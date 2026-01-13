# Project Overview & Goals
**Owner:** ML Hardware Assessment | **Last Updated:** 2025-10-25

## The Problem
Power wheelchair users can have their capabilities extended through assistive technology. Machine learning models can be run on embedded systems installed on wheelchairs to analyze live video of users’ eyes. This allows the system to understand user needs and monitor occupants for stress-related conditions detected through anomalies.

## Project Scope
The scope of this project is to port existing machine learning algorithms and eye-box detection (EBD) code from an older AMD Kria KV260 board to a new **TI AM69 Evaluation Board**. We must integrate the EBD into the main codebase, evaluate the algorithms against old benchmarks, and optimize for the new hardware.

## Definition of Success
* **Performance:** Achieve a target framerate [NDA protected] higher than the previous platform.
* **Accuracy:** Maintain [NDA protected] accuracy between the two platforms.
* **Integration:** Successfully integrate Face-to-Eye Box Detection pipeline into the ML workflow.
* **Optimization:** Operating system built to optimize accelerator and core usage (offloading ML to MMA).

## Stakeholders
* **Project Partner:** [Industry Partner Name]
* **Users:** Power wheelchair users.

## Non-Goals
* **No Training:** The project shall not include model training. The four models are used as-is.
* **No Runtime Monitor:** We will not implement a runtime monitor to check if input/output is out of bounds.