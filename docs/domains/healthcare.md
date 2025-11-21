# Quantum Computing in Healthcare

This document covers quantum computing applications in healthcare, including drug discovery, protein folding, medical imaging, and genomics.

---

## Use Case 1: Drug Discovery - Molecular Simulation

**Maturity:** 🟡 Likely Advantage | 🟣 Fault-Tolerant Required

### Problem Statement

**Goal:** Simulate molecular interactions to identify drug candidates that bind to target proteins

**Input:** Molecular structure (atoms, bonds, electrons)
**Output:** Ground state energy, binding affinity, reaction pathways

### Classical Approach

**Methods:**
- **Density Functional Theory (DFT):** O(n³-n⁴) scaling
- **Coupled Cluster (CCSD(T)):** O(n⁷) scaling, "gold standard"
- **Molecular Dynamics:** Classical force fields, approximate

**Limitations:**
- Exact methods: exponential scaling, limited to ~50 electrons
- Approximate methods: miss quantum effects (strong correlation)
- Drug candidates: typically 100+ atoms, infeasible for exact simulation

### Quantum Approach: VQE

**Algorithm:** [Variational Quantum Eigensolver](../algorithms/04-vqe.md)

**How it works:**
1. Map molecular Hamiltonian to qubit operators
2. Prepare trial state with parameterized circuit
3. Measure energy expectation value
4. Optimize parameters to minimize energy
5. Extract binding affinity, reaction barriers

**Circuit Structure:**
```
Prepare Hartree-Fock state:
|HF⟩ = |1100...0⟩ (occupied/virtual orbitals)

Apply UCCSD ansatz:
q0: ─┤ HF ├─┤ Single ├─┤ Double ├─┤ Single ├─
q1: ─┤ Prep├─┤ Excit. ├─┤ Excit. ├─┤ Excit. ├─
q2: ─┤    ├─┤        ├─┤        ├─┤        ├─
q3: ─┤    ├─┤        ├─┤        ├─┤        ├─

Measure Hamiltonian terms:
H = Σᵢ cᵢ Pᵢ (Pauli strings)
```

### Complexity Analysis

| Aspect | Classical (CCSD(T)) | Quantum (VQE) | Advantage |
|--------|---------------------|---------------|-----------|
| **Scaling** | O(n⁷) | O(n⁴) measurements | Polynomial improvement |
| **Caffeine (102e⁻)** | Infeasible | Potentially feasible | Enables new molecules |
| **Accuracy** | Chemical accuracy | Chemical accuracy | Comparable |

### Resource Reduction

**Classical Resources:**
- 100-electron molecule: ~10²⁰ operations (years on supercomputer)
- Memory: exponential in system size

**Quantum Resources:**
- 100 qubits for 100 orbitals
- Shallow circuits (NISQ-friendly)
- Polynomial measurements

**Speedup:** Enables simulation of molecules impossible classically

### Assumptions

1. **Good ansatz:** UCCSD captures molecular physics
2. **Noise mitigation:** NISQ devices have errors
3. **Measurement efficiency:** Need many shots for accuracy
4. **Active space:** May need to reduce problem size

### Current Status

- Demonstrated: H₂, LiH, BeH₂ (small molecules)
- Target: Drug-like molecules (100+ atoms)
- Timeline: 5-10 years for practical advantage

---

## Use Case 2: Protein Folding

**Maturity:** 🟡 Likely Advantage | 🔵 NISQ-Ready

### Problem Statement

**Goal:** Predict 3D structure of protein from amino acid sequence

**Input:** Amino acid sequence (e.g., 100 residues)
**Output:** Minimum energy conformation (folded structure)

### Classical Approach

**Methods:**
- **Molecular dynamics:** Simulate folding, O(10⁶) timesteps
- **AlphaFold (ML):** Predict structure from sequence, very successful
- **Energy minimization:** Search conformational space

**Limitations:**
- Conformational space: exponential in degrees of freedom
- Energy landscape: many local minima
- Timescale: folding takes microseconds to seconds (hard to simulate)

### Quantum Approach: QAOA

**Algorithm:** [Quantum Approximate Optimization Algorithm](../algorithms/05-qaoa.md)

**How it works:**
1. Encode protein conformation as binary variables (angles, contacts)
2. Define energy function (force field) as QUBO
3. Apply QAOA to find low-energy conformations
4. Measure to get candidate structures

**Circuit Structure:**
```
QUBO encoding:
E(x) = Σᵢ hᵢxᵢ + Σᵢⱼ Jᵢⱼxᵢxⱼ
where xᵢ = dihedral angles, contacts

QAOA circuit (p=1):
q0: ─┤H├─●─────────┤RX(2β)├─┤M├─
          │         └───────┘ └─┘
q1: ─┤H├─●─────●───┤RX(2β)├─┤M├─
              │   └───────┘ └─┘
q2: ─┤H├─────●───┤RX(2β)├─┤M├─
                  └───────┘ └─┘

Problem Hamiltonian: H_C = energy function
Mixer Hamiltonian: H_B = Σᵢ Xᵢ
```

### Complexity Analysis

| Aspect | Classical (MD) | Quantum (QAOA) | Advantage |
|--------|----------------|----------------|-----------|
| **Search space** | 3^n conformations | Explore in superposition | Exponential states |
| **Local minima** | Gets stuck | Quantum tunneling | Escape barriers |
| **100 residues** | Days-weeks | Hours (estimated) | Potential speedup |

### Resource Reduction

**Classical Resources:**
- Molecular dynamics: 10⁶ timesteps × 10⁶ atoms = 10¹² operations
- Energy minimization: many local minima, restart required

**Quantum Resources:**
- n qubits for n degrees of freedom
- Shallow QAOA circuits (p=1-10 layers)
- Quantum tunneling helps escape local minima

**Speedup:** Heuristic, problem-dependent

### Assumptions

1. **QUBO formulation:** Protein energy encodable as QUBO
2. **Sufficient depth:** p layers capture energy landscape
3. **Measurement:** Need many samples for good conformation
4. **Hybrid approach:** Combine with classical refinement

### Current Status

- Demonstrated: Small peptides (10-20 residues)
- Challenge: AlphaFold already very successful classically
- Opportunity: Protein design, dynamics, rare conformations

---

## Use Case 3: Medical Imaging - Image Reconstruction

**Maturity:** 🟢 Proven Advantage | 🟣 Fault-Tolerant Required

### Problem Statement

**Goal:** Reconstruct high-quality medical images from incomplete measurements (MRI, CT)

**Input:** Partial measurements (k-space data, projections)
**Output:** Reconstructed image

### Classical Approach

**Methods:**
- **Inverse problem:** Solve Ax = b where A is measurement operator
- **Iterative methods:** Conjugate gradient, ADMM
- **Compressed sensing:** L1 minimization for sparse images

**Complexity:** O(N²) to O(N³) for N-pixel image

### Quantum Approach: HHL + VQLS

**Algorithms:** 
- [HHL Algorithm](../algorithms/07-hhl.md) (fault-tolerant)
- [VQLS](../algorithms/09-vqls.md) (NISQ-friendly)

**How it works:**
1. Encode measurement operator A and data b
2. Solve Ax = b for image x using quantum linear solver
3. Extract image features or properties

**Circuit Structure:**
```
HHL circuit:
Clock: |0⟩^t ─┤ QPE ├─────────────┤ QPE† ├─
              └──┬──┘             └──┬───┘
Image: |b⟩ ──────●─────┤ R(λ) ├────●────── |x⟩
Ancilla: |0⟩ ──────────┤      ├───────────┤M├

VQLS circuit (NISQ alternative):
|0⟩ ─┤V(θ)├─ (variational ansatz)
     └─────┘
Optimize θ to minimize ||A|x(θ)⟩ - |b⟩||²
```

### Complexity Analysis

| Aspect | Classical (CG) | Quantum (HHL) | Advantage |
|--------|----------------|---------------|-----------|
| **Time** | O(N√κ) | O(log N polylog(κ)) | Exponential in N |
| **512×512 image** | O(10⁶) | O(10³) | 1000× faster |
| **1024×1024 image** | O(10⁷) | O(10³) | 10,000× faster |

### Resource Reduction

**Classical Resources:**
- Store N-pixel image: O(N) memory
- Iterative solver: O(N√κ) operations
- High-resolution images: slow reconstruction

**Quantum Resources:**
- log(N) qubits for N-pixel image
- Polylog(N) operations
- Extract image properties efficiently

**Caveat:** Cannot read out all pixels efficiently (quantum output)

### Assumptions

1. **Sparse measurement matrix:** A must be sparse
2. **Well-conditioned:** Condition number κ not too large
3. **State preparation:** Efficient encoding of measurements b
4. **Quantum output:** Extract features, not full image

### Current Status

- Demonstrated: Toy problems (4×4, 8×8 images)
- Challenge: State preparation for real medical data
- Opportunity: Real-time imaging, dose reduction

---

## Use Case 4: Genomics - Sequence Alignment

**Maturity:** 🟢 Proven Advantage | 🟣 Fault-Tolerant Required

### Problem Statement

**Goal:** Find optimal alignment between DNA/protein sequences

**Input:** Two sequences of length N
**Output:** Alignment score and positions

### Classical Approach

**Methods:**
- **Dynamic programming:** Smith-Waterman algorithm
- **Heuristics:** BLAST, FASTA

**Complexity:** O(N²) for two sequences of length N

### Quantum Approach: Grover Search

**Algorithm:** [Grover's Algorithm](../algorithms/02-grover.md)

**How it works:**
1. Encode all possible alignments in superposition
2. Define oracle that marks good alignments (high score)
3. Apply Grover iterations to amplify good alignments
4. Measure to find optimal alignment

**Circuit Structure:**
```
Initialize superposition:
|0⟩^n ─┤ H^n ├─ (all alignments)

Grover iteration:
     ┌──────┐  ┌──────────┐
|ψ⟩ ─┤Oracle├──┤ Diffusion├─ (repeat √N times)
     └──────┘  └──────────┘

Oracle marks alignments with score > threshold
```

### Complexity Analysis

| Aspect | Classical (DP) | Quantum (Grover) | Advantage |
|--------|----------------|------------------|-----------|
| **Time** | O(N²) | O(N√N) | Modest speedup |
| **1000 bp sequences** | 10⁶ ops | ~30,000 ops | 30× faster |
| **10,000 bp** | 10⁸ ops | ~10⁶ ops | 100× faster |

### Resource Reduction

**Classical Resources:**
- Dynamic programming table: O(N²) memory
- Fill table: O(N²) operations

**Quantum Resources:**
- log(N²) qubits for alignment space
- O(N√N) Grover iterations
- Oracle must compute alignment score

**Speedup:** Quadratic for search, but oracle cost matters

### Assumptions

1. **Efficient oracle:** Scoring function implementable in quantum circuit
2. **Known threshold:** Need target score for oracle
3. **Multiple alignments:** May need to run multiple times

### Current Status

- Theoretical framework developed
- Challenge: Oracle implementation for real scoring functions
- Opportunity: Metagenomic analysis, large-scale comparisons

---

## Summary: Healthcare Applications

| Use Case | Algorithm | Maturity | Key Advantage |
|----------|-----------|----------|---------------|
| **Drug Discovery** | VQE | 🟡 NISQ | Simulate large molecules |
| **Protein Folding** | QAOA | 🟡 NISQ | Escape local minima |
| **Medical Imaging** | HHL/VQLS | 🟢/🔵 | Exponential speedup in image size |
| **Genomics** | Grover | 🟢 | Quadratic search speedup |

### Cross-Cutting Challenges

1. **State preparation:** Loading classical medical data into quantum states
2. **Noise:** NISQ devices have errors, need mitigation
3. **Readout:** Extracting useful information from quantum states
4. **Integration:** Combining with classical pipelines

### Timeline to Impact

- **Near-term (1-3 years):** Small molecule simulation, proof-of-concept
- **Mid-term (3-7 years):** Drug-like molecules, protein design
- **Long-term (7-15 years):** Routine use in drug discovery, personalized medicine

## References

1. Cao et al. (2019). "Quantum Chemistry in the Age of Quantum Computing"
2. Outeiral et al. (2021). "The prospects of quantum computing in computational molecular biology"
3. Zinner et al. (2021). "Quantum computing's potential for drug discovery"
4. Emani et al. (2021). "Quantum computing at the frontiers of biological sciences"
