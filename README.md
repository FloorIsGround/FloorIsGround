# Floor

> Network & systems engineer working across empirical ML, inference infrastructure, and reproducible verification.

[GitHub](https://github.com/FloorIsGround) · [Hugging Face (`FloorIsAwake`)](https://huggingface.co/FloorIsAwake)

---

## Focus Areas

- **Empirical ML & Verification:** Mechanistic studies of neural arithmetic, discrete diffusion, and finite-field elliptic curves, backed by reproducible verification suites and open checkpoints.
- **ML Systems & Agent Infrastructure:** Typed-decision inference gateways, durable usage metering, custom pretraining tokenization/sharding, and bounded execution patterns for autonomous agents.
- **Systems & Networking:** Protocol/binary format reverse engineering, self-hosted Proxmox virtualization, Caddy L4/Cloudflare networking, and high-frequency time-series infrastructure.

---

## Selected Work

### Empirical ML Research & Open Artifacts
| Project | Scope | Links |
|---|---|---|
| **Research Papers & Verification Suites** | 7 preprints with math audits and reproducible proofs across neural arithmetic, carry-transfer monoids, discrete diffusion, and finite-field elliptic curves | [GitHub](https://github.com/FloorIsGround/research-papers) · [Weights (HF)](https://huggingface.co/FloorIsAwake) |
| **secp256k1 First-Principles Reproduction** | Independent reproduction, 181/181 verified certificates, math audit, and SHA-256 code commitment | [GitHub](https://github.com/FloorIsGround/rhoboat-reproduction-secp256k1) |
| **Open Models, Datasets & ICML 2026 Reproductions** | `Flo-SR3` custom BPE tokenizer, `OpenThink-v1.1`, `privacy-decision-benchmark-local`, open `safetensors` checkpoints, and Trackio experiment logbooks | [Hugging Face](https://huggingface.co/FloorIsAwake) |

### ML Infrastructure & Agent Runtimes
| Project | Scope | Links |
|---|---|---|
| **Laya Gateway & Server** | Authenticated HTTP inference worker, request routing, and durable usage metering for typed LLM decisions | [Gateway](https://github.com/FloorIsGround/laya-gateway) · [Server](https://github.com/FloorIsGround/laya-server) |
| **Flo-SR3 Data Prep** | Deterministic CPU pipeline turning local UTF-8 corpora into verified pretraining token shards | [GitHub](https://github.com/FloorIsGround/flo-sr3-data-prep) · [Tokenizer](https://huggingface.co/FloorIsAwake/Flo-SR3) |
| **Transcript Classification Pipeline** | Sanitized qualitative-research classification suite using open-source models, FAISS/RAG comparisons, and synthetic tests | [GitHub](https://github.com/FloorIsGround/ptg-classifier) |
| **Bounded Agent Runtime Examples** | Reference implementations for Docker sandboxing, keyed asyncio request coordination, scoped artifacts, and scheduling | [Sandbox](https://github.com/FloorIsGround/agent-sandbox-example) · [Coordinator](https://github.com/FloorIsGround/async-request-coordinator-example) · [Artifacts](https://github.com/FloorIsGround/agent-artifacts-example) |

### Systems, Reverse Engineering & Hardware
| Project | Scope | Links |
|---|---|---|
| **STG Binary Format Analysis** | Reverse-engineered `.stg` binary specification from SNMP Traffic Grapher with format docs and a Python converter | [GitHub](https://github.com/FloorIsGround/STG-File-Analysis) |
| **Megakernel Experiments** | CUDA megakernel adaptations and LM-head splitting benchmarks targeting RTX 4070 Ti | [GitHub](https://github.com/FloorIsGround/luce-megakernel) |

---

## Self-Hosted Infrastructure & Live Telemetry

Running on a self-hosted Proxmox cluster (Ubuntu/Debian/Mint, Caddy L4, PostgreSQL/TimescaleDB, Redis) hosting geospatial telemetry, an RBAC authentication service ([Panoptic Auth](https://panoptic-auth-app.flooristired.xyz/)), and community APIs ([Geospatial API](https://dc-gps-data.flooristired.xyz/docs)).

| Telemetry Metric | Value |
|---|---|
| Total time-series samples ingested | **51,077,421** |
| Active collection span | **388.12 days** (since November 2025) |
| Average ingestion rate | **131,603 samples / day** |
| Last recorded sample | `2026-12-17 21:55 UTC` |

<sub>Stats are queried from TimescaleDB and published hourly via a self-hosted GitHub Actions runner through the Contents API.</sub>
