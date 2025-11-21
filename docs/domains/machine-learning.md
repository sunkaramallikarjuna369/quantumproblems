# Quantum Computing in Machine Learning & AI

This document covers quantum computing applications in machine learning and AI, including quantum kernels, classification, neural networks, and data analysis.

---

## Use Case 1: Quantum Support Vector Machines (QSVM)

**Maturity:** 🟡 Likely Advantage | 🔵 NISQ-Ready

### Problem Statement

**Goal:** Classify data using quantum-enhanced support vector machines

**Input:** Training data {(xᵢ, yᵢ)} with features xᵢ and labels yᵢ
**Output:** Classifier that predicts labels for new data

### Classical Approach

**Methods:**
- **SVM with kernel trick:** Map data to high-dimensional space
- **Kernel computation:** K(x,x') = φ(x)·φ(x')
- **Training:** Solve quadratic programming problem

**Complexity:** 
- Kernel matrix: O(N²) for N training samples
- Training: O(N³) for quadratic programming
- Feature space: Limited by classical computation

### Quantum Approach: Quantum Kernel Methods

**Algorithm:** Quantum feature maps + classical SVM

**How it works:**
1. Encode classical data into quantum states |φ(x)⟩
2. Compute quantum kernel K(x,x') = |⟨φ(x)|φ(x')⟩|²
3. Use classical SVM with quantum kernel matrix
4. Classify new data using quantum kernel

**Circuit Structure:**
```
Quantum feature map:
|0⟩ ─┤ U(x) ├─ → |φ(x)⟩

Where U(x) encodes features:
U(x) = Π_i RZ(xᵢ) RY(xᵢ) CNOT_pairs

Example for 2 features:
q0: ─┤RZ(x₀)├─┤RY(x₀)├─●─────
                        │
q1: ─┤RZ(x₁)├─┤RY(x₁)├─●─────

Kernel computation:
Prepare |φ(x)⟩ and |φ(x')⟩
Compute overlap: |⟨φ(x)|φ(x')⟩|²

SWAP test circuit:
Ancilla: |0⟩ ─┤H├─●─────┤H├─┤M├─
               │         └──┘ └─┘
State 1: |φ(x)⟩ ─┤SWAP├──────────
                 │     │
State 2: |φ(x')⟩─┤     ├──────────

Measurement gives kernel value
```

### Complexity Analysis

| Aspect | Classical SVM | Quantum SVM | Advantage |
|--------|---------------|-------------|-----------|
| **Feature space** | Polynomial | Exponential (2^n qubits) | Exponential capacity |
| **Kernel computation** | O(d) per pair | O(poly(d)) | Comparable |
| **Training** | O(N³) | O(N³) | Same (classical SVM) |

### Resource Reduction

**Classical Resources:**
- Feature space: Limited by polynomial kernels
- Kernel computation: O(d) for d features

**Quantum Resources:**
- Feature space: 2^n dimensional with n qubits
- Exponentially large feature space
- Potential for better classification

**Advantage:** Exponential feature space, potential for quantum advantage in specific problems

### Assumptions

1. **Efficient encoding:** Classical data encodable in quantum states
2. **Kernel advantage:** Quantum kernel provides better separation
3. **Barren plateaus:** Feature map must be trainable
4. **Problem-dependent:** Advantage not universal

### Current Status

- Demonstrated: Toy datasets (Iris, MNIST subsets)
- Challenge: Proving quantum advantage for real problems
- Opportunity: High-dimensional data, complex patterns

---

## Use Case 2: Quantum Neural Networks (QNN)

**Maturity:** 🟡 Likely Advantage | 🔵 NISQ-Ready

### Problem Statement

**Goal:** Train neural networks using quantum circuits

**Input:** Training data {(xᵢ, yᵢ)}
**Output:** Trained quantum circuit that predicts outputs

### Classical Approach

**Methods:**
- **Deep neural networks:** Layers of neurons with nonlinear activations
- **Backpropagation:** Gradient-based training
- **Training:** O(N × E × P) for N samples, E epochs, P parameters

**Complexity:** Polynomial in network size and data

### Quantum Approach: Variational Quantum Circuits

**Algorithm:** Parameterized quantum circuits + classical optimization

**How it works:**
1. Design quantum circuit with trainable parameters θ
2. Encode input data into quantum state
3. Apply parameterized gates
4. Measure output
5. Optimize parameters using classical optimizer

**Circuit Structure:**
```
Quantum neural network:

Input encoding:
|0⟩ ─┤ U(x) ├─ (encode features)

Variational layers (repeat L times):
q0: ─┤RY(θ₀)├─┤RZ(θ₁)├─●─────┤RY(θ₆)├─
                        │     └───────┘
q1: ─┤RY(θ₂)├─┤RZ(θ₃)├─●─────┤RY(θ₇)├─
                              └───────┘
q2: ─┤RY(θ₄)├─┤RZ(θ₅)├───────┤RY(θ₈)├─
                              └───────┘

Measurement:
Measure qubits → output prediction

Training:
Loss = Σᵢ (prediction(xᵢ) - yᵢ)²
Optimize θ using gradient descent
```

### Complexity Analysis

| Aspect | Classical NN | Quantum NN | Advantage |
|--------|--------------|------------|-----------|
| **Parameters** | O(L×W²) | O(L×n) | Fewer parameters |
| **Expressivity** | Polynomial | Exponential (2^n states) | More expressive |
| **Training** | Backprop | Parameter shift | Comparable |

### Resource Reduction

**Classical Resources:**
- Deep networks: many parameters (millions)
- Training: expensive for large networks

**Quantum Resources:**
- Fewer parameters: O(L×n) for L layers, n qubits
- Exponential expressivity: 2^n dimensional space
- Potential for more efficient models

**Advantage:** Exponential expressivity with fewer parameters (heuristic)

### Assumptions

1. **Good ansatz:** Circuit architecture captures problem structure
2. **Trainability:** No barren plateaus (gradients don't vanish)
3. **Measurement efficiency:** Need many shots for training
4. **Problem-dependent:** Advantage not universal

### Current Status

- Demonstrated: Small datasets (MNIST, Fashion-MNIST subsets)
- Challenge: Barren plateaus, scaling to large datasets
- Opportunity: Quantum data, hybrid classical-quantum models

---

## Use Case 3: Quantum Principal Component Analysis (QPCA)

**Maturity:** 🟢 Proven Advantage | 🟣 Fault-Tolerant Required

### Problem Statement

**Goal:** Find principal components (eigenvectors) of covariance matrix

**Input:** Data matrix X (N samples, d features)
**Output:** Principal components (top k eigenvectors)

### Classical Approach

**Methods:**
- **Eigenvalue decomposition:** O(d³) for d×d covariance matrix
- **SVD:** O(min(Nd², N²d)) for N×d data matrix
- **Iterative methods:** Power iteration, Lanczos

**Complexity:** O(d³) or O(Nd²) depending on method

### Quantum Approach: Quantum Phase Estimation

**Algorithm:** [Quantum Phase Estimation](../algorithms/03-qpe.md) on covariance matrix

**How it works:**
1. Encode covariance matrix as quantum operator
2. Prepare quantum state (data superposition)
3. Apply QPE to extract eigenvalues
4. Measure to get principal components

**Circuit Structure:**
```
QPCA circuit:

State preparation:
|0⟩ ─┤ρ├─ (encode data as density matrix ρ)

QPE on covariance matrix C:
Clock: |0⟩^t ─┤H^t├─●─────────┤QFT†├─┤M├─
                   │          └────┘ └─┘
State: |ρ⟩ ────────●──────────────────────

Extracts eigenvalues (principal component magnitudes)

Eigenvector extraction:
Use amplitude estimation to get components
```

### Complexity Analysis

| Aspect | Classical PCA | Quantum PCA | Advantage |
|--------|---------------|-------------|-----------|
| **Time** | O(d³) or O(Nd²) | O(log(Nd) poly(κ)) | Exponential |
| **1000 features** | O(10⁹) ops | O(10³) ops | 10⁶× faster |
| **Output** | All components | Quantum state | Cannot read all |

### Resource Reduction

**Classical Resources:**
- Eigenvalue decomposition: O(d³) operations
- Large datasets: slow for high-dimensional data

**Quantum Resources:**
- log(Nd) qubits for N samples, d features
- Polylog(Nd) operations
- Exponential speedup in data size

**Advantage:** Exponential speedup (with caveats on output)

### Assumptions

1. **Efficient state preparation:** Can prepare data state efficiently
2. **Sparse covariance:** Matrix must be sparse
3. **Well-conditioned:** Condition number κ not too large
4. **Quantum output:** Cannot extract all components efficiently
5. **Fault tolerance:** Deep QPE circuits need error correction

### Current Status

- Demonstrated: Toy datasets (small matrices)
- Challenge: State preparation, extracting useful information
- Opportunity: High-dimensional data analysis

---

## Use Case 4: Quantum Clustering

**Maturity:** 🟡 Likely Advantage | 🔵 NISQ-Ready

### Problem Statement

**Goal:** Group similar data points into clusters

**Input:** N data points with d features
**Output:** Cluster assignments

### Classical Approach

**Methods:**
- **K-means:** O(N×k×d×iterations)
- **Hierarchical:** O(N²log N)
- **Spectral clustering:** O(N³) for eigenvalue decomposition

**Complexity:** Polynomial in data size

### Quantum Approach: Quantum K-Means

**Algorithm:** Quantum distance estimation + classical clustering

**How it works:**
1. Encode data points as quantum states
2. Use quantum circuits to compute distances
3. Apply quantum amplitude estimation for centroids
4. Update clusters classically

**Circuit Structure:**
```
Quantum distance estimation:

Prepare states:
|x⟩ = Σᵢ xᵢ|i⟩ (data point)
|c⟩ = Σᵢ cᵢ|i⟩ (centroid)

SWAP test for distance:
Ancilla: |0⟩ ─┤H├─●─────┤H├─┤M├─
               │         └──┘ └─┘
Data: |x⟩ ─────┤SWAP├──────────
               │     │
Centroid: |c⟩ ─┤     ├──────────

Measurement gives |⟨x|c⟩|² (similarity)
Distance = 1 - |⟨x|c⟩|²

Quantum centroid update:
Use amplitude estimation to compute mean
```

### Complexity Analysis

| Aspect | Classical K-Means | Quantum K-Means | Advantage |
|--------|-------------------|-----------------|-----------|
| **Distance computation** | O(d) | O(log d) | Exponential in features |
| **Iterations** | Same | Same | No change |
| **Overall** | O(Nkd×I) | O(Nk log d×I) | Speedup in d |

### Resource Reduction

**Classical Resources:**
- Distance computation: O(d) per pair
- High-dimensional data: expensive

**Quantum Resources:**
- log(d) qubits for d features
- Quantum distance estimation
- Speedup in feature dimension

**Advantage:** Exponential in feature dimension (heuristic)

### Assumptions

1. **Efficient encoding:** Data encodable as quantum states
2. **Many features:** Advantage for high-dimensional data
3. **Measurement overhead:** Need many shots for distances

### Current Status

- Demonstrated: Small datasets (100s of points)
- Challenge: State preparation overhead
- Opportunity: High-dimensional clustering, large datasets

---

## Use Case 5: Quantum Generative Models

**Maturity:** 🟡 Likely Advantage | 🔵 NISQ-Ready

### Problem Statement

**Goal:** Learn probability distribution from data and generate new samples

**Input:** Training data from distribution P(x)
**Output:** Quantum circuit that generates samples from P(x)

### Classical Approach

**Methods:**
- **Generative Adversarial Networks (GANs):** Neural network competition
- **Variational Autoencoders (VAEs):** Encoder-decoder with latent space
- **Normalizing flows:** Invertible transformations

**Complexity:** Training requires many iterations and large networks

### Quantum Approach: Quantum GANs / Born Machines

**Algorithm:** Variational quantum circuits for generation

**How it works:**
1. Design quantum generator circuit G(θ)
2. Prepare quantum state |ψ(θ)⟩ = G(θ)|0⟩
3. Measure to get samples
4. Optimize θ to match training distribution

**Circuit Structure:**
```
Quantum generator:

|0⟩ ─┤RY(θ₀)├─┤RZ(θ₁)├─●─────┤RY(θ₆)├─┤M├─
                        │     └───────┘ └─┘
|0⟩ ─┤RY(θ₂)├─┤RZ(θ₃)├─●─────┤RY(θ₇)├─┤M├─
                              └───────┘ └─┘
|0⟩ ─┤RY(θ₄)├─┤RZ(θ₅)├───────┤RY(θ₈)├─┤M├─
                              └───────┘ └─┘

Measurement gives samples from P(x|θ)

Training:
Minimize distance between P(x|θ) and P_data(x)
Use maximum likelihood or adversarial training
```

### Complexity Analysis

| Aspect | Classical GAN | Quantum GAN | Advantage |
|--------|---------------|-------------|-----------|
| **Model capacity** | Polynomial | Exponential (2^n) | More expressive |
| **Parameters** | Millions | O(n×L) | Fewer parameters |
| **Training** | Many iterations | Many iterations | Comparable |

### Resource Reduction

**Classical Resources:**
- Large networks: millions of parameters
- Training: expensive, unstable

**Quantum Resources:**
- Fewer parameters: O(n×L)
- Exponential model capacity
- Potential for more efficient models

**Advantage:** Exponential expressivity (heuristic)

### Assumptions

1. **Trainability:** No barren plateaus
2. **Measurement efficiency:** Need many samples for training
3. **Problem structure:** Quantum advantage for specific distributions

### Current Status

- Demonstrated: Simple distributions (Gaussian, bars and stripes)
- Challenge: Training stability, scaling
- Opportunity: Quantum data generation, simulation

---

## Summary: Machine Learning Applications

| Use Case | Algorithm | Maturity | Key Advantage |
|----------|-----------|----------|---------------|
| **QSVM** | Quantum Kernels | 🟡 NISQ | Exponential feature space |
| **QNN** | Variational Circuits | 🟡 NISQ | Exponential expressivity |
| **QPCA** | QPE | 🟢 | Exponential speedup in data size |
| **Clustering** | Quantum Distance | 🟡 NISQ | Speedup in feature dimension |
| **Generative Models** | Quantum GANs | 🟡 NISQ | Exponential model capacity |

### Cross-Cutting Challenges

1. **Barren plateaus:** Gradients vanish in deep quantum circuits
2. **State preparation:** Loading classical data into quantum states
3. **Measurement overhead:** Need many shots for training
4. **Proving advantage:** Hard to show quantum advantage for real problems
5. **Hybrid approaches:** Combine quantum and classical methods

### When Quantum Helps

**Potential advantages:**
- High-dimensional data (exponential feature space)
- Complex patterns (exponential expressivity)
- Quantum data (native quantum processing)

**Limitations:**
- No proven universal advantage for ML
- Problem-dependent, instance-specific
- Classical ML improving rapidly

### Timeline to Impact

- **Near-term (1-3 years):** NISQ experiments, proof-of-concept
- **Mid-term (3-7 years):** Quantum advantage for specific problems
- **Long-term (7-15 years):** Practical quantum ML applications

## References

1. Biamonte et al. (2017). "Quantum machine learning"
2. Schuld & Petruccione (2018). "Supervised Learning with Quantum Computers"
3. Havlíček et al. (2019). "Supervised learning with quantum-enhanced feature spaces"
4. Lloyd et al. (2014). "Quantum principal component analysis"
5. McClean et al. (2018). "Barren plateaus in quantum neural network training landscapes"
