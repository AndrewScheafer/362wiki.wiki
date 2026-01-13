# Decision Log (ADRs)
**Owner:** ML Hardware Assessment | **Last Updated:** 2026-01-12

## ADR-001: Switching from AMD Kria KV260 to TI AM69
* **Date:** 2025-10-25
* **Context:** Previous teams used the AMD Kria KV260 (FPGA-based DPU). We need to improve inference speed and integration.
* **Decision:** Port all code to the TI AM69 Evaluation Board.
* **Rationale:** The TI AM69 has specialized Deep Learning Accelerators (Matrix Multiplication Accelerators) and 8x Cortex-A72 cores, offering significantly higher TOPS (up to 32) compared to the Kria's 1-4 TOPS.
* **Consequences:** We must rewrite the interface to use TI Edge AI libraries instead of Vitis AI. We risk hardware compatibility issues during the port.