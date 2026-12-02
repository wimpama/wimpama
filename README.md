# Zixuan Tang (唐子轩)

**Senior AI Systems Architect · Founding AI Engineer (`Rust` + `TypeScript`)**  
Building **capability-governed Rust AI runtimes, verifiable dual-agent harnesses, and contract-tested production systems**—not fragile prompt wrappers.

[Interactive Portfolio, Live Terminal & Demos](https://wimpama.github.io) · [Flagship OSS: `seed-store-rs`](https://github.com/wimpama/seed-store-rs) · [Live Commercial AIGC: `artz.zone`](https://www.artz.zone) · `radwimpama@gmail.com`

---

### Featured Open-Source & Agent Systems Infrastructure

| Project | Visibility | Highlights | Stack |
|---|---|---|---|
| **[`seed-store-rs`](https://github.com/wimpama/seed-store-rs)** | Public (MIT) | Deterministic Agent store & runtime kernel: `Minter/WriteCap` capability handles, human-only `Vault` isolation, `ContextTaint`, tri-state `Outcome::Unconfirmed` + `Expect` OCC preconditions, `Atlas` compiled zero-LLM hotpaths, and `sqlparser` AST-allow-listed SQLite driver (**205 passing offline tests + 4 runnable zero-API-key demos**) | Rust (4-crate workspace) |
| **Deterministic Agent Runtime** | Private R&D | Contract-driven **130K+ LOC** runtime featuring strict mechanical invariants, tamper-evident append-only execution logs, capability attenuation, and deterministic simulation test harnesses | Rust 2024 · 16 crates · `unsafe_code = "forbid"` |

---

### Production AI Systems Shipped (0 → 1)

| System | Domain & Deployment | Core Engineering & Measured Impact |
|---|---|---|
| **Future Classroom Dual-Agent RAG & Meta-Analytics (`未来课堂 AI 助教`)** | Commercial Higher-Ed Deployment (Harbin Eng. Univ.) | **`33K+ LOC` host-isolated `Rust Axum + SQLite + Qdrant` backend**: Office-free ingestion (`PDF`, `PPTX` OMML-to-LaTeX via MathJax SVG, `DOCX`, macro-safe `Excel`, video keyframes) + resumable VLM OCR; **Student Agent Harness** binds inline clickable page citations, passes a Socratic pedagogy verifier (`pedagogy.rs`), renders schema-validated STEM physics widgets (`teaching_visuals.rs`), and logs JSON AI Trace cost audits; **Teacher Meta-Agent** (`teaching_analysis.rs` + `teaching_insights.rs`) turns live student-AI dialogue histories into cohort misconception clustering & KB blind-spot detection |
| **Seed Narrative Engine** | Local-First AI Long-Form Scriptwriting IDE | `Rust + Tauri (86 IPCs) + React`; `Markdown + YAML` SSOT with rebuildable SQLite/Vector index; `DirtyPropagationService` over `Influences/Contains/Next` DAG; pre-write clarification & Diff gates; `gpt-5.4-mini` L4 A/B eval (`8/8` black-box acceptance) |
| **OneTap Design (`一点设计`)** | Visual Knowledge Creation Agent | `24K+ LOC` Electron/React + Rust/Qdrant workbench (`76` skill registry entries, `117+` automated tests) closing the retrieval → storyboarding → animated 1080p video loop with automated visual contrast/layout self-correction |
| **[`artz.zone`](https://www.artz.zone)** | Live Commercial AIGC Video/Image SaaS | `Rust (Axum + SQLx) + PostgreSQL + React 19` (`162+ commits`); immutable versioned pricing, idempotent token-cost wallet, dual-bucket Aliyun OSS + CDN, `sqlx::test` + `wiremock` contracts |
| **Hello AI & `product-release`** | National Science Museum (Soong Ching Ling Youth Science Center) | Replaced Python/CUDA with standalone native Rust + managed local Qdrant; parallelized routing/presets/RAG + 3-sentence ordered WebSocket TTS + incremental PCM decoding: **first-audio latency cut from `18.30s` to `5.24s` (`4.45s` cached, `-71% to -76%`, `36` offline tests)**; Ed25519-signed OTA with one-click rollback |

---

### Core Stack

- **Systems & Backend**: Rust (`Axum`, `Actix-Web`, `Tokio`, `SQLx`, `Tauri`, `sqlparser`, `proc-macro`), Java (`Spring Cloud`), Python (`PyTorch`), Solidity
- **Frontend & Desktop**: TypeScript, React 19, Vue 3, Electron, Tauri
- **AI / Data / Infra**: Qdrant, PostgreSQL, SQLite (SSOT dual-index), Redis, WebSocket Streaming TTS/PCM, Ed25519, Docker Compose, Caddy, Nginx
