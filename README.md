# HQH-539-RTL

Public SystemVerilog implementation of the HQH-539 resonant hash core.

This repository publishes the algorithmic and silicon-ready design in accordance with **Kerckhoffs's principle**: a cryptosystem must remain secure even when the entire design is public. Security rests on the hardness of the underlying problem (the resonant path / fixed 539-step ternary structure under the stated constraints), not on secrecy of the code or the map.

## Status

This is the public design repository. The core RTL, testbenches, timing reports, and reference materials are intended for open inspection and independent cryptanalysis.

## Planned contents

- `rtl/` — production SystemVerilog
  - `hqh539_t3core.sv` (17-cycle T4121 core)
  - `div3_1024_pipelined.sv`
  - `hqh539_t3core_top.sv`
  - `hqh539_full_pipeline.sv`
  - supporting modules and testbenches
- Timing and utilization reports from Vivado (M2 / M4 post-route results, including WNS +0.162 ns)
- Python reference model and Known Answer Tests
- Formal specification notes and Category A / Category B claim labeling

## Security framing

Claims derived from the S²-11DM²ET-X framework that have not received independent peer review remain labeled as proprietary framework claims (Category B). Claims reducible to standard cryptographic assumptions (e.g., the SHA3-512 component) are Category A.

All security statements for the HQH-539 layer itself are framed as: computationally infeasible with known classical and quantum methods, pending independent cryptanalysis and peer review.

## Related repositories

- Private engineering workspace (process, deploy, TDP, NDA materials): ArvinHampton/539-Labs-repo
- Public engine demos and product-facing materials under the same account

## License

Copyright © 539 Labs LLC / Arvin B. Hampton.

The design published in this repository is released for public inspection, verification, and cryptanalysis. Operational secrets, deploy credentials, and NDA-gated packages remain outside this repository.

Contact: arvin@539labs.org

---

Kerckhoffs compliance: the algorithm and the RTL are public. The key (or the hard problem) is what must remain secret.
