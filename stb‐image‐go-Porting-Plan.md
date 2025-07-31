# Deep Dive: `stb-image-go` Architecture & Porting Plan

This document outlines the planned architecture for the pure-Go port of `stb_image.h` and serves as a guide for contributors. Unlike the other deep dives, this page describes what we **will build**.

---

### 1. Current State: The Dispatcher Skeleton

The current implementation in the `main` branch is a basic dispatcher, not a decoder. Its sole purpose is to provide a structure for us to incrementally add pure-Go decoders.

* The `Load` function calls a private `decode` function.
* The `decode` function inspects the first few "magic bytes" of the data slice to identify the image format.
* Currently, it only identifies JPEG (`0xFF 0xD8`) and routes the data to a `decodeJPEG` stub.
* All other formats are passed to Go's standard library `image.Decode` as a temporary fallback.

---

### 2. The Porting Plan: A Pure-Go `stb_image.h`

The primary goal is to replace the fallback to the standard library with our own pure-Go decoders, mirroring the logic in `stb_image.h`.

#### Phase 1: JPEG Decoder (`decodeJPEG`)

This is the top priority. Porting the JPEG decoder involves several major sub-tasks:

1.  **Marker Parsing**: Scan the byte stream for JPEG markers (e.g., `SOI`, `EOI`, `DHT`, `DQT`, `SOF0`, `SOS`).
2.  **Huffman Decoding**: Build the Huffman tables from the `DHT` marker and use them to decode the entropy-coded image data from the `SOS` section.
3.  **Dequantization**: Use the quantization tables from the `DQT` marker to de-quantize the decoded data.
4.  **Inverse Discrete Cosine Transform (IDCT)**: Implement the IDCT algorithm to transform the frequency-domain data back into spatial-domain data.
5.  **Color Space Conversion**: Convert the final pixel data from YCbCr color space to RGB.

#### Phase 2: PNG Decoder (`decodePNG`)

After JPEG is complete, we will add a pure-Go PNG decoder.

1.  **DEFLATE Decompression**: The core image data is compressed with DEFLATE. We can leverage Go's standard `compress/flate` library for this.
2.  **Filter Un-doing**: PNG uses predictive filters to improve compression. We must implement the logic to reverse the five filter types (None, Sub, Up, Average, Paeth) on a per-scanline basis.

#### The `LoadRaw` Function

The ultimate output of these new decoders will be a raw `[]uint8` pixel buffer, which will be returned by the `LoadRaw` function, fulfilling a key project goal.

---

### 3. How to Contribute

This is a large undertaking perfect for community contributions. You can help by:
* Picking a single sub-task (e.g., "Implement the IDCT function" or "Write the Huffman table generation logic").
* Submitting a PR with a well-tested, focused implementation.
* Leaving a comment on the main tracking issue to claim a piece of the work.