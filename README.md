# Energy efficiency RAG Q&A bot (n8n)

My RAG app helps energy efficiency analysts answer how energy savings are calculated, what changed between program years, and what the plan says about incentives and evaluation findings, from public Connecticut program documents, in an n8n web chat, with 90% faithfulness and answers in under 15 seconds.

**Demo video:** [FILL: link]  ·  **Project documentation:** [FILL: Google Doc link]

## How it works

Two branches on one n8n canvas:

- **Upload branch:** form upload → data loader (adds a `source` tag) → recursive text splitter (2,000 / 200 characters) → `text-embedding-3-small` (1,536 dims) → Pinecone index (dense, cosine).
- **Chat branch:** chat trigger → AI Agent (14-rule system message) with an OpenRouter chat model (`openai/gpt-4.1-mini`, temperature 0.2), Simple Memory and two tools:
  - `ct_docs_pinecone`: meaning (dense) search, top-k 5
  - `keyword_search`: exact-word (full-text) search on a second Pinecone index, top-k 10

The agent picks one or both tools per question (hybrid search at the agent level).

![Upload branch](screenshots/upload-branch.png)
![Chat branch](screenshots/chat-branch.png)

## Setup

1. Import [`CT CLM RAG Bot Pine.json`](CT%20CLM%20RAG%20Bot%20Pine.json) into n8n.
2. Add an OpenAI-type credential to both embeddings nodes (I pointed its base URL at OpenRouter, `https://openrouter.ai/api/v1`, with an OpenRouter key) and an OpenRouter credential to the chat model.
3. Add a Pinecone credential. Create a plain index (1,536 dimensions, cosine) through the Pinecone API, because the console now creates only schema indexes, which the n8n Pinecone node cannot write to.
4. Create a second Pinecone index with full-text search for `keyword_search`, load the same documents, and replace `PASTE-HOST-HERE` and `YOUR_PINECONE_KEY` in the keyword_search node with your index host and key. (The extra "HTTP Request" node only creates the plain index; run it once, then ignore it.)
5. Upload each document through the form, with a unique `source` tag.
6. Open the chat and ask a question.

## Evaluation (15 questions)

| Metric | Result |
| --- | --- |
| Pass / Partial / Fail | 9 / 4 / 2 |
| Faithfulness | 87% (target 90%) |
| Retrieval hit rate | 75% |
| Refusal accuracy | 2 of 2 |
| Average latency | About 5 s (target under 15 s) |

Details: `evaluation/eval-15-questions.csv`. Prompts: `prompts/system-message.md`.

## Limitations and next steps

- Spreadsheet chunks lose row and column labels; next: load each row as a labelled sentence, then a structured table tool.
- Vague and cross-document questions: add an ambiguity rule and search each named document separately.
- Two indexes must hold the same documents; next: one index serving both searches, plus reranking.
