# Quantum Computing via Linear Algebra — 30-Minute Talk Design Notes (English)

- **Title**: Quantum Computing via Linear Algebra
- **Duration**: 30 minutes (25 min talk + 5 min Q&A)
- **Audience Assumptions (Kept Off-Slide)**:
  - **Known**: Vectors, matrix multiplication, inner products, orthonormal bases, eigenvalues, basic probability
  - **Unknown**: Qubits, Dirac notation (ket/bra/outer product), Born rule, why gates must be unitary, Kronecker-product scaling, entanglement and controlled gates (`●`/`⊕`/`\mathrm{CX}`/`\mathrm{MCZ}`), interference circuits, $\ket{s}$ and Grover rotation, verification oracle $U_f$

---

## Slide-by-Slide Symbol Dependency Table (Define-Before-Use Policy)

| Slide | Topic | Newly Introduced (Defined Here) | Depends Only On |
| :---: | :--- | :--- | :--- |
| 1 | Title | Quantum Computing via Linear Algebra | — |
| 2 | Execution Workflow & Circuit Reading | 4-stage flow, wire diagram, left-to-right time vs.\ right-to-left matrix (`U_2 U_1`) | Matrix product |
| 3 | Qubits & Superposition | $\ket{0}, \ket{1}$, $\ket{\psi}=\alpha\ket{0}+\beta\ket{1}$, probability amplitudes | $\mathbb{C}^2$ vectors |
| 4 | Measurement & Born Rule | $\Pr(0)=|\alpha|^2,\ \Pr(1)=|\beta|^2$, collapse, $\|\ket{\psi}\|_2=1$, $\ket{+}, \ket{-}$ | Slide 3 |
| 5 | Quantum Gates & Unitarity | $U^* := \overline{U}^T$, $U^*U=I$, $X, Z, H$ matrices & circuit boxes | Slide 4 |
| 6 | Multi-Qubit Space & Kronecker Product | $(\mathbb{C}^2)^{\otimes n} \cong \mathbb{C}^{2^n}$, $\ket{0}^{\otimes n}$, parallel gates $(U\otimes V)$ | Slides 3, 5 |
| 7 | Multi-Qubit Born Rule | Joint $\Pr(x)=|c_x|^2$, independent $\Pr(ij)=|\alpha_i|^2|\beta_j|^2$, 2-qubit partial measurement | Slides 4, 6 |
| 8 | Entanglement & Bell Circuit | Control dot `●`, target `⊕`, CNOT ($\mathrm{CX}\ket{x,y}=\ket{x,x\oplus y}$), $\ket{\Phi^+}$ | Slides 5–7 |
| 9 | Quantum Interference | $\ell_1$ non-negative vs.\ $\ell_2$ signed/complex, constructive/destructive interference | Slides 4–7 |
| 10 | Single-Qubit Interference Circuits | $H \to H$ cancellation and $H \to Z \to H$ circuit diagrams | Slides 5, 9 |
| 11 | Dirac Outer Product & Grover Mean Inversion | Bra $\bra{\psi}:=\ket{\psi}^*$, $\ketbra{u}{v}$, $\ket{s}:=H^{\otimes n}\ket{0}^{\otimes n}$, $O_w, D$, $\bar{a}$ | Slides 6, 10 |
| 12 | Grover Geometry (2D Rotation) | $\ket{s_\perp}$, $\theta$, $G=DO_w$, $O(\sqrt{N})$ convergence, overshooting | Slide 11 |
| 13 | Multi-Controlled $Z$ ($\mathrm{MCZ}$): Definition & Matrix Form | Multi-control dots `●`, $\mathrm{CZ}$ ($4\times 4$), $\mathrm{MCZ}_n = \operatorname{diag}(1,\ldots,1,-1) = I_{2^n} - 2\ketbra{1\cdots 1}{1\cdots 1}$ | Slides 8, 11 |
| 14 | Decomposing Grover Operators via $\mathrm{MCZ}$ | $O_{101}$ $X$-sandwich, Diffusion $D = -H^{\otimes n}X^{\otimes n}\mathrm{MCZ}X^{\otimes n}H^{\otimes n}$ | Slides 11, 13 |
| 15 | Full Grover Quantum Circuit | $n=3,\ w=\texttt{101}$ full circuit ($H^{\otimes 3}, O_{101}, D, \times k^*, M$) | Slides 12, 14 |
| 16 | Verification-Based Grover Circuit | Verifier $U_f$, $Z\ket{f(x)}=(-1)^{f(x)}\ket{f(x)}$, uncomputation $U_f^*$, $M$-solution $k^*$ | Slides 5, 13, 15 |
| 17 | Verification Grover Example: 8-Node 2-Coloring | Concrete $n=8, N=256, M=2$ graph example ($k^*=8$, $\approx 99.56\%$) | Slide 16 |
| 18 | Verification Oracle Circuit: 2-Coloring | Edge ancillas $a_i = q_i \oplus q_{i+1}$ (two $\mathrm{CX}$s), $\mathrm{MCZ}$ phase flip, reversed $\mathrm{CX}$ ($U_f^*$) circuit | Slides 8, 13, 17 |
| 19 | Scope & Hardware Constraints | Grover/Shor/QAOA vs.\ $NP$-complete boundaries; decoherence, NISQ, logical qubits | Slides 4–18 |
| 20 | Summary & Q&A | Recap of workflow, circuits, Born rule, Kronecker product, entanglement, and Grover | Slides 2–19 |

---

## 30-Minute Guardrails (Intentionally Left Out)
- Schrödinger equation & Hamiltonian derivations, Bloch sphere angles, density matrices & partial traces, Bell inequality proofs, QAOA $R_{ZZ}$ decompositions
