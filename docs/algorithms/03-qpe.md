# Quantum Phase Estimation (QPE)

**Maturity:** 🟢 Proven Advantage | 🟣 Fault-Tolerant Required

## Problem Statement

**Input:** 
- Unitary operator U
- Eigenstate |ψ⟩ of U (U|ψ⟩ = e^(2πiφ)|ψ⟩)

**Output:** Phase φ (eigenvalue) to precision ε

**Goal:** Estimate the eigenvalue of a quantum state

## Classical Baseline

**Classical Simulation:**
- Represent n-qubit state: 2^n complex numbers
- Apply unitary: O(2^(2n)) operations
- Extract eigenvalue: O(2^n) operations

**Complexity:** Exponential in number of qubits

**Example:** 50-qubit system
- Classical: 2^50 ≈ 10^15 numbers to store
- Quantum: 50 qubits + ancillas

## Quantum Algorithm: Quantum Phase Estimation

### Overview

QPE uses controlled unitary operations and the Quantum Fourier Transform to extract the phase (eigenvalue) encoded in a quantum state. It's a fundamental subroutine in many quantum algorithms.

### Algorithm Steps

**Step 1: Initialize**
- Prepare t ancilla qubits in |0⟩ (precision register)
- Prepare eigenstate |ψ⟩ in work register

**Step 2: Create Superposition**
- Apply Hadamard gates to all ancilla qubits
- Creates uniform superposition over all phase estimates

**Step 3: Controlled Unitaries**
- Apply controlled-U^(2^k) for k = 0 to t-1
- Encodes phase information in ancilla register

**Step 4: Inverse QFT**
- Apply inverse Quantum Fourier Transform to ancilla register
- Converts phase to computational basis

**Step 5: Measure**
- Measure ancilla register
- Result is binary approximation of φ

### Quantum Circuit

```
Ancilla register (t qubits for precision):

|0⟩ ─┤H├─●───────────────────────────┤     ├─┤M├─
         │                           │     │ └─┘
|0⟩ ─┤H├─┼────●──────────────────────┤     ├─┤M├─
         │    │                      │ QFT†│ └─┘
|0⟩ ─┤H├─┼────┼────●─────────────────┤     ├─┤M├─
         │    │    │                 │     │ └─┘
         │    │    │                 └─────┘
         │    │    │
|ψ⟩ ─────●────●────●─────────────────────────────
       U^1  U^2  U^4  ... U^(2^(t-1))

Detailed steps:

1. Hadamard on ancillas: Create superposition
   State: (1/√2^t) Σ_j |j⟩|ψ⟩

2. Controlled unitaries: Encode phase
   For each ancilla qubit k:
   - If |1⟩: apply U^(2^k) to |ψ⟩
   - U^(2^k)|ψ⟩ = e^(2πi·2^k·φ)|ψ⟩
   
   State after: (1/√2^t) Σ_j e^(2πijφ)|j⟩|ψ⟩

3. Inverse QFT: Convert to computational basis
   State: |φ̃⟩|ψ⟩ where φ̃ ≈ φ (binary approximation)

4. Measure: Get t-bit estimate of φ
```

### Controlled Unitary Implementation

```
For controlled-U^(2^k):

Ancilla_k ─────●─────
               │
State ─────┤ U^(2^k) ├───

Where U^(2^k)|ψ⟩ = e^(2πi·2^k·φ)|ψ⟩

Key insight:
- U^(2^k) can be implemented by repeating U 2^k times
- Or use efficient decomposition if U has structure
- Phase kickback: phase appears on ancilla qubit
```

### Inverse Quantum Fourier Transform

```
QFT† on t qubits:

q0 ─┤R2†├─●─────┤H├─
          │         
q1 ─┤R3†├─┼──●──┤H├─
          │  │      
q2 ─┤R4†├─●──┼──┤H├─
             │      
q3 ─────────●──┤H├─

Where Rk† = rotation by -2π/2^k

Effect: |j⟩ → (1/√2^t) Σ_k e^(-2πijk/2^t) |k⟩
Inverse of QFT used in Shor's algorithm
```

## Complexity Analysis

### Quantum Complexity

**Time:** O(t²) gates + O(U) per controlled-U
- Hadamards: O(t) gates
- Controlled unitaries: t applications of U^(2^k)
- Inverse QFT: O(t²) gates

**Space:** O(t + n) qubits
- t ancilla qubits (precision)
- n qubits for eigenstate |ψ⟩

**Precision:** ε = 1/2^t
- t bits of precision
- Error probability: O(1/t)

### Classical vs Quantum

| Precision ε | Classical Operations | Quantum Gates | Advantage |
|-------------|---------------------|---------------|-----------|
| 0.1 (4 bits) | O(2^n) | O(16 + U) | Exponential |
| 0.01 (7 bits) | O(2^n) | O(49 + U) | Exponential |
| 0.001 (10 bits) | O(2^n) | O(100 + U) | Exponential |

**Key:** Advantage depends on efficient implementation of U

## Why Quantum Helps

1. **Superposition:** Evaluate U^(2^k) for all k simultaneously
2. **Phase Kickback:** Phase information transfers to ancilla qubits
3. **QFT:** Efficiently extracts phase from superposition
4. **Parallelism:** All controlled unitaries encode phase in parallel

### Classical Limitation

Classical eigenvalue estimation:
- Store full state vector: O(2^n) memory
- Apply unitary: O(2^(2n)) operations
- Diagonalize or power iteration: exponential cost

### Quantum Advantage

Quantum phase estimation:
- Store state: O(n) qubits
- Apply controlled unitaries: polynomial gates (if U is efficient)
- Extract phase: O(t²) gates
- Total: polynomial in n and t

## Assumptions and Constraints

### Requirements

1. **Eigenstate Preparation:** Must prepare |ψ⟩ efficiently
   - If |ψ⟩ preparation is hard, no advantage
   - Often use ground state or known eigenstates

2. **Efficient Unitary:** U must be implementable in polynomial gates
   - Sparse Hamiltonians: efficient
   - Dense Hamiltonians: may require exponential gates

3. **Precision vs Resources:** Trade-off between accuracy and qubits
   - t bits precision: 2^t possible outcomes
   - Higher precision: more ancilla qubits, deeper circuit

4. **Success Probability:** ~83% with t bits
   - Can boost with repetition
   - Or use more ancilla qubits

### Limitations

1. **Eigenstate Required:** Must know or prepare eigenstate |ψ⟩
2. **Single Eigenvalue:** Gives one eigenvalue per run
3. **Measurement:** Probabilistic outcome, may need repetition
4. **Circuit Depth:** Deep circuits require error correction

## Practical Status

**Current State (2025):**
- Demonstrated for small systems (few qubits)
- Key subroutine in many algorithms
- Requires fault-tolerant qubits for practical advantage

**Challenges:**
- Preparing eigenstates is often hard
- Controlled unitaries can be expensive
- Circuit depth grows with precision

## Applications

### Chemistry and Materials
- **Molecular energies:** Estimate ground state energy
- **Excited states:** Find energy levels of molecules
- **Reaction dynamics:** Compute transition rates

### Shor's Algorithm
- **Period finding:** Extract period from modular exponentiation
- **Order finding:** Find multiplicative order in groups

### Quantum Simulation
- **Hamiltonian simulation:** Estimate eigenvalues of physical systems
- **Time evolution:** Compute dynamics of quantum systems

### Linear Systems (HHL)
- **Eigenvalue inversion:** Estimate λ for 1/λ rotation
- **Condition number:** Assess problem difficulty

### Quantum Machine Learning
- **Principal Component Analysis:** Find eigenvalues of covariance matrix
- **Kernel methods:** Estimate kernel eigenvalues

## Variants and Extensions

### Iterative Phase Estimation
- Use fewer ancilla qubits (even just 1)
- Repeat with different controlled powers
- Trade qubits for circuit repetitions

### Robust Phase Estimation
- Handle unknown eigenstates (mixed states)
- Use multiple ancilla qubits for error correction

### Bayesian Phase Estimation
- Update phase estimate iteratively
- Optimal use of measurement outcomes

## References

1. Kitaev, A. Y. (1995). "Quantum measurements and the Abelian Stabilizer Problem"
2. Nielsen & Chuang, Chapter 5: "Quantum Phase Estimation"
3. Cleve et al. (1998). "Quantum algorithms revisited"
4. Svore et al. (2014). "Faster phase estimation"

## Related Algorithms

- [Shor's Algorithm](01-shor.md) - Uses QPE for period finding
- [HHL Algorithm](07-hhl.md) - Uses QPE for eigenvalue inversion
- [VQE](04-vqe.md) - Alternative for ground state energy (NISQ)
- [Quantum Amplitude Estimation](06-qae.md) - Generalization of QPE
