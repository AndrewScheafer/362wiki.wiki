# System Design
**Owner:** ML Hardware Assessment | **Last Updated:** 2025-10-25

## Architecture Overview
The system runs on the **TI AM69 Evaluation Board** (Heterogeneous SoC).


**Parallel Processing Strategy:**
* **General Logic:** 8x ARM Cortex-A72 cores (OS and Application Logic).
* **Inference:** Matrix Multiplication Accelerator (MMA) (High-throughput ML).
* **Optimization:** Use CPU affinity to "pin" processes (like VPP) to dedicated A72 cores to prevent scheduler migration and ensure cache efficiency. 100% of ML models should be offloaded to the MMA.

## Hardware Comparison
| Feature | AMD Kria KV260 (Old) | TI AM69 (New) |
| :--- | :--- | :--- |
| **Core SoC** | Zynq™ UltraScale+™ MPSoC | TI AM69 Processor (Heterogeneous SoC) |
| **App Cores** | Quad-core Arm® Cortex®-A53 | Up to 8x Arm® Cortex®-A72 @ 2.0GHz |
| **AI Hardware** | DPU in FPGA fabric | Up to 4x C7x DSP + MMAv2 Accelerators |
| **Performance** | 1-4 TOPS | Up to 32 TOPS |
| **SDK** | Vitis™ AI | TI Processor SDK with Edge AI Tools |

## Domain Model & Data Flow


1.  **Video-In:** Takes mp4 video from memory.
2.  **Face Extraction:** Identifies and extracts sub-image of a face.
3.  **Eye Box Detector (EBD):** Takes face image -> outputs eye sub-image.
4.  **ML Algorithms:** 4 distinct algorithms process the eye image using the MMA.
5.  **Overlay/Output:** Results overlaid onto original frame and output as video feed.

## Resources
* [Edge AI for AM69A Documentation](https://software-dl.ti.com/jacinto7/esd/processor-sdk-linux-am69a/11_00_00/exports/edgeai-docs/common/sdk_overview.html)
* [TI AMD69x Datasheet](https://www.ti.com/lit/ds/symlink/am69a.pdf?ts=1761404081099&ref_url=https%253A%252F%252Fwww.ti.com%252Fproduct%252FAM69A)