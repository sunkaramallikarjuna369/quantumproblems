# Quantum Computing in Logistics

This document covers quantum computing applications in logistics, including vehicle routing, supply chain optimization, warehouse management, and delivery scheduling.

---

## Use Case 1: Vehicle Routing Problem (VRP)

**Maturity:** 🟡 Likely Advantage | 🔵 NISQ-Ready

### Problem Statement

**Goal:** Find optimal routes for fleet of vehicles to serve customers

**Input:**
- N customers with locations and demands
- M vehicles with capacities
- Depot location
- Distance/time matrix

**Output:** Routes for each vehicle minimizing total distance/time

### Classical Approach

**Methods:**
- **Exact:** Branch and bound, dynamic programming (exponential)
- **Heuristics:** Clarke-Wright, sweep algorithm
- **Metaheuristics:** Genetic algorithms, simulated annealing

**Complexity:** NP-hard, O(N!) for exact solution

**Limitations:**
- 50 customers: 10^64 possible routes
- Real-world: 100+ customers, multiple constraints
- Heuristics: local optima, 10-30% from optimal

### Quantum Approach: QAOA

**Algorithm:** [Quantum Approximate Optimization Algorithm](../algorithms/05-qaoa.md)

**How it works:**
1. Encode VRP as QUBO
2. Variables: xᵢⱼₖ = 1 if vehicle k visits customer j after customer i
3. Objective: minimize total distance + constraint penalties
4. Apply QAOA to find near-optimal routes

**QUBO Formulation:**
```
Minimize: H = Σᵢⱼₖ dᵢⱼxᵢⱼₖ + λ₁(capacity violations) + λ₂(route continuity) + λ₃(visit once)

where:
- dᵢⱼ = distance from customer i to j
- xᵢⱼₖ = 1 if vehicle k goes from i to j
- λ = penalty weights for constraints
```

**Circuit Structure:**
```
QAOA circuit for VRP:

Initialize (all possible routes):
q0: ─┤H├─ (vehicle 1, edge 1)
q1: ─┤H├─ (vehicle 1, edge 2)
...
qₙ: ─┤H├─ (vehicle M, edge N)

Problem Hamiltonian:
Apply ZZ for distance costs
Apply penalties for constraint violations

Mixer Hamiltonian:
Apply RX to explore route space

Measure: Get vehicle routes
```

### Complexity Analysis

| Aspect | Classical (Heuristic) | Quantum (QAOA) | Advantage |
|--------|----------------------|----------------|-----------|
| **Search space** | N! routes | Explore in superposition | Exponential states |
| **50 customers** | ~10^64 routes | Shallow circuit | Potential speedup |
| **Solution quality** | 10-30% from optimal | Quantum tunneling | Better solutions |

### Resource Reduction

**Classical Resources:**
- Exact: N! enumeration (infeasible for N > 20)
- Heuristics: many iterations, stuck in local minima
- Typical: hours for 100+ customers

**Quantum Resources:**
- O(N²M) qubits for N customers, M vehicles
- Shallow QAOA circuits (p=1-10 layers)
- Quantum tunneling escapes local minima

**Speedup:** Heuristic, instance-dependent, potential for 10-20% improvement

### Assumptions

1. **QUBO encoding:** VRP constraints fit QUBO form
2. **Sufficient depth:** p layers capture route landscape
3. **Penalty tuning:** Constraint penalties must be balanced
4. **Hybrid approach:** Combine with classical post-processing

### Current Status

- Demonstrated: 10-20 customer problems on NISQ devices
- Challenge: Scaling to 100+ customers
- Opportunity: Dynamic routing, real-time optimization

---

## Use Case 2: Supply Chain Network Optimization

**Maturity:** 🟡 Likely Advantage | 🔵 NISQ-Ready

### Problem Statement

**Goal:** Optimize flow of goods through supply chain network

**Input:**
- Suppliers, warehouses, distribution centers, retailers
- Capacities, costs, demands
- Transportation costs

**Output:** Optimal flow quantities minimizing total cost

### Classical Approach

**Methods:**
- **Linear programming:** Simplex, interior point (polynomial)
- **Network flow:** Min-cost flow algorithms
- **Integer constraints:** NP-hard with discrete quantities

**Complexity:** 
- Continuous: Polynomial (LP)
- Discrete: NP-hard (integer programming)

### Quantum Approach: QAOA + HHL

**Algorithms:**
- [QAOA](../algorithms/05-qaoa.md) for discrete decisions
- [HHL](../algorithms/07-hhl.md) for continuous flow optimization

**How it works:**
1. Encode network flow as optimization problem
2. Use HHL for continuous flow (linear constraints)
3. Use QAOA for discrete decisions (facility selection)
4. Combine for hybrid solution

**Circuit Structure:**
```
HHL for flow optimization:
Solve Ax = b where:
- A = network flow constraints
- b = demands
- x = flow quantities

QAOA for facility selection:
Variables: yᵢ = 1 if facility i is open
Objective: minimize fixed costs + flow costs
```

### Complexity Analysis

| Aspect | Classical | Quantum | Advantage |
|--------|-----------|---------|-----------|
| **Continuous flow** | O(N³) (LP) | O(log N) (HHL) | Exponential |
| **Discrete decisions** | NP-hard | QAOA | Quantum tunneling |
| **Large networks** | Hours | Minutes (estimated) | Potential speedup |

### Resource Reduction

**Classical Resources:**
- LP: O(N³) for N variables
- Integer programming: exponential with discrete constraints
- Large networks: slow optimization

**Quantum Resources:**
- log(N) qubits for N variables (HHL)
- Polynomial qubits for discrete decisions (QAOA)
- Hybrid classical-quantum approach

**Speedup:** Exponential for continuous (HHL), heuristic for discrete (QAOA)

### Assumptions

1. **Sparse constraints:** Network flow matrix must be sparse
2. **Well-conditioned:** Condition number not too large
3. **Hybrid approach:** Combine quantum and classical methods

### Current Status

- Demonstrated: Small networks (10-20 nodes)
- Challenge: State preparation, scaling
- Opportunity: Real-time supply chain optimization

---

## Use Case 3: Warehouse Layout Optimization

**Maturity:** 🟡 Likely Advantage | 🔵 NISQ-Ready

### Problem Statement

**Goal:** Optimize placement of items in warehouse to minimize picking time

**Input:**
- N items with pick frequencies
- Warehouse layout (aisles, shelves)
- Picking patterns

**Output:** Item-location assignments minimizing total travel distance

### Classical Approach

**Methods:**
- **Quadratic assignment problem (QAP):** NP-hard
- **Heuristics:** Simulated annealing, genetic algorithms
- **ABC analysis:** High-frequency items near entrance

**Complexity:** NP-hard, exponential worst-case

### Quantum Approach: QAOA

**Algorithm:** [QAOA](../algorithms/05-qaoa.md)

**How it works:**
1. Encode warehouse layout as QUBO
2. Variables: xᵢⱼ = 1 if item i at location j
3. Objective: minimize Σᵢⱼₖₗ fᵢₖdⱼₗxᵢⱼxₖₗ (frequency × distance)
4. Apply QAOA to find near-optimal layout

**QUBO Formulation:**
```
Minimize: H = Σᵢⱼₖₗ fᵢₖdⱼₗxᵢⱼxₖₗ + penalties(one item per location)

where:
- fᵢₖ = frequency of picking items i and k together
- dⱼₗ = distance between locations j and l
- xᵢⱼ = 1 if item i at location j
```

**Circuit Structure:**
```
QAOA for warehouse layout:

Variables: N items × M locations
Quadratic objective (item pairs, location distances)

Standard QAOA circuit with:
- Problem Hamiltonian encoding objective
- Mixer Hamiltonian for exploration
```

### Complexity Analysis

| Aspect | Classical (Heuristic) | Quantum (QAOA) | Advantage |
|--------|----------------------|----------------|-----------|
| **Search space** | N! assignments | Superposition | Exponential states |
| **100 items** | ~10^157 layouts | Shallow circuit | Potential speedup |
| **Solution quality** | Local optimum | Quantum tunneling | Better layouts |

### Resource Reduction

**Classical Resources:**
- Exact: N! enumeration (infeasible)
- Heuristics: local minima, suboptimal

**Quantum Resources:**
- N×M qubits for N items, M locations
- Shallow QAOA circuits
- Quantum tunneling explores layout space

**Speedup:** Heuristic, potential for 5-15% improvement in picking time

### Assumptions

1. **QUBO encoding:** Warehouse problem fits QUBO
2. **Static layout:** Items don't change frequently
3. **Known patterns:** Pick frequency data available

### Current Status

- Demonstrated: Small warehouses (20-30 items)
- Challenge: Scaling to large warehouses (1000+ items)
- Opportunity: Dynamic layout, seasonal optimization

---

## Use Case 4: Delivery Scheduling and Time Windows

**Maturity:** 🟡 Likely Advantage | 🔵 NISQ-Ready

### Problem Statement

**Goal:** Schedule deliveries to customers within specified time windows

**Input:**
- N customers with time windows [earliest, latest]
- M vehicles with capacities
- Travel times between locations

**Output:** Delivery schedule minimizing late deliveries and total time

### Classical Approach

**Methods:**
- **VRP with time windows (VRPTW):** NP-hard
- **Branch and bound:** Exact but exponential
- **Heuristics:** Insertion algorithms, local search

**Complexity:** NP-hard, more constrained than basic VRP

### Quantum Approach: QAOA

**Algorithm:** [QAOA](../algorithms/05-qaoa.md)

**How it works:**
1. Encode VRPTW as QUBO
2. Variables: route assignments + time slot assignments
3. Objective: minimize distance + time window violations
4. Apply QAOA to find feasible schedules

**QUBO Formulation:**
```
Minimize: H = Σᵢⱼ dᵢⱼxᵢⱼ + λ₁(time window violations) + λ₂(capacity) + λ₃(route continuity)

where:
- Time window penalty: max(0, arrival - latest)² + max(0, earliest - arrival)²
- Encoded as quadratic terms in QUBO
```

**Circuit Structure:**
```
QAOA for VRPTW:

Variables: routes + time slots
Constraints: time windows, capacity, continuity

Problem Hamiltonian:
- Distance costs (ZZ interactions)
- Time window penalties (Z rotations)
- Constraint penalties

Mixer Hamiltonian:
- Explore feasible schedules
```

### Complexity Analysis

| Aspect | Classical (Heuristic) | Quantum (QAOA) | Advantage |
|--------|----------------------|----------------|-----------|
| **Feasible solutions** | Hard to find | Quantum tunneling | Better feasibility |
| **Solution quality** | Local optimum | Global exploration | Better schedules |
| **50 customers** | Hours | Minutes (estimated) | Potential speedup |

### Resource Reduction

**Classical Resources:**
- Finding feasible solutions: difficult with tight time windows
- Optimization: local minima, many restarts

**Quantum Resources:**
- Polynomial qubits
- Quantum tunneling finds feasible solutions
- Shallow circuits

**Speedup:** Heuristic, especially valuable for tight time windows

### Assumptions

1. **QUBO encoding:** Time windows encodable as quadratic penalties
2. **Sufficient depth:** Capture time window constraints
3. **Hybrid approach:** Classical post-processing for refinement

### Current Status

- Demonstrated: Small problems (10-15 customers)
- Challenge: Tight time windows, scaling
- Opportunity: Same-day delivery, dynamic scheduling

---

## Use Case 5: Inventory Optimization

**Maturity:** 🟢 Proven Advantage | 🟣 Fault-Tolerant Required

### Problem Statement

**Goal:** Optimize inventory levels to minimize costs while meeting demand

**Input:**
- Demand distribution (stochastic)
- Holding costs, ordering costs
- Lead times, service level requirements

**Output:** Optimal order quantities and reorder points

### Classical Approach

**Methods:**
- **Economic Order Quantity (EOQ):** Analytical formula
- **Stochastic models:** (s,S) policies
- **Monte Carlo:** Simulate demand scenarios

**Complexity:** O(1/ε²) scenarios for precision ε (Monte Carlo)

### Quantum Approach: Quantum Amplitude Estimation

**Algorithm:** [Quantum Amplitude Estimation](../algorithms/06-qae.md)

**How it works:**
1. Prepare quantum state encoding demand distribution
2. Compute cost function in superposition
3. Use QAE to estimate expected cost
4. Optimize inventory policy

**Circuit Structure:**
```
Demand distribution:
|0⟩ ─┤A├─ → Σᵢ √pᵢ |demandᵢ⟩

Cost computation:
|demand⟩|0⟩ → |demand⟩(√(1-cost/M)|0⟩ + √(cost/M)|1⟩)

QAE circuit:
Estimate amplitude of |1⟩ → expected cost

Optimize policy parameters classically
```

### Complexity Analysis

| Aspect | Classical (MC) | Quantum (QAE) | Advantage |
|--------|----------------|---------------|-----------|
| **Scenarios** | O(1/ε²) | O(1/ε) | Quadratic |
| **ε = 0.01** | 10,000 samples | 100 queries | 100× fewer |
| **Multi-item** | Exponential in items | Polynomial | Exponential |

### Resource Reduction

**Classical Resources:**
- Monte Carlo: 1/ε² demand scenarios
- Multi-item: exponential in number of items

**Quantum Resources:**
- log(N) qubits for N demand scenarios
- O(1/ε) amplitude estimation queries
- Quadratic reduction in samples

**Speedup:** Quadratic in precision, exponential for multi-item

### Assumptions

1. **Demand distribution:** Can prepare quantum state efficiently
2. **Cost function:** Implementable as quantum circuit
3. **Fault tolerance:** Deep QAE circuits need error correction

### Current Status

- Theoretical framework developed
- Challenge: State preparation for real demand data
- Opportunity: Multi-echelon inventory, real-time optimization

---

## Summary: Logistics Applications

| Use Case | Algorithm | Maturity | Key Advantage |
|----------|-----------|----------|---------------|
| **Vehicle Routing** | QAOA | 🟡 NISQ | Quantum tunneling, better routes |
| **Supply Chain** | QAOA + HHL | 🟡 NISQ | Hybrid optimization |
| **Warehouse Layout** | QAOA | 🟡 NISQ | Better item placement |
| **Delivery Scheduling** | QAOA | 🟡 NISQ | Handle time windows better |
| **Inventory** | QAE | 🟢 | Quadratic reduction in scenarios |

### Cross-Cutting Challenges

1. **Dynamic environments:** Logistics changes in real-time
2. **Integration:** Must work with existing systems (WMS, TMS)
3. **Scalability:** Real-world problems have 100+ variables
4. **Hybrid approaches:** Combine quantum and classical methods

### Timeline to Impact

- **Near-term (1-3 years):** Small VRP instances on NISQ
- **Mid-term (3-7 years):** Practical routing and scheduling
- **Long-term (7-15 years):** Large-scale supply chain optimization

## References

1. Feld et al. (2019). "A Hybrid Solution Method for the Capacitated Vehicle Routing Problem Using a Quantum Annealer"
2. Borle et al. (2020). "Quantum Annealing for Constrained Optimization"
3. Venturelli et al. (2015). "Quantum Optimization of Fully Connected Spin Glasses"
4. Egger et al. (2020). "Quantum Computing for Finance: State of the Art"
