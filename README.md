I built a real-time fraud detection pipeline with Kafka and Redis. In banking, I used OCR and BERT to screen onboarding documents. My open-source projects test how language models use evidence and follow instructions.

### [Second Brain RAG Benchmark](https://github.com/ilya-yarats/second-brain-rag-benchmark)

In [one test](https://github.com/ilya-yarats/second-brain-rag-benchmark/blob/main/results/REPORT.md#b23--bridge), I asked how long temporary storage stays available after a recovery drill. Qwen gave the right answer (**90 minutes**) but cited an on-call policy about acknowledging alerts within seven minutes.

I compared seven retrievers on 72 synthetic questions. Here’s how Qwen2.5 1.5B did on the 60 answerable ones when I combined BM25, MiniLM, and linked notes.

![All required sources appeared in the top five for 59 of 60 questions. The model matched 26 answers exactly. Only 16 had both the exact answer and the correct set of citations.](./rag-results.svg)

In all **10** cases where the answer matched but the citations failed, the model had every source it needed. I’d test evidence selection before tuning retrieval again.

[Scoring code](https://github.com/ilya-yarats/second-brain-rag-benchmark/blob/main/benchmark.py#L16-L39) · [All 144 responses](https://github.com/ilya-yarats/second-brain-rag-benchmark/blob/main/results/REPORT.md#inspect-each-prediction) · [Reproduce the benchmark](https://github.com/ilya-yarats/second-brain-rag-benchmark#reproduce)

### How I test AI agents

- [Genealogy Skills](https://github.com/ilya-yarats/genealogy-skills/blob/main/evals/README.md#historical-known-failure) · Can the agent tell a possible family relationship from a confirmed one?
- [Apple Contacts Audit](https://github.com/ilya-yarats/apple-contacts-audit/blob/main/tests/test_contacts_mcp.py#L135-L146) · Does the MCP server reject a merge without explicit confirmation?
- [Adaptive Prompt Architect](https://github.com/ilya-yarats/adaptive-prompt-architect/blob/main/evals/evals.json#L26-L37) · Can the agent clean up a voice transcript without changing a name, date, or spending limit?
