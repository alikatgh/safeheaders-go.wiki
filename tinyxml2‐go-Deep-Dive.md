The `tinyxml2-go` library evolved from a simple stub into a functional, recursive DOM parser with a mutation API and a high-performance concurrency model. This document explains its key architectural components.

---

### 1. The Recursive DOM Parser

While the parser uses the standard `encoding/xml` package as a tokenizer to read the XML stream, it does **not** use the standard library to build the document structure. Instead, it builds its own DOM tree using our custom `Node` and `XMLDocument` structs.

The core of this logic is the `parseElement` function, which works as a recursive-descent parser:

1.  When a `<tag>` (`xml.StartElement`) is encountered, `parseElement` is called. It creates a new `Node`, populating its `Name` and `Attributes`.
2.  It then enters a loop to process the content inside that tag.
3.  If a nested `<child>` tag is found, `parseElement` **calls itself recursively** to build the complete subtree for that child. The result is then appended to the parent's `Children` slice.
4.  If text content (`xml.CharData`) is found, it's added to the current node's `Text` field.
5.  When the corresponding `</tag>` (`xml.EndElement`) is found, the function returns the fully constructed `Node`, unwinding the recursion stack.

This approach allows us to build a complete and correct DOM tree from the token stream.

---

### 2. The Mutation API

To achieve closer feature-parity with the original C library, `tinyxml2-go` includes a simple but powerful mutation API. This allows for the programmatic creation and modification of the DOM tree in memory.

The key functions are:
* `NewNode(name string) *Node`: Creates a new, empty element.
* `node.AddChild(child *Node)`: Adds a child node to an existing node, correctly setting the `Parent` pointer.
* `node.SetText(txt string)`: Sets the text content of a node.
* `node.SetAttr(k, v string)`: Sets an attribute on a node.

---

### 3. The High-Performance Concurrency Model

The `TraverseConcurrent` function is designed to process the children of a node in parallel without locking, using a "scatter-gather" pattern.

A naive approach would be to have all workers append results to a single shared slice protected by a `sync.Mutex`. This causes lock contention and hurts performance.

Our implementation avoids this:

1.  **Scatter**: The main goroutine divides the `root.Children` slice into smaller, even chunks. It also creates a slice of slices (e.g., `[][]string`) to hold the results, with one inner slice for each worker.
2.  Each worker goroutine is given its own dedicated slice to write its results to. Because no two workers write to the same memory, **no mutex is needed**.
3.  **Gather**: After the `sync.WaitGroup` confirms all workers are finished, the main goroutine iterates through the slice of slices and flattens them into a single, final result slice.

This is a highly idiomatic and performant Go concurrency pattern that scales well with the number of CPU cores.