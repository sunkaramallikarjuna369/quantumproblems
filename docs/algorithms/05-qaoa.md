# Quantum Approximate Optimization Algorithm (QAOA)

**Maturity:** 🟡 Likely Advantage | 🔵 NISQ-Ready

## Problem Statement

**Input:** Combinatorial optimization problem (cost function C(x))
**Output:** Approximate solution x* that minimizes C(x)
**Goal:** Find near-optimal solutions to NP-hard problems

## Classical Baseline

**Classical Approaches:**
- **Exact algorithms:** Exponential time O(2^n)
- **Simulated annealing:** Heuristic, no guarantees
- **Genetic algorithms:** Heuristic, problem-dependent
- **Branch and bound:** Exponential worst-case

**Complexity:** NP-hard problems have no known polynomial classical algorithms

**Example:** Traveling Salesman Problem with 50 cities
- Exact: 50! ≈ 10^64 possible tours
- Classical heuristics: good but not guaranteed optimal

## Quantum Algorithm: QAOA

### Overview

QAOA is a variational quantum algorithm that alternates between problem-specific and mixing operators to find approximate solutions to combinatorial optimization problems. It's designed for NISQ devices.

### Problem Encoding: QUBO

Most optimization problems can be encoded as Quadratic Unconstrained Binary Optimization (QUBO):

```
Minimize: C(x) = Σᵢ hᵢxᵢ + Σᵢⱼ Jᵢⱼxᵢxⱼ

Where:
- x = (x₁, x₂, ..., xₙ) ∈ {0,1}^n (binary variables)
- hᵢ = linear coefficients
- Jᵢⱼ = quadratic coefficients

Quantum encoding:
- Binary variable xᵢ → qubit |qᵢ⟩
- xᵢ ∈ {0,1} → measurement outcome
- Cost function C(x) → Hamiltonian H_C
```

### Algorithm Steps

**Step 1: Initialize**
- Prepare uniform superposition |+⟩^n = H^n|0⟩^n
- Equal amplitude for all possible solutions

**Step 2: Apply QAOA Layers (repeat p times)**
- **Problem Hamiltonian:** U_C(γ) = e^(-iγH_C)
  - Encodes cost function
  - Parameter γ controls problem influence
- **Mixer Hamiltonian:** U_B(β) = e^(-iβH_B)
  - Explores solution space
  - Parameter β controls mixing

**Step 3: Measure**
- Measure all qubits in computational basis
- Get bitstring x = (x₁, ..., xₙ)
- Evaluate cost C(x)

**Step 4: Classical Optimization**
- Optimize parameters (γ, β) to minimize ⟨C⟩
- Repeat Steps 2-3 with new parameters
- Return best solution found

### Quantum Circuit

```
QAOA circuit with p layers:

Initialize:
|0⟩ ─┤H├─────────────────────────────────────────┤M├─
|0⟩ ─┤H├─────────────────────────────────────────┤M├─
|0⟩ ─┤H├─────────────────────────────────────────┤M├─
|0⟩ ─┤H├─────────────────────────────────────────┤M├─
     └─┘                                          └─┘
      │                                            │
      │  Layer 1        Layer 2       Layer p     │
      │  ┌────┬────┐   ┌────┬────┐   ┌────┬────┐ │
      └──┤U_C │U_B ├───┤U_C │U_B ├───┤U_C │U_B ├─┘
         └────┴────┘   └────┴────┘   └────┴────┘
         γ₁   β₁       γ₂   β₂       γₚ   βₚ

Detailed layer structure:

Problem Hamiltonian U_C(γ):
For H_C = Σᵢ hᵢZᵢ + Σᵢⱼ JᵢⱼZᵢZⱼ

Single-qubit terms:
qᵢ: ─┤RZ(2γhᵢ)├─

Two-qubit terms:
qᵢ: ─●─────────●─
     │         │
qⱼ: ─●─┤RZ(2γJᵢⱼ)├─●─
       └──────────┘

Mixer Hamiltonian U_B(β):
For H_B = Σᵢ Xᵢ (standard mixer)

qᵢ: ─┤RX(2β)├─  for all i
```

### Example: MaxCut Problem

```
Problem: Partition graph vertices to maximize cut edges

Graph with 4 vertices:
  0 ─── 1
  │  ×  │
  3 ─── 2

Cost Hamiltonian:
H_C = -½ Σ_(i,j)∈E (1 - ZᵢZⱼ)
    = -½[(1-Z₀Z₁) + (1-Z₁Z₂) + (1-Z₂Z₃) + (1-Z₃Z₀) + (1-Z₀Z₂)]

QAOA circuit (p=1):

q0: ─┤H├─●─────────●─────────●─────────┤RX(2β)├─┤M├─
          │         │         │         └───────┘ └─┘
q1: ─┤H├─●─────●───┼─────────┼─────────┤RX(2β)├─┤M├─
              │   │         │         └───────┘ └─┘
q2: ─┤H├─────●───●─────●───┼─────────┤RX(2β)├─┤M├─
                      │   │         └───────┘ └─┘
q3: ─┤H├─────────────●───●─────────┤RX(2β)├─┤M├─
                                    └───────┘ └─┘

ZZ interactions implement edge terms
RX rotations implement mixer
```

## Complexity Analysis

### Quantum Complexity

**Circuit Depth:** O(p × m)
- p layers (typically p = 1 to 10)
- m edges/constraints in problem
- Shallow for NISQ devices

**Parameters:** 2p (γ₁, β₁, ..., γₚ, βₚ)
- Few parameters for small p
- Classical optimization feasible

**Measurements:** O(1/ε²) shots for precision ε
- Estimate expectation value ⟨C⟩
- More shots → better estimate

### Classical vs Quantum

| Problem Size n | Classical Exact | QAOA (p=1) | QAOA (p→∞) |
|----------------|-----------------|------------|------------|
| **Time** | O(2^n) | O(n × poly(p)) | O(2^n) |
| **Quality** | Optimal | ~0.7 × optimal | Optimal |
| **Hardware** | Classical | NISQ | Fault-tolerant |

**Key:** QAOA with small p gives approximate solutions on NISQ devices

## Why Quantum Helps

1. **Quantum Annealing:** Smoothly interpolates from easy to hard problem
   - Start: uniform superposition (all solutions equal)
   - End: peaked at optimal solution

2. **Quantum Tunneling:** Can escape local minima
   - Classical: trapped in local minima
   - Quantum: tunnel through barriers

3. **Interference:** Amplifies good solutions
   - Constructive interference on low-cost states
   - Destructive interference on high-cost states

4. **Parallelism:** Explores solution space in superposition
   - Classical: sequential search
   - Quantum: parallel evaluation

### Classical Limitation

Classical optimization:
- Simulated annealing: can get stuck in local minima
- Genetic algorithms: no guarantees on quality
- Exact algorithms: exponential time

### Quantum Advantage (Heuristic)

QAOA advantages:
- Quantum tunneling helps escape local minima
- Shallow circuits work on NISQ devices
- Provable approximation ratios for some problems
- Potential advantage for specific problem instances

**Note:** No proven exponential speedup for general case

## Assumptions and Constraints

### Requirements

1. **QUBO Formulation:** Problem must be encodable as QUBO
   - Most combinatorial problems can be encoded
   - May require auxiliary variables

2. **Sparse Connectivity:** Graph structure affects circuit depth
   - Dense graphs: many ZZ gates
   - Sparse graphs: shallower circuits

3. **Parameter Optimization:** Need good (γ, β) values
   - Classical optimizer must find good parameters
   - Landscape can have local minima

4. **Sufficient Depth:** p layers must be enough
   - p=1: simple, fast, approximate
   - p→∞: optimal, deep, requires error correction

### Limitations

1. **Heuristic:** No proven speedup for all problems
2. **Approximation:** Small p gives approximate solutions
3. **Problem-Dependent:** Performance varies by problem structure
4. **Parameter Optimization:** Finding good (γ, β) can be hard
5. **Measurement Overhead:** Need many shots for good estimates

## Practical Status

**Current State (2025):**
- Demonstrated on NISQ devices for small problems
- MaxCut, graph coloring, TSP instances solved
- Competitive with classical heuristics for some cases

**Successes:**
- Provable approximation ratios for MaxCut (p=1: 0.6924)
- Outperforms random guessing
- Scales to 100+ qubits on current hardware

**Challenges:**
- Classical optimization of parameters
- Noise in NISQ devices
- Unclear when quantum advantage appears
- Classical algorithms improving too

## Applications

### Logistics and Supply Chain
- **Vehicle routing:** Optimize delivery routes
- **Warehouse layout:** Minimize picking time
- **Scheduling:** Assign tasks to resources

### Finance
- **Portfolio optimization:** Select assets under constraints
- **Risk management:** Diversification strategies
- **Trading:** Optimal execution strategies

### Telecommunications
- **Network design:** Minimize cost, maximize coverage
- **Frequency assignment:** Avoid interference
- **Routing:** Optimize data paths

### Manufacturing
- **Job shop scheduling:** Minimize makespan
- **Resource allocation:** Assign machines to jobs
- **Supply chain:** Inventory optimization

### Machine Learning
- **Feature selection:** Choose relevant features
- **Clustering:** Partition data optimally
- **Training:** Optimize neural network parameters

## Problem Encodings

### MaxCut
```
Maximize edges between partitions
H_C = -Σ_(i,j)∈E (1 - ZᵢZⱼ)/2
```

### Traveling Salesman
```
Minimize tour length
H_C = Σ_t Σ_(i,j) d_ij x_it x_j(t+1) + penalties
```

### Graph Coloring
```
Minimize conflicts
H_C = Σ_(i,j)∈E Σ_c x_ic x_jc + constraints
```

### Portfolio Optimization
```
Maximize return, minimize risk
H_C = -Σᵢ rᵢxᵢ + λΣᵢⱼ σᵢⱼxᵢxⱼ + budget constraint
```

## Variants and Extensions

### Constrained QAOA
- Add penalty terms for constraints
- Feasibility-preserving mixers

### Multi-Angle QAOA
- Different angles for different qubits
- More parameters, potentially better

### Recursive QAOA
- Solve subproblems recursively
- Combine solutions

### Warm-Start QAOA
- Initialize with classical solution
- Refine with quantum

## References

1. Farhi et al. (2014). "A Quantum Approximate Optimization Algorithm"
2. Farhi & Harrow (2016). "Quantum Supremacy through the Quantum Approximate Optimization Algorithm"
3. Zhou et al. (2020). "Quantum Approximate Optimization Algorithm: Performance, Mechanism, and Implementation on Near-Term Devices"
4. Harrigan et al. (2021). "Quantum approximate optimization of non-planar graph problems on a planar superconducting processor"

## Related Algorithms

- [VQE](04-vqe.md) - Similar variational approach for chemistry
- [Grover's Algorithm](02-grover.md) - Different optimization approach
- [Quantum Annealing](https://en.wikipedia.org/wiki/Quantum_annealing) - Alternative quantum optimization
