# SEO Playbook RAG

> Ask SEO and GEO questions in plain English and get answers grounded in official documentation and your own team playbooks, with a citation for every claim.

**Status:** 🚧 Building in public (started Dec 2026). This README is the design. Code is added as each roadmap item works.

---

## The problem

SEO teams answer the same questions again and again ("should this page be noindexed or canonicalised?", "how do we handle hreflang for /in/ and /hi/?"). The answers are scattered across official docs, old Slack threads and internal SOPs. General chatbots answer confidently but often cite outdated practice.

## My approach

- **Two knowledge sources:** public documentation (for example Google Search Central, which is published under a Creative Commons licence and is attributed) and a team's private SOPs. Private documents are loaded locally and never committed to this repo.
- **Hybrid retrieval.** Keyword search (BM25) plus embeddings, then a reranker. SEO questions are full of exact terms ("rel=canonical", "x-default") that pure embedding search can miss.
- **Citations required.** Every answer links to the passage it used. If nothing relevant is retrieved, the bot says it doesn't know.
- **Freshness.** Each chunk stores its source date, so answers can flag old guidance.
- **Measured.** Retrieval and answer quality are tested with my [agent-eval-suite](https://github.com/NishantK11/agent-eval-suite).

## How this differs from existing tools

"Chat with your docs" RAG apps are very common. This one is built for one domain (SEO/GEO), uses hybrid search because the domain is full of exact technical terms, and is evaluated rather than demoed.

## How it will work

```mermaid
flowchart LR
    D[Docs + SOPs] --> C[Chunk by heading<br/>+ source date]
    C --> I[(BM25 index + vector store)]
    Q[Question] --> H[Hybrid search]
    I --> H
    H --> RR[Reranker]
    RR --> LLM[LLM answer<br/>with citations]
```

## Key design decisions

| Decision | Why | Trade-off |
|---|---|---|
| Chunk by heading, not fixed size | Keeps each rule with its context | Uneven chunk sizes |
| Hybrid search + reranker | Exact SEO terms + meaning | More moving parts |
| "I don't know" over guessing | A wrong SEO answer can deindex pages | Some questions go unanswered |

## Tech stack (planned)

Python 3.11 · rank-bm25 · sentence-transformers · Chroma or pgvector · cross-encoder reranker · FastAPI · Streamlit

## Roadmap

- [ ] Loader + heading-based chunking for public docs
- [ ] BM25 + vector hybrid search
- [ ] Reranker
- [ ] Cited answers + "don't know" behaviour
- [ ] Private SOP loading (local only)
- [ ] Eval set of 50 real SEO questions

## Author

Nishant — SEO / GEO & AI Search Strategist, building AI agents and automations.

## License

MIT for code — see [LICENSE](LICENSE). Third-party documentation keeps its own licence.
