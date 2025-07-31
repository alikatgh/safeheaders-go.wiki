# Contributor's Guide

Welcome! We're thrilled you're interested in contributing to SafeHeaders-Go. This guide outlines our project philosophy and the steps to contribute code.

### Our Philosophy

Our goal is to create a collection of high-quality, pure-Go ports of popular single-header C libraries. We are guided by these core principles:

* **Zero-CGO, Total Safety**: All ports must be written in pure, idiomatic Go. We do not use CGO. This ensures memory safety and easy cross-compilation.
* **Performance is Key**: Implementations should be fast. We value benchmarks and performance-conscious designs, like the lock-free concurrency in `tinyxml2-go`.
* **Honest and Functional**: We do not accept non-functional stubs. It's better to have a minimal but *real* implementation than a misleading placeholder.
* **Go-Specific Enhancements**: Every port should include a novel, Go-specific enhancement, such as the parallel processing in `jsmn-go`.

### Contribution Workflow

To ensure quality and a clear direction, we follow a structured workflow for adding new libraries or major features.

1.  **Claim an Issue or Library**: Start by looking at our open [Issues](https://github.com/alikatgh/safeheaders-go/issues) or the "Wishlist" in the main [README.md](https://github.com/alikatgh/safeheaders-go/blob/main/README.md). Leave a comment to claim the task you want to work on.

2.  **Create an "Honest Stub"**: Before writing the full implementation, create a new package with the public API and data structures that mirror the C library you're porting. This ensures the design is correct from the start.

3.  **Submit an API Review PR**: Open a Pull Request with your initial "Honest Stub". This allows the maintainers to review the API design *before* you invest time in the full implementation.

4.  **Implement the Logic**: Once the API is approved, implement the core logic. Your PR should include:
    * The full implementation.
    * Comprehensive unit tests.
    * Performance benchmarks (`go test -bench`).

5.  **The "Honest Review" Cycle**: Your PR will be subject to a rigorous, honest code review to ensure it meets the project's standards for quality, performance, and correctness.