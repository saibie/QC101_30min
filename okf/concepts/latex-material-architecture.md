---
type: design
title: LaTeX Beamer & Handout Architecture
description: Bilingual (KO/EN) 18-frame Beamer slide architecture, handout wrapper pattern, TikZ circuit conventions, Korean nominal style, and zero-overfull xelatex guidelines.
tags:
  - latex
  - beamer
  - handout
  - architecture
---

# LaTeX Beamer & Handout Architecture

## Styling & Formatting Rules
- **Slide Aspect & Preamble**: 16:9 Beamer (`aspectratio=169, 10pt`) sharing `latex/preamble.tex` (`qcDarkBlue`, `qcAccentBlue`, `qcTeal`, `qcblock`, `qcalert`, `qctip`, `kotex`, `tikz`).
- **Title & Prose Discipline**: No numbered titles or numbered principles; Korean slides use concise nominal endings (`~함`, `~됨`, `~임`) with AI-style prose tells removed; linear-algebra standard $U^* := \overline{U}^T$ is defined upfront.
- **TeX Typography**: Use TeX quotes (`` `...' ``, `` ``...'' ``) and `\texttt{...}` for inline bitstrings/identifiers rather than straight ASCII quotes or Markdown backticks.
- **Compiler**: Two-pass `xelatex -interaction=nonstopmode` verified with zero `Overfull` warnings.

## Presentation vs. Handout Pairing
- Presentation files (`latex/qc101_30min_ko.tex`, `latex/qc101_30min_en.tex`) use `\pause` for step-by-step live reveal (59 overlay pages across 18 frames each).
- Handout wrappers (`latex/qc101_30min_ko_handout.tex`, `latex/qc101_30min_en_handout.tex`) use `\PassOptionsToClass{handout}{beamer}\input{...}` so slide content has a single source of truth while disabling `\pause` (18 pages each).
