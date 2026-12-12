# Lab Proof — Relevance Scoring and Rerankers

## 1. Objective

Build a retrieval-augmented generation (RAG) pipeline using the Trustworthy AI podcast transcript and the EU AI Act PDF. Compare baseline vector retrieval, metadata filtering and LLM-based relevance scoring.

## 2. Source Documents and Chunking

Two documents were loaded:

- `EU_AI_Act.pdf`
- `trustworthy_ai_podcast.txt`

Extracted text:

- EU AI Act: 404,776 characters
- Podcast transcript: 16,463 characters

Both documents were divided into chunks using character-based chunking:

- Chunk size: 1,000 characters
- Overlap: 200 characters

Each chunk included metadata identifying its source type and chunk number.

Results:

- EU AI Act chunks: 506
- Podcast chunks: 21
- Total chunks: 527

## 3. Embeddings and Baseline Retrieval

Embeddings were generated for all 527 chunks using OpenAI's `text-embedding-3-small` model.

Cosine similarity was used to retrieve the five most relevant chunks.

**Query:**

What are the requirements for high-risk AI systems under the EU AI Act?

**Baseline retrieval results:**

| Chunk | Similarity |
|---|---:|
| 67 | 0.7477 |
| 127 | 0.7317 |
| 56 | 0.7302 |
| 301 | 0.7179 |
| 132 | 0.7118 |

All five retrieved chunks came from the EU AI Act.

## 4. Metadata Filtering

Retrieval was filtered to include only chunks from the EU AI Act.

Results:

- Baseline result count: 5
- Filtered result count: 5
- Baseline chunk numbers: 67, 127, 56, 301, 132
- Filtered chunk numbers: 67, 127, 56, 301, 132
- Same retrieved chunks: True

Metadata filtering did not change the results for this query because the baseline retrieval had already returned five EU AI Act chunks.

## 5. LLM Relevance Scoring and Reranking

An LLM-based relevance scoring function using `gpt-4o-mini` was implemented to score and reorder the five retrieved chunks.

The relevance scores were:

| Chunk | Relevance score |
|---|---:|
| 67 | 8 |
| 132 | 8 |
| 127 | 7 |
| 56 | 7 |
| 301 | 7 |

The reranked order was:

67, 132, 127, 56, 301.

The reranker moved Chunk 132 from fifth position to second position.

## 6. RAG Answer — Baseline and Reranked

The same question was answered using the retrieved context and `gpt-4o-mini`.

**Baseline answer:**

High-risk AI systems shall comply with the requirements laid down in the relevant section of the EU AI Act, taking into account their intended purpose and the generally acknowledged state of the art on AI and AI-related technologies. Deployers of high-risk AI systems must also carry out a data protection impact assessment where applicable, and cooperate with relevant competent authorities regarding the use of these systems.

**Reranked answer:**

High-risk AI systems shall comply with requirements taking into account their intended purpose as well as the generally acknowledged state of the art on AI and AI-related technologies. Additionally, they must carry out a fundamental rights impact assessment prior to deployment, cooperate with relevant competent authorities, and comply with registration obligations if they are public authorities or certain bodies.

## 7. Evaluation and Comparison

- Baseline retrieval returned five chunks ranked by cosine similarity.
- Metadata filtering returned exactly the same five chunks in the same order.
- LLM relevance scoring changed the retrieval order.
- Chunk 67 remained first, while Chunk 132 moved from fifth to second.
- The reranked answer included a fundamental rights impact assessment and cooperation with competent authorities.
- Article 27 in Chunk 132 supports a fundamental rights impact assessment for specified categories of deployers, not every deployer.
- The retrieved passage in Chunk 132 also supports cooperation with relevant competent authorities.

The comparison shows that LLM relevance scoring can change the order of retrieved evidence and influence the generated answer.

## 8. Failure or Limitation

The generated answers were not fully grounded in the retrieved evidence.

The baseline answer mentioned a data protection impact assessment, while the reranked answer mentioned registration obligations. These claims were not verified in the retrieved passages inspected for this query.

Article 27 also applies the fundamental rights impact assessment requirement to specified categories of deployers, rather than all deployers.

LLM relevance scores are subjective, and reranking does not guarantee that the retrieved evidence is complete or that the generated answer is accurate.

The results demonstrate the importance of checking generated answers against the original source documents.