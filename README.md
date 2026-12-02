# Zixuan Tang (唐子轩)

**Senior AI Systems Architect · Founding AI Engineer (`Rust` + `TypeScript`)**  
Building **low-latency, contract-verified 0-to-1 AI Agent systems, multimodal RAG, and real-time voice pipelines**—not fragile prompt wrappers.

[Interactive Portfolio & Video Demos](https://wimpama.github.io) · [Flagship OSS: `seed-store-rs`](https://github.com/wimpama/seed-store-rs) · [Live Commercial AIGC: `artz.zone`](https://www.artz.zone) · `radwimpama@gmail.com`

---

### Featured Open-Source & Agent OS Architecture

| Project | Visibility | Highlights | Stack |
|---|---|---|---|
| **[`seed-store-rs`](https://github.com/wimpama/seed-store-rs)** | Public (MIT) | Deterministic Agent store, `Minter/WriteCap` capability handles, `as-of` fact log, `Atlas` retrieval-chain planner, `sqlparser` AST-allow-listed SQLite driver (**201 passing offline tests**) | Rust (4-crate workspace) |
| **`myseed-future`** | Private Flagship | Formal self-evolving Agent OS (`205 commits`), `Pure / Observe / Mutate` primitives, capability attenuation, Ed25519/KERI tamper-evident audit chain & deterministic sim harness | Rust 2024 · 18 crates · `unsafe_code = "forbid"` |

---

### Production AI Systems Shipped (0 → 1)

| System | Domain & Deployment | Core Engineering & Measured Impact |
|---|---|---|
| **Seed Narrative Engine** | Local-First AI Long-Form Scriptwriting IDE | `Rust + Tauri (86 IPCs) + React`; `Markdown + YAML` SSOT with rebuildable SQLite/Vector index; `DirtyPropagationService` over `Influences/Contains/Next` DAG; pre-write clarification & Diff gates; `gpt-5.4-mini` L4 A/B eval (`8/8` black-box acceptance) |
| **Hello AI & `product-release`** | National Science Museum (Soong Ching Ling Youth Science Center) | Replaced Python/CUDA with standalone native Rust + managed local Qdrant; parallelized routing/presets/RAG + 3-sentence ordered WebSocket TTS + incremental PCM decoding: **first-audio latency cut from `18.30s` to `5.24s` (`4.45s` cached, `-71% to -76%`)**; Ed25519-signed OTA with one-click rollback |
| **Future Classroom AI Teaching Assistant (`未来课堂 AI 助教`)** | Commercial Higher-Ed Deployment (Harbin Eng. Univ.) | Host-isolated `Rust Axum + SQLite + Qdrant` RAG backend; Office-free parsers (`PDF`, `PPTX` OMML-to-LaTeX via MathJax SVG, `DOCX`, macro-safe `Excel`, video keyframes) + resumable VLM page OCR; structured pedagogical strategy & independent verification guardrail, in-chat interactive STEM/physics simulation widgets, dual-layer learning memory, teacher handoff & per-turn JSON AI Trace cost audit |
| **OneTap Design (`一点设计`)** | Visual Knowledge Creation Agent | `24K+ LOC` Electron/React + Rust/Qdrant workbench (`76` skill registry entries, `117+` automated tests) closing the retrieval → storyboarding → animated 1080p video loop with automated visual contrast/layout self-correction |
| **[`artz.zone`](https://www.artz.zone)** | Live Commercial AIGC Video/Image SaaS | `Rust (Axum + SQLx) + PostgreSQL + React 19` (`162+ commits`); immutable versioned pricing, idempotent token-cost wallet, dual-bucket Aliyun OSS + CDN, `sqlx::test` + `wiremock` contracts |

---

### Core Stack

- **Systems & Backend**: Rust (`Axum`, `Actix-Web`, `Tokio`, `SQLx`, `Tauri`, `proc-macro`), Java (`Spring Cloud`), Python (`PyTorch`), Solidity
- **Frontend & Desktop**: TypeScript, React 19, Vue 3, Electron, Tauri
- **AI / Data / Infra**: Qdrant, PostgreSQL, SQLite (SSOT dual-index), Redis, WebSocket Streaming TTS/PCM, Ed25519/KERI, Docker Compose, Caddy, Nginx
