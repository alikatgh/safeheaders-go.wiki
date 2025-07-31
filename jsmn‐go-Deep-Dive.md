# Deep Dive: The `jsmn-go` Parallel Parser

The core innovation of the `jsmn-go` library is its `ParseParallel` function. This document provides a technical overview of its architecture and how it safely tokenizes large JSON payloads concurrently.

---

### The Challenge: Naive Parallelism is Dangerous

A simple approach to parallelizing a parser is to split the input data into chunks and give each chunk to a worker. For a structured format like JSON, this is extremely dangerous.

A naive byte-wise split can cut through the middle of a string, number, or object, resulting in invalid JSON fragments. This would cause the worker's parser to fail, making the entire operation useless.

```go
// Example of a bad split
// {"key": "a very long string that gets split"}
//          ^----------- WORKER 1 -----------^
//                                           ^----------- WORKER 2 -----------^
// Worker 2 receives: "that gets split"}", which is invalid JSON.
````

-----

### The Solution: "Smart Chunking"

To solve this, `jsmn-go` uses a "Smart Chunking" strategy implemented in the `findSplitPoints` function.

1.  **Single Pass Scan**: Before any parallel work begins, the function performs a single, fast scan over the entire JSON byte slice.

2.  **Context-Aware Boundary Detection**: During the scan, it maintains two key pieces of state:

      * The nesting `depth` of objects (`{}`) and arrays (`[]`).
      * A boolean flag `inStr` to track whether the scanner is currently inside a string literal (`"`). It also correctly handles escaped quotes (`\"`).

3.  **Identifying Safe Splits**: A "safe" split point is a comma (`,`) that is **not** inside a string and is at the **top level** (nesting depth of 0 or 1, depending on a root array or object). These commas separate complete elements in a root-level array or object.

The `findSplitPoints` function returns a slice of integer offsets corresponding to these safe boundaries.

-----

### Concurrent Architecture

The `ParseParallel` function uses these split points to distribute work safely.

1.  **Intelligent Fallback**: If the number of safe split points is less than the number of available CPU cores, the function falls back to the standard single-threaded `Parse`. This avoids the overhead of concurrency for inputs that can't be parallelized (like a single large JSON object with no top-level commas).

2.  **Job Distribution**: A channel of `job` structs is created. Each job contains the `start` and `end` byte positions for a safe chunk.

3.  **Worker Implementation**: Each worker goroutine:

      * Receives a job from the channel.
      * Creates its own `Parser` instance.
      * Parses only its assigned, structurally-sound chunk of the JSON.
      * Uses a dynamically-growing token slice to prevent overflows.

4.  **Offset-Aware Merging**: A token's `Start` and `End` positions are relative to the chunk it was parsed from. Before sending results back, each worker adds its chunk's original `offset` to all token positions. This makes the token positions correct relative to the original, full JSON input.

5.  **Ordered Assembly**: The results from all workers are collected and re-ordered based on their original job ID. This ensures the final, merged slice of tokens is in the correct sequence.