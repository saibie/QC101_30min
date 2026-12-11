---
okf_version: "0.1"
title: QC101 30-Minute Talk Knowledge Base
description: Domain concepts, presentation architecture, and design decisions for QC101_30min.
---

# QC101 30-Minute Talk Knowledge Bundle

Open Knowledge Format (OKF) bundle for **QC101_30min** (*선형대수로 보는 양자컴퓨팅* / *Quantum Computing via Linear Algebra*).

## Core Catalogs

### Domain Concepts & Architecture
* [Domain Concepts Overview](concepts/overview.md) - High-level scope and mathematical framing for the 30-minute quantum computing talk.
* [30-Minute Talk Design & Cognitive Arc](concepts/talk-design-30min.md) - Pedagogical arc connecting Superposition, Entanglement, Measurement, Interference, and Grover's 2D rotation within 30 minutes.
* [LaTeX Beamer & Handout Architecture](concepts/latex-material-architecture.md) - Bilingual (KO/EN) Beamer slide architecture, `\pause` handout wrapper pattern, and compilation guidelines.

### Architectural Decision Records (ADRs)
* [ADR-001: Presentation Purity, Bilingual Parity & Knowledge Pipeline](concepts/adr-001-presentation-design.md) - Decisions on presentation-vs-report separation, title simplicity, handout generation, independent submodule history, and OKF/Graphify integration.

### Artifact Mappings
* `README.md` -> Bilingual entry point (Korean `<details open>`, English `<details>`).
* `draft_ko.md`, `draft_en.md` -> Speaker design notes and timing guardrails (kept off the slides).
* `latex/qc101_30min_ko.tex`, `latex/qc101_30min_en.tex` -> 18-frame live Beamer presentations (KO/EN).
* `latex/qc101_30min_ko_handout.tex`, `latex/qc101_30min_en_handout.tex` -> `\PassOptionsToClass{handout}{beamer}` wrappers disabling `\pause`.

# Subdirectories

* [concepts](concepts/index.md)
