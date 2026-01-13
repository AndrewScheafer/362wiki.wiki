# Requirements & Scope
**Owner:** ML Hardware Assessment | **Last Updated:** 2025-10-25

## Functional Requirements
### Video Pre-Processor (VPP)
* Input: mp4 file containing images of a person.
* Output: Greyscale image containing just the eye.
* Rate: Process images at [NDA protected] per second.

### Eye Box Detection (EBD)
* Input: Greyscale image and x/y size parameters.
* Output: Greyscale image of the eye of the size given by coordinates.
* Performance: Run at same speed as overall system ([NDA protected] FPS).

### Machine Learning Algorithms (MLA)
* **Engine:** TensorFlow Lite or ONNX frameworks using TIDL (Texas Instruments Deep Learning) and Edge AI libraries.
* **Accuracy:** MLA 1, 2, 3, and 4 shall all run at the same or better [NDA protected] accuracy as the prior platform.

### Operating System & Overlay
* OS must be optimized to achieve [NDA protected] inferences per second.
* Application must overlay results of all 4 algorithms onto the input image and display to the user.

## Project Risks
* **Hardware Compatibility:** Transitioning from AMD Kria to TI AM69 may cause algorithm compatibility issues, impacting performance metrics.
* **NDA Delays:** Late access to source code/docs may delay research. *Mitigation: Work on "First Steps" (SSH, compiling basic C, running generic TI models).*