# Relevance Scoring and Rerankers

## Implementation
[Notebook](relevance_scoring_rerankers.ipynb)

## Query and retrieved evidence
[Baseline](outputs/baseline_retrieval.json)
[Reranked results](outputs/reranked_retrieval.json)
[Rank comparison](outputs/rank_comparison.csv)

## Generated answers
[Answer comparison](outputs/answer_comparison.json)

## Metadata filtering
[Podcast-only retrieval](outputs/metadata_filter_test.json)

## My evaluation together with the AI

My assessment is cautious. Cohere reranking changed the order of the
retrieved chunks, but did not clearly improve the final answer.

The passage about intervening and stopping the system moved from
position 8 to 4, but remained outside the top three used for generation.
Meanwhile, a useful passage about automation bias and interpreting
outputs dropped from position 3 to 6.

Both answers contained relevant information, but neither covered all
the important measures. This single test does not demonstrate that
reranking is consistently better than similarity search alone.

## Failure or limitation

The chunking strategy uses character limits and text separators.
It does not explicitly preserve complete legal articles, conditions
or arguments. Related information can therefore be separated across
chunks or pages.

The reranker evaluates only the candidates it receives. It cannot
recover missing passages, and a high relevance score does not
guarantee sufficient context or a correct answer.

The generated answers also changed the meaning of a timing condition:
the source says the provider identifies measures before market
placement, while the answers suggested a deadline for implementation
by the deployer. This shows that valid citations do not guarantee
faithful interpretation.

A useful next improvement would be article-aware chunking, retaining
related paragraphs and exceptions together, followed by testing on
several questions with human review.