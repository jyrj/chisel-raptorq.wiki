This section details the internal architecture of the `RAPTOR-FEC-GEN` modules.

## Parameterization

The generator's flexibility comes from the `RaptorFECParameters` case class. All core modules, like `RSEncoder` and `LTDecoder`, are instantiated with a `RaptorFECParameters` object, which defines their geometry and behavior.

> This approach is demonstrated in `ParametersTest.scala`, which shows how both default and custom configurations can be created and how `require` statements enforce valid parameter combinations.

## GF(256) Multiplier

The core of the Reed-Solomon codec is the `GF256Multiplier` module.

- Performs multiplication in GF(2^8) using the primitive polynomial `0x11D` (RFC 6330).
- Implements a combinational Russian-peasant algorithm with chained `xtime` operations.
- No lookup tables (ROMs), ensuring portability.
- Verified against known-answer tests and a Scala reference model in `G256MultiplierTest.scala`.

## Reed-Solomon Encoder (`RSEncoder`)

A streaming module that calculates and appends parity symbols:

- FSM states: `sIdle`, `sPassThruSource`, and `sOutputParity`.
- In `sPassThruSource`, source symbols are streamed through while parity is updated.
- Parity is calculated using a chain of `GF256Multiplier`s.
- In `sOutputParity`, the parity symbols are output in reverse order.
- Fully verified in `RSEncoderTest.scala`.

## Reed-Solomon Decoder (`RSDecoder`)

Implements the pipeline for identifying and correcting errors:

- **Syndrome Calculation:** Detects errors as symbols are received.
- **Berlekamp-Massey:** Computes error locator polynomial σ; final degree `L` = error count.
- **Chien Search:** Locates roots of σ (error positions) by evaluating at α⁻⁰ to α⁻²⁵⁴.
- Verified with `RSDecoderTest.scala` for multiple error conditions.

## LT Encoder & Decoder

### LTEncoder

- Takes a block of `sourceK` symbols and produces repair symbols.
- Uses PRNG and RFC 6330 helpers to determine source-symbol connections.
- Streams out XOR’d repair symbol with associated `symbolInfo`.

### LTDecoder

- Builds a decoding matrix from received source + repair symbols.
- Belief Propagation Algorithm:
    1. Identify received symbol connected to 1 unknown source symbol.
    2. Solve it and propagate.
    3. Repeat until complete or stuck.
- Verified in `LTDecoderTest.scala`.
