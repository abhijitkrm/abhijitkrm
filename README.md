# Hi, I am Abhijit

**Full Stack & Blockchain Engineer**

[abhijitkrm.com](https://abhijitkrm.com) · [hi@abhijitkrm.com](mailto:hi@abhijitkrm.com) · [github.com/abhijitkrm](https://github.com/abhijitkrm) · Remote/Bengaluru

---

8+ years building scalable systems, secure smart contracts, and high-performance applications across blockchain and trading systems. A disciplined, competitive builder; focused on reliability, clarity, and technology with real-world impact.

## Open Source Contributions

Bugs found while running a live Cosmos-EVM testnet, reported upstream with a reproducing test, then fixed.

| Repo | PR | Fix | Status |
|---|---|---|---|
| cosmos/evm | [#1324](https://github.com/cosmos/evm/pull/1324) | EVM indexer retries blocks it fails to index instead of skipping them ([#1323](https://github.com/cosmos/evm/issues/1323)) | Merged |
| cosmos/evm | [#1350](https://github.com/cosmos/evm/pull/1350) | Data race on `latestBlock` in the EVM indexer ([#1349](https://github.com/cosmos/evm/issues/1349)) | Merged |
| cometbft/cometbft | [#6167](https://github.com/cometbft/cometbft/pull/6167) | Restarted proposer no longer rejects its own re-signed proposal and loses the round ([#6166](https://github.com/cometbft/cometbft/issues/6166)) | In review |
| cosmos/evm | [#1359](https://github.com/cosmos/evm/pull/1359) | `eth_getBlockByNumber("latest")`, `eth_getLogs` and `eth_gasPrice` no longer fail with "tx not found" while the newest block is not indexed ([#1358](https://github.com/cosmos/evm/issues/1358)) | In review |
| cosmos/evm | [#1212](https://github.com/cosmos/evm/pull/1212) | Governance authority address exposed through a precompile query ([#1211](https://github.com/cosmos/evm/issues/1211)) | In review |

## Projects

**[evm-hft](https://abhijitkrm.com/projects/evm-hft)** `Cosmos-EVM · Go` `Private` `In Progress`
Cosmos-EVM chain built for HFT trading: HotStuff consensus (switchable with CometBFT), native spot and perpetuals order book with a parallel matching engine, 1.18M spot / ~750K perps orders/s on one node at ~160 ms blocks (p50), ~15 µs CPU per order.

**[monadbft-go](https://github.com/abhijitkrm/monadbft-go)** `Consensus · Go`
Go port of MonadBFT, pipelined two-phase BFT consensus for Cosmos-EVM: consensus core, deterministic swarm, WAL persistence, ABCI bridge running 4-node evmd testnets.

**[oxide](https://abhijitkrm.com/projects/oxide)** `L1 stack · Rust` `Private` `In Progress`
An ultra-low-latency, high-throughput L1 built in Rust from first principles for HFT, where the order book is the chain: ~925K orders/s committed through real consensus at 23 ms blocks; matching engine 74 ns per order (13.5M orders/s on one core).

**[sona](https://github.com/abhijitkrm/sona)** `Design system · HTML/CSS`
Token-enforced design system for landing pages and printable documents: canonical register, self-contained templates, drift-guard checker.

**[cometcli](https://github.com/abhijitkrm/cometcli)** `CLI · Go` `v0.8.2`
An agentic SRE terminal for Cosmos-EVM validators.

**[cometduty](https://github.com/abhijitkrm/cometduty)** `Daemon · Go` `v0.4.0`
Monitoring and alerting daemon for Cosmos-EVM validators: missed-block detection, jail/tombstone watch, EVM execution checks, Prometheus metrics and alerts.

**[faster](https://github.com/abhijitkrm/faster)** `EVM data stack · Rust/TS` `Monorepo`
Open-source chain data stack for EVM networks: a live block explorer, millisecond history queries over any block range (3.4 ms for one contract's logs across a whole chain), standard JSON-RPC with uncapped `eth_getLogs` (550/550 identical to reth on mainnet), and a reorg-safe GraphQL indexer.
[faster-explorer](https://github.com/abhijitkrm/faster/tree/main/faster-explorer) · [faster-sync](https://github.com/abhijitkrm/faster/tree/main/faster-sync) · [faster-rpc](https://github.com/abhijitkrm/faster/tree/main/faster-rpc) · [faster-index](https://github.com/abhijitkrm/faster/tree/main/faster-index)

**shrt** `Service · Multi`
High-performance URL shortener: custom AOF storage engine, 256-shard index, SO_REUSEPORT multi-worker with ~150K RPS.
[Go](https://github.com/abhijitkrm/shrt-go) · [Rust](https://github.com/abhijitkrm/shrt-rust) · [C++20](https://github.com/abhijitkrm/shrt-cpp) · [Java 20](https://github.com/abhijitkrm/shrt-java) · [TypeScript](https://github.com/abhijitkrm/shrt-ts)

**[matcher](https://github.com/abhijitkrm/matcher)** `Engine · Multi`
Deterministic, zero-allocation FIFO order-matching engine: same core, five languages, byte-identical output, benchmarked per implementation (orders/sec on one core, cache-resident book; ~44-46M on a mixed 100k-order workload in Rust and C++).
[Rust (~115M/s)](https://github.com/abhijitkrm/matcher-rust) · [C++20 (~105M/s)](https://github.com/abhijitkrm/matcher-cpp) · [Java (~69M/s)](https://github.com/abhijitkrm/matcher-java) · [Go (~68M/s)](https://github.com/abhijitkrm/matcher-go) · [TypeScript (~34M/s)](https://github.com/abhijitkrm/matcher-ts)

**[findcmd](https://github.com/abhijitkrm/findcmd)** `CLI · Shell` `v1.0.1`
CLI tool for fast command-history search: interactive mode, multi-term search, clipboard support.

**[orderer](https://github.com/abhijitkrm/orderer)** `Order System · Multi`
LMAX-disruptor multi-core order-matching pipeline with CRC-sealed journals, crash recovery and Raft-style replicated failover (kill -9-tested). Five languages, byte-identical output, and replicas of different languages share one cluster; ~17-19M replicated commands/s in Rust, C++ and Go.
[Rust (~33M/s)](https://github.com/abhijitkrm/orderer-rust) · [C++20 (~28M/s)](https://github.com/abhijitkrm/orderer-cpp) · [Java (~20M/s)](https://github.com/abhijitkrm/orderer-java) · [Go (~19M/s)](https://github.com/abhijitkrm/orderer-go) · [TypeScript (~8M/s)](https://github.com/abhijitkrm/orderer-ts)
