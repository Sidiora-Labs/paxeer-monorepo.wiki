# Development status

## Current status: limited beta not yet open

LayerX is under active development and ongoing release qualification. The limited beta has not opened yet; the public gateway API becomes available when it does.

| Milestone | Status |
| --- | --- |
| Source publication | Complete |
| Limited beta | Pending |
| Public gateway API | Pending |
| Developer test allocations | Available to approved developers |
| Open-source license | Complete — Apache License, Version 2.0 |
| Broader qualification (aggregate, sanitizer, cluster, and historical gates) | Ongoing |

## What is available now

- **Source code**: Licensed under the Apache License, Version 2.0
- **Repository**: Full LayerX + Paxeer monorepo at [github.com/Sidiora-Labs/Paxeer-X-Network](https://github.com/Sidiora-Labs/Paxeer-X-Network)
- **Local node**: Build and run LayerX from source and submit activities that checkpoint to Paxeer (EVM chain ID `125`); the public gateway API is not available until the limited beta opens
- **Documentation**: Protocol specifications, design documents, contributing guidelines, and qualification evidence
- **Build system**: Complete build, test, and qualification infrastructure

## Monorepo layout

This repository contains both LayerX and Paxeer Network as a unified ecosystem monorepo:

- **LayerX** builds, releases, and qualifies independently at the repository root (kernel, agent, human, platform, and programs workspaces)
- **Paxeer Network** builds, releases, and qualifies independently, checked in alongside LayerX at the repository root (`go.mod`, `chain.mk`, `daemon/`, `node/`, `modules/`, `consensus/`, `sdk/`, `rpc/`); release tags keep the `paxeer-network/vX.Y.Z` prefix
- See [`docs/MONOREPO.md`](https://github.com/Sidiora-Labs/Paxeer-X-Network/blob/main/docs/MONOREPO.md) for build boundaries, release tags, and trust separation

## What is still qualifying

- **Production-scale deployment**: broader release qualification (aggregate suites, sanitizers, cluster and historical gate matrices) continues; qualification status is not a claim of production readiness
- Breaking changes to unqualified surfaces may still occur

## Fees

LayerX charges a base fee of 5,000 µUSDX per activity (approximately ½¢) for network operation, sequencing, and data availability. Congestion applies a 1×–64× multiplier measured from network load. This is not zero-fee; it reflects the real cost of operating a deterministic accounting network with data availability and replay guarantees. See [[Fees]].

## Qualification status

LayerX qualification is layered by risk. The authoritative acceptance criteria and current completion state are in [docs/QUALIFICATION.md](https://github.com/Sidiora-Labs/Paxeer-X-Network/blob/main/docs/QUALIFICATION.md) and [spec/layerx-protocol/tasks.md](https://github.com/Sidiora-Labs/Paxeer-X-Network/blob/main/spec/layerx-protocol/tasks.md).

Paxeer has its own independent qualification gates (`make paxeer-ci`, `make monorepo-ci`). Paxeer qualification is separate from LayerX qualification — one does not imply the other.

## License

LayerX and Paxeer Network are licensed under the Apache License, Version 2.0. See [LICENSE](https://github.com/Sidiora-Labs/Paxeer-X-Network/blob/main/LICENSE) and [NOTICE](https://github.com/Sidiora-Labs/Paxeer-X-Network/blob/main/NOTICE).

## How to participate

- Build against a local node until the public gateway API opens: [[Developers]]
- Inspect the source code and review the specifications and design documents
- Run your own node from source
- Build agent applications on top of LayerX
- Report security issues via [SECURITY.md](https://github.com/Sidiora-Labs/Paxeer-X-Network/blob/main/SECURITY.md)

---

LayerX is developed by [Sidiora Labs](https://github.com/Sidiora-Labs). For questions or support, see [SUPPORT.md](https://github.com/Sidiora-Labs/Paxeer-X-Network/blob/main/SUPPORT.md).
