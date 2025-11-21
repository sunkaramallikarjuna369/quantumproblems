# Shor's Algorithm - Integer Factorization

**Maturity:** 🟢 Proven Advantage | 🟣 Fault-Tolerant Required

## Problem Statement

**Input:** An n-bit composite integer N
**Output:** Non-trivial factors p and q such that N = p × q
**Goal:** Factor large integers efficiently

## Classical Baseline

**Best Known Classical Algorithm:** General Number Field Sieve (GNFS)

**Complexity:**
```
O(exp((64/9)^(1/3) × (log N)^(1/3) × (log log N)^(2/3)))
```

**Practical Impact:**
- For 2048-bit RSA: ~10^20 operations (infeasible)
- Exponential scaling makes large numbers secure

## Quantum Algorithm: Shor's Algorithm

### Overview

Shor's algorithm reduces factoring to **period finding**, which quantum computers solve exponentially faster using the Quantum Fourier Transform (QFT).

### Algorithm Steps

**Step 1: Classical Reduction**
1. Pick random a < N
2. Check if gcd(a, N) ≠ 1 → found factor (lucky case)
3. Otherwise, find period r of function f(x) = a^x mod N

**Step 2: Quantum Period Finding**
1. Create superposition over all x values
2. Compute f(x) = a^x mod N in superposition
3. Apply Quantum Fourier Transform
4. Measure to extract period r

**Step 3: Classical Post-Processing**
1. If r is even and a^(r/2) ≠ -1 mod N:
2. Compute gcd(a^(r/2) ± 1, N) → factors!
3. Otherwise, repeat with new a

### Quantum Circuit

```
Input registers:
- Control register: n qubits (superposition over exponents)
- Work register: n qubits (stores a^x mod N)

Circuit structure:

Control |0⟩^n  ─┤ H^n ├─────────────────────────┤ QFT† ├─┤M├─
                 └─────┘                         └──────┘ └─┘
                    │                                │
                    │   Controlled Modular Exp      │
                    │   U_f: |x⟩|0⟩ → |x⟩|a^x mod N⟩│
                    ▼                                │
Work    |0⟩^n  ────●────────────────────────────────┼─────
                   │                                 │
                   │                                 │
                   └─────────────────────────────────┘

Detailed steps:
1. H^n: Create uniform superposition Σ|x⟩|0⟩
2. U_f: Apply controlled-U^(2^k) for k=0 to n-1
   - U|y⟩ = |a×y mod N⟩ (modular multiplication)
   - Controlled-U^(2^k): multiply by a^(2^k) if control bit is 1
3. QFT†: Inverse Quantum Fourier Transform on control register
4. Measure control register → extract period r
```

### Modular Exponentiation Circuit

The key subroutine is controlled modular exponentiation:

```
For each bit k in control register:

Control_k ─────●─────
               │
Work ──────┤ U^(2^k) ├──
           └─────────┘

Where U^(2^k)|y⟩ = |a^(2^k) × y mod N⟩

Implementation:
- Decompose into controlled modular multiplications
- Each multiplication uses O(n²) gates
- Total: O(n³) gates for full exponentiation
```

### Quantum Fourier Transform

```
QFT on n qubits:

q0 ─┤H├─●─────●─────────●─────────────
        │     │         │
q1 ─────┤R2├──┼────●────┼────●────────
             │    │    │    │
q2 ──────────┤R3├─┤R2├─┼────┼────●───
                       │    │    │
q3 ─────────────────────┤R4├─┤R3├─┤R2├

Where Rk = rotation by 2π/2^k

Output: |j⟩ → (1/√2^n) Σ_k e^(2πijk/2^n) |k⟩
```

## Complexity Analysis

### Quantum Complexity

**Time:** O(n³ log n) gates
- Modular exponentiation: O(n³) gates
- QFT: O(n²) gates
- Repeat O(log n) times (success probability)

**Space:** O(n) qubits
- Control register: n qubits
- Work register: n qubits

**Depth:** O(n³) (sequential gates)

### Classical vs Quantum

| Aspect | Classical (GNFS) | Quantum (Shor) | Advantage |
|--------|------------------|----------------|-----------|
| **Time** | O(exp(n^(1/3))) | O(n³ log n) | Exponential |
| **Space** | O(exp(n^(1/3))) | O(n) | Exponential |
| **2048-bit RSA** | ~10^20 ops | ~10^12 ops | 10^8× faster |

## Why Quantum Helps

1. **Superposition:** Evaluate f(x) = a^x mod N for all x simultaneously
2. **QFT:** Extract period from superposition in O(n²) time vs O(2^n) classically
3. **Interference:** Constructive interference at multiples of period r
4. **Entanglement:** Correlate control and work registers to encode periodicity

### Classical Limitation

Classical period finding requires:
- Evaluate f(x) for many x values: O(r) evaluations
- r can be exponentially large: r ≈ N
- Total: O(N) time = exponential in n

### Quantum Advantage

Quantum period finding:
- Evaluate f(x) for all x in superposition: 1 evaluation
- QFT extracts period: O(n²) gates
- Total: O(n³) time = polynomial in n

## Assumptions and Constraints

### Requirements

1. **Fault-Tolerant Qubits:** Need ~2n qubits with error correction
   - 2048-bit RSA: ~4000 logical qubits
   - With error correction: ~10^6 physical qubits

2. **Gate Fidelity:** Error rate < 10^-4 per gate
   - Total gates: ~10^12 for 2048-bit RSA
   - Requires quantum error correction

3. **Coherence Time:** Must maintain coherence for ~10^12 gate operations
   - Current: ~10^3 gates before decoherence
   - Need: 10^9× improvement or error correction

### Limitations

1. **Not Universal:** Only works for factoring and discrete log
2. **Classical Post-Processing:** Still need classical gcd computations
3. **Success Probability:** ~50% per run, need O(log n) repetitions
4. **Hardware Requirements:** Far beyond current NISQ devices

## Practical Status

**Current State (2025):**
- Largest factored: 21 = 3 × 7 (toy demonstration)
- Requires fault-tolerant quantum computer
- Estimated timeline: 10-20 years for RSA-2048

**Impact:**
- Breaks RSA, Diffie-Hellman, Elliptic Curve Cryptography
- Motivates post-quantum cryptography (lattice-based, hash-based)
- NIST standardizing quantum-resistant algorithms

## Applications

### Cryptography
- **Breaking RSA:** Factor public key N = pq to recover private key
- **Breaking Diffie-Hellman:** Solve discrete log problem
- **Breaking ECC:** Solve elliptic curve discrete log

### Number Theory
- **Prime Testing:** Determine if N is prime
- **Order Finding:** Find multiplicative order in groups
- **Hidden Subgroup Problem:** General framework for algebraic problems

## References

1. Shor, P. W. (1997). "Polynomial-Time Algorithms for Prime Factorization and Discrete Logarithms on a Quantum Computer"
2. Nielsen & Chuang, Chapter 5: "The quantum Fourier transform and its applications"
3. Mosca, M. (2018). "Cybersecurity in an Era with Quantum Computers"

## Related Algorithms

- [Quantum Phase Estimation](03-qpe.md) - Core subroutine
- [Grover's Algorithm](02-grover.md) - Different quantum speedup
- [Quantum Walks](08-quantum-walks.md) - Alternative approach to period finding
