# HQH-539-RTL

Public Kerckhoffs-facing target for SystemVerilog of the HQH-539 ternary-map cores.

## Status (2026-07-31)

**This repository is a stub.** It currently contains this README only.  
Full RTL, testbenches, and Vivado projects live in:

**[ArvinHampton/539-Labs-repo](https://github.com/ArvinHampton/539-Labs-repo)** → `rtl/`, `vivado/`, `test_vectors/`, `python/`.

Python goldens and KATs also appear under Master:

**[docs/hqh539-verification](https://github.com/ArvinHampton/539-Labs-Master/tree/main/docs/hqh539-verification)**

Until RTL sources are copied or mirrored here, treat **539-Labs-repo** as the implementation source for hardware.

---

## Intended contents (when populated)

- `rtl/div3_*.sv` — pipelined division by 3
- `rtl/hqh539_t3core_canonical.sv` — Canonical T3 (production map)
- `rtl/hqh539_t3core_t4121.sv` — historical experimental variant (set aside for crypto)
- Testbenches and KAT vectors
- Timing notes

## Maps

**Canonical T3 (production):**

```
T3(n) =
  n // 3            if n ≡ 0 (mod 3)
  (4*n + 2) // 3    if n ≡ 1 (mod 3)
  (2*n + 1) // 3    if n ≡ 2 (mod 3)
```

T4121 is retained only as historical hardware exploration (weaker observed crypto hardness).

## Category A / Category B

- **Category A:** local map definitions; measured synth/timing metrics; constant-time RTL structure; SHA3-512 front-end properties.
- **Category B:** framework hardness, free-map “exactly 539 steps”, G4 clock, full HQCC global claims.

Hardness language only:

> Computationally infeasible to break with known classical and quantum methods, pending independent peer review of the full S²-11DM²ET-X security reduction.

## License

Copyright © 539 Labs LLC / Arvin B. Hampton.  
Released for public inspection when sources are published here.  
Contact: arvin@539labs.org

## Option A (Canonical product core)

Primary map is **Canonical T3**. T4121 is historical.

- `rtl/hqh539_t3core.sv` — Canonical  
- `rtl/hqh539_t3core_t4121.sv` — historical  
- `test_vectors_canonical/` — product Phase-2 KATs  
