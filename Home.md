This wiki provides in-depth documentation for developers and contributors to the **SafeHeaders-Go** project. Our mission is to create a collection of high-quality, pure-Go ports of popular single-header C libraries, enhanced with Go's native safety and concurrency features.

For a general overview, installation instructions, and basic usage examples, please see our main repository **[README.md](https://github.com/alikatgh/safeheaders-go/blob/main/README.md)**.

## Quick Navigation

* **[[Contributor's Guide]]**: The essential guide for anyone who wants to contribute to the project. It details our development philosophy and workflow.
* **[[Project Roadmap]]**: The long-term vision for the project, including planned features and new libraries to be ported.
* **[[`jsmn-go` Deep Dive|Deep Dive: 'jsmn-go' Parallel Parser]]**: Technical details on the parallel JSON tokenizer's "Smart Chunking" algorithm.
* **[[`tinyxml2-go` Deep Dive|Deep Dive: 'tinyxml2-go' Architecture]]**: An architectural look at the recursive DOM parser and its concurrency model.
* **[[`stb-image-go` Porting Plan|Deep Dive: stb-image-go Architecture and Porting Plan]]**: The architectural blueprint for the pure-Go image decoder port.

## Library Status

This table provides a high-level status of the current ports.

| Library | Status | Description |
|---|---|---|
| **`jsmn-go`** | ✅ Stable & Mature | A robust, high-performance parallel JSON tokenizer. |
| **`tinyxml2-go`** | ✅ Functional & Stable | A feature-rich DOM parser with a mutation API and concurrency. |
| **`stb-image-go`** | 🛠️ Planned (Help Wanted) | The skeleton exists. The C-to-Go port is the next major development goal. |