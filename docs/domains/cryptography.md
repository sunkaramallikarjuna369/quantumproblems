# Quantum Computing in Cryptography

This document covers quantum computing applications in cryptography, including breaking classical encryption, quantum-safe cryptography, and quantum key distribution.

---

## Use Case 1: Breaking RSA Encryption

**Maturity:** 🟢 Proven Advantage | 🟣 Fault-Tolerant Required

### Problem Statement

**Goal:** Factor large composite numbers to break RSA encryption

**Input:** RSA public key N = p × q (product of two primes)
**Output:** Prime factors p and q

### Classical Approach

**Methods:**
- **General Number Field Sieve (GNFS):** Best known classical algorithm
- **Trial division:** Exponential time
- **Pollard's rho:** Subexponential but still slow

**Complexity:** O(exp((64/9)^(1/3) × (log N)^(1/3) × (log log N)^(2/3)))

**Security:**
- 2048-bit RSA: ~10^20 operations (infeasible)
- Security relies on factoring being hard

### Quantum Approach: Shor's Algorithm

**Algorithm:** [Shor's Algorithm](../algorithms/01-shor.md)

**How it works:**
1. Pick random a < N
2. Use quantum period finding to find period r of f(x) = a^x mod N
3. If r is even and a^(r/2) ≠ -1 mod N, compute gcd(a^(r/2) ± 1, N)
4. Extract factors p and q

**Circuit Structure:**
```
Shor's algorithm circuit:

Control register (n qubits):
|0⟩^n ─┤H^n├─────────────────────────┤QFT†├─┤M├─
        └───┘                         └────┘ └─┘
          │                              │
          │  Modular Exponentiation      │
          │  U_f: |x⟩|0⟩ → |x⟩|a^x mod N⟩│
          ▼                              │
Work register (n qubits):
|0⟩^n ────●──────────────────────────────┼─────
          │                              │
          └──────────────────────────────┘

Modular exponentiation:
For each bit k in control:
Control_k ─────●─────
               │
Work ──────┤U^(2^k)├──
           └────────┘
where U^(2^k)|y⟩ = |a^(2^k) × y mod N⟩

Quantum Fourier Transform extracts period r
```

### Complexity Analysis

| Aspect | Classical (GNFS) | Quantum (Shor) | Advantage |
|--------|------------------|----------------|-----------|
| **Time** | O(exp(n^(1/3))) | O(n³ log n) | Exponential |
| **2048-bit RSA** | ~10^20 ops | ~10^12 ops | 10^8× faster |
| **4096-bit RSA** | ~10^25 ops | ~10^13 ops | 10^12× faster |

### Resource Reduction

**Classical Resources:**
- GNFS: exponential time in key size
- 2048-bit RSA: centuries on classical computer

**Quantum Resources:**
- ~4000 logical qubits for 2048-bit RSA
- ~10^12 gate operations
- Requires fault-tolerant quantum computer

**Speedup:** Exponential - breaks RSA completely

### Assumptions

1. **Fault-tolerant qubits:** Need ~10^6 physical qubits with error correction
2. **Gate fidelity:** Error rate < 10^-4 per gate
3. **Coherence time:** Maintain coherence for ~10^12 operations
4. **Classical post-processing:** Still need gcd computations

### Current Status

- Demonstrated: 21 = 3 × 7 (toy example)
- Required: ~10^6 physical qubits for RSA-2048
- Timeline: 10-20 years for practical RSA breaking

### Impact

**Broken Cryptosystems:**
- RSA encryption and signatures
- Diffie-Hellman key exchange
- Elliptic Curve Cryptography (ECC)
- Digital signatures (DSA, ECDSA)

**Response:**
- NIST post-quantum cryptography standardization
- Migration to quantum-resistant algorithms

---

## Use Case 2: Breaking Elliptic Curve Cryptography

**Maturity:** 🟢 Proven Advantage | 🟣 Fault-Tolerant Required

### Problem Statement

**Goal:** Solve discrete logarithm problem on elliptic curves

**Input:** Elliptic curve point Q = kP (k unknown)
**Output:** Secret key k

### Classical Approach

**Methods:**
- **Pollard's rho:** O(√n) for n-bit key
- **Baby-step giant-step:** O(√n) time and space
- **Index calculus:** Doesn't work for elliptic curves

**Complexity:** O(2^(n/2)) for n-bit key

**Security:**
- 256-bit ECC ≈ 3072-bit RSA security
- Smaller keys than RSA for same security

### Quantum Approach: Shor's Algorithm (Modified)

**Algorithm:** Shor's algorithm adapted for discrete log

**How it works:**
1. Encode elliptic curve operations as quantum circuits
2. Use quantum period finding on group structure
3. Extract discrete logarithm k

**Circuit Structure:**
```
Similar to integer factoring, but:
- Work with elliptic curve point addition
- Modular exponentiation → point multiplication
- Period finding on elliptic curve group

Control: |0⟩^n ─┤H^n├─────────────┤QFT†├─┤M├─
                 └───┘             └────┘ └─┘
                   │                  │
Work: |P⟩ ────────●──────────────────┼─────
                  │                  │
                  └──────────────────┘
Controlled point multiplication: |k⟩|P⟩ → |k⟩|kP⟩
```

### Complexity Analysis

| Aspect | Classical | Quantum (Shor) | Advantage |
|--------|-----------|----------------|-----------|
| **Time** | O(2^(n/2)) | O(n³ log n) | Exponential |
| **256-bit ECC** | ~10^38 ops | ~10^11 ops | 10^27× faster |
| **384-bit ECC** | ~10^57 ops | ~10^12 ops | 10^45× faster |

### Resource Reduction

**Classical Resources:**
- Pollard's rho: 2^(n/2) elliptic curve operations
- 256-bit ECC: ~10^38 operations (infeasible)

**Quantum Resources:**
- ~2000 logical qubits for 256-bit ECC
- Polynomial gate operations
- Requires fault-tolerant quantum computer

**Speedup:** Exponential - breaks ECC completely

### Assumptions

1. **Efficient curve arithmetic:** Elliptic curve operations in quantum circuits
2. **Fault tolerance:** Similar requirements to RSA breaking
3. **Point encoding:** Efficient representation of curve points

### Current Status

- Theoretical framework complete
- Requires fault-tolerant quantum computer
- Timeline: Similar to RSA breaking (10-20 years)

### Impact

**Broken Systems:**
- Bitcoin and cryptocurrency signatures
- TLS/SSL with ECDHE
- Modern authentication systems
- IoT device security

---

## Use Case 3: Symmetric Key Search (AES)

**Maturity:** 🟢 Proven Advantage | 🔵 NISQ-Ready (small keys)

### Problem Statement

**Goal:** Find secret key for symmetric encryption (e.g., AES)

**Input:** Plaintext-ciphertext pair (P, C)
**Output:** Key K such that AES_K(P) = C

### Classical Approach

**Methods:**
- **Brute force:** Try all 2^n keys for n-bit key
- **Meet-in-the-middle:** O(2^(n/2)) for some constructions

**Complexity:** O(2^n) for n-bit key

**Security:**
- AES-128: 2^128 keys (secure)
- AES-256: 2^256 keys (very secure)

### Quantum Approach: Grover's Algorithm

**Algorithm:** [Grover's Algorithm](../algorithms/02-grover.md)

**How it works:**
1. Create superposition over all possible keys
2. Define oracle that checks if key decrypts correctly
3. Apply Grover iterations to amplify correct key
4. Measure to find key

**Circuit Structure:**
```
Initialize superposition:
|0⟩^n ─┤H^n├─ (all 2^n keys)

Grover iteration:
     ┌──────────┐  ┌──────────┐
|K⟩ ─┤Oracle_AES├──┤Diffusion├─ (repeat 2^(n/2) times)
     └──────────┘  └──────────┘

Oracle checks: AES_K(P) = C ?
If yes, flip phase

After √(2^n) = 2^(n/2) iterations:
Measure to find correct key K
```

### Complexity Analysis

| Aspect | Classical | Quantum (Grover) | Advantage |
|--------|-----------|------------------|-----------|
| **Time** | O(2^n) | O(2^(n/2)) | Quadratic |
| **AES-128** | 2^128 ops | 2^64 ops | 2^64× faster |
| **AES-256** | 2^256 ops | 2^128 ops | 2^128× faster |

### Resource Reduction

**Classical Resources:**
- Brute force: 2^n key trials
- AES-128: 2^128 ≈ 10^38 trials (infeasible)

**Quantum Resources:**
- n qubits for n-bit key
- 2^(n/2) Grover iterations
- Each iteration: implement AES in quantum circuit

**Speedup:** Quadratic - effectively halves key length

### Assumptions

1. **AES oracle:** Can implement AES encryption in quantum circuit
2. **Circuit depth:** AES circuit must be implementable
3. **Known plaintext:** Need plaintext-ciphertext pair

### Current Status

- Demonstrated: Toy ciphers (4-8 bit keys)
- Challenge: AES circuit is very large (~1000 qubits, deep)
- Impact: Doubles effective key length requirement

### Impact

**Security Response:**
- AES-128 → AES-256 (128-bit quantum security)
- AES-256 → still secure (128-bit quantum security)
- Symmetric crypto less affected than public-key

---

## Use Case 4: Hash Function Collision Finding

**Maturity:** 🟢 Proven Advantage | 🟣 Fault-Tolerant Required

### Problem Statement

**Goal:** Find collision in cryptographic hash function H(x) = H(y) where x ≠ y

**Input:** Hash function H
**Output:** Pair (x, y) such that H(x) = H(y)

### Classical Approach

**Methods:**
- **Birthday attack:** O(2^(n/2)) for n-bit hash
- **Brute force:** O(2^n)

**Complexity:** O(2^(n/2)) using birthday paradox

**Security:**
- SHA-256: 2^128 operations for collision
- SHA-512: 2^256 operations for collision

### Quantum Approach: Grover + Birthday

**Algorithm:** Grover's algorithm with quantum birthday attack

**How it works:**
1. Use Grover to search for collisions
2. Quantum birthday attack: O(2^(n/3)) complexity
3. Find x, y such that H(x) = H(y)

**Circuit Structure:**
```
Quantum collision search:

|0⟩^n ─┤H^n├─┤Grover├─┤M├─
        └───┘ └──────┘ └─┘
        
Oracle marks pairs with same hash value

Complexity: O(2^(n/3)) vs O(2^(n/2)) classical
```

### Complexity Analysis

| Aspect | Classical (Birthday) | Quantum | Advantage |
|--------|---------------------|---------|-----------|
| **Time** | O(2^(n/2)) | O(2^(n/3)) | Cubic root |
| **SHA-256** | 2^128 ops | 2^85 ops | 2^43× faster |
| **SHA-512** | 2^256 ops | 2^170 ops | 2^86× faster |

### Resource Reduction

**Classical Resources:**
- Birthday attack: 2^(n/2) hash evaluations
- SHA-256: 2^128 operations

**Quantum Resources:**
- Quantum walk or Grover-based search
- 2^(n/3) quantum queries
- Cubic root speedup

**Speedup:** Cubic root improvement

### Assumptions

1. **Hash oracle:** Can implement hash function in quantum circuit
2. **Memory:** Quantum RAM for storing hash values
3. **Fault tolerance:** Deep circuits need error correction

### Current Status

- Theoretical framework developed
- Requires fault-tolerant quantum computer
- Impact: Reduces hash security by factor of 3/2

### Impact

**Security Response:**
- SHA-256 → SHA-384 or SHA-512
- Increase hash output length by 50%
- Less severe than public-key crypto impact

---

## Use Case 5: Quantum Key Distribution (QKD)

**Maturity:** 🟢 Proven Advantage | ✅ Available Today

### Problem Statement

**Goal:** Distribute cryptographic keys with information-theoretic security

**Input:** Alice and Bob want shared secret key
**Output:** Secret key K known only to Alice and Bob

### Classical Approach

**Methods:**
- **Diffie-Hellman:** Relies on computational hardness
- **Public-key crypto:** Vulnerable to quantum attacks
- **Pre-shared keys:** Requires secure channel

**Limitations:**
- Computational security (can be broken)
- Vulnerable to future quantum computers
- Man-in-the-middle attacks

### Quantum Approach: BB84 Protocol

**Algorithm:** BB84 Quantum Key Distribution

**How it works:**
1. Alice sends qubits in random bases (rectilinear or diagonal)
2. Bob measures in random bases
3. Alice and Bob compare bases (keep matching measurements)
4. Detect eavesdropping via error rate
5. Extract secret key from matching measurements

**Protocol:**
```
Alice prepares qubits:
Bit 0, Basis +: |0⟩
Bit 0, Basis ×: |+⟩ = (|0⟩+|1⟩)/√2
Bit 1, Basis +: |1⟩
Bit 1, Basis ×: |-⟩ = (|0⟩-|1⟩)/√2

Alice sends: |0⟩ |+⟩ |1⟩ |-⟩ |0⟩ ...
Bob measures: +   ×   +   ×   ×  ...
Bob gets:     0   0   1   1   1  ...

Alice announces bases: + × + × + ...
Bob announces bases:   + × + × × ...
Matching bases:        ✓ ✓ ✓ ✓ ✗ ...

Shared key: 0 0 1 1 (discard non-matching)

Eavesdropping detection:
- Eve's measurement disturbs qubits
- Alice and Bob compare subset of key
- High error rate → eavesdropper present
```

### Complexity Analysis

| Aspect | Classical (DH) | Quantum (QKD) | Advantage |
|--------|----------------|---------------|-----------|
| **Security** | Computational | Information-theoretic | Unconditional |
| **Quantum attack** | Vulnerable (Shor) | Secure | Quantum-safe |
| **Eavesdropping** | Undetectable | Detectable | Physical security |

### Resource Reduction

**Classical Resources:**
- Diffie-Hellman: Vulnerable to quantum attacks
- Pre-shared keys: Requires secure courier

**Quantum Resources:**
- Single photon sources
- Quantum channel (fiber optic)
- Classical channel for basis comparison

**Advantage:** Information-theoretic security, eavesdropping detection

### Assumptions

1. **Authenticated channel:** Need to authenticate classical messages
2. **Single photons:** Ideal sources (practical: weak coherent pulses)
3. **Low noise:** Quantum channel must have low error rate
4. **Distance:** Limited by photon loss (~100 km fiber)

### Current Status

- **Commercially available:** Multiple vendors (ID Quantique, Toshiba, etc.)
- **Deployed:** Government, financial institutions, data centers
- **Satellite QKD:** China's Micius satellite (1000+ km)
- **Networks:** QKD networks in China, Europe, US

### Impact

**Applications:**
- Secure government communications
- Financial transactions
- Data center interconnects
- Future quantum internet

**Limitations:**
- Distance limited (need quantum repeaters)
- Requires dedicated quantum channel
- More expensive than classical crypto

---

## Summary: Cryptography Applications

| Use Case | Algorithm | Maturity | Key Advantage |
|----------|-----------|----------|---------------|
| **Breaking RSA** | Shor | 🟢 | Exponential speedup, breaks RSA |
| **Breaking ECC** | Shor | 🟢 | Exponential speedup, breaks ECC |
| **AES Key Search** | Grover | 🟢 | Quadratic speedup, halves key length |
| **Hash Collisions** | Quantum Walk | 🟢 | Cubic root speedup |
| **QKD** | BB84 | ✅ | Information-theoretic security |

### Cross-Cutting Challenges

1. **Fault tolerance:** Breaking crypto requires error correction
2. **Circuit depth:** Cryptographic functions need deep circuits
3. **Timeline:** 10-20 years for practical attacks
4. **Migration:** Need to deploy post-quantum crypto now

### Post-Quantum Cryptography

**NIST Standardization (2024):**
- **Lattice-based:** CRYSTALS-Kyber (encryption), CRYSTALS-Dilithium (signatures)
- **Hash-based:** SPHINCS+ (signatures)
- **Code-based:** Classic McEliece (encryption)

**Migration Strategy:**
- Deploy quantum-resistant algorithms now
- Hybrid schemes (classical + post-quantum)
- Crypto-agility for future updates

### Timeline to Impact

- **Today:** QKD commercially available
- **Near-term (1-5 years):** Post-quantum crypto deployment
- **Mid-term (10-15 years):** Quantum computers threaten RSA/ECC
- **Long-term (15-20 years):** Quantum-safe infrastructure standard

## References

1. Shor, P. W. (1997). "Polynomial-Time Algorithms for Prime Factorization"
2. Grover, L. K. (1996). "A fast quantum mechanical algorithm for database search"
3. Bennett & Brassard (1984). "Quantum cryptography: Public key distribution and coin tossing"
4. NIST (2024). "Post-Quantum Cryptography Standardization"
5. Mosca, M. (2018). "Cybersecurity in an Era with Quantum Computers"
