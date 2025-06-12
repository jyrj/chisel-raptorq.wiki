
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

# Project Proposal

This page outlines the original project proposal for `RAPTOR-FEC-GEN` as submitted for the CSE228A course.

## 1. Generator Function (What & Why)

> RAPTOR-FEC-GEN is a Chisel generator that emits a streaming-ready RaptorQ-compatible encoder and decoder for real-time video over lossy IP networks.  
> The core idea is to leverage fountain codes, which can generate a virtually unlimited number of repair symbols, allowing a receiver to reconstruct a frame once it has received any combination of *k*+ε symbols (source or repair).  
> By embedding this FEC generator before the packetizer (e.g., RTP/MPEG-TS), it's possible to harden high-resolution video streams against packet loss without the overhead of traditional block codes or software-based solutions.

## 2. Proposed Parameters & Integration

> The generator was envisioned to be highly configurable across several axes:

| Category                  | Parameter        | Proposed Range/Value              | Description                              |
|---------------------------|------------------|-----------------------------------|------------------------------------------|
| **Codec Geometry**        | `sourceK`        | 4–4096                            | Source symbols per block                 |
|                           | `repairCap`      | 0–65535                           | Max repair symbols                       |
|                           | `symbolBits`     | 8, 10, 12                         | Width of each symbol in bits             |
| **Throughput/Micro-arch** | `streamWidth`    | 1, 2, 4, 8                        | Symbols processed per cycle              |
|                           | `pipelineStages` | 0–3                               | Extra pipeline registers for timing      |
|                           | `implOpt`        | Area-Balanced-Speed               | Trade-off optimizations                  |
| **Reliability & Modes**   | `crcCheck`       | on/off                            | Append/verify CRC-32                     |
|                           | `eccInternal`    | on/off                            | SECDED on internal SRAMs                 |
| **Integration**           | `Standalone`     | -                                 | AXI-Stream Ready/Valid interface         |
|                           | `SoC IP Block`   | -                                 | MMIO + DMA to DRAM                       |

## 3. Initial Model (Bootstrap MVP)

> The first development phase, or "Bootstrap Model," focused on implementing the foundational `RS(255,223)+LT` codec with 8-bit symbols, as specified in RFC 6330. The key deliverables for this stage were:

- A single-lane (`streamWidth=1`) combinational GF(256) multiplier.
- Verification against a C-based reference implementation (OpenRQ) using `ChiselTest`.

## 4. Final Goal ("Close-the-Loop" MVP)

> The ultimate goal of the project was to create a closed-loop system that could demonstrate practical FEC capabilities:

1. Encode a block of data.
2. Simulate a **10% erasure** channel.
3. Decode the data and assert perfect recovery.
4. Demonstrate this with a **1 kB H.264 NAL unit**.
5. Have a passing Continuous Integration (CI) build that validates the entire pipeline.

---
