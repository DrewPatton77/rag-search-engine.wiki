A search may have specific use-cases, for example a simple query like 'Purple dinosaur' is perfect for a keyword search and a more context-driven query like 'Sad movie about the power of friendship' is better with a semantic search. To catch all these queries, we can mix the scores in some fashion such that each search algorithm is used and ranked accordingly.

The keyword search and the semantic search use different scores to rank their search results, and as a result can have scores at different scales. To account for this, a normalization is needed. Here, we use two forms of normalization: i) the min-max, where the scores are re-scaled to fit in the range from [-1,1] using the minimum and the maximum of the scores, and ii) simply sorting the scores and ranking them, then mixing those ranks from both the keyword search and the semantic search. For the latter, we use reciprocal rank fusion (RRF).

Top fusion rankings can then be retrieved and improved upon further through re-ranking. For this search engine, the two models used are cross-encoding and an LLM. With a smaller pool of documents, a cross-encoder is a better model to utilize than the bi-encoder, which is better for finding an initial ranking for a larger dataset. The cross-encoder takes both the query and the document together providing more context the model can work with to rank more accurately. Using the same reasoning, the LLM is better for a re-ranking than a ranking, since an LLM will burn through many tokens on a larger dataset.



# Reciprocal Rank Fusion Search (RRF)

Takes a query and outputs the top search results with their rank fusion, BM25 rank, semantic rank, and document.

The number of top search results is set with the optional argument `--limit` (default = 5). The

Example:

```bash
Input:
	cli/hybrid_search_cli.py rrf-search "A movie about a fairytale with a wold and the colour red" --limit 3

Output:
	1. Hoodwinked!
	   Reciprocal Rank Fusion: 0.032
	   BM25 Rank 3, Semantic Rank: 1
	   An old film projector is heard running...
	
	2. Little Red Riding Rabbit
	   Reciprocal Rank Fusion: 0.032
	   BM25 Rank 2, Semantic Rank: 3
	   Little Red Riding Hood is depicted as a...
	   
	3. The Windblown Hare
	   Reciprocal Rank Fusion: 0.032
	   BM25 Rank: 4, Semantic Rank: 2
	   The Three Little Pigs, reading their own...
	   
```

## Enhance

### Spell

### Rewrite

### Expand

## Rerank-Method

### Individual

### Batch

### Cross Encoder

# Weighted Search

# Normalize