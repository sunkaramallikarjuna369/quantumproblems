# Quantum Computing Use Cases Across All Domains

A comprehensive guide to quantum computing applications across healthcare, finance, aviation, logistics, cryptography, machine learning, chemistry, energy, and telecommunications. This repository focuses on problems where quantum computing provides significant advantages over classical approaches.

## Overview

This guide explains:
- **What problems** quantum computers can solve better than classical computers
- **Why quantum helps** - the algorithmic advantage and resource reduction
- **How it works** - algorithm descriptions and circuit diagrams
- **When to use it** - maturity level and practical considerations

## Navigation

### Getting Started
- [Quantum Computing Primer](docs/00-primer.md) - Understanding qubits, gates, and circuits

### Core Algorithms
1. [Shor's Algorithm](docs/algorithms/01-shor.md) - Integer factorization
2. [Grover's Algorithm](docs/algorithms/02-grover.md) - Unstructured search
3. [Quantum Phase Estimation (QPE)](docs/algorithms/03-qpe.md) - Eigenvalue estimation
4. [Variational Quantum Eigensolver (VQE)](docs/algorithms/04-vqe.md) - Ground state energy
5. [Quantum Approximate Optimization Algorithm (QAOA)](docs/algorithms/05-qaoa.md) - Combinatorial optimization
6. [Quantum Amplitude Estimation (QAE)](docs/algorithms/06-qae.md) - Monte Carlo speedup
7. [Harrow-Hassidim-Lloyd (HHL)](docs/algorithms/07-hhl.md) - Linear systems
8. [Quantum Walks](docs/algorithms/08-quantum-walks.md) - Graph algorithms
9. [Variational Quantum Linear Solver (VQLS)](docs/algorithms/09-vqls.md) - Linear systems (NISQ)

### Domain Applications

#### Industry Sectors
- [Healthcare](docs/domains/healthcare.md) - Drug discovery, protein folding, medical imaging, genomics
- [Finance](docs/domains/finance.md) - Portfolio optimization, risk analysis, option pricing, fraud detection
- [Aviation](docs/domains/aviation.md) - Route optimization, scheduling, aerodynamics simulation
- [Logistics](docs/domains/logistics.md) - Supply chain, vehicle routing, warehouse optimization
- [Energy](docs/domains/energy.md) - Grid optimization, battery design, renewable integration
- [Telecommunications](docs/domains/telecommunications.md) - Network routing, capacity planning

#### Technology Domains
- [Cryptography](docs/domains/cryptography.md) - Breaking RSA/ECC, quantum-safe crypto, QKD
- [Machine Learning & AI](docs/domains/machine-learning.md) - Quantum kernels, QNNs, classification
- [Chemistry & Materials](docs/domains/chemistry-materials.md) - Molecular simulation, catalysis, materials design

## Quick Reference: Algorithm × Domain Matrix

| Domain | Shor | Grover | QPE | VQE | QAOA | QAE | HHL | Q-Walks |
|--------|------|--------|-----|-----|------|-----|-----|---------|
| **Healthcare** | | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | |
| **Finance** | | ✓ | | | ✓ | ✓ | ✓ | |
| **Aviation** | | ✓ | | | ✓ | ✓ | ✓ | ✓ |
| **Logistics** | | ✓ | | | ✓ | | | ✓ |
| **Cryptography** | ✓ | ✓ | | | | | | |
| **ML/AI** | | ✓ | ✓ | ✓ | | ✓ | | |
| **Chemistry** | | | ✓ | ✓ | | | | |
| **Energy** | | | | ✓ | ✓ | | ✓ | |
| **Telecom** | | ✓ | | | ✓ | ✓ | | ✓ |

## Understanding Quantum Advantage

### Types of Quantum Advantage

1. **Proven Exponential Speedup**
   - Shor's Algorithm: Factoring (exponential → polynomial)
   - Quantum Simulation: Chemistry/materials (exponential → polynomial)
   - Complexity: Classical requires exponential resources, quantum requires polynomial

2. **Proven Polynomial Speedup**
   - Grover's Search: O(√N) vs O(N)
   - Quantum Amplitude Estimation: O(1/ε) vs O(1/ε²)
   - Complexity: Quadratic improvement in query/sample complexity

3. **Heuristic/Likely Advantage**
   - QAOA for optimization: Instance-dependent, no general proof
   - VQE for chemistry: Practical advantage for specific molecules
   - Quantum ML: Potential exponential feature space, evidence mixed

### Resource Comparison

**Classical Computing Resources:**
- Time complexity (operations)
- Space complexity (memory)
- Sample complexity (Monte Carlo)
- Energy consumption

**Quantum Computing Advantages:**
- Superposition: Process multiple states simultaneously
- Entanglement: Correlate information across qubits
- Interference: Amplify correct answers, cancel wrong ones
- Parallelism: Exponential state space with linear qubits

## Maturity Levels

Each use case is tagged with its current maturity:

- 🟢 **Proven Advantage**: Theoretical proof of quantum speedup
- 🟡 **Likely Advantage**: Strong evidence, heuristic algorithms
- 🔵 **NISQ-Ready**: Runnable on current noisy quantum hardware
- 🟣 **Fault-Tolerant Required**: Needs error-corrected quantum computers
- 🟠 **Research Stage**: Active research, not yet practical

## Key Assumptions

Quantum algorithms often require specific conditions:

1. **Oracle Access**: Efficient quantum circuits for problem-specific operations
2. **State Preparation**: Efficient loading of classical data into quantum states
3. **Sparsity**: Sparse matrices/graphs for linear system solvers
4. **Condition Number**: Well-conditioned problems for HHL
5. **Error Correction**: Fault-tolerant qubits for deep circuits
6. **Connectivity**: Qubit topology matching problem structure

## How to Use This Guide

1. **Start with the Primer** if you're new to quantum computing
2. **Browse by Domain** if you have a specific industry application
3. **Browse by Algorithm** if you want to understand quantum techniques
4. **Check Maturity Levels** to assess practical readiness
5. **Review Assumptions** to understand when quantum helps

## Contributing

This is an educational resource. Each use case includes:
- Problem statement and classical baseline
- Quantum algorithm description
- Circuit diagram (ASCII-based for compatibility)
- Complexity analysis showing quantum advantage
- Assumptions and constraints
- Maturity assessment
- References to research papers

## References

Key surveys and resources:
- Nielsen & Chuang, "Quantum Computation and Quantum Information"
- Montanaro, "Quantum algorithms: an overview" (2016)
- Cao et al., "Quantum Chemistry in the Age of Quantum Computing" (2019)
- Biamonte et al., "Quantum machine learning" (2017)
- Preskill, "Quantum Computing in the NISQ era and beyond" (2018)

---

**Note**: This guide focuses on algorithmic descriptions and circuit diagrams without implementation code. The goal is to understand HOW quantum computing provides advantages and WHEN to apply it, not to provide production-ready code.
