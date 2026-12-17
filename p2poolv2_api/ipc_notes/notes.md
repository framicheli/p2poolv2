# Bitcoin Core IPC in P2Poolv2: working notes

Status: design notes. See [upstream checks and regtest timings](#upstream-checks-and-regtest-timings) for pinned sources, benchmark methodology and limitations.

Start with full templates. With 1,000 synthetic transactions, median ZMQ + GBT vs full IPC latency was 16.36 vs 5.33 ms on Core 30.4 and 16.38 vs 6.29 ms on 31.0. Full IPC was slower on empty templates. These are local core-link measurements from the mining request, not P2Poolv2 or miner delivery timings. Measure through the Stratum write before adding deferred transaction retrieval.

Ownership: issue #404 is assigned to johnnyasantoss, who wrote bitcoin-capnp (https://github.com/johnnyasantoss/bitcoin-capnp). Agree with him on the source before step 1. Prefer [core-link](#client-comparison). Check whether upstream can support our reservation options and runtime before porting.

## How Bitcoin Core does IPC

- From v30, Core can run as separate processes (`bitcoin-node`, `bitcoin-gui`, etc) talking Cap'n Proto RPC over a Unix socket using `libmultiprocess`.
- Start: `bitcoin -m node -ipcbind=unix` or `libexec/bitcoin-node -ipcbind=unix`.
    - Socket: `<datadir>/<chain>/node.sock`.
- External processes can connect to the same socket. The first interface exposed is **Mining**, built for Stratum v2 template providers and pools.

## Decisions

- P2Poolv2 consumes Bitcoin Core IPC mining interface, it doesn't expose an IPC API of its own.
- The IPC client inside the `p2poolv2_api` crate. No new crate. Keeps the capnp dependencies out of `p2poolv2_lib`; since lib does not depend on api, the IPC loop is a producer into lib's `NotifySender`.
- Required rules: GBT runs `check_required_rules()` on every template (`gbt.rs`, `fetch_and_send_template`), but the IPC mining interface returns no rules list. At startup, on reconnect and whenever the template parent changes, call `getdeploymentinfo(previousblockhash)` over RPC. Both versions report rules active for the next block on that parent. Overlap the check with transaction retrieval, but do not publish until it succeeds. Shut down on an unknown active deployment. This guard is not equivalent to GBT's required-rule list. Not `SUPPORTED_RULES`: `getdeploymentinfo` also reports `csv`, `taproot` and buried deployments that GBT never marks required (`!`), so that list would always trip. Protocol probing and deployment checks serve different purposes: a compatible Mining interface does not guarantee compatible consensus rules. The guard trips on any unknown active deployment, including a new optional one P2Poolv2 would handle fine: intended, conservative. The known-deployments list is per network (signet differs from mainnet). IPC templates leave `rules` empty (only `check_required_rules` reads it, and an empty list passes it: it only rejects `!`-prefixed rules missing from `SUPPORTED_RULES`). `bitcoindrpc` has no `getdeploymentinfo` call yet; add it. The guard lives inside `start_ipc`, so `p2poolv2_api` gains a `bitcoindrpc` dependency (today it depends only on `p2poolv2_lib`).
- ZMQ + GBT stays as the path for Core < 30 and when `ipc_socket` is unset. It is not dead code; do not remove it.
- Version detection: the `makeMining` probe is the check, not the Core version number. Core bumps `makeMining`'s ordinal whenever the Mining interface breaks and leaves a stub at the old one (v31 `init.capnp`: `makeMiningOld2 @2 () -> ()`). Fall back to v30 only on `Unimplemented` from the v31 probe (@3). The probe selected the correct protocol on 30.4 and 31.0. Do not assume how future stubs respond; reject errors or missing capabilities. No `getnetworkinfo` version gate: it would add nothing to the probe and would reject Knots, which numbers its versions differently (bitcoin-capnp's README says Knots works over IPC), and a compatible later Core until a P2Poolv2 release.
- Network check: at connect (and every reconnect), compare `getblockchaininfo.chain` over RPC with the P2Poolv2 network; a mismatch is fatal. This checks only the RPC endpoint. The parent-specific deployment check also requires RPC to recognize the IPC parent, not necessarily to have it as its current tip. An unknown parent may mean temporary lag or a misconfigured socket. Do not publish that work. A shared parent does not prove process identity.
- Reconnection: if the socket drops or Core restarts, retry connect with backoff (1 s doubling to a 30 s cap, no attempt limit: Core restarts and long reindexes are normal; log every attempt), then restart from `createNewBlock`. Error classes, following core-link's `ipc_err`: `capnp::ErrorKind::Disconnected` (socket closed, Core restart) and a hung Core (below) reconnect; every other error (`Unimplemented` on a call after connect, schema mismatch, failed conversion, network check, deployment guard) is fatal. No retry-in-place.
- `waitNext` timeout: 10 s, passed in **milliseconds** (`10_000.0`): the capnp field is a `MillisecondsDouble`, so `10.0` means 10 ms and a hot spin. Same value as core-link's `WAIT_NEXT_SLICE`, whose reason also applies: a call dropped mid-wait (shutdown, reconnect) leaves Core holding the thread for at most one slice. A timeout returns no template; on a quiet chain about 60 per block are normal, not a fault.
- Hung Core: an empty `waitNext` result shows Core is alive; a hung Core is one where the call does not return at all. Wrap each `waitNext` in a client-side `tokio::time::timeout` of the `waitNext` timeout plus 5 s of slack; expiry reconnects.
- Template refresh: `fee_threshold = MAX_MONEY` (no wake on fee rises) for the first version, and when a `waitNext` times out after the GBT path's poll interval has passed since the last template, call `createNewBlock` again for a fresh template (sequential: no call runs beside the pending `waitNext`). Reproduces today's GBT poll (which already pays for a full template every interval) without guessing a fee threshold. A real `fee_threshold` can replace the interval later. `waitNext` then wakes only on tip changes, so every template it returns is a new tip.
- Heavy work off the main thread: decoding `getBlock` (up to 4 MB), hex-encoding every transaction and building `BlockTemplate` is tens of milliseconds of CPU per template, which must not run on the main task that also hosts the shutdown branch. The capnp read stays in the `LocalSet`; once the bytes are copied out they are `Send`, so the conversion runs in `tokio::task::spawn_blocking`. Tradeoff, stated: core-link and bitcoin-capnp both give capnp a dedicated OS thread instead, which isolates the `!Send` work and the decode from the node at the cost of one thread; this design keeps the maintainers' "no dedicated thread" and moves only the CPU work off the main task.
- Socket access: Unix file permissions on `node.sock` are the only access control; P2Poolv2 must run as a user that can open it. Core 30.4 and 31.0 both served two simultaneous IPC clients with matching template parents.
- CI: IPC tests need a Core 30/31 binary run with `-m node`. When none is available the test skips, it does not fail.
- Shutdown: the IPC future is dropped with the `LocalSet` when `NodeRunner::run` returns. No graceful teardown; Core frees the templates when the connection closes. Considered and not used: `BlockTemplate.destroy @0` (both versions), `interruptWait` (30.4 and 31.0, absent in 30.0), `Mining.interrupt @6` (v31). Closing the connection does the same, and a pending `waitNext` holds Core's thread for at most one 10 s slice.
- Initial block download: Core 30.4 `createNewBlock` waits for a tip, not IBD completion. Core 31.0 waits through IBD by default (see `cooldown` below). Check `isInitialBlockDownload` at startup and reconnect before serving work on a syncing network. Define an explicit bootstrap policy for isolated networks before wiring the loop.
- Failure coupling: `start_ipc` is a branch of the `select!` in `NodeRunner::run`, so if it returns, the node shuts down. Intended: an IPC node without templates is useless. `start_ipc` keeps retrying on connection loss and returns only on fatal errors. A panic in a `spawn_local` task does not crash the main thread, but would be swallowed silently, leaving the node running with no templates. So `start_ipc` awaits the loop's `JoinHandle` and turns a `JoinError` into a fatal error: a dead loop is a shutdown, not a silent no-work state. The loop must stay async (no blocking work), since it shares the main thread with the shutdown branch; the template conversion goes to `spawn_blocking` (see "Heavy work off the main thread").

Flow:

1. **Bootstrap**: connect, get the `Init` capability, call `makeMining` to get a `Mining` object.
2. **Thread context**: every call names a Core-side thread. Core 30 refuses a call on a thread already running one ("thread busy"), so the client needs a pool of threads. Otherwise a long `waitNext` blocks `submitSolution`.
    - Sizing: one Core-side thread per call in flight. The loop is sequential between templates, but the getters on a new template (`getBlockHeader`, `getCoinbaseTx`, `getCoinbaseMerklePath`, `getBlock`, `getTxFees`) run concurrently to make one round trip, so each needs its own thread; one shared thread would hit "thread busy" on Core 30. Port core-link's lease pool as is (`Lease`, `lease()` in `version.rs`): idle threads are reused, a new one is made with `ThreadMap.makeThread` when all are busy, and a thread whose call was dropped mid-flight is not pooled again. It also covers `submitSolution` (step 6) running beside `waitNext`.
3. **Templates**: `createNewBlock(options)` returns a `BlockTemplate` _object_ (not JSON). Methods on it: `getBlockHeader`, `getCoinbaseTx`, `getCoinbaseMerklePath`, `getBlock`, `getTxFees`, `getTxSigops`, etc. Calls can be pipelined on the promised result: one round trip (needs one Core-side thread per concurrent call, see Thread context).
4. **Push instead of poll**: `template.waitNext(fee_threshold, timeout)` returns a new template when the tip changes or fees rise. Replaces ZMQ `hashblock` and, once a `fee_threshold` is chosen, `getblocktemplate` polling (the first version keeps a refresh interval, see "Template refresh").
5. **Submit**: `template.submitSolution(version, time, nonce, coinbase)`. Only header fields and coinbase are sent; Core already has the rest.
6. **Lifetime**: templates live server-side. Dropping the reference lets Core free it.

Catches:

- **Protocol differs by version.** Source of truth for method numbers and signatures is the committed verbatim schemas in `schema/v30` and `schema/v31`. Core 31 renumbered methods (`makeMining` @2 -> @3, `submitSolution` @9 -> @7, `getCoinbaseMerklePath` @8 -> @6, `waitNext` @10 -> @8), added a context argument to `createNewBlock` and `checkBlock`, added a `cooldown: Bool = true` argument to `createNewBlock` and `Mining.interrupt @6`, removed `getCoinbaseCommitment` and `getWitnessCommitmentIndex`, and turned `getCoinbaseTx` from a placeholder transaction into a `CoinbaseTx` struct (`blockRewardRemaining`, `requiredOutputs`, `scriptSigPrefix`, ...).
    - Separate generated code per version, and on connect try Core 31's `makeMining` first, fall back to Core 30's on `Unimplemented`.
- **`capnp-rpc` types are not `Send`.** Async tasks, no dedicated OS thread (maintainers' request; core-link used `std::thread` + its own `current_thread` runtime). `start_ipc` owns a `LocalSet` and runs the `RpcSystem` and the template loop with `spawn_local`. Its future is not `Send`, so it cannot be `tokio::spawn`ed: the node awaits it on the main task (`#[tokio::main]` thread), the rest of the node stays on the worker pool.
    - No job channel or `Send + Sync` handle: the template loop is the only caller and uses the capnp objects directly. A channel comes back only if step 6 (`submitSolution`) is built.
- **Core 30's schema has no defaults, so every unset option field is 0 or `false`**: always set every field of both option structs. `BlockWaitOptions`: `timeout` (milliseconds) and `feeThreshold`. `BlockCreateOptions`: `useMempool = true` (unset, Core 30 returns empty templates), `blockReservedWeight` (step 2) and `coinbaseOutputMaxAdditionalSigops` (step 2). core-link's `create` and `wait_next` do this.
- **`cooldown` (v31 `createNewBlock`, default `true`)**: waits through IBD, then waits in 3-20 second windows while headers are ahead, extending the deadline on progress. This is not a fixed delay on each tip. Fresh regtest or isolated signet can wait indefinitely for a first recent block. The `waitNext` watchdog does not cover `createNewBlock`.
- Templates have no `min_time` over IPC; use the header's time. Height comes from the coinbase BIP 34 push (first scriptSig push, a script number); a missing or malformed push is a fatal error. Port core-link's `bip34_height` and its tests.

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

Field by field, for the `BlockTemplate` fields stratum reads (step 2):

| `BlockTemplate` field        | IPC source                                                                                                                                                        |
| ---------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `version`                    | `getBlockHeader`                                                                                                                                                  |
| `previousblockhash`          | `getBlockHeader`                                                                                                                                                  |
| `bits`                       | `getBlockHeader` (bitcoin nBits for the notify; share difficulty is ASERT, not this)                                                                              |
| `curtime`                    | `getBlockHeader` time (no `min_time` over IPC)                                                                                                                    |
| `height`                     | coinbase BIP 34 push                                                                                                                                              |
| `transactions`               | `getBlock`, minus the coinbase; `txid`, `hash`, `weight`, `fee` computed / from `getTxFees`                                                                       |
| `coinbasevalue`              | v30: sum of the placeholder coinbase's outputs that are not the commitment; v31: `CoinbaseTx.blockRewardRemaining` (core-link `Parts`)                            |
| `default_witness_commitment` | v30: `getCoinbaseCommitment` (@6); v31: the single entry of `CoinbaseTx.requiredOutputs`; more than one required output is fatal, since P2Poolv2 appends only one |
| `coinbaseaux`                | empty map (`parse_flags(None)` pushes `0x00`, same as Core's GBT empty flags)                                                                                     |
| `weightlimit`                | must bound actual transaction weight plus required reservation; do not infer headroom from the IPC request (step 2)                                                                  |
| `rules`                      | empty; parent-specific deployment check required before publication                                                                                                                                |

Port core-link's `Parts::from_placeholder` (v30) and `Parts::new` (v31) for the coinbase fields, with the `core30_placeholder_becomes_a_coinbase` test and its Core 30.4 fixture. The coinbase `version`, `sequence` and `lock_time` Core 31 sends match what P2Poolv2 already builds (BIP 54: `lock_time = height - 1`, sequence `0xfffffffe`, `stratum/work/coinbase.rs`); assert that in a test so a change on either side is caught.

P2Poolv2 builds its own coinbase (PPLNS outputs) and share validation inspects the bitcoin block's transactions (`shares/validation/bitcoin_block_validation.rs`).
So the IPC path still needs the full transaction list via `getBlock`, which eats part of the latency gain.

Hex round trip: `getBlock` removes JSON parsing, but converting into the GBT-shaped `BlockTemplate` re-encodes every transaction as hex (`TemplateTransaction.data`, `txid`, `hash` in `stratum/work/block_template.rs`), roughly 4 MB per full template, which `From<&TemplateTransaction>` then hex-decodes and deserializes again. This cost was not measured by the core-link benchmark. Keep the existing transaction representation for the first version. Later: carry decoded `bitcoin::Transaction`s; `BlockTemplate<T>` is already generic over the transaction type, but `NotifyCmd::SendToAll` pins it to the default `TemplateTransaction`.

Critical path: keep `getBlock` and actual transaction weights before notify. In the populated regtest runs, fetching and decoding transactions added about 1.5 ms to median IPC metadata latency. If step 5 shows a bottleneck, measure the hex round trip first. Publishing from header, coinbase and `getCoinbaseMerklePath` alone would need a reliable weight bound and a plan for shares or solutions arriving before transactions are available.

## Upstream checks and regtest timings

### Bitcoin Core sources

- **Reservation precedence:** [30.4 `createNewBlock`](https://github.com/bitcoin/bitcoin/blob/v30.4/src/node/interfaces.cpp#L960-L968) copies the IPC options before [applying `-blockreservedweight`](https://github.com/bitcoin/bitcoin/blob/v30.4/src/node/miner.cpp#L96-L114). [30.0 does the same](https://github.com/bitcoin/bitcoin/blob/v30.0/src/node/miner.cpp#L96-L113). [31.0](https://github.com/bitcoin/bitcoin/blob/v31.0/src/node/miner.cpp#L82-L115) consults the flag only if there is no explicit IPC reservation. See step 2 for the weight checks this requires.
- **IBD and cooldown:** [30.4](https://github.com/bitcoin/bitcoin/blob/v30.4/src/node/interfaces.cpp#L945-L968) waits for a tip, not IBD completion. [31.0](https://github.com/bitcoin/bitcoin/blob/v31.0/src/node/interfaces.cpp#L960-L995) defaults to `cooldown = true`, which waits through IBD and then [while headers are ahead](https://github.com/bitcoin/bitcoin/blob/v31.0/src/node/miner.cpp#L458-L489).
- **Deployment guard:** both [30.4](https://github.com/bitcoin/bitcoin/blob/v30.4/src/rpc/blockchain.cpp#L1425-L1478) and [31.0](https://github.com/bitcoin/bitcoin/blob/v31.0/src/rpc/blockchain.cpp#L1453-L1510) accept a block hash for `getdeploymentinfo`; `active` covers the next block on that parent.
- **Protocol:** the init and mining schemas for [30.4](https://github.com/bitcoin/bitcoin/blob/v30.4/src/ipc/capnp/mining.capnp) and [31.0](https://github.com/bitcoin/bitcoin/blob/v31.0/src/ipc/capnp/mining.capnp) matched core-link byte for byte. [30.0](https://github.com/bitcoin/bitcoin/blob/v30.0/src/ipc/capnp/mining.capnp) lacks `interruptWait`. The live probe selected the correct protocol on 30.4 and 31.0, and both served two concurrent clients with matching parents.

### Client comparison

[core-link 3b50b33](https://github.com/framicheli/core-link/tree/3b50b338c941148a5be9b7a185a449145b429a0b/crates/bitcoin-core-ipc/src) commits generated bindings, probes v31 then v30, leases threads per call, converts timeouts to milliseconds, uses 10 s wait slices and tests a real Core 30.4 placeholder coinbase. Its public `template()` and `transactions()` already separate metadata from transaction retrieval. Its [options](https://github.com/framicheli/core-link/blob/3b50b338c941148a5be9b7a185a449145b429a0b/crates/bitcoin-core-ipc/src/version.rs#L14-L18) reserve 8,000 WU and 400 sigop cost, not the P2Poolv2 budget. Its runtime uses a dedicated thread. Preserve Apache-2.0 notices if porting.

[bitcoin-capnp 24a3883](https://github.com/johnnyasantoss/bitcoin-capnp/blob/24a38834c45548952998c6b510cf2f7fb5a831a3/src/actor.rs#L761-L797) has unfinished coinbase handlers. Its actor initializes one thread client; its schema uses Core 31 `makeMining @3` without a v30 fallback. [build.rs](https://github.com/johnnyasantoss/bitcoin-capnp/blob/24a38834c45548952998c6b510cf2f7fb5a831a3/build.rs) needs the external `capnp` compiler and schema includes. Despite the nightly requirement in its justfile, `cargo +stable check --lib` passed with Rust 1.100.0 and Cap'n Proto 1.6.1 (two warnings). Rust 1.89 compatibility and live interoperability were not tested.

### Local regtest benchmark

Median / p95 in milliseconds, 100 paired tip changes per row after 5 warmups. All times start just before issuing `generateblock`, so include local mining, RPC and validation, not network discovery or Stratum delivery.

| Core | Non-coinbase txs | ZMQ + GBT | IPC metadata | IPC metadata then transactions |
| --- | ---: | ---: | ---: | ---: |
| 30.4 | 0 | 5.03 / 10.85 | 5.17 / 12.14 | 5.93 / 12.71 |
| 31.0 | 0 | 4.75 / 9.75 | 4.87 / 10.13 | 5.70 / 11.21 |
| 30.4 | 1,000 | 16.36 / 16.86 | 3.89 / 4.17 | 5.33 / 5.74 |
| 31.0 | 1,000 | 16.38 / 17.81 | 4.77 / 5.44 | 6.29 / 6.95 |

Full IPC was faster in all 100 populated pairs on each version, but only one of 200 empty pairs. Both paths competed on the same node. The workload was synthetic, not a mainnet sample.

- **Environment:** Apple Silicon macOS, temporary release-mode Rust harness against the pinned core-link clients, fresh isolated `test-node` regtest per row. Official [30.4](https://bitcoincore.org/bin/bitcoin-core-30.4/SHA256SUMS) and [31.0](https://bitcoincore.org/bin/bitcoin-core-31.0/SHA256SUMS) binaries checked against published SHA256 sums.
- **Workload:** spend mature P2WSH `OP_TRUE` coinbases independently, each with a P2PKH payout, 800-byte `OP_RETURN` payload and 10,000 sat fee. Mine empty blocks with `generateblock(address, [])` to retain the same mempool.
- **Timing:** run the `hashblock` subscription and `wait_next` concurrently, allowing 15 ms for the wait to arm before mining. Check both parents against the generated hash and assert the IPC transaction count. Use nearest-rank p95.
- **Endpoints:** GBT ends after core-link parses JSON and computes the Merkle path, retaining hex transactions. IPC metadata includes header, coinbase and Merkle path. Full IPC adds `transactions()`, including block decode, fees and sigops. The benchmark excludes P2Poolv2 hex re-encoding, deployment checks, payout calculation and Stratum writes.

## Planned layout inside `p2poolv2_api`

```
p2poolv2_api/
  schema/v30/*.capnp, schema/v31/*.capnp   # verbatim from Core + libmultiprocess (MIT)
  schema/v30/SOURCE, schema/v31/SOURCE     # Core tag + commit each schema was copied from
  src/ipc/
    mod.rs            # pub use, start_ipc
    generated/        # committed capnp output, v30 + v31
    client.rs         # connect, v31->v30 fallback, Core-side thread lease pool (runs inside the LocalSet)
    template.rs       # IPC template -> lib BlockTemplate
    template_loop.rs  # createNewBlock + waitNext loop -> NotifySender
```

New dependencies: `capnp`, `capnp-rpc`, `tokio-util` (compat, to adapt tokio `UnixStream` for capnp-rpc), and workspace crate `bitcoindrpc` (deployment guard).

## Steps

Order: step 5 (latency metric) first, on the GBT path only, to have a baseline before any IPC code; then steps 1 to 4, then the IPC side of step 5.

1. Port the IPC client from core-link: schemas, generated code, `client.rs`, live regtest test. Plain return types, no `bitcoin-node-api` traits. Drop the worker thread, its runtime and the job channel; keep version fallback and the Core-side thread lease pool. Also port `bip34_height`, `Parts::from_placeholder` / `Parts::new` and their unit tests. Reconnection is new code: core-link does not reconnect (its event stream ends after a transport error). The init and mining schemas matched Core 30.4 and 31.0 byte for byte. Preserve upstream license notices. Cover protocol selection, concurrent clients, startup during sync and reconnect in live tests.
2. `template.rs`: IPC template -> `BlockTemplate`. Unread GBT-only fields get defaults (see "Fields stratum reads"). Per-tx `weight` is computed from the transactions decoded from `getBlock` (CPU only, no extra round trip). Request `use_mempool = true` and `block_reserved_weight = RECOMMENDED_RESERVED_WEIGHT` (104,000 WU for 500 payees, `stratum/work/block_weight.rs`).
    - Weight: Core 30.0 and 30.4 apply `bitcoin.conf`'s `blockreservedweight` over the request; Core 31.0 honors the explicit IPC value instead. On v30, an 8,000 WU setting can defeat the 104,000 WU request. Never set `weightlimit` to transaction weight plus the requested reservation without an independent bound. Before publication, ensure actual non-coinbase transaction weight plus `required_reserved_weight` (header, transaction count and PPLNS coinbase) fits the 4,000,000 WU consensus limit. This alone does not enforce a lower operator `blockmaxweight`; resolve that before wiring. Test conflicting reservations on full templates and document version-specific remediation in errors, `config.sample.toml` and release notes.
    - Sigops: Stratum username validation accepts P2PKH. Each such output costs 4 sigop units, so 500 need 2,000 before any additional outputs. P2WPKH and P2TR outputs cost 0. Size `coinbase_output_max_additional_sigops` for the worst complete payout, not core-link's 400. Track the existing GBT gap separately.
    - Testability: split `template.rs` into a thin capnp read and a pure conversion function taking the decoded header, coinbase, transactions and fees (plain `bitcoin` types) and returning `BlockTemplate`. Unit-test the conversion for both v30 and v31 coinbase shapes without a Core binary, since CI skips the live IPC tests when no Core 30/31 is available. Same for the deployment guard: a pure function over the parsed `getdeploymentinfo` result.
3. `template_loop.rs`: `start_ipc(socket, notify_tx, bitcoind_rpc)` runs `createNewBlock` then loops on `waitNext`, sending each template on `NotifySender`. With `fee_threshold = MAX_MONEY`, `waitNext` wakes on tip changes. Check the parent of every template, including periodic `createNewBlock` refreshes that can race a tip change. On the first template of each connection or a changed parent, start `getdeploymentinfo(previousblockhash)` as soon as the header is available, alongside transaction retrieval. Publish only after conversion and the guard succeed. Reuse a successful check only for the same parent on the same connection. `NotifySender` is bounded; the loop awaiting a slow notifier is fine, since templates arrive at most once per tip change or refresh interval and the next `waitNext` simply starts later.
4. Config and wiring: optional `ipc_socket` in `[stratum]`, next to `zmqpubhashblock`, which becomes optional (required only when `ipc_socket` is unset). `build_node` branches: with `ipc_socket`, build the RPC client from `[bitcoinrpc]` for `start_ipc`, skip `ZmqListener.start` and `start_gbt` entirely, and hand `start_ipc` to `NodeRunner` to await on the main task (a branch of its `select!`, not `tokio::spawn`); else keep ZMQ + GBT as today. If both `ipc_socket` and `zmqpubhashblock` are set, IPC wins and the node logs a warning that `zmqpubhashblock` is ignored. Document in `config.sample.toml`.
5. Latency metric: establish the GBT baseline first. For each new Bitcoin parent, measure from the local trigger (ZMQ `hashblock` or `waitNext` returning) through the first successful Stratum `mining.notify` write for that parent. Record template enqueue and prepared-notify publication as intermediate points, not delivery. This includes queueing, payout calculation, coinbase construction and Merkle work. Exclude same-tip refreshes. Neither trigger measures network discovery, and `waitNext` returns after Core builds the template. Use a common external start for paired regtest comparisons, as in the [local regtest benchmark](#local-regtest-benchmark). See `docs/architecture/metrics.md`.
6. Optional, later: submission via `submitSolution` through a channel. Until then `submitblock` stays on `bitcoindrpc` even with `ipc_socket` set, so the bitcoind RPC config remains required. Once jobs submit via `submitSolution`, each job must keep its capnp template reference alive; dropping it lets Core free the template the solution targets.

## Open questions

- Before step 2: how do we enforce a lower operator `blockmaxweight` when the effective reservation is unknown on Core 30? What is the worst sigop cost including additional coinbase outputs?
- Agree with johnnyasantoss on core-link reuse vs porting and upstream changes (see Ownership).
- Define isolated-network bootstrap, handling for a stalled `createNewBlock`, and retry vs fatal policy when RPC does not recognize the IPC parent.
- Read `docs/architecture/async-flow.md` before step 3 to fit the loop into the worker/channel topology.
