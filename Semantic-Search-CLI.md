A search engine that uses semantics to find the best document matches in a document dataset to a given query.

Oftentimes a search will include a query or question that contains contextual information that requires semantics for an appropriate match. In those cases, it is better to use a semantics search over the keyword search, as the simple keyword search does not have the capabilities to find similarity of words or sentences.

This search engine uses a vector embedding model trained for similar meaning. Each word or sentence is embedded as a vector in a high dimensional space such that each word can be given a unique position in this space and matches patterns that the model picked up during its training. In this embedding space, words that are similar are in close proximity to one another allowing a similarity score between a document in a document dataset and the given query. The similarity score used is simply the cosine of the angle between the two embedded vectors, which was the training objective for the model used (all-MiniLM-L6-v2).

# Search Chunked
Takes a query and outputs the top matches with rank, title, score, and description. 

The number of top matches is set by the optional argument `--limit` (default = 5).

Example:
```
Input:
	cli/semantic_search_cli.py search_chunked "Purple dinosaur" --limit 3
	
Output:
	1. Jurassic Park (score: 0.4710)
	   Industrialist John Hammod and his bioengine...
	   
	2. The Good Dinosaur (score: 0.4587)
	   65 million years ago, an asteroid made its...
	   
	3. The Crater Lake Monster (score: 0.4514)
	   In Crater Lake, Northern California, Dr. Ric...
	
```

Explanation:
This search engine uses a vector embedding model trained for similar meaning. Each word or sentence is embedded as a vector in a high dimensional space such that each word can be given a unique position in this space and matches patterns that the model picked up during its training. In this embedding space, words that are similar are in close proximity to one another allowing a similarity score between a document in a document dataset and the given query. 

The similarity score used is simply the cosine of the angle between the two embedded vectors, which was the training objective for the model used (all-MiniLM-L6-v2). For example, let $\vec{u}$ be the vector associated with the query and let $\vec{v}$ be the vector associated with a set of sentences in a given document. Then, the cosine similarity is calculated with:
$$\cos(\theta) = \frac{\vec{u} \cdot \vec{v}}{\lvert \vec{u} \rvert \lvert \vec{v} \rvert},$$

where $\theta$ is the angle between the two vectors $\vec{u}$ and $\vec{v}$, $$\vec{u} \cdot \vec{v}$$ is the dot product between vectors $\vec{u}$ and $\vec{v}$, and $|\cdot|$ is the norm (or length/magnitude) of a vector, where $\lvert \vec{u} \rvert = \sqrt{\sum_{i}u_{i}^2}$.

To get the fuller context, the document is chunked with respect to sentence structure giving a string with a maximum number of sentences joined together and overlap to provide context from the previous chunk.

Each chunk is then embedded as a vector, cached, and compared to the embedded query to get its cosine similarity score. The document associated with the highest score is returned and only the top n documents are returned set by the optional `--limit` argument.

# Semantic Chunk
Takes text, chunks according to sentence structure to preserve the natural language context, and outputs the sentence chunks with associated ordering.

A chunk size is set by the optional argument `--max-chunk-size` (default=4), which is the number of sentences to join together as a single chunk. Chunk overlap is set by the optional argument `--overlap` (default=0), which allows chunks to overlap.

Example:
```
Input:
	cli/semantic_search_cli.py semantic_chunk "This is a sentence? This is also a sentence! Lastly, this is also a sentence. Sentence one. Sentence two. Sentence three. Sentence four. Sentence five." --max-chunk-size 3 --overlap 1
	
Output:
	1. This is a sentence? This is also a sentence! Lastly, this is also a sentence.
	   
	2. Lastly, this is also a sentence. Sentence One. Sentence two.
	   
	3. Sentence two. Sentence three. Sentence four.
	   
	4. Sentence four. Sentence five.

```

# Chunk
Takes text and chunks according to word. Does not output anything.

The chunk has size set by the optional argument `--chunk-size` (default = 200). An overlap of chunks can be set by the optional argument `--overlap` (default = 0).

Example:
```
Input:
	cli/semantic_search_cli.py chunk "The bear attack in a manner that was every so very terrifying." --chunk-size 3 --overlap 1
	
Output:
	Chunking 63 characters:
	1. The bear attacked
	2. attacked in a
	3. a manner that
	4. that was ever
	5. ever so very
	6. very terrifying.
```


# Search
Takes a query and outputs top matching documents with the highest score. 

The number of top matching documents is set by the optional argument  `--limit` (default = 5).

Example:
```
Input:
	cli/semantic_search_cli.py search "Purple dinosaur" --limit 3
	
Output:
	1. When Dinosaurs Ruled the Earth (score: 0.428)
	   A tribe on a cliff are about to sacrifice...
	   
	2. The Good Dinosaur (score: 0.392)
	   65 million years ago, an asteroid made its...
	   
	3. A Claymation Christmas Celebration (score: 0.378)
		Situated in a facsimile of London's Christmas...
	
```


# Embed Query
Takes a query, embeds it as a vector, and outputs the vector description.

Example:
```
Input:
	cli/semantic_search_cli.py embed_query "Purple dinosaur"
	
Output:
	Query: Purple dinosaur
	First 3 dimensions: [-0.112, -0.002, -0.004]
	Shape: (384, )
	
```

# Verify Embeddings:
Simple test command to verify that all the documents have been embedded. It outputs total number of documents and the embedding shape.

Example:
```
Input:
	cli/semantic_search_cli.py verify_embeddings
	
Output:
	Number of docs: 5000
	Embeddings shape: 5000 vectors in 284 dimensions
	
```

# Embed Text
Takes text, embeds it as a vector, and outputs the embedding information.

Example:
```
Input:
	cli/semantic_search_cli.py embed_text "Purple dinosaur"
	
Output:
	Text: Purple dinosaur
	First 3 dimensions: [-0.112, -0.002, -0.004]
	Dimensions: 384
	
```
# Verify 
Simple test command to verify that the embedding model is loaded. It outputs the model information.

Example:
```
Input:
	cli/semantic_search_cli.py verify

Output:
	Model loaded: SentenceTransformer(
		(0): Transformer(
			{'transformer_task': ...}
		)
		(1): Pooling(
			{'embedding_dimension: 384, ...}
		)
		(2): Normalize({})
	)
	Max sequence length: 256
	
```

