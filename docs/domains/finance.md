# Quantum Computing in Finance

This document covers quantum computing applications in finance, including portfolio optimization, risk analysis, option pricing, and fraud detection.

---

## Use Case 1: Portfolio Optimization

**Maturity:** 🟡 Likely Advantage | 🔵 NISQ-Ready

### Problem Statement

**Goal:** Select optimal portfolio of assets to maximize return while minimizing risk

**Input:** 
- N assets with expected returns rᵢ
- Covariance matrix Σ (risk)
- Budget constraint

**Output:** Asset weights wᵢ that optimize risk-return tradeoff

### Classical Approach

**Methods:**
- **Markowitz mean-variance:** Quadratic programming
- **Integer constraints:** NP-hard with discrete allocations
- **Heuristics:** Genetic algorithms, simulated annealing

**Complexity:** 
- Continuous: O(N³) for quadratic programming
- Discrete: NP-hard, exponential worst-case

### Quantum Approach: QAOA

**Algorithm:** [Quantum Approximate Optimization Algorithm](../algorithms/05-qaoa.md)

**How it works:**
1. Encode portfolio selection as QUBO
2. Objective: maximize return - λ × risk
3. Apply QAOA to find near-optimal allocation
4. Measure to get portfolio weights

**QUBO Formulation:**
```
Minimize: H = -Σᵢ rᵢxᵢ + λ Σᵢⱼ σᵢⱼxᵢxⱼ + penalty(budget constraint)

where:
- xᵢ ∈ {0,1} = include asset i
- rᵢ = expected return of asset i
- σᵢⱼ = covariance between assets i,j
- λ = risk aversion parameter
```

**Circuit Structure:**
```
QAOA circuit for N assets (p=1):

Initialize:
q0: ─┤H├─ (asset 0)
q1: ─┤H├─ (asset 1)
...
qₙ: ─┤H├─ (asset N-1)

Problem Hamiltonian (encode objective):
q0: ─●─────────●─────────
     │         │
q1: ─●─────●───┼─────────
           │   │
q2: ───────●───●─────────

Apply RZ rotations based on returns and covariances

Mixer Hamiltonian:
q0: ─┤RX(2β)├─
q1: ─┤RX(2β)├─
...
qₙ: ─┤RX(2β)├─

Measure: Get bitstring → portfolio allocation
```

### Complexity Analysis

| Aspect | Classical (Heuristic) | Quantum (QAOA) | Advantage |
|--------|----------------------|----------------|-----------|
| **Search space** | 2^N portfolios | Explore in superposition | Exponential states |
| **50 assets** | ~10¹⁵ combinations | Shallow circuit | Potential speedup |
| **Quality** | Local optimum | Quantum tunneling | Escape local minima |

### Resource Reduction

**Classical Resources:**
- Enumerate portfolios: 2^N combinations
- Heuristics: many iterations, local minima

**Quantum Resources:**
- N qubits for N assets
- Shallow QAOA circuits (p=1-10)
- Quantum tunneling explores solution space

**Speedup:** Heuristic, instance-dependent

### Assumptions

1. **QUBO encoding:** Portfolio problem fits QUBO form
2. **Sufficient depth:** p layers capture optimization landscape
3. **Discrete allocation:** Binary or small integer weights
4. **Risk model:** Covariance matrix available

### Current Status

- Demonstrated: 10-20 asset portfolios on NISQ devices
- Challenge: Scaling to 100+ assets
- Opportunity: Dynamic rebalancing, constraints

---

## Use Case 2: Risk Analysis - Value at Risk (VaR)

**Maturity:** 🟢 Proven Advantage | 🟣 Fault-Tolerant Required

### Problem Statement

**Goal:** Estimate probability of large losses (tail risk) in portfolio

**Input:** Portfolio value distribution P(V)
**Output:** VaR at confidence level α (e.g., 95%)

**Definition:** VaR_α = value such that P(V < VaR_α) = 1-α

### Classical Approach

**Methods:**
- **Monte Carlo simulation:** Generate N samples, estimate tail probability
- **Historical simulation:** Use past data
- **Parametric methods:** Assume distribution (e.g., Gaussian)

**Complexity:** O(1/ε²) samples for precision ε (Monte Carlo)

### Quantum Approach: Quantum Amplitude Estimation

**Algorithm:** [Quantum Amplitude Estimation](../algorithms/06-qae.md)

**How it works:**
1. Prepare quantum state encoding portfolio value distribution
2. Mark states with V < threshold (loss region)
3. Use QAE to estimate amplitude (probability) of loss
4. Extract VaR from probability estimates

**Circuit Structure:**
```
State preparation:
|0⟩ ─┤ A ├─ → Σᵢ √pᵢ |Vᵢ⟩ (portfolio values)

Oracle (marks losses):
     ┌──────┐
|V⟩ ─┤ O_VaR├─ (flips phase if V < threshold)
     └──────┘

QAE circuit:
Ancilla: |0⟩^t ─┤H^t├─●─────────────┤QFT†├─┤M├─
                     │              └────┘ └─┘
State: |0⟩ ─┤A├─────●──────────────────────────
            └─┘  Controlled-Grover iterations

Measure ancilla → extract probability of loss
```

### Complexity Analysis

| Aspect | Classical (MC) | Quantum (QAE) | Advantage |
|--------|----------------|---------------|-----------|
| **Samples** | O(1/ε²) | O(1/ε) | Quadratic |
| **ε = 0.01** | 10,000 samples | 100 queries | 100× fewer |
| **ε = 0.001** | 1,000,000 samples | 1,000 queries | 1,000× fewer |

### Resource Reduction

**Classical Resources:**
- Monte Carlo: 1/ε² samples for precision ε
- Each sample: evaluate portfolio value (expensive)

**Quantum Resources:**
- log(N) qubits for N scenarios
- O(1/ε) amplitude estimation queries
- Quadratic reduction in samples

**Speedup:** Quadratic in precision

### Assumptions

1. **Efficient state preparation:** Can prepare |V⟩ efficiently
2. **Oracle implementation:** Can check V < threshold
3. **Fault-tolerant qubits:** Deep QAE circuits need error correction
4. **Known distribution:** Portfolio value distribution available

### Current Status

- Demonstrated: Toy risk models (few scenarios)
- Challenge: State preparation for real portfolios
- Opportunity: Real-time risk monitoring, stress testing

---

## Use Case 3: Option Pricing - Monte Carlo Speedup

**Maturity:** 🟢 Proven Advantage | 🟣 Fault-Tolerant Required

### Problem Statement

**Goal:** Price financial derivatives (options) using Monte Carlo simulation

**Input:** 
- Option contract (strike K, maturity T)
- Underlying asset dynamics (stochastic process)

**Output:** Fair option price (expected payoff)

### Classical Approach

**Methods:**
- **Monte Carlo:** Simulate N price paths, average payoff
- **Black-Scholes:** Analytical formula (limited cases)
- **PDE methods:** Solve pricing PDE numerically

**Complexity:** O(1/ε²) paths for precision ε

### Quantum Approach: Quantum Amplitude Estimation

**Algorithm:** [Quantum Amplitude Estimation](../algorithms/06-qae.md)

**How it works:**
1. Prepare quantum state encoding asset price distribution
2. Compute payoff function in superposition
3. Use QAE to estimate expected payoff
4. Extract option price

**Circuit Structure:**
```
Asset price distribution:
|0⟩ ─┤ A ├─ → Σᵢ √pᵢ |Sᵢ⟩ (stock prices at maturity)

Payoff computation:
     ┌────────────┐
|S⟩ ─┤ f(S) = max(S-K,0) ├─ (call option payoff)
     └────────────┘

Amplitude encoding:
|S⟩|0⟩ → |S⟩(√(1-f(S)/M)|0⟩ + √(f(S)/M)|1⟩)

QAE on ancilla qubit:
Estimate amplitude of |1⟩ → expected payoff

European call option circuit:
Ancilla: |0⟩^t ─┤H^t├─●─────────────┤QFT†├─┤M├─
                     │              └────┘ └─┘
Price: |0⟩ ─┤A├──┤Payoff├─●──────────────────
            └─┘  └───────┘
            
Measure → option price estimate
```

### Complexity Analysis

| Aspect | Classical (MC) | Quantum (QAE) | Advantage |
|--------|----------------|---------------|-----------|
| **Paths** | O(1/ε²) | O(1/ε) | Quadratic |
| **ε = 0.01** | 10,000 paths | 100 queries | 100× fewer |
| **Multi-asset** | Exponential in dimensions | Polynomial | Exponential |

### Resource Reduction

**Classical Resources:**
- Monte Carlo: 1/ε² paths for precision ε
- Multi-dimensional: exponential in number of assets

**Quantum Resources:**
- Polynomial qubits in number of assets
- O(1/ε) amplitude estimation queries
- Quadratic speedup in precision

**Speedup:** Quadratic for single asset, exponential for multi-asset

### Assumptions

1. **Efficient state preparation:** Can prepare price distribution
2. **Payoff function:** Implementable as quantum circuit
3. **Path-independent:** Works best for European options
4. **Fault-tolerant:** Deep circuits need error correction

### Current Status

- Demonstrated: Simple options (European call/put)
- Challenge: Path-dependent options (American, Asian)
- Opportunity: Multi-asset derivatives, real-time pricing

---

## Use Case 4: Credit Risk - Default Probability

**Maturity:** 🟢 Proven Advantage | 🟣 Fault-Tolerant Required

### Problem Statement

**Goal:** Estimate probability of loan default or credit loss

**Input:** 
- Borrower characteristics
- Economic scenarios
- Portfolio of loans

**Output:** Default probability, expected loss

### Classical Approach

**Methods:**
- **Monte Carlo:** Simulate economic scenarios, count defaults
- **Credit scoring:** Statistical models (logistic regression)
- **Structural models:** Merton model (option-based)

**Complexity:** O(1/ε²) scenarios for tail probability estimation

### Quantum Approach: Quantum Amplitude Estimation

**Algorithm:** [Quantum Amplitude Estimation](../algorithms/06-qae.md)

**How it works:**
1. Prepare quantum state encoding economic scenarios
2. Mark scenarios leading to default
3. Use QAE to estimate default probability
4. Extract credit risk metrics

**Circuit Structure:**
```
Scenario preparation:
|0⟩ ─┤ A ├─ → Σᵢ √pᵢ |scenarioᵢ⟩

Default oracle:
     ┌──────────┐
|s⟩ ─┤ O_default├─ (marks default scenarios)
     └──────────┘

QAE circuit:
Estimate amplitude of default states
→ default probability
```

### Complexity Analysis

| Aspect | Classical (MC) | Quantum (QAE) | Advantage |
|--------|----------------|---------------|-----------|
| **Scenarios** | O(1/ε²) | O(1/ε) | Quadratic |
| **Portfolio (N loans)** | O(N × 1/ε²) | O(N × 1/ε) | Quadratic per loan |
| **Tail events** | Many samples needed | Fewer queries | Better for rare events |

### Resource Reduction

**Classical Resources:**
- Monte Carlo: 1/ε² scenarios
- Rare events: need many samples to observe

**Quantum Resources:**
- Amplitude estimation: O(1/ε) queries
- Better for tail probabilities (rare defaults)

**Speedup:** Quadratic, especially valuable for rare events

### Assumptions

1. **Scenario encoding:** Can prepare economic state efficiently
2. **Default model:** Can implement as quantum oracle
3. **Independence:** Correlations increase complexity

### Current Status

- Theoretical framework developed
- Challenge: Realistic credit models in quantum circuits
- Opportunity: Portfolio credit risk, stress testing

---

## Use Case 5: Fraud Detection - Pattern Matching

**Maturity:** 🟢 Proven Advantage | 🟣 Fault-Tolerant Required

### Problem Statement

**Goal:** Detect fraudulent transactions in large transaction database

**Input:** Database of N transactions, fraud pattern
**Output:** Transactions matching fraud pattern

### Classical Approach

**Methods:**
- **Linear search:** Check each transaction, O(N)
- **Machine learning:** Train classifier, O(N) inference
- **Rule-based:** Pattern matching, O(N)

**Complexity:** O(N) for N transactions

### Quantum Approach: Grover Search

**Algorithm:** [Grover's Algorithm](../algorithms/02-grover.md)

**How it works:**
1. Encode all transactions in superposition
2. Define oracle marking fraudulent patterns
3. Apply Grover iterations to amplify fraud signals
4. Measure to find fraudulent transactions

**Circuit Structure:**
```
Initialize:
|0⟩^n ─┤H^n├─ (all N transactions in superposition)

Grover iteration:
     ┌──────────┐  ┌──────────┐
|ψ⟩ ─┤Oracle_fraud├┤Diffusion├─ (repeat √N times)
     └──────────┘  └──────────┘

Oracle marks transactions matching fraud pattern
```

### Complexity Analysis

| Aspect | Classical | Quantum (Grover) | Advantage |
|--------|-----------|------------------|-----------|
| **Search** | O(N) | O(√N) | Quadratic |
| **1M transactions** | 1M checks | ~1,000 queries | 1,000× faster |
| **1B transactions** | 1B checks | ~31,623 queries | 31,623× faster |

### Resource Reduction

**Classical Resources:**
- Check each transaction sequentially: O(N)
- Real-time detection: latency issues for large N

**Quantum Resources:**
- log(N) qubits for N transactions
- O(√N) Grover iterations
- Quadratic speedup

**Speedup:** Quadratic in database size

### Assumptions

1. **Oracle implementation:** Fraud pattern encodable as quantum circuit
2. **Database access:** Efficient quantum database encoding
3. **Multiple frauds:** May need to run multiple times

### Current Status

- Theoretical framework developed
- Challenge: Encoding real transaction data
- Opportunity: Real-time fraud detection, anomaly detection

---

## Summary: Finance Applications

| Use Case | Algorithm | Maturity | Key Advantage |
|----------|-----------|----------|---------------|
| **Portfolio Optimization** | QAOA | 🟡 NISQ | Quantum tunneling, discrete allocation |
| **Risk Analysis (VaR)** | QAE | 🟢 | Quadratic reduction in samples |
| **Option Pricing** | QAE | 🟢 | Quadratic speedup, multi-asset advantage |
| **Credit Risk** | QAE | 🟢 | Better tail probability estimation |
| **Fraud Detection** | Grover | 🟢 | Quadratic search speedup |

### Cross-Cutting Challenges

1. **State preparation:** Loading financial data into quantum states
2. **Oracle design:** Encoding financial models as quantum circuits
3. **Fault tolerance:** Most advantages require error correction
4. **Integration:** Embedding in existing financial systems

### Timeline to Impact

- **Near-term (1-3 years):** QAOA for small portfolios on NISQ
- **Mid-term (3-7 years):** QAE for risk analysis (requires error correction)
- **Long-term (7-15 years):** Routine use in trading, risk management

## References

1. Egger et al. (2020). "Quantum Computing for Finance: State of the Art and Future Prospects"
2. Woerner & Egger (2019). "Quantum Risk Analysis"
3. Stamatopoulos et al. (2020). "Option Pricing using Quantum Computers"
4. Rebentrost & Lloyd (2018). "Quantum computational finance"
