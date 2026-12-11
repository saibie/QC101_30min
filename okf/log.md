# Knowledge Log

## 2026-12-11 - Cognitive Progression Rework, Humanizer Pass, OKF & Graphify Sync
- **Cognitive & Structural Rework (`latex/qc101_30min_ko.tex`, `latex/qc101_30min_en.tex`, `draft_ko.md`, `draft_en.md`)**:
  - Finalized titles without subtitles: `선형대수로 보는 양자컴퓨팅` (`latex/qc101_30min_ko.tex`) and `Quantum Computing via Linear Algebra` (`latex/qc101_30min_en.tex`).
  - Expanded to 16 frames with zero numbered frame titles or numbered principles.
  - Added quantum execution workflow slide ($\ket{0}^{\otimes n}$ initialization $\to$ gates $\to$ repeated shots), promoted Born rule & collapse before unitarity derivation ($U^* U = I$), added dedicated multi-qubit Born rule slide (independent product factorization + 2-qubit partial measurement), added explicit CNOT ($\mathrm{CX}$) Bell-state derivation, inserted single-qubit interference demos ($H^2 = I$ and $H \to Z \to H$) before Grover, and explicitly defined $\ket{s}$ and $\ket{s_\perp}$ before Grover's 2D rotation.
  - Applied `/humanizer` rewrite and uniform Korean nominal endings (`~함`/`~됨`/`~임`), removing abrupt hardware analogies and em-dashes.
  - Replaced `tensor product` / `텐서곱` and `Rank 1` / `Rank >= 2` terminology across slides, notes, and OKF with `Kronecker product` / `크로네커 곱` and factorizability phrasing.
  - Enforced strict slide-by-slide symbol dependency table across 18 frames (moved `\otimes` parallel-gate notation to Slide 6, added explicit control-dot `●` definition on Slide 8, added bra $\bra{\psi}:=\ket{\psi}^*$ and outer product $\ketbra{u}{v}$ plus $\bar{a}$ definitions on Slide 11, dedicated Slide 13 to formal $\mathrm{MCZ}$ definition before Slide 14's full circuit, and added Slide 16 concrete 8-node 2-coloring verification Grover example with $M=2, k^*=8$) (59p presentation / 18p handout each, zero `Overfull`).
- **Bilingual `README.md` & OKF/Graphify Initialization (`okf/`, `graphify-out/`)**:
  - Structured `README.md` with Korean `<details open>` and English `<details>`.
  - Established OKF bundle (`okf/.okf.yaml`, `okf/index.md`, `okf/concepts/*.md`) and Graphify knowledge graph linked via `okf-bridge`.
