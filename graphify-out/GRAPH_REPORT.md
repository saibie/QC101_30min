# Graph Report - QC101_30min  (2026-12-11)

## Corpus Check
- Corpus is ~17,088 words - fits in a single context window. You may not need a graph.

## Summary
- 17 nodes · 39 edges · 3 communities
- Extraction: 95% EXTRACTED · 5% INFERRED · 0% AMBIGUOUS · INFERRED: 2 edges (avg confidence: 0.95)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- Quantum Core Progression & Decks
- Quantum Core Progression & Decks
- Talk Index, Notes & Handouts

## God Nodes (most connected - your core abstractions)
1. `Korean Beamer Deck (선형대수로 보는 양자컴퓨팅)` - 13 edges
2. `English Beamer Deck (Quantum Computing via Linear Algebra)` - 13 edges
3. `Superposition and Born Rule Normalization` - 6 edges
4. `QC101_30min Bilingual Index` - 6 edges
5. `Grover's Algorithm (Mean Inversion & 2D Rotation)` - 5 edges
6. `Multi-Qubit Born Rule (Joint & Partial Measurement)` - 4 edges
7. `MCZ Definition and Grover Circuit (X-Sandwich)` - 4 edges
8. `Verification Oracles and 8-Node 2-Coloring Example` - 4 edges
9. `Kronecker Product and CNOT Entanglement` - 3 edges
10. `Quantum Execution Workflow (Zero Init to Shots)` - 3 edges

## Surprising Connections (you probably didn't know these)
- `QC101_30min Bilingual Index` --references--> `Korean Beamer Deck (선형대수로 보는 양자컴퓨팅)`  [EXTRACTED]
  README.md → latex/qc101_30min_ko.pdf
- `QC101_30min Bilingual Index` --references--> `English Beamer Deck (Quantum Computing via Linear Algebra)`  [EXTRACTED]
  README.md → latex/qc101_30min_en.pdf
- `QC101_30min Bilingual Index` --references--> `English Handout Deck (No Pause)`  [EXTRACTED]
  README.md → latex/qc101_30min_en_handout.pdf
- `QC101_30min Bilingual Index` --references--> `Korean Handout Deck (No Pause)`  [EXTRACTED]
  README.md → latex/qc101_30min_ko_handout.pdf
- `Korean Beamer Deck (선형대수로 보는 양자컴퓨팅)` --semantically_similar_to--> `English Beamer Deck (Quantum Computing via Linear Algebra)`  [INFERRED] [semantically similar]
  latex/qc101_30min_ko.pdf → latex/qc101_30min_en.pdf

## Hyperedges (group relationships)
- **Born Rule to Interference Progression** — concept_execution_workflow, concept_superposition_born_rule, concept_unitary_gates, concept_multi_qubit_born_rule, concept_entanglement_cnot, concept_single_qubit_interference, concept_grover_2d_rotation [EXTRACTED 1.00]

## Communities (3 total, 0 thin omitted)

### Community 0 - "Quantum Core Progression & Decks"
Cohesion: 0.52
Nodes (7): Kronecker Product and CNOT Entanglement, Quantum Execution Workflow (Zero Init to Shots), Multi-Qubit Born Rule (Joint & Partial Measurement), Problem Boundaries and Logical Qubits, Superposition and Born Rule Normalization, Unitary Gates Derived from Born Rule, Korean Beamer Deck (선형대수로 보는 양자컴퓨팅)

### Community 1 - "Quantum Core Progression & Decks"
Cohesion: 0.80
Nodes (5): Grover's Algorithm (Mean Inversion & 2D Rotation), MCZ Definition and Grover Circuit (X-Sandwich), Single-Qubit Interference (H2=I and HZH), Verification Oracles and 8-Node 2-Coloring Example, English Beamer Deck (Quantum Computing via Linear Algebra)

### Community 2 - "Talk Index, Notes & Handouts"
Cohesion: 0.50
Nodes (5): English 30-Minute Talk Design Notes, Korean 30-Minute Talk Design Notes, QC101_30min Bilingual Index, English Handout Deck (No Pause), Korean Handout Deck (No Pause)

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Korean Beamer Deck (선형대수로 보는 양자컴퓨팅)` connect `Quantum Core Progression & Decks` to `Quantum Core Progression & Decks`, `Talk Index, Notes & Handouts`?**
  _High betweenness centrality (0.350) - this node is a cross-community bridge._
- **Why does `English Beamer Deck (Quantum Computing via Linear Algebra)` connect `Quantum Core Progression & Decks` to `Quantum Core Progression & Decks`, `Talk Index, Notes & Handouts`?**
  _High betweenness centrality (0.350) - this node is a cross-community bridge._
- **Why does `QC101_30min Bilingual Index` connect `Talk Index, Notes & Handouts` to `Quantum Core Progression & Decks`, `Quantum Core Progression & Decks`?**
  _High betweenness centrality (0.250) - this node is a cross-community bridge._