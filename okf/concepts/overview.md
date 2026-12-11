---
type: architecture
title: Domain Concepts & Architecture Overview
description: High-level scope and mathematical framing for the QC101_30min quantum computing presentation repository.
tags:
  - architecture
  - quantum-computing
  - linear-algebra
---

# Domain Concepts & Architecture Overview

`QC101_30min` delivers a self-contained 30-minute introduction to quantum computing for an international audience composed primarily of mathematics majors without quantum physics background alongside industry attendees.

## Core Pillars Covered
- **Superposition & Unitary Gates**: Qubits as unit vectors in $\mathbb{C}^2$ ($\ell_2$-norm $1$) and gates as unitary operators ($U^* U = I$).
- **Entanglement**: Exponential Kronecker-product space $(\mathbb{C}^2)^{\otimes n} \cong \mathbb{C}^{2^n}$ and Bell states not factorizable as $u \otimes v$.
- **Measurement & Collapse**: Probabilistic Born-rule projection ($\Pr(x) = |c_x|^2$) returning a single bitstring, motivating why superposition alone is insufficient.
- **Interference & Grover's Search**: Signed/complex $\ell_2$ phase cancellation ($H^2 = I$) and two Householder reflections forming a 2D rotation ($O(\sqrt{N})$).
- **Capabilities & Hardware Limits**: Shor/QAOA/simulation scope, $NP$-complete boundaries, decoherence, and error-corrected logical qubits.
