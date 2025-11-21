# Variational Quantum Eigensolver (VQE)

**Maturity:** 🟡 Likely Advantage | 🔵 NISQ-Ready

## Problem Statement

**Input:** Hamiltonian H (energy operator) of a quantum system
**Output:** Ground state energy E₀ and approximate ground state |ψ₀⟩
**Goal:** Find the lowest energy state of a molecule or material

## Classical Baseline

**Best Classical Methods:**
- **Exact diagonalization:** O(2^n) for n qubits
- **Density Functional Theory (DFT):** Approximate, scales as O(n³-n⁴)
- **Coupled Cluster (CCSD(T)):** "Gold standard", scales as O(n⁷)

**Limitations:**
- Exact methods: exponential scaling, limited to ~50 electrons
- Approximate methods: accuracy issues for strongly correlated systems

**Example:** Caffeine molecule (C₈H₁₀N₄O₂)
- 102 electrons
- Classical exact: impossible (2^102 states)
- DFT: approximate, may miss important effects

## Quantum Algorithm: Variational Quantum Eigensolver

### Overview

VQE is a hybrid quantum-classical algorithm that uses a parameterized quantum circuit (ansatz) to prepare trial states and classical optimization to minimize energy. It's designed for NISQ devices with limited coherence.

### Algorithm Steps

**Step 1: Choose Ansatz**
- Design parameterized quantum circuit U(θ)
- Parameters θ = (θ₁, θ₂, ..., θₘ)
- Prepares trial state |ψ(θ)⟩ = U(θ)|0⟩

**Step 2: Measure Energy**
- Prepare state |ψ(θ)⟩ on quantum computer
- Measure expectation value E(θ) = ⟨ψ(θ)|H|ψ(θ)⟩
- Repeat for statistical accuracy

**Step 3: Classical Optimization**
- Use classical optimizer to update θ
- Minimize E(θ) → find optimal θ*

**Step 4: Iterate**
- Repeat Steps 2-3 until convergence
- Final E(θ*) ≈ E₀ (ground state energy)

### Quantum Circuit (Ansatz)

```
Hardware-Efficient Ansatz (example for 4 qubits):

Layer 1: Single-qubit rotations
q0: ─┤RY(θ₀)├─┤RZ(θ₁)├─
q1: ─┤RY(θ₂)├─┤RZ(θ₃)├─
q2: ─┤RY(θ₄)├─┤RZ(θ₅)├─
q3: ─┤RY(θ₆)├─┤RZ(θ₇)├─

Layer 2: Entangling gates
q0: ─────●─────────────
         │
q1: ─────●─────●───────
               │
q2: ───────────●─────●─
                     │
q3: ─────────────────●─

Layer 3: Single-qubit rotations
q0: ─┤RY(θ₈)├─┤RZ(θ₉)├─
q1: ─┤RY(θ₁₀)├┤RZ(θ₁₁)├
q2: ─┤RY(θ₁₂)├┤RZ(θ₁₃)├
q3: ─┤RY(θ₁₄)├┤RZ(θ₁₅)├

Repeat layers L times for depth

Total parameters: 2 × 4 × (L+1) = 8(L+1)
```

### UCCSD Ansatz (Chemistry-Inspired)

```
Unitary Coupled Cluster with Singles and Doubles:

|ψ(θ)⟩ = e^(T-T†)|HF⟩

Where:
- |HF⟩ = Hartree-Fock reference state
- T = T₁ + T₂ (single and double excitations)
- T₁ = Σᵢₐ θᵢₐ (aᵢ†aₐ - aₐ†aᵢ) (single excitations)
- T₂ = Σᵢⱼₐᵦ θᵢⱼₐᵦ (aᵢ†aⱼ†aᵦaₐ - aₐ†aᵦ†aⱼaᵢ) (double excitations)

Circuit implementation:
1. Prepare Hartree-Fock state |HF⟩
2. Apply Trotter-decomposed excitation operators
3. Each excitation → sequence of CNOT and rotation gates

Example single excitation (i→a):
     ┌────────┐
qᵢ: ─┤        ├─●─────────●─┤        ├─
     │ Prep   │ │         │ │ Unprep │
qₐ: ─┤ |HF⟩  ├─●─┤RY(θ)├─●─┤        ├─
     └────────┘   └──────┘   └────────┘
```

### Energy Measurement

```
Hamiltonian decomposition:
H = Σᵢ cᵢ Pᵢ

Where Pᵢ are Pauli strings (e.g., X₀Y₁Z₂)

Energy expectation:
E(θ) = ⟨ψ(θ)|H|ψ(θ)⟩
     = Σᵢ cᵢ ⟨ψ(θ)|Pᵢ|ψ(θ)⟩

Measure each Pauli term separately:

For Pᵢ = X₀Y₁Z₂:
1. Prepare |ψ(θ)⟩
2. Change basis: H on q₀, S†H on q₁, I on q₂
3. Measure in computational basis
4. Compute expectation ⟨Pᵢ⟩
5. Repeat for all Pauli terms
6. Combine: E(θ) = Σᵢ cᵢ⟨Pᵢ⟩

Number of measurements: O(n⁴) Pauli terms for molecules
```

## Complexity Analysis

### Quantum Complexity

**Circuit Depth:** O(n × L)
- n qubits (electrons/orbitals)
- L layers in ansatz
- Shallow circuits suitable for NISQ

**Measurements:** O(n⁴/ε²) for chemistry
- n⁴ Pauli terms in molecular Hamiltonian
- 1/ε² shots per term for precision ε

**Classical Optimization:** Problem-dependent
- Gradient-free: O(m²) evaluations (m parameters)
- Gradient-based: O(m) evaluations per iteration

### Classical vs Quantum

| System | Classical (CCSD(T)) | Quantum (VQE) | Status |
|--------|---------------------|---------------|--------|
| **H₂** | Exact | Exact | Demonstrated |
| **LiH** | Exact | Close | Demonstrated |
| **H₂O** | Feasible | Promising | Research |
| **Caffeine** | Infeasible | Potentially feasible | Future |

**Note:** VQE advantage is heuristic, not proven for all cases

## Why Quantum Helps

1. **Exponential State Space:** n qubits represent 2^n states
   - Classical: store 2^n amplitudes
   - Quantum: store in n qubits

2. **Natural Representation:** Electrons map to qubits
   - Fermionic operators → Pauli operators
   - Quantum hardware natively represents quantum systems

3. **Shallow Circuits:** NISQ-friendly
   - No error correction required
   - Works with current noisy devices

4. **Variational Principle:** E(θ) ≥ E₀
   - Any trial state gives upper bound on ground energy
   - Optimization finds better approximations

### Classical Limitation

Classical quantum chemistry:
- Exact: exponential memory and time
- Approximate (DFT): struggles with strong correlation
- CCSD(T): accurate but scales as O(n⁷)

### Quantum Advantage

VQE on quantum hardware:
- Polynomial qubits: O(n) qubits for n orbitals
- Shallow circuits: O(n × L) depth
- Measurement: polynomial Pauli terms
- Potential advantage for strongly correlated systems

## Assumptions and Constraints

### Requirements

1. **Good Ansatz:** Must capture ground state
   - Hardware-efficient: may miss physics
   - UCCSD: chemically motivated, more parameters
   - Trade-off: expressibility vs trainability

2. **Classical Optimizer:** Must avoid local minima
   - Gradient-free (COBYLA, Nelder-Mead): robust but slow
   - Gradient-based (ADAM, L-BFGS): fast but may get stuck
   - Barren plateaus: gradients vanish for deep circuits

3. **Measurement Precision:** Need many shots
   - Statistical error: O(1/√shots)
   - Total measurements: O(n⁴ × shots)
   - Can dominate runtime

4. **Noise Tolerance:** NISQ devices have errors
   - Gate errors accumulate
   - Mitigation techniques help but add overhead

### Limitations

1. **Heuristic:** No proven speedup for all problems
2. **Ansatz Design:** Choosing good ansatz is hard
3. **Barren Plateaus:** Gradients vanish for random circuits
4. **Local Minima:** Optimization may get stuck
5. **Measurement Cost:** Many Pauli terms to measure

## Practical Status

**Current State (2025):**
- Demonstrated for small molecules (H₂, LiH, BeH₂)
- Active research on larger systems
- Noise mitigation techniques improving results

**Successes:**
- Ground state energies within chemical accuracy (~1 kcal/mol)
- Excited states via orthogonality constraints
- Potential energy surfaces for reactions

**Challenges:**
- Scaling to larger molecules
- Barren plateaus in deep circuits
- Measurement overhead
- Noise in NISQ devices

## Applications

### Drug Discovery
- **Molecular properties:** Binding energies, reaction barriers
- **Protein-ligand binding:** Interaction energies
- **Pharmacokinetics:** Molecular stability

### Materials Science
- **Catalysts:** Reaction mechanisms, active sites
- **Batteries:** Electrode materials, ion transport
- **Superconductors:** Electronic structure, pairing mechanisms

### Chemical Industry
- **Ammonia synthesis:** Haber-Bosch process optimization
- **CO₂ capture:** Adsorbent materials
- **Polymer design:** Mechanical properties

## Variants and Extensions

### VQE Variants
- **Adaptive VQE:** Grow ansatz iteratively
- **SSVQE:** Subspace search for excited states
- **VQD:** Variational Quantum Deflation for multiple states
- **Folded Spectrum VQE:** Target specific energy ranges

### Noise Mitigation
- **Zero-noise extrapolation:** Extrapolate to zero noise
- **Probabilistic error cancellation:** Cancel errors statistically
- **Symmetry verification:** Check physical symmetries

### Measurement Reduction
- **Grouping:** Measure commuting Pauli terms together
- **Classical shadows:** Efficient state tomography
- **Importance sampling:** Focus on significant terms

## References

1. Peruzzo et al. (2014). "A variational eigenvalue solver on a photonic quantum processor"
2. McClean et al. (2016). "The theory of variational hybrid quantum-classical algorithms"
3. Cao et al. (2019). "Quantum Chemistry in the Age of Quantum Computing"
4. Cerezo et al. (2021). "Variational quantum algorithms"

## Related Algorithms

- [Quantum Phase Estimation](03-qpe.md) - Fault-tolerant alternative
- [QAOA](05-qaoa.md) - Similar variational approach for optimization
- [Quantum Amplitude Estimation](06-qae.md) - For expectation values
