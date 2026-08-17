A search may have specific use-cases, for example a simple query like 'Purple dinosaur' is perfect for a keyword search and a more context-driven query like 'Sad movie about the power of friendship' is better with a semantic search. To catch all these queries, we can mix the scores in some fashion such that each search algorithm is used and ranked accordingly.

The keyword search and the semantic search use different scores to rank their search results, and as a result can have scores at different scales. To account for this, a normalization is needed. Here, we use two forms of normalization: i) the min-max, where the scores are re-scaled to fit in the range from [-1,1] using the minimum and the maximum of the scores, and ii) simply sorting the scores and ranking them, then mixing those ranks from both the keyword search and the semantic search. For the latter, we use reciprocal rank fusion (RRF).

Top fusion rankings can then be retrieved and improved upon further through re-ranking. For this search engine, the two models used are cross-encoding and an LLM. With a smaller pool of documents, a cross-encoder is a better model to utilize than the bi-encoder, which is better for finding an initial ranking for a larger dataset. The cross-encoder takes both the query and the document together providing more context the model can work with to rank more accurately. Using the same reasoning, the LLM is better for a re-ranking than a ranking, since an LLM will burn through many tokens on a larger dataset.



# Reciprocal Rank Fusion Search (RRF)

Takes a query and outputs the top search results with their rank fusion, BM25 rank, semantic rank, and document.

Arguments:

query:   The query to search for

--limit: 
	The number of top search results is set with the optional argument `--limit`. 
	(default = 5). 

-k:     
	A parameter that controls how much more weight we give to higher-ranked results vs lower-ranked ones. Where a lower k values like 20 gives more weight to top-ranked results, creating a steep drop-off in score. While higher k values like 100 creates a more gradual decline, giving lower-ranked results more influence. (limit = 60).

--enhance (-e): 
	Enhances the query using an LLM. 
	Choices: 
		- spell: fixes any spelling errors.
		- rewrite: rewrites the query to be more specific and searchable to help the search engine.
		- expand:  expands the query to include synonyms and related concepts. 

--rerank-method (-r): 
	Calls a ML model to do a reranking of the top-scored documents.
	Choices:
		- individual: An LLM takes a single document at a time and rates the document from 0-10 (10 = perfect match).
		- batch: An LLM ranks the top-scored documents together and returns an array of document ids ordered by the most relevant document.
		- cross_encoder: Uses a cross-encoder to rerank the top-scored documents with the query and encodes them together.
--evaluate (-ev):
	Calls an LLM to evaluate the search results with the query.
		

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
Enhances the query using an LLM. 

Choices: 
	- spell: fixes any spelling errors.
	- rewrite: rewrites the query to be more specific and searchable to help the search engine.
	- expand:  expands the query to include synonyms and related concepts. 
### Spell
Uses an LLM to fix any spelling errors.

Example:
```bash
Input:
	cli/hybrid_seach_cli.py "A mvie abut a farietail with a  wold and the color rd"
	
Output:
	'A mvie abut a farietail with a  wold and the color rd' -> 'A movie about a fairytale with a wolf and the color red'
	
```
### Rewrite
Calls an LLM to rewrite the query to be more specific and searchable to help the search engine.

Example:
```bash
Input:
	cli/hybrid_search_cli.py "A movie about a fairytale with a wolf and the colour red" --limit 3 --enhance rewrite
	
Output: 
	'A movie about a fairytale with a wolf and the colour red' -> 'Red Riding Hood wolf fairytale'
	
	1. The Windblown Hare
	   Reciprocal Rank Fusion: 0.033
	   BM25 Rank: 3, Semantic Rank: 0
	   The Three Little Pigs, reading their own...
	
	2. Redux Riding Hood
	   Reciprocal Rank Fusion: 0.032
	   BM25 Rank: 1, Semantic Rank: 3
	   5 years after his attempt to eat Red Riding...
	   
	3. Hoodwinked!
	   Reciprocal Rank Fusion: 0.032
	   BM25 Rank: 4, Semantic Rank: 1
	   An old film projector is heard running in the...
	   
```

### Expand
Calls an LLM to expand the query to include synonyms and related concepts. 

Example:
```bash
Input:
	cli/hybrid_search_cli.py "A movie about a fairytale with a wolf and the colour red"
	
Output:
	'A movie about a fairytale with a wolf and the colour red' -> 'Grimm Brothers Red Riding Hood cape grandmother woods hunter fantasy folklore adaptation'
	
	1. Into the Woods
	   Reciprocal Rank Fusion: 0.033
	   BM25 Rank: 0, Semantic Rank: 0
	   The film begins by introducing several...
	   
	2. Hoodwinked
	   Reciprocal Rank Fusion: 0.032
	   BM25 Rank: 3, Semantic Rank: 2
	   An old film projector is heard running in...
	   
	3. Redux Riding Hood
	   Reciprocal Rank fusion: 0.032
	   BM25 Rank: 5, Semantic Rank: 1
	   5 years after his attempt to eat Red Riding...
	   
```
## Rerank-Method
Calls a ML model to do a reranking of the top-scored documents.

Choices:
	- individual: An LLM takes a single document at a time and rates the document from 0-10 (10 = perfect match).
	- batch: An LLM ranks the top-scored documents together and returns an array of document ids ordered by the most relevant document.
	- cross_encoder: Uses a cross-encoder to rerank the top-scored documents with the query and encodes them together.

### Individual
An LLM takes a single document at a time and rates the document from 0-10 (10 = perfect match).

Example:
```bash
Input:
	cli/hybrid_search_cli.py rrf-search "A movie about a fairytale with a wolf and the colour red" --limit 1 --rerank-method individual
	
Output:
	1. Into the Woods
	   Re-rank Rank: 1
	   Re-rank Score: 10.0/10
	   Reciprocal Rank Fusion: 0.031
	   BM25 Rank: 10, Semantic Rank: 0
	   The film begins by introducing several...
	   
```

### Batch
An LLM ranks the top-scored documents together and returns an array of document ids ordered by the most relevant document.

Example:
```bash
Input:
	cli/hybrid_search_cli.py rrf-search "A movie about a fairytale with a wolf and the colour red" --limit 1 --rerank-method batch

Output:
	1. Hoodwinked!
	   Re-rank Rank: 1
	   Reciprocal Rank Fusion: 0.032
	   BM25 Rank: 3, Semantic Rank: 1
	   An old film projectory is heard running...

```

### Cross Encoder
Uses a cross-encoder to rerank the top-scored documents with the query and encodes them together.

Example:
```
Input:
	cli/hybrid_search_cli "A movie about a fairytale with a wolf and the colour red" --limit 3 --rerank-method cross_encoder
	
Output:
	1. Hoodwinked!
	   Re-rank Rank: 1
	   Cross Encoder Score: 1.00
	   BM25 Rank: 3, Semantic Rank: 1
	   An old film projector is heard running...
	
	2. The Company of Wolves
	   Re-rank Rank: 2
	   Cross Encoder Score: -4.85
	   BM25 Rank: 0, Semantic Rank: 16
	   In the present day, a young girl named...
	   
	3. The Windblown Hare
	   Re-rank Rank: 3
	   Cross Encoder Score: -6.29
	   BM25 Rank: 4, Semantic Rank: 2
	   The Three Little Pigs, reading their own...
	   
```

## Evaluate
Calls an LLM to evaluate the search results with the query.

Example:
```bash
Input:
	cli/hybrid_search_cli "A movie about a fairytale with a wolf and the colour red" --limit 3 --evaluate
	
Output:
	[3, 3, 1]
	1. Hoodwinked!: 3/3
	2. Little Red Riding Rabbi: 3/3
	3. The Windblown Hare: 1/3
	
```
# Weighted Search
Normalizes the keyword search score and the semantic search score using min-max:

$$s_{n} = \frac{s - \min(s)}{\max(s) - \min(s)},$$
 where $s$ is the score,  and $\min(s), \max(s)$ is the minimum and maximum score.

Arguments:

query:
	The number of results to return.

--alpha (-a):
	The weight parameter. A proportional ratio between the keyword:semantic. 1 - gives a 100% keyword return, 0 - gives a 100% semantic return, 0.5 - 50/50 split, etc... 
	(default = 0.5)
	
--limit (-l):
	The number of results to return.
	(default = 5).
	
# Normalize
Normalize the cosine similarity and the BM25 scores using min-max normalization.
$$s_{n} = \frac{s - \min(s)}{\max(s) - \min(s)},$$
where $s$ is the score,  and $\min(s), \max(s)$ is the minimum and maximum score.

Arguments:

scores:
	A list of scores to normalize using min-max normalization.