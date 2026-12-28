# Ilya Yarats

I build search systems and test how AI agents use evidence. In 2023, I built retrieval for engineers looking up equipment manuals and operating procedures. Today I study what happens after the right document reaches a language model.

My background is in JVM services for cross-border payments, real-time fraud detection with Kafka and Redis, and document screening with OCR and BERT.

## [Can you trust the citation?](https://github.com/ilya-yarats/second-brain-rag-benchmark/blob/main/results/REPORT.md#b23--bridge)

How long does temporary storage stay available in the environment used for recovery drills?

Qwen answered **90 minutes** and cited a rule about acknowledging an alert within **seven minutes**. The first two search results contained the entire chain of evidence. One identified the environment. The other gave its retention period. The model cited the third result.

I compared seven retrieval methods on 72 synthetic questions in [Second Brain](https://github.com/ilya-yarats/second-brain-rag-benchmark). I then ran the same local Qwen2.5 1.5B reader over two sets of search results. Here’s what happened on the 60 answerable questions.

| What passed | BM25 | BM25 + MiniLM + linked notes |
|---|---:|---:|
| All required notes appeared in the top five | 57 | 59 |
| Answer matched the reference text | 26 | 26 |
| Answer and cited source set both matched | 14 | 16 |

The toughest cases needed two notes. Each search method retrieved both in 11 of 12 cases. **The reader never cited both.** My next test would require the reader to identify a source for each step before composing an answer. I'd keep the retrieved passages fixed so the comparison isolates the reader.

[Review the two-source audit](https://github.com/ilya-yarats/second-brain-rag-benchmark/blob/main/results/audit.md) · [Try the offline TypeScript viewer](https://github.com/ilya-yarats/second-brain-rag-benchmark/blob/main/results/review.html) · [Inspect all 144 responses](https://github.com/ilya-yarats/second-brain-rag-benchmark/blob/main/results/REPORT.md#inspect-each-prediction) · [Reproduce the experiment](https://github.com/ilya-yarats/second-brain-rag-benchmark#reproduce)

## Two more checks I care about

- [Apple Contacts Audit](https://github.com/ilya-yarats/apple-contacts-audit/blob/main/tests/test_contacts_mcp.py#L135-L146) · What happens if an MCP client sends the number `1` instead of the boolean `true` to confirm a change?
- [Genealogy Skills](https://github.com/ilya-yarats/genealogy-skills/blob/main/evals/README.md#historical-known-failure) · Can a citation pass validation while the underlying record fails to support a family relationship?
