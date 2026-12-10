# Bitcoin Core IPC in P2Poolv2: working notes

Status: design notes

## How Bitcoin Core does IPC

- From v30, Core can run as separate processes (`bitcoin-node`, `bitcoin-gui`, etc) talking Cap'n Proto RPC over a Unix socket using `libmultiprocess`.
- Start: `bitcoin -m node -ipcbind=unix` or `libexec/bitcoin-node-ipcbind=unix`.
    - Socket: `<datadir>/<chain>/node.sock`.
- External processes can connect to the same socket. The first interface exposed is **Mining**, built for Stratum v2 template providers and pools.

## Decisions

- P2PoolV2 consumes Bitcoin Core IPC mining interface, it doesn't expose an IPC API of its own.
- The IPC client inside the `p2poolv2_api` crate. No new crate.
- ZMQ + GBT stays as the path for Core < 30 and when `ipc_socket` is unset. It is not dead code; do not remove it.
- Reconnection: if the socket drops or Core restarts, retry connect with backoff, then restart from `createNewBlock`. The `waitNext` timeout doubles as the liveness check.
- CI: IPC tests need a Core 30/31 binary run with `-m node`. When none is available the test skips, it does not fail.

Flow:

1. **Bootstrap**: connect, get the `Init` capability, call `makeMining` to get a `Mining` object.
2. **Thread context**: every call names a Core-side thread. Core 30 refuses a call on a thread already running one ("thread busy"), so the client needs a pool of threads. Otherwise a long `waitNext` blocks `submitSolution`.
3. **Templates**: `createNewBlock(options)` returns a `BlockTemplate` _object_ (not JSON). Methods on it: `getBlockHeader`, `getCoinbaseTx`, `getCoinbaseMerklePath`, `getBlock`, `getTxFees`, `getTxSigops`, etc. Calls can be pipelined on the promised result: one round trip.
4. **Push instead of poll**: `template.waitNext(fee_threshold, timeout)` returns a new template when the tip changes or fees rise. Replaces both `getblocktemplate` polling and ZMQ `hashblock`.
5. **Submit**: `template.submitSolution(version, time, nonce, coinbase)`. Only header fields and coinbase are sent; Core already has the rest.
6. **Lifetime**: templates live server-side. Dropping the reference lets Core free it.

Catches:

- **Protocol differs by version.** Core 31 renumbered methods (`makeMining` @2 -> @3, `submitSolution` @9 -> @7), added a context argument to `createNewBlock` and `checkBlock`, and turned `getCoinbaseTx` from a placeholder transaction into a `CoinbaseTx` struct.
    - Separate generated code per version, and on connect try Core 31's `makeMining` first, fall back to Core 30's on `Unimplemented`.
- **`capnp-rpc` types are not `Send`.** Async tasks, no dedicated OS thread (maintainers' request; core-link used `std::thread` + its own `current_thread` runtime). `start_ipc` owns a `LocalSet` and runs the `RpcSystem` and the template loop with `spawn_local`. Its future is not `Send`, so it cannot be `tokio::spawn`ed: the node awaits it on the main task (`#[tokio::main]` thread), the rest of the node stays on the worker pool.
    - No job channel or `Send + Sync` handle: the template loop is the only caller and uses the capnp objects directly. A channel comes back only if step 5 (`submitSolution`) is built.
- **Core 30 schema defaults `waitNext` options to 0**: always set both.
- Templates have no `min_time` over IPC; use the header's time. Height comes from the coinbase BIP 34 push.

## How P2Poolv2 talks to bitcoind today

- **Templates**: `start_gbt` (`p2poolv2_lib/src/stratum/work/gbt.rs`) polls `getblocktemplate` on an interval and also refetches on a ZMQ hashblock trigger (`stratum/zmq_listener.rs`). Each template is sent as `NotifyCmd::SendToAll { template }` on `NotifySender`.
- **Wiring**: `p2poolv2_node/src/lib.rs` (around line 286) starts the ZMQ listener and spawns `start_gbt`.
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

New dependencies: `capnp`, `capnp-rpc`, `tokio-util` (compat, to adapt tokio `UnixStream` for capnp-rpc).

## Steps

1. Port the IPC client from core-link: schemas, generated code, `client.rs`, live regtest test. Plain return types, no `bitcoin-node-api` traits. Drop the worker thread, its runtime and the job channel; keep version fallback and Core-side thread handles.
2. `template.rs`: IPC template -> `BlockTemplate`. First check which `BlockTemplate` fields stratum actually reads, to pick defaults for GBT-only fields (`longpollid`, `vbavailable`, etc.). Also resolve the `createNewBlock` options open question here, before wiring: the PPLNS coinbase must fit `block_reserved_weight` / sigops limits or the solved block is rejected.
3. `template_loop.rs`: `start_ipc(socket, notify_tx)` runs `createNewBlock` then loops on `waitNext`, sending each template on `NotifySender`.
4. Config and wiring: optional `ipc_socket` in the bitcoin config. In `p2poolv2_node/src/lib.rs`, when set, await `start_ipc` on the main task (e.g. a branch of the `select!` in `NodeRunner::run`, not `tokio::spawn`), else keep ZMQ + GBT. Document in `config.sample.toml`.
5. Optional, later: submission via `submitSolution` through a channel.

## Open questions

- Which `BlockTemplate` fields does stratum read?
- `createNewBlock` options to pass (`block_reserved_weight`, `coinbase_output_max_additional_sigops`) given P2Poolv2's coinbase size.
- Read `docs/architecture/async-flow.md` before step 3 to fit the loop into the worker/channel topology.
