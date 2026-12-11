# QC101_30min

30-minute introductory talk/lecture materials on Quantum Computing for an international audience — primarily **mathematics majors with no quantum physics background**, alongside a **small number of business/industry attendees**.

## Target & Design Principles

- **Duration**: 30 minutes (25 min talk + 5 min Q&A)
- **Audience**:
  - Majority: Mathematics majors familiar with linear algebra, complex numbers, inner products, and tensor products, without physics background.
  - Minority: Business / industry participants looking for what quantum computing actually does, where speedups come from, and current practical limits.
- **Core Thesis**:
  > A quantum computer does not compute all answers in parallel and read them out for free. It is a **unitary linear-algebraic machine** that uses **superposition**, **entanglement**, and **interference** to cancel wrong probability amplitudes and amplify the right answer before **measurement** collapses the state to a single classical bitstring.

## Drafts & Slides

- Markdown outlines:
  - [Korean Draft (`draft_ko.md`)](draft_ko.md)
  - [English Draft (`draft_en.md`)](draft_en.md)
- LaTeX Beamer slides (`xelatex`):
  - [Korean Beamer (`latex/qc101_30min_ko.tex`)](latex/qc101_30min_ko.tex) ([PDF](latex/qc101_30min_ko.pdf))
  - [English Beamer (`latex/qc101_30min_en.tex`)](latex/qc101_30min_en.tex) ([PDF](latex/qc101_30min_en.pdf))

## Structure at a Glance

| Section | Time | Focus |
| :--- | :---: | :--- |
| 1. Opening & Myth-Busting | 3 min | Breaking the "reads all answers at once" myth; posing the practical question |
| 2. The Three Pillars | 11 min | **Superposition** (linear combination & unitary gates), **Entanglement** (non-factorizable tensor states), **Measurement** (probabilistic projection / collapse) |
| 3. Interference & Grover | 8 min | $\ell_1$ stochastic vs $\ell_2$ unitary ($\pm$ cancellation), $H^2=I$, Grover as 2D reflection-composition ($O(\sqrt{N})$) |
| 4. Reality & Takeaways | 3 min | Noise/decoherence, NISQ vs Fault-Tolerant, Shor/QAOA map, next steps for math & business |
| 5. Q&A | 5 min | Open discussion |
