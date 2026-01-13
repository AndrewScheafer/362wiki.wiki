# Developer Setup
**Owner:** ML Hardware Assessment | **Last Updated:** 2026-01-12

*Page needs updated as much progress has been made here (01-12)*

## First Steps (Getting Started)
Before the NDA codebase is available, all developers must complete these initialization tasks:
1.  **Remote Access:** Set up SSH remote login to the TI AM69 board.
2.  **Basic Compilation:** Compile and execute a non-ML "Hello World" C program on the board.
3.  **Test Run:** Run existing TI machine learning models (from the TI Edge AI Model Zoo) to verify hardware status.

## Porting Workflow
* **Conversion:** We need a scriptable API for repeatability when converting models to the TI platform.
* **Validation:** Verify that `Input Image (100x200 greyscale) -> Algorithm -> Output Result` works.

## Resources
* [Edge AI Model Zoo (GitHub)](https://github.com/TexasInstruments/edgeai-tensorlab/tree/main/edgeai-modelzoo)