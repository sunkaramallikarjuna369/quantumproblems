# Quantum Amplitude Estimation (QAE)

**Maturity:** 🟢 Proven Advantage | 🟣 Fault-Tolerant Required

## Problem Statement

**Input:** 
- Quantum operator A that prepares state A|0⟩ = √a|ψ₁⟩ + √(1-a)|ψ₀⟩
- Good state |ψ₁⟩ (marked by oracle)

**Output:** Estimate of amplitude a to precision ε

**Goal:** Estimate probability/expectation value with quadratic speedup

## Classical Baseline

**Monte Carlo Sampling:**
- Generate N random samples
- Count successes
- Estimate probability a ≈ (# successes) / N

**Complexity:**
- **Samples needed:** O(1/ε²) for additive error ε
- **Confidence:** 95% confidence requires ~1/ε² samples

**Example:** Estimate probability to ε = 0.01 (1% error)
- Classical: ~10,000 samples
- Quantum: ~100 queries (QAE)

## Quantum Algorithm: Quantum Amplitude Estimation

### Overview

QAE uses Quantum Phase Estimation on the Grover operator to estimate the amplitude a with O(1/ε) queries, achieving quadratic speedup over classical Monte Carlo.

### Algorithm Steps

**Step 1: Prepare State**
- Apply A to |0⟩ to get A|0⟩ = √a|ψ₁⟩ + √(1-a)|ψ₀⟩
- Amplitude √a encodes probability a

**Step 2: Define Grover Operator**
- Q = AS₀A†S_ψ₁
- S₀ = I - 2|0⟩⟨0| (reflection about |0⟩)
- S_ψ₁ = I - 2|ψ₁⟩⟨ψ₁| (reflection about good state)

**Step 3: Apply Phase Estimation**
- Q has eigenvalues e^(±2πiθ) where a = sin²(πθ)
- Use QPE to estimate θ
- Extract a = sin²(πθ)

**Step 4: Classical Post-Processing**
- Convert θ to amplitude estimate â
- Confidence intervals from measurement statistics

### Quantum Circuit

```
Full QAE circuit:

Ancilla (t qubits for precision):
|0⟩ ─┤H├─●─────────────────────────┤     ├─┤M├─
         │                         │     │ └─┘
|0⟩ ─┤H├─┼────●────────────────────┤     ├─┤M├─
         │    │                    │ QFT†│ └─┘
|0⟩ ─┤H├─┼────┼────●───────────────┤     ├─┤M├─
         │    │    │               │     │ └─┘
         │    │    │               └─────┘
         │    │    │
|0⟩ ─┤A├─●────●────●───────────────────────────
     └─┘ Q^1  Q^2  Q^4  ... Q^(2^(t-1))

Where Q is the Grover operator:
Q = AS₀A†S_ψ₁

Grover operator Q:
     ┌───┐┌────┐┌────┐┌────┐
|0⟩: ─┤ A ├┤ S₀ ├┤ A† ├┤S_ψ₁├─
     └───┘└────┘└────┘└────┘

S₀ (reflection about |0⟩):
     ┌───┐┌───┐┌────┐┌───┐┌───┐
|0⟩: ─┤ X ├┤ H ├┤ CZ ├┤ H ├┤ X ├─
     └───┘└───┘└────┘└───┘└───┘

S_ψ₁ (reflection about good state):
Implemented by oracle that marks |ψ₁⟩
```

### Relationship to Grover's Algorithm

```
Grover's algorithm is a special case of QAE:

Grover: Find marked item (a unknown)
- Apply Q exactly r = π/(4θ) times
- Measure to find marked item

QAE: Estimate amplitude a
- Apply controlled-Q^(2^k) for k = 0 to t-1
- Use QPE to estimate θ
- Calculate a = sin²(πθ)

Key insight:
Q rotates state by angle 2θ where a = sin²(πθ)
QPE extracts θ → estimate a
```

### Precision Analysis

```
Phase estimation with t ancilla qubits:

θ̃ = measured value (t-bit approximation)
θ = true value

Error: |θ̃ - θ| ≤ 1/2^t with high probability

Amplitude error:
|â - a| = |sin²(πθ̃) - sin²(πθ)|
        ≤ 2π√(a(1-a))/2^t
        ≤ π/2^t  (worst case)

For error ε in amplitude:
Need t = log₂(π/ε) qubits
```

## Complexity Analysis

### Quantum Complexity

**Queries:** O(1/ε)
- t = O(log(1/ε)) ancilla qubits
- Each controlled-Q^(2^k) uses 2^k queries to A
- Total: O(2^t) = O(1/ε) queries

**Gates:** O(t² + tG_A)
- QPE: O(t²) gates
- Controlled-A operations: t × G_A gates
- G_A = gates in operator A

**Space:** O(t + n) qubits
- t ancilla qubits
- n qubits for state preparation

### Classical vs Quantum

| Precision ε | Classical Samples | Quantum Queries | Speedup |
|-------------|-------------------|-----------------|---------|
| 0.1 | 100 | 10 | 10× |
| 0.01 | 10,000 | 100 | 100× |
| 0.001 | 1,000,000 | 1,000 | 1,000× |
| 0.0001 | 100,000,000 | 10,000 | 10,000× |

**Speedup:** Quadratic (1/ε vs 1/ε²)

## Why Quantum Helps

1. **Amplitude Amplification:** Grover operator amplifies good state
2. **Phase Estimation:** Extracts rotation angle efficiently
3. **Quantum Parallelism:** Evaluates multiple powers of Q simultaneously
4. **Interference:** Constructive interference on correct phase

### Classical Limitation

Monte Carlo estimation:
- Each sample gives 0 or 1 (binary outcome)
- Variance: σ² = a(1-a)
- Standard error: σ/√N = √(a(1-a)/N)
- For error ε: need N = O(a(1-a)/ε²) = O(1/ε²) samples

### Quantum Advantage

Quantum amplitude estimation:
- Phase estimation gives θ to precision 1/2^t
- Amplitude a = sin²(πθ) has error O(1/2^t)
- For error ε: need t = O(log(1/ε)) qubits
- Queries: O(2^t) = O(1/ε)
- Quadratic improvement: 1/ε vs 1/ε²

## Assumptions and Constraints

### Requirements

1. **Efficient State Preparation:** Operator A must be implementable
   - If A requires exponential gates, no advantage
   - Often A encodes problem-specific data

2. **Oracle Access:** Need oracle for good state |ψ₁⟩
   - Oracle marks good state with phase flip
   - Must be efficient to implement

3. **Fault-Tolerant Qubits:** Deep circuits require error correction
   - Controlled-Q^(2^k) has exponential depth
   - Current NISQ devices limited to small t

4. **Known Structure:** Must know how to construct Q
   - Requires understanding of problem structure

### Limitations

1. **Circuit Depth:** O(2^t) depth for precision 1/2^t
2. **Error Correction:** Requires fault-tolerant qubits
3. **State Preparation:** A must be efficient
4. **Single Amplitude:** Estimates one amplitude per run

## Practical Status

**Current State (2025):**
- Demonstrated for small problems on NISQ devices
- Limited precision due to noise
- Requires error correction for practical advantage

**Challenges:**
- Deep circuits accumulate errors
- State preparation can be expensive
- Classical post-processing needed

## Applications

### Finance - Risk Analysis
- **Value at Risk (VaR):** Estimate tail probabilities
- **Credit risk:** Default probability estimation
- **Portfolio risk:** Loss distribution quantiles

### Finance - Option Pricing
- **European options:** Estimate expected payoff
- **American options:** Optimal exercise probability
- **Exotic options:** Path-dependent payoffs

### Machine Learning
- **Expectation estimation:** Compute E[f(X)]
- **Quantum sampling:** Generate samples from quantum states
- **Kernel methods:** Estimate kernel values

### Optimization
- **Solution quality:** Estimate success probability
- **Constraint satisfaction:** Feasibility probability
- **Approximation ratios:** Expected objective value

### Physics Simulation
- **Observables:** Measure quantum expectation values
- **Correlation functions:** Estimate ⟨ψ|O|ψ⟩
- **Partition functions:** Thermodynamic quantities

## Variants and Extensions

### Maximum Likelihood Amplitude Estimation (MLAE)
- Use fewer ancilla qubits
- Repeat with different powers of Q
- Combine measurements with maximum likelihood

### Iterative Quantum Amplitude Estimation (IQAE)
- Adaptive approach
- Refine estimate iteratively
- Trade queries for qubits

### Real Quantum Amplitude Estimation (RQAE)
- No ancilla qubits needed
- Use single-qubit rotations
- Suitable for NISQ devices

### Quantum Monte Carlo Integration
- Estimate multi-dimensional integrals
- Quadratic speedup over classical Monte Carlo
- Applications in physics and finance

## Example: Option Pricing

```
Problem: Price European call option
Payoff: max(S_T - K, 0) where S_T is stock price at maturity

Classical Monte Carlo:
1. Generate N stock price paths
2. Compute average payoff
3. Discount to present value
4. Error: O(1/√N)

Quantum Amplitude Estimation:
1. Prepare state encoding stock price distribution
   A|0⟩ = Σ_i √p_i |S_i⟩|payoff_i⟩
2. Mark states with positive payoff
3. Use QAE to estimate amplitude a
4. Option price = a × (max payoff)
5. Error: O(1/M) for M queries

Speedup: M = O(1/ε) vs N = O(1/ε²)
```

## References

1. Brassard et al. (2002). "Quantum Amplitude Amplification and Estimation"
2. Montanaro, A. (2015). "Quantum speedup of Monte Carlo methods"
3. Woerner & Egger (2019). "Quantum Risk Analysis"
4. Grinko et al. (2021). "Iterative Quantum Amplitude Estimation"

## Related Algorithms

- [Grover's Algorithm](02-grover.md) - Special case of amplitude amplification
- [Quantum Phase Estimation](03-qpe.md) - Core subroutine
- [HHL Algorithm](07-hhl.md) - Uses amplitude estimation
