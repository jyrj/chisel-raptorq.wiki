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
