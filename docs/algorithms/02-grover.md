# Grover's Algorithm - Unstructured Search

**Maturity:** 🟢 Proven Advantage | 🔵 NISQ-Ready (small instances)

## Problem Statement

**Input:** 
- Database of N items (or function f: {0,1}^n → {0,1})
- One marked item (or one input where f(x) = 1)

**Output:** The marked item (or x such that f(x) = 1)

**Goal:** Find the marked item with minimum queries

## Classical Baseline

**Best Classical Algorithm:** Linear search

**Complexity:**
- **Average case:** O(N/2) queries
- **Worst case:** O(N) queries
- **Lower bound:** Ω(N) queries (must check items one by one)

**Example:** Finding a name in unsorted phone book with 1 million entries
- Classical: ~500,000 queries on average
- Quantum: ~1,000 queries (Grover)

## Quantum Algorithm: Grover's Algorithm

### Overview

Grover's algorithm searches an unsorted database in O(√N) queries using **amplitude amplification** - repeatedly amplifying the amplitude of the marked item while suppressing others.

### Algorithm Steps

**Step 1: Initialize**
- Create uniform superposition over all N items
- All items have equal amplitude 1/√N

**Step 2: Grover Iteration (repeat ~√N times)**
- **Oracle:** Mark the target item (flip its phase)
- **Diffusion:** Amplify marked item, suppress others

**Step 3: Measure**
- Measure to get marked item with high probability (~99%)

### Quantum Circuit

```
Initialize in superposition:

|0⟩^n ─┤ H^n ├─────────────────────────────────┤M├
       └─────┘                                  └─┘
          │                                      │
          │    Repeat √N times:                  │
          │    ┌──────────┐  ┌──────────┐       │
          └────┤ Oracle O ├──┤ Diffusion├───────┘
               └──────────┘  └──────────┘

Detailed circuit for one Grover iteration:

Step 1: Oracle (marks target by phase flip)
     ┌───┐
q0: ─┤   ├─
     │   │
q1: ─┤ O ├─  O|x⟩ = (-1)^f(x)|x⟩
     │   │
q2: ─┤   ├─
     └───┘

Step 2: Diffusion operator (amplifies marked item)
     ┌───┐┌───┐┌───┐┌───┐
q0: ─┤ H ├┤ X ├┤   ├┤ X ├┤ H ├─
     ├───┤├───┤│   │├───┤├───┤
q1: ─┤ H ├┤ X ├┤ CZ├┤ X ├┤ H ├─
     ├───┤├───┤│   │├───┤├───┤
q2: ─┤ H ├┤ X ├┤   ├┤ X ├┤ H ├─
     └───┘└───┘└───┘└───┘└───┘
     
     H^n   X^n  Multi-CZ  X^n  H^n
     
Diffusion = H^n X^n (Multi-controlled-Z) X^n H^n
          = 2|ψ⟩⟨ψ| - I  (reflection about average)
```

### Oracle Construction

The oracle marks the target item by flipping its phase:

```
For target item |w⟩:
O|w⟩ = -|w⟩
O|x⟩ = |x⟩  for x ≠ w

Example: Mark |101⟩ in 3-qubit system

q0: ──●──
      │
q1: ──┼──  (no control, since bit 1 is 0)
      │
q2: ──●──
    ┌─┴─┐
aux: ┤ Z ├  (apply Z if q0=1 AND q2=1)
    └───┘

Implementation:
1. Apply X to qubits where target bit is 0
2. Multi-controlled Z gate
3. Undo X gates
```

### Diffusion Operator

The diffusion operator reflects amplitudes about their average:

```
Diffusion D = 2|ψ⟩⟨ψ| - I

Where |ψ⟩ = (1/√N) Σ|x⟩ (uniform superposition)

Effect:
- If amplitude α_x > average: increase α_x
- If amplitude α_x < average: decrease α_x
- Marked item has negative amplitude → becomes large positive

Geometric interpretation:
- Reflection about average amplitude
- Rotates state vector toward |w⟩
```

## Complexity Analysis

### Quantum Complexity

**Queries:** O(√N)
- Number of Grover iterations: π/4 × √N ≈ 0.785√N
- Each iteration: 1 oracle call + 1 diffusion

**Gates:** O(n√N)
- Each iteration: O(n) gates
- Total: O(n√N) gates

**Space:** O(n) qubits
- n = log₂(N) qubits to represent N items

### Classical vs Quantum

| Database Size N | Classical Queries | Quantum Queries | Speedup |
|----------------|-------------------|-----------------|---------|
| 1,000 | 500 | 32 | 16× |
| 1,000,000 | 500,000 | 1,000 | 500× |
| 1,000,000,000 | 500,000,000 | 31,623 | 15,811× |
| 2^256 | 2^255 | 2^128 | 2^127× |

**Speedup:** Quadratic (√N improvement)

## Why Quantum Helps

1. **Superposition:** Check all N items simultaneously in one query
2. **Interference:** Constructive interference on marked item, destructive on others
3. **Amplitude Amplification:** Each iteration rotates state ~1/√N toward target
4. **Optimal:** Proven to be optimal for unstructured search (no algorithm can do better)

### Geometric Interpretation

Think of Grover's algorithm as rotation in 2D space:

```
Initial state: |ψ⟩ = (1/√N)|w⟩ + √((N-1)/N)|s⟩
- |w⟩ = marked item
- |s⟩ = uniform superposition of unmarked items
- Angle from |s⟩ to |ψ⟩: θ ≈ 1/√N (small)

Each Grover iteration:
- Rotates state by 2θ toward |w⟩
- After k iterations: angle = (2k+1)θ

Optimal k: (2k+1)θ ≈ π/2
→ k ≈ π/(4θ) ≈ π√N/4
```

### Classical Limitation

Classical search must query items sequentially:
- No way to check multiple items simultaneously
- Each query reveals information about only one item
- Lower bound: Ω(N) queries proven

### Quantum Advantage

Quantum search uses amplitude amplification:
- Oracle marks target in superposition (all items at once)
- Diffusion amplifies marked item's amplitude
- After √N iterations, marked item has amplitude ~1
- Measurement finds it with high probability

## Assumptions and Constraints

### Requirements

1. **Oracle Access:** Efficient quantum circuit for f(x)
   - Oracle must be implementable in polynomial gates
   - If oracle requires exponential resources, no advantage

2. **Known Number of Solutions:** Algorithm assumes exactly 1 marked item
   - Multiple solutions: modify iteration count
   - Unknown number: use quantum counting

3. **Unstructured Search:** No additional structure to exploit
   - If database is sorted, classical binary search is O(log N)
   - Grover only helps for truly unstructured problems

### Limitations

1. **Quadratic Speedup:** Not exponential like Shor's algorithm
2. **Oracle Complexity:** Advantage depends on oracle implementation cost
3. **Measurement:** Single measurement gives one answer (not all solutions)
4. **Optimal:** Cannot improve beyond O(√N) for unstructured search

## Practical Status

**Current State (2025):**
- Demonstrated on small databases (N ≤ 256)
- Works on NISQ devices for toy problems
- Practical advantage requires large N and efficient oracles

**Challenges:**
- Oracle construction often requires many gates
- Noise accumulates over √N iterations
- Classical preprocessing may be more efficient for small N

## Applications

### Database Search
- **Unstructured databases:** Find record matching criteria
- **Constraint satisfaction:** Find solution to Boolean formula (SAT)
- **Graph problems:** Find clique, coloring, etc.

### Cryptography
- **Key search:** Break symmetric encryption (AES)
  - 128-bit key: 2^128 → 2^64 quantum queries
  - Doubles effective key length requirement
- **Hash collisions:** Find collisions in hash functions
- **Password cracking:** Search password space

### Optimization
- **Combinatorial search:** Find optimal configuration
- **Traveling salesman:** Search tour space (with oracle)
- **Scheduling:** Find valid schedule

### Machine Learning
- **Nearest neighbor:** Find closest data point
- **Clustering:** Search cluster assignments
- **Feature selection:** Find best feature subset

## Variants and Extensions

### Amplitude Amplification
- Generalization of Grover to arbitrary initial states
- Used in many quantum algorithms as subroutine

### Quantum Counting
- Estimate number of marked items
- Uses Quantum Phase Estimation + Grover

### Fixed-Point Search
- Modified Grover that doesn't need exact iteration count
- Robust to unknown number of solutions

### Multi-Target Search
- Find any of M marked items
- Speedup: O(√(N/M))

## References

1. Grover, L. K. (1996). "A fast quantum mechanical algorithm for database search"
2. Boyer et al. (1998). "Tight bounds on quantum searching"
3. Nielsen & Chuang, Chapter 6: "Quantum search algorithms"
4. Brassard et al. (2002). "Quantum Amplitude Amplification and Estimation"

## Related Algorithms

- [Quantum Amplitude Estimation](06-qae.md) - Uses Grover as subroutine
- [Shor's Algorithm](01-shor.md) - Different type of quantum speedup
- [QAOA](05-qaoa.md) - Optimization using quantum circuits
