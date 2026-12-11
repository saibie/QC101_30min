---
type: decision
title: "ADR-001: Presentation Purity, Bilingual Parity & Knowledge Pipeline"
description: Architectural decisions on presentation-vs-report separation, title simplicity, handout pairing, submodule independence, and OKF/Graphify integration.
tags:
  - adr
  - presentation
  - okf
  - graphify
---

# ADR-001: Presentation Purity, Bilingual Parity & Knowledge Pipeline

## Decisions
1. **Presentation vs. Report Separation**: Live Beamer slides never display meta-report artifacts (audience labels, minute allocations, "for business leaders" callouts, or pre-written Q&A lists). Speaker prep notes live strictly in `draft_ko.md` and `draft_en.md`.
2. **Simple, Direct Titles**: Use *선형대수로 보는 양자컴퓨팅* (KO) and *Quantum Computing via Linear Algebra* (EN) with no subtitle.
3. **Bilingual Parity & README Structure**: Maintain parallel Korean and English slide decks and handouts; `README.md` presents Korean in `<details open>` and English in `<details>`.
4. **Independent Submodule Commits**: `QC101_30min` maintains its own commit history independent of parent `QC101` (`wizardbc/QC101`), without forcing 1:1 parent-child commits.
5. **OKF & Graphify Sync**: Maintain `okf/` (excluding it from `graphify` via `.graphifyignore`) and link code/document graphs with `okf-bridge`.
