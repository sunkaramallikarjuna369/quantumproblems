# Quantum Walks

**Maturity:** 🟢 Proven Advantage | 🟣 Fault-Tolerant Required (most cases)

## Problem Statement

**Input:** Graph G = (V, E) with N vertices
**Output:** Properties of graph (connectivity, hitting time, etc.)
**Goal:** Explore graphs and solve graph problems faster than classical random walks

## Classical Baseline

**Classical Random Walk:**
- Start at vertex v
- At each step, move to random neighbor
- Repeat until reaching target or time limit

**Complexity:**
- **Hitting time:** O(N²) for general graphs
- **Mixing time:** O(N²) to reach uniform distribution
- **Graph connectivity:** O(N²) steps to explore

## Quantum Algorithm: Quantum Walks

Quantum walks use superposition and interference to explore graphs quadratically faster. Two main types:

### Discrete-Time Quantum Walk

```
State: |position⟩|coin⟩

Step 1: Apply coin operator C (creates superposition)
Step 2: Apply shift operator S (move conditionally)

One step circuit on line:

Coin: |c⟩ ─┤ H ├─────●─────────●─────
                    │         │
Position: |x⟩ ──────┤ INC ├───┤ DEC ├─
                    └─────┘   └─────┘

Spread: O(t) positions (ballistic)
Classical: O(√t) positions (diffusive)
```

### Continuous-Time Quantum Walk

```
Hamiltonian: H = adjacency matrix A
Evolution: |ψ(t)⟩ = e^(-iAt)|ψ(0)⟩

Implemented via Hamiltonian simulation
```

## Complexity Analysis

| Graph Property | Classical Walk | Quantum Walk | Speedup |
|----------------|----------------|--------------|---------|
| **Line hitting** | O(N²) | O(N) | Quadratic |
| **Cycle mixing** | O(N²) | O(N) | Quadratic |
| **Hypercube** | O(n2^n) | O(n√(2^n)) | Quadratic |

## Why Quantum Helps

1. **Ballistic Spreading:** O(t) vs O(√t) classical
2. **Interference:** Guides walk constructively
3. **Superposition:** Explores multiple paths simultaneously

## Applications

- **Element distinctness:** O(N^(2/3)) vs O(N)
- **Triangle finding:** O(N^(1.3)) vs O(N²)
- **Spatial search:** O(√N) vs O(N)
- **Graph connectivity:** Faster exploration

## References

1. Aharonov et al. (2001). "Quantum random walks"
2. Ambainis (2007). "Quantum walk algorithm for element distinctness"
3. Childs & Goldstone (2004). "Spatial search by quantum walk"
