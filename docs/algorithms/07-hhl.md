# Harrow-Hassidim-Lloyd (HHL) Algorithm

**Maturity:** 🟢 Proven Advantage | 🟣 Fault-Tolerant Required

## Problem Statement

**Input:** 
- Matrix A (N×N, sparse, well-conditioned)
- Vector b (N-dimensional)

**Output:** Solution vector x such that Ax = b

**Goal:** Solve linear systems exponentially faster than classical algorithms

## Classical Baseline

**Best Classical Algorithms:**
- **Direct methods (Gaussian elimination):** O(N³) for dense, O(N²) for sparse
- **Iterative methods (Conjugate Gradient):** O(N√κ log(1/ε)) for sparse
  - κ = condition number = λ_max/λ_min
  - ε = desired precision

**Complexity:** Polynomial in N (system size)

**Example:** 1 million equations (N = 10⁶)
- Direct: ~10¹⁸ operations (infeasible)
- Iterative: ~10⁹ operations (feasible but slow)

## Quantum Algorithm: HHL

### Overview

HHL solves Ax = b by encoding the solution in a quantum state |x⟩, achieving exponential speedup in system size N. However, the output is a quantum state, not classical vector components.

### Algorithm Steps

**Step 1: State Preparation**
- Encode vector b as quantum state |b⟩
- Requires efficient state preparation circuit

**Step 2: Quantum Phase Estimation**
- Apply QPE to extract eigenvalues of A
- Decomposes |b⟩ in eigenbasis of A

**Step 3: Eigenvalue Inversion**
- Rotate ancilla qubit by angle proportional to 1/λ
- Implements matrix inversion A⁻¹

**Step 4: Uncompute QPE**
- Apply inverse QPE to clean up ancilla qubits
- Leaves system in state proportional to |x⟩

**Step 5: Post-Selection**
- Measure ancilla qubit
- If outcome is |1⟩, remaining state is |x⟩
- Success probability depends on condition number

### Quantum Circuit

```
Full HHL circuit:

Clock register (t qubits):
|0⟩^t ─┤     ├─────────────────────┤      ├─
       │ QPE │                     │ QPE† │
|0⟩^t ─┤     ├─────────────────────┤      ├─
       └──┬──┘                     └──┬───┘
          │                           │
Input register (n qubits):
|b⟩ ──────●───────────────────────────●──────── |x⟩
          │                           │
Ancilla (1 qubit):
|0⟩ ──────┼────┤ R(λ) ├──────────────┼─────┤M├─
          │    └──────┘              │     └─┘
          └───────────────────────────┘

Detailed steps:

Step 1: Quantum Phase Estimation
Extracts eigenvalues λ_j of A

|0⟩^t ─┤H^t├─●─────────────────┤QFT†├─
            │                  └─────┘
|b⟩ ────────●──────────────────────────

Result: Σ_j β_j |λ̃_j⟩|u_j⟩
where |b⟩ = Σ_j β_j|u_j⟩ (eigenbasis)

Step 2: Controlled Rotation
Implements eigenvalue inversion

Clock: |λ̃⟩ ─────●─────
               │
Ancilla: |0⟩ ─┤RY(θ)├─

where θ = 2arcsin(C/λ̃)
C = normalization constant

Result: |λ̃⟩(√(1-C²/λ̃²)|0⟩ + C/λ̃|1⟩)

Step 3: Uncompute QPE
Remove eigenvalue information

Apply QPE† to clock register

Step 4: Measure Ancilla
Post-select on |1⟩ outcome

If ancilla = |1⟩:
State is Σ_j β_j/λ_j |u_j⟩ = |x⟩
```

### Eigenvalue Inversion

```
Key subroutine: Rotate ancilla by 1/λ

For eigenvalue λ encoded in clock register:

Clock |λ̃⟩ ─────●─────
               │
Ancilla |0⟩ ─┤RY(θ)├─

where θ(λ̃) = 2arcsin(C/λ̃)

Effect:
|λ̃⟩|0⟩ → |λ̃⟩(cos(θ/2)|0⟩ + sin(θ/2)|1⟩)
        = |λ̃⟩(√(1-C²/λ̃²)|0⟩ + C/λ̃|1⟩)

When ancilla measured as |1⟩:
Amplitude is C/λ̃ ≈ C/λ
Implements division by eigenvalue!

Implementation:
- Controlled rotation based on clock register value
- Requires arithmetic on quantum register
- Can use lookup table or polynomial approximation
```

## Complexity Analysis

### Quantum Complexity

**Time:** O(log(N) s² κ² / ε)
- log(N) for n = log₂(N) qubits
- s = sparsity (max non-zeros per row)
- κ = condition number
- ε = precision

**Space:** O(log(N)) qubits
- n = log₂(N) qubits for state
- t = O(log(κ/ε)) qubits for QPE
- 1 ancilla qubit

**Success Probability:** O(1/κ²)
- Post-selection on ancilla = |1⟩
- Probability ∝ 1/κ²
- Need O(κ²) repetitions for success

### Classical vs Quantum

| System Size N | Classical (CG) | Quantum (HHL) | Advantage |
|---------------|----------------|---------------|-----------|
| 1,000 | O(10⁶) | O(10³) | 1,000× |
| 1,000,000 | O(10⁹) | O(10⁴) | 100,000× |
| 10⁹ | O(10¹⁵) | O(10⁵) | 10¹⁰× |

**Key:** Exponential speedup in N, but polynomial in κ and s

## Why Quantum Helps

1. **Exponential State Space:** log(N) qubits represent N-dimensional vector
2. **Quantum Parallelism:** Process all eigenvalues simultaneously
3. **Phase Estimation:** Extract eigenvalues efficiently
4. **Amplitude Encoding:** Solution encoded in quantum amplitudes

### Classical Limitation

Classical linear solvers:
- Must compute all N components of x
- Reading output requires Ω(N) time
- Iterative methods: O(N√κ) operations

### Quantum Advantage

HHL algorithm:
- Encodes solution in log(N) qubits
- Computes |x⟩ in polylog(N) time
- Can extract properties (e.g., ⟨x|M|x⟩) without full readout

**Caveat:** Cannot efficiently extract all components of x

## Assumptions and Constraints

### Critical Requirements

1. **Sparse Matrix:** A must have O(polylog(N)) non-zeros per row
   - Dense matrices: no exponential advantage
   - Sparsity s appears polynomially in complexity

2. **Well-Conditioned:** Condition number κ must be polynomial
   - κ = λ_max/λ_min
   - Large κ: low success probability, many repetitions
   - κ appears quadratically in complexity

3. **Efficient State Preparation:** Must prepare |b⟩ efficiently
   - If preparation requires O(N) time, no advantage
   - Often the bottleneck in practice

4. **Quantum Output:** Solution is quantum state |x⟩
   - Cannot efficiently read all components
   - Can compute ⟨x|M|x⟩ for observables M
   - Useful for expectation values, not full vector

### Limitations

1. **State Preparation:** Loading b can be expensive
2. **Condition Number:** κ² in success probability
3. **Readout:** Cannot extract all components efficiently
4. **Sparsity:** Dense matrices lose advantage
5. **Error Correction:** Requires fault-tolerant qubits

## Practical Status

**Current State (2025):**
- Demonstrated for 2×2 and 4×4 toy systems
- Requires fault-tolerant quantum computer
- State preparation remains major challenge

**Challenges:**
- Efficient state preparation for |b⟩
- Handling ill-conditioned systems (large κ)
- Extracting useful information from |x⟩
- Circuit depth requires error correction

## Applications

### Computational Fluid Dynamics
- **Navier-Stokes equations:** Discretized PDEs
- **Weather simulation:** Atmospheric models
- **Aerodynamics:** Flow around aircraft

### Finite Element Analysis
- **Structural engineering:** Stress analysis
- **Heat transfer:** Temperature distribution
- **Electromagnetics:** Field simulations

### Machine Learning
- **Least squares regression:** Solve X^T X w = X^T y
- **Support vector machines:** Kernel methods
- **Principal component analysis:** Covariance matrix

### Finance
- **Portfolio optimization:** Quadratic programming
- **Risk models:** Covariance matrices
- **Option pricing:** PDEs for derivatives

### Optimization
- **Interior point methods:** Newton systems
- **Augmented Lagrangian:** Constraint handling
- **Trust region:** Quadratic subproblems

## Variants and Extensions

### Variational Quantum Linear Solver (VQLS)
- NISQ-friendly alternative
- Variational approach, no QPE
- Shallower circuits, heuristic

### Quantum Linear System Solver with Preconditioning
- Improve condition number
- Classical preconditioning + quantum solving
- Reduce κ dependence

### Block-Encoding Methods
- Modern approach using block-encoding
- Better scaling in some parameters
- More general framework

## Example: Solving 2×2 System

```
Problem: Solve Ax = b
A = [3  1]    b = [1]
    [1  3]        [1]

Solution: x = [1/4]
              [1/4]

Classical: Direct inversion, O(1) for 2×2

Quantum HHL:
1. Prepare |b⟩ = (1/√2)(|0⟩ + |1⟩)
2. A has eigenvalues λ₁=4, λ₂=2
   Eigenvectors: |u₁⟩=(1/√2)(|0⟩+|1⟩), |u₂⟩=(1/√2)(|0⟩-|1⟩)
3. |b⟩ = |u₁⟩ (already in eigenbasis!)
4. QPE extracts λ₁=4
5. Rotate ancilla by arcsin(C/4)
6. Uncompute QPE
7. Measure ancilla = |1⟩
8. Result: |x⟩ = (1/4)|u₁⟩ = (1/4√2)(|0⟩+|1⟩)

Verification: ⟨x|x⟩ = 1/8 = (1/4)² + (1/4)²  ✓
```

## References

1. Harrow, Hassidim, Lloyd (2009). "Quantum algorithm for linear systems of equations"
2. Childs et al. (2017). "Quantum Algorithm for Systems of Linear Equations with Exponentially Improved Dependence on Precision"
3. Bravo-Prieto et al. (2020). "Variational Quantum Linear Solver"
4. Gilyén et al. (2019). "Quantum singular value transformation"

## Related Algorithms

- [Quantum Phase Estimation](03-qpe.md) - Core subroutine
- [VQLS](09-vqls.md) - NISQ-friendly alternative
- [Quantum Amplitude Estimation](06-qae.md) - For extracting properties
