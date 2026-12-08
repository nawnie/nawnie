# Shawn O'Hagan

**Applied AI systems developer | Systems integration | Hospitality technology**

I build reliable software for real operational problems: local AI applications, agent runtimes, workflow automation, and business systems. My background in multi-state hotel operations informs how I approach requirements, exceptions, recovery, and deployment.

[AI Embedded Systems](https://aiembeddedsystems.com/) · [AI Without Fear](https://ai-wf.org/)

## Start here — selected engineering work

| Project | Problem solved | Evidence and maturity |
| --- | --- | --- |
| [Atlas Core](https://github.com/nawnie/atlas-core) ([demo guide](projects/atlas-core/DEMO.md)) | Reliable business automation with provenance, approval and repeat-safe execution | Runnable deterministic hotel sandbox; not a live vendor integration |
| [AIWF Studio / AES Studio](https://github.com/nawnie/AIWF-Studio) | Local creative AI on consumer Windows hardware | Native tester preview; hardware/backend limitations documented |
| [Model Operating Kernel](https://github.com/nawnie/Model-Operating-Kernel) | Resource-aware model routing and bounded fallback | Implemented router and test harness; research paths separately scoped |
| [ReTrain](https://github.com/nawnie/ReTrain) | Inspectable local model fine-tuning | Supported training paths, readiness checks and run telemetry |
| [Model Speedometer](https://github.com/nawnie/model-speedometer) | Accurate local inference and hardware telemetry | Native Windows utility with build-verification command |
| [Front Desk Lite](projects/frontdesk-lite/ROADMAP.md) | Offline hotel PMS with migration, permissions and backup recovery | Private C++17/Win32/SQLite release candidate; Windows validation and pilot pending |

## Industry experience

My hospitality background includes multi-property operations, property conversions, PMS administration, staff training and coordination of system cutovers. I work across technical and operational teams and focus on making systems understandable and recoverable for their users.

**Role interests:** technical implementation, systems integration, hospitality technology, applied AI engineering, developer tools and agent reliability.

**Technical stack:** Python, FastAPI, React, TypeScript, C++17, Win32, SQLite, Git, PowerShell, CMake, pytest, local inference and GPU-aware tooling.

[Practical operations demos and case studies](projects/client-work-samples/README.md) · [Front Desk Lite validation roadmap](projects/frontdesk-lite/ROADMAP.md)

---

## Extended engineering portfolio

## Selected client-work samples

These are inspectable portfolio examples built around problems I have handled in hotel and multi-site operations. The first three have working, deterministic demos using fictional inputs; the remaining studies distinguish architecture and product plans from finished deployments.

<p align="center">
  <a href="projects/client-work-samples/case-studies/01_predictive_operations.pdf"><img src="projects/client-work-samples/assets/01_predictive_operations.svg" width="260" alt="Hotel staffing planner working demonstration"></a>
  &nbsp;
  <a href="projects/client-work-samples/case-studies/02_property_due_diligence.pdf"><img src="projects/client-work-samples/assets/02_property_due_diligence.svg" width="260" alt="Property operating scenario working demonstration"></a>
  &nbsp;
  <a href="projects/client-work-samples/case-studies/03_property_management.pdf"><img src="projects/client-work-samples/assets/03_property_management.svg" width="260" alt="Room readiness audit working demonstration"></a>
</p>

- **Working demos:** [staffing calculations](projects/client-work-samples/case-studies/01_predictive_operations.md), [property operating screen](projects/client-work-samples/case-studies/02_property_due_diligence.md), and [room-readiness reconciliation](projects/client-work-samples/case-studies/03_property_management.md).
- **Process and automation samples:** [human-approval workflow](projects/client-work-samples/case-studies/04_ai_workflow.md) and [multi-site operations review](projects/client-work-samples/case-studies/05_multilocation_operations.md).
- **AI product studies:** [AES Studio](projects/client-work-samples/case-studies/06_aes_studio.md) (experimental MOSS Image generation and Qwen Image 2.1 editing) and [AES ReTrain](projects/client-work-samples/case-studies/07_aes_retrain.md) (proposed Qwen Image 2.1 image preparation/evaluation; no image-training result claimed).

[**Explore the seven case studies, source code, and local interactive demos**](projects/client-work-samples/README.md)

## Core systems

| Project | What it demonstrates |
| --- | --- |
| **[Kairo](https://github.com/nawnie/kairo)** | Evidence-oriented program inspection and question answering, with a [newer experimental source snapshot](https://github.com/nawnie/kairo/tree/codex/kairo-latest-source-2026-11-26); research explores selective repair, competing explanations, stateful discovery, and evidence-gated adaptation |
| **[Atlas Core](https://github.com/nawnie/atlas-core)** | Deterministic agent/runtime infrastructure: canonical events, provenance, approval gates, replay/idempotency, recovery, rollback evidence, bounded provider interfaces, and claim-level citations |
| **[AIWF Studio](https://github.com/nawnie/AIWF-Studio)** | Local-first Windows creative AI workspace with FastAPI + React/TypeScript, replaceable local backends, model-family routing, install/upgrade safeguards, benchmarking, and renderer QA |
| **[Model Operating Kernel](https://github.com/nawnie/Model-Operating-Kernel)** | Resource-aware model/backend router and execution runtime with explicit policies, VRAM budgeting, circuit breaking, local backend lanes, and replayable traces; now being narrowed back to routing rather than Kairo-style reasoning research |
| **[Shawn Core](https://github.com/nawnie/shawn-core-mcp)** | Evidence-backed specialist control plane with an Orchestrator, bounded specialist routing, local continuity hooks, schema enforcement, and receipt-oriented handoffs |
| **[ReTrain](https://github.com/nawnie/ReTrain)** | Windows-first local fine-tuning workbench with supported SFT/LoRA/QLoRA paths, readiness/VRAM gates, dry runs, logs, receipts, and TensorBoard summaries |
| **[Model Speedometer](https://github.com/nawnie/model-speedometer)** | Native Windows telemetry for observed local-AI throughput, VRAM, CPU, RAM, and local runtime discovery |

## Edge and product engineering

| Project | What it demonstrates |
| --- | --- |
| **[Astera Emulator XR](https://github.com/nawnie/nawnie/tree/main/projects/astera-emulator-xr)** | Phone-first VR/emulator bridge using native 3DS stereo, DS Z-buffer depth, GBA/DS layer metadata, and AI fallback behind a shared XR compositor |
| **A.C.M.E. Mobile** *(private case study)* | Android edge-AI work validated on physical Galaxy S25 Ultra hardware and emulator, including local inference, thermal pacing, signed APK verification, instrumentation, and real-engine parity testing |
| **[FORMANT](https://github.com/nawnie/formant-studio)** | Local-first Web Audio product design with measured WAV export and an MCP-connected collaborator surface |
| **[Audio Equalizer](https://github.com/nawnie/audio-equalizer)** | Native Windows/PySide6 audio tooling with live spectrum analysis, safe routing, crash recovery, and high-DPI UI |

## Private case studies

- **Project Cosmos** — deterministic SQLite event ledger, projections, causal replay, fenced writers, and recoverable two-phase saves for a persistent Starfield universe core.
- **FrontDesk Lite** — C++17/Win32/SQLite offline-first hotel PMS prototype built around actual front-desk failure modes and migration/recovery requirements.
- **Creation Kit MCP + Bethesda Lore Atlas** — MCP/tool design, domain modeling, provenance-aware corpus engineering, retrieval policy, and deterministic validation.
- **AI Phone Intake** — role-aware workflow control plane with consent/approval gates, deterministic simulation, fail-closed queues, and typed OpenAPI/MCP validation.
- **Identity Android** — local face-processing pipeline with unit, emulator, real-CPU, and physical-device verification.

## How the pieces fit

```text
Shawn Core / human-facing orchestrator
                |
                v
       MoK router specialist
     route -> budget -> invoke
        |             |
        v             v
 local models      expert tools
        |
        +----> Kairo when the task needs Kairo's
               evidence-oriented program reasoning
```

**MoK and Kairo are intentionally different.** MoK is the dispatch/runtime layer around models and experts. Kairo is an experimental reasoning and program-understanding research line. Kairo can be a routed expert; it should not become the router itself.

**Atlas Core is also distinct.** Atlas supplies canonical observations, provenance, approvals, continuity, execution evidence, and recovery contracts. Cartographer is a provenance/lineage subsystem inside Atlas Core; the separate AIWF Research Atlas is a research/knowledge corpus.

## Engineering signals

- **Kairo:** bounded experiments keep evaluator truth isolated, retain failed hypotheses, and distinguish static evidence from runtime observation.
- **Atlas Core:** local deterministic vertical slices prove provenance, approval, idempotency, verification, rollback, and recovery without pretending the sandbox is a production vendor integration.
- **AIWF Studio:** public build documents local creative-AI infrastructure, installation safeguards, model/backend boundaries, benchmarking, and renderer QA.
- **MoK:** existing code already contains R0/R1/R2 routing paths, VRAM budgeting, backend registry/execution, circuit breakers, traces, and evaluation infrastructure; current work is simplifying that into a reliable router specialist.
- **A.C.M.E. Mobile:** private edge-AI case study with device, emulator, installation, and real-engine validation documented in verified status history.

## What I work on

- local inference and consumer-GPU systems
- agent runtimes, tool contracts, orchestration, and evaluation
- provenance, replay, approval, recovery, and observability
- Android/edge AI and native Windows applications
- model training, benchmarking, telemetry, and resource scheduling
- developer tooling that exposes the machinery clearly enough to debug

## Stack

**Python · FastAPI · PyTorch · Hugging Face · Diffusers · Gradio · React · TypeScript · Vite · Kotlin/Compose · ONNX Runtime · C#/.NET WPF · C++17/Win32 · SQLite · PowerShell · CMake · Ollama · llama.cpp · vLLM-compatible services · ComfyUI · NVIDIA RTX**

## The throughline

I am most interested in the layer where models meet real machines. The useful question is not only *can the model do it?* It is also: **what state changed, what evidence do we have, what happens when it fails, and can a person recover the system without rebuilding the universe?**

My technical interests include applied AI, developer tools, agent systems, local inference, edge AI and reliability research.

> Historical forks, mirrors, upstream experiments, and imported projects remain visible on this account as part of the learning trail, but they are not presented as original engineering. The projects above are the work I want evaluated first.

<p align="center">
  <a href="https://github.com/nawnie/ai-embedded-systems">AI Embedded Systems</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/nawnie/ai-without-fear">AI Without Fear</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/nawnie/Rnv1">RNV1</a>
</p>
