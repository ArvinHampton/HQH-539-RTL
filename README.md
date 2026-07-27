# HQH-539-RTL

Public SystemVerilog design of the HQH-539 ternary-map core, published under Kerckhoffs's principle for open inspection and independent cryptanalysis.

Security rests on the hardness of the underlying problem, not on secrecy of the algorithm or the implementation.

## Maps

**Canonical T3 (primary – matches the production HQH-539 cryptographic primitive and Python golden model)**

```
T3(n) =
  n // 3            if n ≡ 0 (mod 3)
  (4*n + 2) // 3    if n ≡ 1 (mod 3)
  (2*n + 1) // 3    if n ≡ 2 (mod 3)
```

**T4121 experimental variant (prior hardware exploration that achieved post-route timing closure)**

Identical for residues 0 and 2; residue 1 uses 4q + 1.

The production HQH-539 construction applies the Canonical map for a fixed total of 539 steps (structured as 18 + 521) inside a SHA3-512 seed/finalize wrapper.

## Repository contents (initial population)

- rtl/div3_1024_pipelined.sv – map-agnostic pipelined 1024-bit division by 3
- rtl/hqh539_t3core_canonical.sv – Canonical T3 core (primary)
- rtl/hqh539_t3core_t4121.sv – T4121 experimental core
- Python reference (Canonical)
- Selected testbenches and Known Answer Test vectors
- Timing notes for the T4121 experimental core (M4 post-route WNS +0.162 ns @ 100 MHz target, 17 cycles/step)

## Category A versus Category B

Category A (concrete, checkable):
- The local map definitions and integrality under integer arithmetic
- Measured hardware metrics of the published cores
- Constant-time properties of the RTL
- The SHA3-512 components of the surrounding construction

Category B (framework-internal, pending independent peer review):
- Claims that the unrestricted raw T3 map terminates in exactly 539 steps
- Holographic enforcement, 61 ω-punctures, brane-leakage clock G4, or the full S²-11DM²ET-X unification interpretation

All security statements for the HQH-539 layer itself are framed as: computationally infeasible with known classical and quantum methods, pending independent cryptanalysis and peer review.

## License

Copyright © 539 Labs LLC / Arvin B. Hampton.

Released for public inspection, verification, and cryptanalysis. Operational secrets, deploy credentials, and NDA-gated packages remain outside this repository.

Contact: arvin@539labs.org

---

Kerckhoffs compliance: the algorithm and the RTL are public. The key (or the hard problem) is what must remain secret.
