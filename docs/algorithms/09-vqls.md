# Variational Quantum Linear Solver (VQLS)

**Maturity:** 🟡 Likely Advantage | 🔵 NISQ-Ready

## Problem Statement

**Input:** Matrix A (N×N), Vector b (N-dimensional)
**Output:** Solution vector x such that Ax = b
**Goal:** Solve linear systems on NISQ devices without fault-tolerant qubits

## Classical Baseline

Same as HHL - see [HHL Algorithm](07-hhl.md)
- **Direct methods:** O(N³) for dense
- **Iterative methods:** O(N√κ log(1/ε))

## Quantum Algorithm: VQLS

VQLS is a variational alternative to HHL that works on NISQ devices using shallow circuits.

### Algorithm Steps

1. **Define Cost:** C(θ) = ||A|x(θ)⟩ - |b⟩||²
2. **Prepare Ansatz:** |x(θ)⟩ = V(θ)|0⟩
3. **Measure Cost:** Evaluate C(θ) on quantum computer
4. **Optimize:** Update θ to minimize C(θ)
5. **Iterate:** Repeat until convergence

### Quantum Circuit

```
Ansatz V(θ):

q0: ─┤RY(θ₀)├─┤RZ(θ₁)├─●─────────┤RY(θ₆)├─
q1: ─┤RY(θ₂)├─┤RZ(θ₃)├─●─────●───┤RY(θ₇)├─
q2: ─┤RY(θ₄)├─┤RZ(θ₅)├─────●───┤RY(θ₈)├─

Output: |x(θ)⟩ = V(θ)|0⟩
```

### Cost Function Evaluation

```
C(θ) = ⟨x(θ)|A†A|x(θ)⟩ - 2Re⟨x(θ)|A†|b⟩ + ⟨b|b⟩

Measured using Hadamard test and quantum circuits
```

## Complexity Analysis

| Aspect | HHL | VQLS |
|--------|-----|------|
| **Circuit Depth** | O(polylog(N)κ) | O(L) |
| **Hardware** | Fault-tolerant | NISQ |
| **Speedup** | Proven exponential | Heuristic |

## Why Quantum Helps

1. **Exponential State Space:** log(N) qubits for N dimensions
2. **Shallow Circuits:** Works on NISQ devices
3. **No QPE Required:** Avoids deep circuits
4. **No Post-Selection:** Unlike HHL

## Applications

Same as HHL:
- Computational Fluid Dynamics
- Finite Element Analysis
- Machine Learning (regression, SVM)
- Finance (portfolio optimization)

## References

1. Bravo-Prieto et al. (2020). "Variational Quantum Linear Solver"
2. Xu et al. (2021). "Variational algorithms for linear algebra"

## Related Algorithms

- [HHL Algorithm](07-hhl.md) - Fault-tolerant alternative
- [VQE](04-vqe.md) - Similar variational approach
