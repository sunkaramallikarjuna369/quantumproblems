# Quantum Computing Primer

A beginner-friendly introduction to quantum computing concepts needed to understand the use cases in this guide.

## Table of Contents
1. [What is a Qubit?](#what-is-a-qubit)
2. [Quantum Gates](#quantum-gates)
3. [Reading Circuit Diagrams](#reading-circuit-diagrams)
4. [Key Quantum Phenomena](#key-quantum-phenomena)
5. [Measurement and Outcomes](#measurement-and-outcomes)

---

## What is a Qubit?

### Classical Bit vs Quantum Bit

**Classical Bit:**
- Can be 0 OR 1 (one state at a time)
- Deterministic: always in a definite state

**Quantum Bit (Qubit):**
- Can be in superposition: 0 AND 1 simultaneously
- Probabilistic: measurement collapses to 0 or 1

### Mathematical Representation

A qubit state is written as:
```
|ψ⟩ = α|0⟩ + β|1⟩
```

Where:
- `|0⟩` and `|1⟩` are basis states (like classical 0 and 1)
- `α` and `β` are complex probability amplitudes
- `|α|² + |β|² = 1` (probabilities must sum to 1)
- `|α|²` = probability of measuring 0
- `|β|²` = probability of measuring 1

### Examples

**Equal superposition:**
```
|ψ⟩ = (1/√2)|0⟩ + (1/√2)|1⟩
```
- 50% chance of measuring 0
- 50% chance of measuring 1

**Biased superposition:**
```
|ψ⟩ = (√3/2)|0⟩ + (1/2)|1⟩
```
- 75% chance of measuring 0
- 25% chance of measuring 1

### Multiple Qubits

With n qubits, you can represent 2^n states simultaneously:
- 2 qubits: 4 states (|00⟩, |01⟩, |10⟩, |11⟩)
- 3 qubits: 8 states
- 10 qubits: 1,024 states
- 50 qubits: 1,125,899,906,842,624 states

This exponential scaling is the source of quantum computing power.

---

## Quantum Gates

Quantum gates are operations that manipulate qubits. Unlike classical gates, quantum gates are:
- **Reversible**: You can undo any quantum gate
- **Unitary**: They preserve probability (no information loss)

### Single-Qubit Gates

#### 1. Hadamard Gate (H)

**Purpose:** Creates equal superposition

**Effect:**
```
H|0⟩ = (1/√2)(|0⟩ + |1⟩)  →  50-50 superposition
H|1⟩ = (1/√2)(|0⟩ - |1⟩)  →  50-50 with phase
```

**Matrix:**
```
H = (1/√2) [ 1   1 ]
           [ 1  -1 ]
```

**Use:** Initialize qubits in superposition for parallel computation

#### 2. Pauli-X Gate (X)

**Purpose:** Quantum NOT gate

**Effect:**
```
X|0⟩ = |1⟩
X|1⟩ = |0⟩
```

**Matrix:**
```
X = [ 0  1 ]
    [ 1  0 ]
```

**Use:** Flip qubit state

#### 3. Pauli-Y Gate (Y)

**Purpose:** Rotation around Y-axis with phase

**Effect:**
```
Y|0⟩ = i|1⟩
Y|1⟩ = -i|0⟩
```

**Matrix:**
```
Y = [ 0  -i ]
    [ i   0 ]
```

#### 4. Pauli-Z Gate (Z)

**Purpose:** Phase flip

**Effect:**
```
Z|0⟩ = |0⟩
Z|1⟩ = -|1⟩
```

**Matrix:**
```
Z = [ 1   0 ]
    [ 0  -1 ]
```

**Use:** Add phase to |1⟩ state

#### 5. Rotation Gates (RX, RY, RZ)

**Purpose:** Rotate qubit by angle θ around X, Y, or Z axis

**RY Gate (most common):**
```
RY(θ)|0⟩ = cos(θ/2)|0⟩ + sin(θ/2)|1⟩
```

**Use:** Encode classical data as quantum angles

### Two-Qubit Gates

#### 1. CNOT (Controlled-NOT)

**Purpose:** Flip target qubit if control qubit is |1⟩

**Effect:**
```
CNOT|00⟩ = |00⟩  (control=0, target unchanged)
CNOT|01⟩ = |01⟩  (control=0, target unchanged)
CNOT|10⟩ = |11⟩  (control=1, target flipped)
CNOT|11⟩ = |10⟩  (control=1, target flipped)
```

**Use:** Create entanglement, conditional operations

#### 2. CZ (Controlled-Z)

**Purpose:** Apply Z gate to target if control is |1⟩

**Effect:**
```
CZ|11⟩ = -|11⟩  (adds phase only when both qubits are |1⟩)
```

**Use:** Phase operations, entanglement

#### 3. SWAP

**Purpose:** Exchange states of two qubits

**Effect:**
```
SWAP|01⟩ = |10⟩
SWAP|10⟩ = |01⟩
```

---

## Reading Circuit Diagrams

### Basic Notation

Quantum circuits are read left to right, like a timeline:

```
Time →
     ┌───┐     
q0: ─┤ H ├──●──────
     └───┘  │      
          ┌─┴─┐    
q1: ──────┤ X ├────
          └───┘    
```

**Components:**
- Horizontal lines = qubits (wires)
- Boxes = gates
- Dots (●) = control qubits
- ⊕ or X = target of CNOT
- Vertical lines = connections between qubits

### Example: Creating Entanglement

```
     ┌───┐     
q0: ─┤ H ├──●──  
     └───┘  │   
          ┌─┴─┐ 
q1: ──────┤ X ├─
          └───┘ 
```

**Step-by-step:**
1. Start: q0=|0⟩, q1=|0⟩ → State: |00⟩
2. Apply H to q0 → State: (1/√2)(|00⟩ + |10⟩)
3. Apply CNOT (q0 controls q1) → State: (1/√2)(|00⟩ + |11⟩)
4. Result: Bell state (maximally entangled)

### Measurement

```
     ┌───┐     ┌─┐
q0: ─┤ H ├─────┤M├
     └───┘     └╥┘
                ║ 
c0: ════════════╩═
```

- Double lines (═) = classical bits
- M in box = measurement
- Measurement collapses superposition to 0 or 1

### Multi-Controlled Gates

```
q0: ──●──
      │  
q1: ──●──
      │  
q2: ──┼──
    ┌─┴─┐
q3: ┤ X ├
    └───┘
```

This is a Toffoli gate (CCNOT): flip q3 only if both q0 AND q1 are |1⟩.

---

## Key Quantum Phenomena

### 1. Superposition

**What:** Qubit exists in multiple states simultaneously

**Advantage:** Process multiple inputs in parallel
- Classical: Check N possibilities one by one → O(N) time
- Quantum: Check all N possibilities at once → O(1) time (with caveats)

**Example:** Grover's search uses superposition to search unsorted database in O(√N) time

### 2. Entanglement

**What:** Qubits become correlated; measuring one instantly affects the other

**Bell State:**
```
|Φ⁺⟩ = (1/√2)(|00⟩ + |11⟩)
```
- If you measure first qubit as 0, second is guaranteed to be 0
- If you measure first qubit as 1, second is guaranteed to be 1
- Correlation exists even before measurement

**Advantage:** Exponential information density
- n entangled qubits can represent 2^n correlated states
- Classical requires exponential memory to simulate

**Example:** Quantum chemistry simulations use entanglement to model electron correlations

### 3. Interference

**What:** Quantum amplitudes can add (constructive) or cancel (destructive)

**Constructive Interference:**
```
|ψ⟩ = (1/√2)|0⟩ + (1/√2)|1⟩
```
Amplitudes add → high probability

**Destructive Interference:**
```
|ψ⟩ = (1/√2)|0⟩ - (1/√2)|1⟩
```
Amplitudes cancel → low probability

**Advantage:** Amplify correct answers, suppress wrong answers

**Example:** Grover's algorithm uses interference to amplify the amplitude of the target item

### 4. Phase

**What:** Complex phase of amplitude (not just magnitude)

**Global Phase:** Doesn't affect measurement
```
|ψ⟩ = e^(iφ)(α|0⟩ + β|1⟩)  ≡  α|0⟩ + β|1⟩
```

**Relative Phase:** Affects interference
```
|ψ⟩ = α|0⟩ + e^(iφ)β|1⟩
```

**Advantage:** Encode information in phase for quantum algorithms

**Example:** Quantum Phase Estimation extracts eigenvalues encoded in phase

---

## Measurement and Outcomes

### Measurement Collapses Superposition

**Before measurement:**
```
|ψ⟩ = (1/√2)|0⟩ + (1/√2)|1⟩
```
Qubit is in both states

**After measurement:**
```
|0⟩ with 50% probability  OR  |1⟩ with 50% probability
```
Qubit is in one definite state

### Repeated Measurements

To estimate probabilities, run circuit many times:
- 1000 shots → measure 1000 times
- Count outcomes: ~500 times |0⟩, ~500 times |1⟩
- Estimate: P(0) ≈ 50%, P(1) ≈ 50%

### Partial Measurement

You can measure some qubits and leave others:
```
|ψ⟩ = (1/√2)|00⟩ + (1/√2)|11⟩
```

Measure first qubit:
- If outcome is 0 → second qubit collapses to |0⟩
- If outcome is 1 → second qubit collapses to |1⟩

---

## Quantum vs Classical Resources

### Time Complexity

**Classical:**
- Search N items: O(N)
- Factor n-bit number: O(exp(n^(1/3)))
- Simulate n qubits: O(2^n)

**Quantum:**
- Search N items: O(√N) (Grover)
- Factor n-bit number: O(n³) (Shor)
- Simulate n qubits: O(n) (native)

### Space Complexity

**Classical:**
- Store n-qubit state: 2^n complex numbers
- Example: 50 qubits → 10^15 numbers → petabytes

**Quantum:**
- Store n-qubit state: n physical qubits
- Example: 50 qubits → 50 qubits → manageable

### Sample Complexity (Monte Carlo)

**Classical:**
- Estimate expectation to error ε: O(1/ε²) samples

**Quantum:**
- Estimate expectation to error ε: O(1/ε) samples (QAE)
- Quadratic speedup in sample complexity

---

## Key Takeaways

1. **Qubits** can be in superposition of 0 and 1 simultaneously
2. **Quantum gates** manipulate qubits reversibly
3. **Entanglement** creates correlations impossible classically
4. **Interference** amplifies correct answers and cancels wrong ones
5. **Measurement** collapses superposition to classical outcome
6. **Exponential state space** (2^n states with n qubits) enables quantum advantage
7. **Circuit diagrams** show the sequence of gates applied to qubits

---

## Next Steps

Now that you understand the basics, explore:
- [Core Algorithms](algorithms/) - How quantum algorithms work
- [Domain Applications](domains/) - Real-world use cases

For deeper understanding, see:
- Nielsen & Chuang, "Quantum Computation and Quantum Information"
- Qiskit Textbook: https://qiskit.org/textbook
- Microsoft Quantum Katas: https://github.com/microsoft/QuantumKatas
