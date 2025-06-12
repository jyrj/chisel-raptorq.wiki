# Home

Welcome to the `RAPTOR-FEC-GEN` project wiki!

`RAPTOR-FEC-GEN` is a hardware generator, written in **Chisel**, for a streaming-ready, RaptorQ-compatible Forward Error Correction (FEC) encoder and decoder. The primary goal of this project is to create a flexible and configurable IP block to harden real-time video links against packet loss over IP networks.

This project implements a proof-of-concept of the `RS(255,223)+LT` pre-coding stage of a RaptorQ system. It is designed to be highly parameterized, allowing designers to generate hardware for different FEC configurations based on their specific needs.

This wiki provides detailed information on the project's original proposal, architecture, implementation, verification strategy, and future development roadmap.

## Key Features

- **Parameterized Generator:** Easily configure parameters like the number of source symbols (`sourceK`), symbol width, and the number of repair symbols to generate different hardware instances.
- **Streaming Architecture:** The core modules use a `Decoupled` streaming interface, making them suitable for real-time, high-throughput applications.
- **Complete RS+LT Pipeline:** The project includes a fully implemented Reed-Solomon (RS) pre-coding stage and a Luby Transform (LT) fountain code stage.
- **Thoroughly Verified:** The entire project is verified using `ChiselTest` with a comprehensive test suite.

---
