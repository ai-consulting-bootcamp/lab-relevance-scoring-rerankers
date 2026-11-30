# First match ≠ right match

> **How you'll submit this lab**
>
> This repo is your lab. Fork it, do the work described below in your fork, then open a pull
> request back into this repository. An AI reviewer will check your PR against `rubric.md` and
> leave feedback directly on the PR. See `README.md` for the full workflow.

## Core path

1. Complete **Step 1: Setup and Data Preparation**.
2. Complete **Step 2: Generate Embeddings and Initial Retrieval**.
3. Complete **Step 5: Add Metadata Filtering**.
4. Complete **Step 6: Complete RAG Pipeline with Reranking**.
5. Complete **Step 7: Evaluate Performance**.

> **Work requirement:** The tips provide guidance and partial templates. They do not provide the complete solution. You must do the work, run the checks, and explain your own result.

## Learning Goal

You will build or evaluate one Relevance Scoring and Rerankers for Trustworthy AI & EU AI Act path and prove the answer is grounded in inspectable evidence.

## Working Context

This lab focuses on the chain between source material, tool behavior, and final answer.
You keep the system small enough to trace one query, one retrieval or tool step, and one final output.
The proof should show grounding, not just a successful response.

## Proof of Learning

Submit one `lab_proof.md` with the code or workflow, one query, retrieved or tool evidence, final output, and one failure or limitation.

## Pseudocode

<details>
<summary>Show code for this step (text)</summary>

```text
INPUT: source documents, tool result, or user query
DECIDE: retrieval, tool, agent, or guardrail path
BUILD: prepare source -> run path -> capture output
VERIFY: inspect evidence that supports the answer
EXPLAIN: identify one grounding risk or failure mode
```

</details>

## Prompt Discipline

Use AI for review, debugging, or critique. Do not ask it to produce the final artifact or final answer.

<details>
<summary>Show code for this step (text)</summary>

```text
Role: Retrieval or agent reviewer
Task: Review my plan for grounding and verification.
Inputs: source material, query, tool path, and proof evidence.
Constraints: Do not produce the final answer. Identify weak grounding and missing traces.
Output format: three grounding risks, two trace checks, and one simplification.
Verification: Name the evidence that ties the answer to the source.
```

</details>

## Build

## Step-by-Step Instructions

### Step 1: Setup and Data Preparation

Do: Set up your environment and prepare documents with metadata.

1. Create a new notebook: `relevance_scoring_rerankers.ipynb`
2. Load Trustworthy AI podcast transcripts and EU AI Act PDF
3. Chunk documents with metadata (source type, section, etc.)
4. Generate embeddings for all chunks

---

### Step 2: Generate Embeddings and Initial Retrieval

Do: Set up basic vector search as baseline. Refer to yesterday's lab and the lecture for examples if you are stuck.

---

### Step 3: Implement Relevance Scoring via an LLM (Optional - Advanced)

Do: Add relevance scoring using LLM to evaluate chunk relevance.

1. Use LLM (i.e. chatgpt with a prompt) to score each retrieved chunk's relevance to the query
2. Combine similarity score with relevance score
3. Reorder results based on combined score

---

### Step 4: Implement Reranker (Cohere or Cross-Encoder) (Optional - Advanced)

Do: Use a dedicated reranker model for better performance.

1. Use Cohere Rerank API or sentence-transformers cross-encoder
2. Rerank initial retrieval results
3. Compare with relevance scoring approach

---

### Step 5: Add Metadata Filtering

Do: Filter results by metadata (source type, section, etc.). If you don't have enough metadata, don't panic. Re-create your vectorstore with good metadata schema! This is an important lesson to learn.

---

### Step 6: Complete RAG Pipeline with Reranking

Do: Build complete RAG system with reranking. Integrate your new vectorstore into a rag pipeline.

Tip: this should be a 1-2 line change.

---

### Step 7: Evaluate Performance

Do: Compare retrieval quality with and without reranking. For this part, you will manually evaluate whether the answers are correct.

---

## Submission Guidelines

Submit one `lab_proof.md` with the code or workflow export, one run or query with its input, the evidence it produced, the final output, and one failure or limitation you hit.

- Make `lab_proof.md` the entry point for the reviewer.
- Keep supporting files next to it and link them from `lab_proof.md`.

## Extension Activities (Optional)

1. **Hybrid search:** Combine keyword search (BM25) with semantic search + reranking
2. **Custom reranker:** Fine-tune a reranker on your specific domain
3. **A/B testing:** Compare different reranking models (spoiler for next weeks!)
4. **Cost analysis:** Compare costs of different reranking approaches

---

## Resources

- [Cohere Rerank API](https://cohere.com/rerank)
- [Sentence Transformers Cross-Encoders](https://www.sbert.net/examples/applications/cross-encoder/README.html)
- [LangChain Rerankers](https://docs.langchain.com/oss/python/integrations/rerankers/)
- [Reranking Explained](https://www.pinecone.io/learn/reranking/)

---

## Troubleshooting

**Issue:** Reranking is too slow
- **Solution:** Reduce initial retrieval size, use faster models, or cache results

**Issue:** Reranker doesn't improve results
- **Solution:** Your initial retrieval might already be good, or try different reranker models

**Issue:** Cohere API rate limits
- **Solution:** Use cross-encoder for local reranking, or implement batching and rate limiting

## Verify

The reviewer can trace one answer back to retrieved content, tool output, or guardrail evidence.

## Explain

Where could the system produce a plausible but unsupported answer?

## Submission Sanity Check

Before you submit:
- Keep only files for this lab.
- Name files clearly.
- Remove secrets, API keys, tokens, and unrelated data.
- Make `lab_proof.md` the entry point for the reviewer.

## Optional Stretch

- Add one targeted improvement: better chunking, reranking, a guardrail, a trace view, or a failure-case test.
- Create a small demo UI with vibecoding only if it helps inspect sources and answers. Deploy only if it can run safely without exposed secrets.

## Progressive tips and templates

Use this section after you try the core path.

### Tip 1: Complete one checkpoint

Finish one task and record its evidence before you start the next task.

### Tip 2: Open only the help for the current task

If the lab contains a collapsed code block, open the block for the current step. The block is a partial template. It is not the complete solution.

### Tip 3: Ask for one missing piece

If you are stuck, state the task, the result you expected, the result you observed, and the smallest check you tried.

## Learning flow and CFU

Use this workflow for the lab.

1. Complete the core path before you start optional work.
2. Work on one step at a time. Use a 20-minute work block.
3. After each block, write one sentence: what changed, what you observed, or what you will check next.
4. If you are stuck for 10 minutes, stop. Record the symptom, two possible causes, and the smallest next check.
5. Use AI for explanation, review, or debugging. Keep the final code, evidence, and decisions in your own files.

### CFU check

Submit `lab_proof.md` with these five items:

- The lab goal and the artifact that you changed.
- One input or run and the evidence that it produced.
- The final output.
- One failure, limitation, or unanswered question.
- One reusable rule for your next lab.

Use short sentences. Name files, commands, inputs, and outputs. This check supports clear technical writing, focused task steps, and structured reflection.
