# Project Roadmap

This document outlines the development goals for the SafeHeaders-Go project. It's a living document that will evolve as we complete milestones and identify new opportunities.

---

## Short-Term Goals (Current Focus)

These are the top priorities for the next development cycle. Completing these tasks will bring our existing ports to a new level of maturity.

* **Complete `stb-image-go` v1.0 Port**:
    * **Priority**: High
    * **Task**: Replace the current standard library wrapper with a full, pure-Go port of the `stb_image.h` C library.
    * **First Steps**: Implement the JPEG and PNG decoders.
    * **Goal**: Achieve feature-parity for common formats and add support for raw pixel access.

* **Enhance `tinyxml2-go` to v1.0**:
    * **Priority**: Medium
    * **Task**: Add advanced, production-grade features to the now-functional DOM parser.
    * **First Steps**: Implement detailed error reporting with line and column numbers. Add support for XML comments.
    * **Goal**: Make the library a fully compliant and robust XML parsing solution.

---

## Long-Term Vision (The Wishlist)

This is a list of single-header C libraries we plan to port in the future. Contributions for these are highly encouraged.

* [ ] **`stb_truetype.h`**: A pure-Go font rendering engine for generating bitmap font atlases.
* [ ] **`miniz.h`**: A lightweight, high-performance DEFLATE/zlib-compatible compression library.
* [ ] **`linenoise.h`**: A minimal, zero-dependency line editor for command-line tools.
* [ ] **`nuklear.h`**: A true, line-by-line port of the immediate-mode GUI library.

---

## Community & Quality Goals

* **Write "Deep Dive" Articles**: Create detailed technical articles for each mature library in this wiki.
* **Increase Test Coverage**: Aim for >80% test coverage for all stable packages.
* **Publish Tutorials**: Write blog posts or create example repositories showing how to use our libraries in real-world applications.