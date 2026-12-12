# Lab proof — relevance scoring and reranking

## Goal and changed artifacts

The goal was to trace one grounded answer from source material through retrieval to final output. The implementation is in [`relevance_scoring_rerankers.ipynb`](./relevance_scoring_rerankers.ipynb).

The pipeline:

1. Loads the podcast transcript and inspects the framework PDF.
2. Chunks the transcript into 67 overlapping chunks with `source_type`, `section`, sentence bounds, and source references.
3. Creates TF–IDF embeddings and retrieves by cosine similarity.
4. Applies metadata filtering (`source_type` and optional `section`).
5. Reranks candidates using `0.70 * cosine_similarity + 0.30 * query_term_coverage`.
6. Produces an extractive answer with the retrieved excerpts attached.

Run the notebook from top to bottom with **Run All**, then save it.

Supporting outputs are [`artifacts/retrieval_evidence.json`](./artifacts/retrieval_evidence.json) and [`artifacts/evaluation.csv`](./artifacts/evaluation.csv).

## One query and its evidence

Input query:

> What are the four ethical principles of trustworthy AI?

The query was filtered to `source_type=podcast_transcript` and `section=principles`. The run retrieved eight ranked evidence chunks, including `data/podcast_transcript.txt#chunk-007`, `chunk-018`, `chunk-021`, and `chunk-024`. The full excerpts, source references, baseline scores, and rerank scores are recorded in `artifacts/retrieval_evidence.json`.

## Final output

> The four principles named in the retrieved evidence are respect for human autonomy, prevention of harm, fairness, and explicability. The evidence also says that tensions between principles should be acknowledged and reasoned about rather than hidden.

This answer is grounded in the retrieved transcript excerpts; it is not generated from an unrecorded external model call.

## Evaluation

The manual `hit@3` check returned 1 for both baseline and reranked retrieval on all three test queries: the four principles, data poisoning, and auditability. Reranking preserved the relevant top result in this small corpus, so the experiment does not demonstrate an improvement; it demonstrates a traceable comparison. The exact rows are in `artifacts/evaluation.csv`.

## Failure or limitation

`data/Trustworthy_AI_Framework.pdf` is a 15-page image-only PDF. Its decompressed content streams contain image drawing commands but no extractable PDF text operators, so it was loaded and recorded in the source inventory but excluded from the text index. The podcast transcript is therefore the indexed evidence source. OCR or an accessible text version would be needed to include the PDF without inventing content.

Another limitation is that TF–IDF plus term coverage is a transparent local reranker, not a neural cross-encoder. It is suitable for this inspectable proof, but it should not be treated as a production-quality relevance model.

## Reusable rule

Record the source reference and retrieval scores beside every answer claim; if a source cannot be inspected, mark it as unavailable instead of silently treating it as evidence.
