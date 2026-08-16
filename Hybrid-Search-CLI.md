A search may have specific use-cases, for example a simple query query like 'Purple dinosaur' is perfect for a keyword search and a more context-driven query like 'Sad movie about the power of friendship' is better with a semantic search. To catch all these queries, we can mix the scores in some fashion such that each search algorithm is used and ranked accordingly.

The keyword search and the semantic search use different scores to rank their search results, and as a result can have scores at different scales. To account for this, a normalization is needed. Here, we use two forms of normalization: i) the min-max, where the scores are re-scaled to fit in the range from [-1,1] using the minimum and the maximum of the scores, and ii) simply sorting the scores and ranking them, then mixing those ranks from both the keyword search and the semantic search. For the latter, we use reciprocal rank fusion (RRF).

# Reciprocal Rank Fusion Search (RRF)

Here, we use the reciprocal rank fusion. 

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