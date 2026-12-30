# Abdel

**Director of Research Partnerships & Standards at [Lucid Computing](https://lucidcomputing.ai)**

[X (@AbdelStark)](https://x.com/AbdelStark) · [LinkedIn](https://www.linkedin.com/in/0xabdelstark/) · [Hugging Face](https://huggingface.co/abdelstark) · [ORCID](https://orcid.org/0009-0006-9640-9194) · [HackMD](https://hackmd.io/@AbdelStark) · `abdel@lucidcomputing.ai`

---

I lead research partnerships and standards at **[Lucid Computing](https://lucidcomputing.ai)**. Most of my time goes into open-source AI verification: shared benchmarks, reproducible experiments, public optimization challenges, and standards.

We measure AI capability in public, on shared benchmarks. Whether a deployed system actually ran the model, weights, hardware, or policy its operator claims is still mostly taken on trust. Closing that gap takes mechanisms built for real adversaries: cryptographic proofs, hardware roots of trust, compute accounting, workload detection, and formal verification. None of those is enough on its own, and none of them holds up unless it is tested in the open.

## Active initiatives

### [AI Verification Observatory](https://github.com/ai-verification-observatory)

A neutral open-source organization convened so verification teams across companies, labs, and academia can compare systems, run experiments in the open, and pool what works and what breaks (negative results included).

- **Benchmarks:** [Inference Proofs](https://github.com/ai-verification-observatory/inference-proofs)
- **Experiments and PoCs:** [memory exhaustion](https://github.com/ai-verification-observatory/poc-memory-exhaustion), [proof of useful work](https://github.com/ai-verification-observatory/poc-proof-useful-work), [workload detectors](https://github.com/ai-verification-observatory/workload-detectors), [proof-friendly LLM design](https://github.com/ai-verification-observatory/poc-provable-friendly-llm-design)
- **Shared memory:** [knowledge-base](https://github.com/ai-verification-observatory/knowledge-base), plain Markdown findings written for both people and coding agents
- **Adversarial testing:** [redteam](https://github.com/ai-verification-observatory/redteam) and [redteam-pouw](https://github.com/ai-verification-observatory/redteam-pouw)
- **Autoresearch:** [autoresearch](https://github.com/ai-verification-observatory/autoresearch)

### [Inference Proofs](https://www.inferenceproofs.ai) ([repo](https://github.com/ai-verification-observatory/inference-proofs))

An open benchmark for provable LLM inference (Level 1, v1.0 live). Shared open-weight models, pinned reference hardware, outside-the-prover timing, automated tampering controls, and a machine-checkable claim card beside every number stating what one proof establishes and what a cheating prover can still do. Measured, not ranked: relying parties decide which thresholds matter, instead of collapsing different security models into a single leaderboard score.

### Autoresearch challenges for AI verification

Many compute-accounting and verification proposals rest on empirical assumptions ("this work cannot run much faster than X on this GPU") that only get tight when people and coding agents attack them against a public frontier.

- **[TPoW-v1](https://github.com/Lucid-Computing/autoresearch-challenge-tpow)** (pre-launch): write the fastest bit-exact INT8 tensor-core implementation of a fixed GPU proof of work on H100 SXM, H200 SXM, and an unconstrained H100 + host CPU red-team track. Spec, trusted harness with CPU spot-checking, and CUDA baseline are ready.
- **[Call for proposals](https://github.com/ai-verification-observatory/autoresearch/discussions/1):** open thread collecting candidate challenges across compute accounting, proof-system subroutines, memory occupancy, workload detection, and red-team contests.

Working on provable inference, proof of exhaustion, proof of useful work, workload detection, TEEs and hardware roots of trust, or formal verification? Open an issue in the Observatory, propose a challenge, or message me directly: `abdel@lucidcomputing.ai`, [X](https://x.com/AbdelStark), or [LinkedIn](https://www.linkedin.com/in/0xabdelstark/).

## Hands-on verification & systems

Alongside ecosystem work, I still test ideas in code:

| Project | What it is |
|---|---|
| [flashprove-bend-verifier](https://github.com/AbdelStark/flashprove-bend-verifier) | Standalone CPU verifier for FlashProve inference proofs in Bend 2, compiling to parallel C (151 modules rechecked by Bend's Lean kernel `BendTT`, 25 proved arithmetic and decoding laws). |
| [flashprove-wasm-verifier](https://github.com/AbdelStark/flashprove-wasm-verifier) | WebAssembly (`wasm32-wasip1`) build of FlashProve's `cp_verify`, running proof checks in Node or Wasmtime without a Linux C++ toolchain. |
| [oboro](https://github.com/AbdelStark/oboro) | Reference Rust workspace exploring single-pass, post-quantum QROM zero-knowledge inference proofs over Circle-Ligerito for dense and MoE LLMs (CPU reference and negative controls run today; GPU figures are analytical rooflines). |
| [tessera](https://github.com/AbdelStark/tessera) | Pre-release CPU reference implementation of a sumcheck/GKR proof system for committed integer language models. |
| [llm-provable-computer](https://github.com/AbdelStark/llm-provable-computer) | Compiles a small assembly language into a transformer-shaped runtime, checks determinism across backends, and proves execution traces with STARKs. |
| [verifiable-gemma](https://github.com/AbdelStark/verifiable-gemma) | Signed, auditable receipts for Gemma 4 inference using CommitLLM, checked on CPU without the weights. |
| [zigrad](https://github.com/AbdelStark/zigrad) | Zig deep-learning framework with an independent Zig port of CommitLLM interoperable with LambdaClass's Rust prover. |
| [awesome-ai-safety](https://github.com/AbdelStark/awesome-ai-safety) | Curated map of AI safety tooling: verification, formal methods, zkML, interpretability, red teaming, and governance. |

## 🩸 Blood Arc

Open-source projects written in [Blood](https://blood-lang.org/), a systems language with algebraic effects and linear ownership, each designed around a Lean 4 specification. All five are pre-alpha and under active construction. [Open the lab](https://abdelstark.github.io/blood-arc/) to try an experiment from each one in your browser ([source](https://github.com/AbdelStark/blood-arc)):

| Project | What it is |
|---|---|
| [sanguine](https://github.com/AbdelStark/sanguine) | Clean-room post-quantum cryptography library targeting ML-KEM, ML-DSA, SLH-DSA, and SHRINCS, with no unsafe code and no foreign bindings. |
| [bloodline](https://github.com/AbdelStark/bloodline) | Deterministic simulation testing for distributed protocols, designed to replay any failure exactly from a seed and a small config. |
| [bloodtorch](https://github.com/AbdelStark/bloodtorch) | Tensor and neural-network inference library with a PyTorch-style API, built to run Llama and Qwen2 checkpoints on CPU and in the browser. |
| [hemoterm](https://github.com/AbdelStark/hemoterm) | Terminal interface and small coding agent, designed around approved, undoable edits, branching sessions, and sandboxed extensions. |
| [hematome](https://github.com/AbdelStark/hematome) | Capability-safe, deterministic WebAssembly sandbox, designed for fuel-bounded runs, host access only through granted capabilities, and offline replay. |

## Research & writing

Preprints and technical reports. Full record on [ORCID](https://orcid.org/0009-0006-9640-9194).

- **[Toward High-Assurance AI: Safety by Design for Autonomous Systems](https://doi.org/10.5281/zenodo.20512718)** (2026). Names the integrity gap, the assurance claim ladder, and a composed stack for treating verification as a system property rather than an afterthought.
- **[CodeLeWM: A Reproducible, Claim-Gated Code World-Model Study](https://zenodo.org/records/20630120)** (2026). Tests whether a JEPA-style latent world model can rerank candidate code edits without executing them; published with negative action-use results and a narrow downstream slice ([code](https://github.com/AbdelStark/CodeLeWM)).
- **[Frozen-Backbone JEPA-Style Probes on HAM10000](https://doi.org/10.5281/zenodo.20556968)** (2026). Nine-experiment ablation on a leakage-controlled dermoscopy proxy, with a pretraining-contamination audit and explicit claim boundaries ([code](https://github.com/AbdelStark/derma-jepa)).
- **[Patch-Token Geometry of Four Released Vision Encoders](https://doi.org/10.5281/zenodo.20048509)** (2026). Multi-dataset comparison of DINOv2, I-JEPA, V-JEPA 2, and EUPE representation geometry ([code](https://github.com/AbdelStark/latent-inspector)).
- **[The Half-Life of Trust](https://doi.org/10.5281/zenodo.19682195)** (2026). Why long-lived AI verification needs mathematics-rooted, post-quantum foundations.

Selected essays (more on [HackMD](https://hackmd.io/@AbdelStark)):

- [The Age of Hardcore Specialization](https://hackmd.io/@AbdelStark/hardcore-specialization-age): why agents collapse the cost of specialization, why generality is attack surface, and why review at scale has to become a proof.
- [Provable World Model](https://hackmd.io/@AbdelStark/provable-world-model): world models, the integrity gap, and the fork in the road.
- [Can LLMs Be Provable Computers?](https://hackmd.io/@AbdelStark/llm-provable-computers): compiling programs into a transformer runtime and proving execution traces with STARKs.
- [Math Is Humanity's Last Bastion Against Skynet](https://hackmd.io/@AbdelStark/math-humanity-last-bastion-skynet): the cypherpunk case for mathematical verification over institutional trust.
- [Sommelier](https://hackmd.io/@AbdelStark/sommelier): post-training small open models for reliable tool calls with digest-gated evaluations.
- [Before Fighting Banks, Let's Understand How They Actually Work](https://hackmd.io/@AbdelStark/BeforeFightingBanks): a practical guide to the financial rails behind payments.

## Background

I've been shipping production software for 15+ years across payments, banking security, cryptography, and blockchains, mostly where getting it wrong costs real money or breaks real trust.

- **Payments & banking security:** main architect and Chief Security Officer of a cloud contactless payment platform deployed by major European retail banks (whitebox cryptography, multi-tier obfuscation, anti-tamper, PCI DSS and EMV card-scheme certifications).
- **Ethereum:** co-author and technical champion of **[EIP-1559](https://eips.ethereum.org/EIPS/eip-1559)**, the fee-market mechanism running on Ethereum mainnet, and former Ethereum protocol engineer at ConsenSys / PegaSys.
- **StarkWare (4+ years):** Head of Ecosystem, then Head of Applied AI & Verifiable Intelligence. Originated **[Kakarot](https://github.com/kkrt-labs/kakarot)** (zkEVM in Cairo) and **[Madara](https://github.com/keep-starknet-strange/madara)** (Starknet sequencer) from zero; both now run under independent teams. Helped grow the Starknet developer ecosystem to thousands.

## Other selected work

### World models, representation learning & AI tooling

| Project | What it is |
|---|---|
| [awesome-typesafe-jev](https://github.com/AbdelStark/awesome-typesafe-jev) | Source-backed field guide to TypeSafe's System One model, with SDKs, demos, agent tools, and independent evaluations. |
| [awesome-jepa](https://github.com/AbdelStark/awesome-jepa) | Curated resources on JEPA world models and self-supervised learning. |
| [worldforge](https://github.com/AbdelStark/worldforge) | Testable world-model workflows for physical AI: providers, planning, evaluation, and diagnostics. |
| [ProvableWorldModel](https://github.com/AbdelStark/ProvableWorldModel) | Commit-and-audit proof system for deterministic, quantized inference of a JEPA world model (LeWorldModel). |
| [Lensemble](https://github.com/AbdelStark/Lensemble) | Federated JEPA world models trained across mutually distrusting data silos. |
| [jepa-rs](https://github.com/AbdelStark/jepa-rs) | Rust implementation of JEPA primitives: I-JEPA, V-JEPA, C-JEPA, VICReg, EMA. |
| [latent-inspector](https://github.com/AbdelStark/latent-inspector) | Compare DINOv2, I-JEPA, V-JEPA 2, and EUPE representation geometry on the same image (Rust + ONNX). |
| [attnres](https://github.com/AbdelStark/attnres) | Rust implementation of Attention Residuals inspired by Kimi / MoonshotAI. |
| [turboquant](https://github.com/AbdelStark/turboquant) | Rust implementation of Google's TurboQuant for KV-cache quantization. |
| [anthropic-rs](https://github.com/AbdelStark/anthropic-rs) | Async Rust SDK for the Anthropic API. |

### Zero-knowledge, Starknet & Bitcoin

| Project | What it is |
|---|---|
| [Kakarot](https://github.com/kkrt-labs/kakarot) | EVM interpreter in Cairo: Ethereum compatibility on Starknet via ZK proofs. |
| [Madara](https://github.com/keep-starknet-strange/madara) | Modular Rust Starknet sequencer for sovereign appchains. |
| [Raito](https://github.com/starkware-bitcoin/raito) | Bitcoin ZK client in Cairo: verifies Bitcoin consensus inside a STARK proof. |
| [Askeladd](https://github.com/starkware-bitcoin/askeladd) | Verifiable computation for Nostr Data Vending Machines via STARKs. |
| [collidervm](https://github.com/AbdelStark/collidervm) | Stateful computation on Bitcoin without fraud proofs. |

<details>
<summary><strong>More repositories &amp; earlier work</strong> (world-model experiments, Nostr/Bitcoin, Hellhound 2018)</summary>
<br>

- **[GenoLeWM](https://github.com/AbdelStark/GenoLeWM):** action-conditioned JEPA world model for DNA edits over a frozen encoder.
- **[CodeLeWM](https://github.com/AbdelStark/CodeLeWM):** latent transition models over code edits as a patch reranker (infrastructure plus negative result).
- **[derma-jepa](https://github.com/AbdelStark/derma-jepa):** frozen-backbone JEPA probes on HAM10000 with contamination audit.
- **[gpc_rs](https://github.com/AbdelStark/gpc_rs):** generative robot policies in Rust (diffusion policy, world model, evaluator).
- **[asimov-sim-lab](https://github.com/AbdelStark/asimov-sim-lab):** schema-backed validation and deterministic evidence packaging for the Asimov v1 MuJoCo humanoid model.
- **[mosaicmem](https://github.com/AbdelStark/mosaicmem):** geometry-aware spatial memory for camera-controlled video generation.
- **[nostrain](https://github.com/AbdelStark/nostrain):** coordinator-free distributed ML training over Nostr relays using DiLoCo.
- **[eu-ai-act-toolkit](https://github.com/AbdelStark/eu-ai-act-toolkit):** open-source toolkit for EU AI Act compliance.
- **[claude-md-compiler](https://github.com/AbdelStark/claude-md-compiler):** compiles `CLAUDE.md` into a versioned policy lockfile enforced in CI.
- **[parler](https://github.com/AbdelStark/parler):** multilingual voice intelligence on Mistral Voxtral for structured decision logs.
- **[cashu-zk-engine](https://github.com/AbdelStark/cashu-zk-engine):** blind Diffie-Hellman key exchange in Cairo for Cashu ecash.
- **[nostringer-rs](https://github.com/AbdelStark/nostringer-rs):** ring signatures for Nostr in Rust.
- **[bitcoin-mcp](https://github.com/AbdelStark/bitcoin-mcp)** & **[nostr-mcp](https://github.com/AbdelStark/nostr-mcp):** MCP servers for Bitcoin/Lightning and Nostr.
- **[bitcoin-honeybadger](https://github.com/AbdelStark/bitcoin-honeybadger):** agent-based modeling for Bitcoin network resilience.
- **[Hellhound](https://github.com/ConsenSys/hellhound) (2018):** co-founded inside ConsenSys R&D for decentralized blind computation over homomorphically encrypted inputs. Built the HHVM register-based VM, Paillier encryption pipeline, Kubernetes/GKE infra, Ethereum verification contracts, and first-authored the [Red Paper](https://github.com/ConsenSys/hellhound/blob/master/hellhound-red-paper.pdf). Live demo at [DevCon4 Prague](https://youtu.be/mztQHrRXEXs).

</details>
