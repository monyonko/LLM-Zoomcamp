Learned what RAG is and why it matters: retrieve documents, build a prompt, let the LLM generate a grounded answer
Built a search engine over a real FAQ dataset using minsearch
Created a prompt template that combines the user's question with search results
Wired search + prompt + LLM into a working RAG pipeline
Split ingestion and query into separate processes with sqlitesearch



Part 2 of this module: Agents. Our pipeline runs search once with the exact user query, unchanged. If that search returns garbage, the LLM has no way to recover. An agent puts the LLM in charge instead. It decides what to search for, how many searches to run, and when to stop.

An agent also handles questions in another language. It translates the query before searching, then translates the answer back afterward.

Module 2: Vector Search. Keyword matches are exact. Vector search matches by semantic meaning instead, which helps when the user phrases things differently from the FAQ.



Elasticsearch is the industry standard for text search.

It supports:

Full-text search with BM25
Filtering, aggregations, and faceting
Vector search (dense and sparse)
Distributed scaling
Real-time indexing
It's heavier than sqlitesearch but handles production workloads at scale. If you're building a real RAG system, Elasticsearch (or OpenSearch) is a common choice for the search backend.


Fine tuning vs RAG
Elasticsearch is the industry standard for text search.

It supports:

Full-text search with BM25
Filtering, aggregations, and faceting
Vector search (dense and sparse)
Distributed scaling
Real-time indexing
It's heavier than sqlitesearch but handles production workloads at scale. If you're building a real RAG system, Elasticsearch (or OpenSearch) is a common choice for the search backend.

Anatomy of an agent
With the LLM in the driver's seat, we have an agent. It's an AI assistant whose goal is to help the user.

An agent has three parts:

Instructions, the role and behavior we want. We pass this as the developer message. The better the instructions, the better the agent helps.
Tools, the functions the agent can call to carry out the task. For us that's only search.
Memory, the message history. We append every prompt, every model output, and every tool result. The agent reads this to know what it has already tried.
Everything below is the code that wires these three together inside a loop.