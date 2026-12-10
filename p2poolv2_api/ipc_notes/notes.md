# Bitcoin Core IPC in P2Poolv2: working notes

Status: design notes

## How Bitcoin Core does IPC

- From v30, Core can run as separate processes (`bitcoin-node`, `bitcoin-gui`, etc) talking Cap'n Proto RPC over a Unix socket using `libmultiprocess`.
- Start: `bitcoin -m node -ipcbind=unix` or `libexec/bitcoin-node-ipcbind=unix`.
    - Socket: `<datadir>/<chain>/node.sock`.
- External processes can connect to the same socket. The first interface exposed is **Mining**, built for Stratum v2 template providers and pools.

## Decisions

- P2PoolV2 consumes Bitcoin Core IPC mining interface, it doesn't expose an IPC API of its own.
- The IPC client inside the `p2poolv2_api` crate. No new crate. Keeps the capnp dependencies out of `p2poolv2_lib`; since lib does not depend on api, the IPC loop is a producer into lib's `NotifySender`.
- Required rules: GBT runs `check_required_rules()` on every template (`gbt.rs`, `fetch_and_send_template`), but the IPC mining interface returns no rules list. Accepted gap, with a guard: at startup, on every reconnect and on every tip change seen by the `waitNext` loop (one RPC per block, like GBT catching an activation within its poll interval), call `getdeploymentinfo` over RPC and shut down if an active deployment is not in a list of known deployments (the ones Core 30/31 ship, all of which P2Poolv2 handles). Not `SUPPORTED_RULES`: `getdeploymentinfo` also reports `csv`, `taproot` and buried deployments that GBT never marks required (`!`), so that list would always trip. The client only accepts Core 30/31, so a new major with new rules already fails at connect; the guard covers a deployment activating on a supported version. The guard trips on any unknown active deployment, including a new optional one P2Poolv2 would handle fine: intended, conservative. The known-deployments list is per network (signet differs from mainnet). IPC templates leave `rules` empty (only `check_required_rules` reads it). `bitcoindrpc` has no `getdeploymentinfo` call yet; add it. The guard lives inside `start_ipc`, so `p2poolv2_api` gains a `bitcoindrpc` dependency (today it depends only on `p2poolv2_lib`).
- ZMQ + GBT stays as the path for Core < 30 and when `ipc_socket` is unset. It is not dead code; do not remove it.
- Reconnection: if the socket drops or Core restarts, retry connect with backoff, then restart from `createNewBlock`. The `waitNext` timeout doubles as the liveness check.
- CI: IPC tests need a Core 30/31 binary run with `-m node`. When none is available the test skips, it does not fail.
- Shutdown: the IPC future is dropped with the `LocalSet` when `NodeRunner::run` returns. No graceful teardown; Core frees the templates when the connection closes.
- Failure coupling: `start_ipc` is a branch of the `select!` in `NodeRunner::run`, so if it returns, the node shuts down. Intended: an IPC node without templates is useless. `start_ipc` keeps retrying on connection loss and returns only on fatal errors. A panic in a `spawn_local` task does not crash the main thread, but would be swallowed silently, leaving the node running with no templates. So `start_ipc` awaits the loop's `JoinHandle` and turns a `JoinError` into a fatal error: a dead loop is a shutdown, not a silent no-work state. The loop must stay async (no blocking work), since it shares the main thread with the shutdown branch.

Flow:

1. **Bootstrap**: connect, get the `Init` capability, call `makeMining` to get a `Mining` object.
2. **Thread context**: every call names a Core-side thread. Core 30 refuses a call on a thread already running one ("thread busy"), so the client needs a pool of threads. Otherwise a long `waitNext` blocks `submitSolution`.
    - Sizing: the template loop is sequential (`waitNext`, then getters on the new template, then `waitNext`), so one Core-side thread context is enough. A second one is needed only when `submitSolution` (step 5) runs alongside `waitNext`.
3. **Templates**: `createNewBlock(options)` returns a `BlockTemplate` _object_ (not JSON). Methods on it: `getBlockHeader`, `getCoinbaseTx`, `getCoinbaseMerklePath`, `getBlock`, `getTxFees`, `getTxSigops`, etc. Calls can be pipelined on the promised result: one round trip.
4. **Push instead of poll**: `template.waitNext(fee_threshold, timeout)` returns a new template when the tip changes or fees rise. Replaces both `getblocktemplate` polling and ZMQ `hashblock`.
5. **Submit**: `template.submitSolution(version, time, nonce, coinbase)`. Only header fields and coinbase are sent; Core already has the rest.
6. **Lifetime**: templates live server-side. Dropping the reference lets Core free it.

Catches:

- **Protocol differs by version.** Source of truth for method numbers and signatures is the committed verbatim schemas in `schema/v30` and `schema/v31`. Core 31 renumbered methods (`makeMining` @2 -> @3, `submitSolution` @9 -> @7), added a context argument to `createNewBlock` and `checkBlock`, and turned `getCoinbaseTx` from a placeholder transaction into a `CoinbaseTx` struct.
    - Separate generated code per version, and on connect try Core 31's `makeMining` first, fall back to Core 30's on `Unimplemented`.
- **`capnp-rpc` types are not `Send`.** Async tasks, no dedicated OS thread (maintainers' request; core-link used `std::thread` + its own `current_thread` runtime). `start_ipc` owns a `LocalSet` and runs the `RpcSystem` and the template loop with `spawn_local`. Its future is not `Send`, so it cannot be `tokio::spawn`ed: the node awaits it on the main task (`#[tokio::main]` thread), the rest of the node stays on the worker pool.
    - No job channel or `Send + Sync` handle: the template loop is the only caller and uses the capnp objects directly. A channel comes back only if step 5 (`submitSolution`) is built.
- **Core 30 schema defaults `waitNext` options to 0**: always set both.
- Templates have no `min_time` over IPC; use the header's time. Height comes from the coinbase BIP 34 push.

## How P2Poolv2 talks to bitcoind today

- **Templates**: `start_gbt` (`p2poolv2_lib/src/stratum/work/gbt.rs`) polls `getblocktemplate` on an interval and also refetches on a ZMQ hashblock trigger (`stratum/zmq_listener.rs`). Each template is sent as `NotifyCmd::SendToAll { template }` on `NotifySender`.
- **Wiring**: `p2poolv2_node/src/lib.rs` (around line 286) starts the ZMQ listener unconditionally and spawns `start_gbt`. `zmqpubhashblock` is a required `String` in `[stratum]`.
- **Fields stratum reads from `BlockTemplate`**: `version`, `rules` (only `check_required_rules`), `previousblockhash`, `transactions`, `coinbaseaux`, `coinbasevalue`, `weightlimit`, `curtime`, `bits`, `height`, `default_witness_commitment`. Not read: `target`, `mintime`, `mutable`, `noncerange`, `sigoplimit`, `sizelimit`, `longpollid`, `vbavailable`, `vbrequired`.
- **Coinbase fit**: `check_coinbase_fits` (`stratum/work/block_weight.rs`) subtracts the sum of `transactions[].weight` from `weightlimit` and stops the node if the PPLNS coinbase does not fit.
- **Block submission**: `submit_block` in `stratum/message_handlers/submit.rs` sends the full block via `bitcoindrpc` `submitblock`.
- **Template shape**: `BlockTemplate` mirrors GBT JSON, transactions included. Merkle branches are computed locally from txids.

## Mapping

| Today (RPC + ZMQ)               | With IPC                                 |
| ------------------------------- | ---------------------------------------- |
| `getblocktemplate` poll loop    | `createNewBlock`, then `waitNext` loop   |
| ZMQ hashblock trigger           | not needed (`waitNext` wakes on new tip) |
| local `compute_merkle_branches` | `getCoinbaseMerklePath`, or keep local   |
| `submitblock` with full block   | `submitSolution` with header + coinbase  |

P2Poolv2 builds its own coinbase (PPLNS outputs) and share validation inspects the bitcoin block's transactions (`shares/validation/bitcoin_block_validation.rs`).
So the IPC path still needs the full transaction list via `getBlock`, which eats part of the latency gain.

Hex round trip: `getBlock` removes JSON parsing, but converting into the GBT-shaped `BlockTemplate` re-encodes every transaction as hex (`TemplateTransaction.data`, `txid`, `hash` in `stratum/work/block_template.rs`), roughly 4 MB per full template, which `From<&TemplateTransaction>` then hex-decodes and deserializes again. Likely a bigger cost than `getBlock` itself. Accepted for the first version to keep lib untouched. Later: carry decoded `bitcoin::Transaction`s; `BlockTemplate<T>` is already generic over the transaction type, but `NotifyCmd::SendToAll` pins it to the default `TemplateTransaction`.

## Planned layout inside `p2poolv2_api`

```
p2poolv2_api/
  schema/v30/*.capnp, schema/v31/*.capnp   # verbatim from Core + libmultiprocess
  src/ipc/
    mod.rs            # pub use, start_ipc
    generated/        # committed capnp output, v30 + v31
    client.rs         # connect, v31->v30 fallback, Core-side thread handles (runs inside the LocalSet)
    template.rs       # IPC template -> lib BlockTemplate
    template_loop.rs  # createNewBlock + waitNext loop -> NotifySender
```

New dependencies: `capnp`, `capnp-rpc`, `tokio-util` (compat, to adapt tokio `UnixStream` for capnp-rpc), and workspace crate `bitcoindrpc` (deployment guard).

## Steps

1. Port the IPC client from core-link: schemas, generated code, `client.rs`, live regtest test. Plain return types, no `bitcoin-node-api` traits. Drop the worker thread, its runtime and the job channel; keep version fallback and Core-side thread handles. First check, gating step 2: confirm `createNewBlock` options accept `block_reserved_weight` in both the v30 and v31 schemas. If not, fall back to `weightlimit` = consensus max and keep requiring `blockreservedweight` in bitcoin.conf, documenting that a lowered `blockmaxweight` is then misjudged.
2. `template.rs`: IPC template -> `BlockTemplate`. Unread GBT-only fields get defaults (see "Fields stratum reads"). Per-tx `weight` is computed from the transactions decoded from `getBlock` (CPU only, no extra round trip). `weightlimit` is NOT the consensus max: hardcoding it would misjudge a lowered `blockmaxweight`, the case `check_coinbase_fits` exists to catch. Instead pass `block_reserved_weight = RECOMMENDED_RESERVED_WEIGHT` (104,000 WU, `stratum/work/block_weight.rs`: the largest coinbase with 500 payees, the value the README and bundled bitcoin.conf already use) in `createNewBlock` options, so Core fills transactions only up to `blockmaxweight - reserved` whatever its config, and set `weightlimit = sum of tx weights + block_reserved_weight`, a safe lower bound for `check_coinbase_fits`. No new config option; IPC operators need no `blockreservedweight` in bitcoin.conf. The reservation is fixed while the PPLNS window grows, same as the GBT path's bitcoin.conf value. Stricter than GBT on a light mempool (available is always exactly the reservation), so past 500 payees the node stops even when the block would fit; acceptable, as the reservation is the documented ceiling. Verify against Core's `BlockAssembler` before wiring. Also settle `coinbase_output_max_additional_sigops` here.
3. `template_loop.rs`: `start_ipc(socket, notify_tx, bitcoind_rpc)` runs `createNewBlock` then loops on `waitNext`, sending each template on `NotifySender`. `waitNext` wakes on both tip changes and fee rises: the loop compares the new template's `previousblockhash` with the previous one and runs the deployment guard only when it differs. Order on a tip change: send the template on `NotifySender` first, then run the guard. Running the guard first would add one RPC round trip to the block-found -> notify path, the latency issue #404 exists to cut; a just-activated rule still stops the node one RPC later.
4. Config and wiring: optional `ipc_socket` in `[stratum]`, next to `zmqpubhashblock`, which becomes optional (required only when `ipc_socket` is unset). `build_node` branches: with `ipc_socket`, build the RPC client from `[bitcoinrpc]` for `start_ipc`, skip `ZmqListener.start` and `start_gbt` entirely, and hand `start_ipc` to `NodeRunner` to await on the main task (a branch of its `select!`, not `tokio::spawn`); else keep ZMQ + GBT as today. Document in `config.sample.toml`.
5. Latency metric: issue #404 is about time from "bitcoin block found" to stratum notify, so measure it. Add a metric for that duration on both paths: from the ZMQ hashblock trigger on GBT, from `waitNext` returning on IPC, to the `NotifyCmd::SendToAll` send. See `docs/architecture/metrics.md`. Without it the IPC gain is unproven.
6. Optional, later: submission via `submitSolution` through a channel. Until then `submitblock` stays on `bitcoindrpc` even with `ipc_socket` set, so the bitcoind RPC config remains required. Once jobs submit via `submitSolution`, each job must keep its capnp template reference alive; dropping it lets Core free the template the solution targets.

## Open questions

- `createNewBlock` options: `block_reserved_weight = RECOMMENDED_RESERVED_WEIGHT` decided in step 2 (pending the schema check in step 1 and `BlockAssembler`); `coinbase_output_max_additional_sigops` still open, tracked in step 2.
- Read `docs/architecture/async-flow.md` before step 3 to fit the loop into the worker/channel topology.
