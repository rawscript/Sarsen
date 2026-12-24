# Sarsen

**Lossless long-term memory for AI. Every word kept. Every thread found.**

Most AI memory throws information away to save space. Sarsen keeps all of it, word for word, and still finds the right piece in a blink.

Named for the sarsen stones of Stonehenge: set in place, built to last.

## Why Sarsen

- **Nothing is lost.** Every message is stored verbatim. Summaries only point back to the original.
- **Fast by design.** A lightweight scorer ranks topics, and the graph is walked best-first within a strict time budget.
- **Always answering.** The model replies from the first results while a background search keeps digging and feeds in late finds.
- **Built to scale.** Each message is stored once, compressed losslessly, and tiered between hot and cold storage.

## How it works

1. **Store.** Every message is saved once, word for word.
2. **Tag.** A small model sorts each message under one or more topics.
3. **Connect.** Topics become nodes in a graph, linked to related topics. Nodes hold pointers, never copies.
4. **Index.** A compact table of nodes is always visible to the main model.
5. **Retrieve.** Score the topics, weight the nodes, and traverse best-first. Seven topics at once? The walk expands from all of them together.

## Retrieval

- A small embedding model scores the index against the current message.
- Nodes are weighted by relevance and by how strongly they connect to other top nodes.
- Best-first traversal, in the spirit of personalized PageRank.
- A hard time budget, for example one second. Whatever is found goes to the model immediately.
- A background service keeps searching and streams in the rest. If a late find changes an answer, the model says so.

## Storage

- One copy of every message, keyed by ID.
- Block compression with zstd. Lossless.
- Deduplication of repeated content by hash.
- Hot tier for recent threads, cold compressed tier for old ones. The index spans both.
- Embeddings and links stored separately, rebuildable from the raw text.

## Roadmap

- [ ] Message store and topic tagging
- [ ] Index table and main-model integration
- [ ] Node links and ranked, time-boxed traversal
- [ ] Compression and hot and cold tiers
- [ ] Benchmarks against keyword and vector search

## Built on strong shoulders

Sarsen builds on research in graph-based agent memory, including GAAMA, which keeps conversations verbatim and retrieves with personalized PageRank.

## Author

**James Mwaura**

## License

MIT
