# Keyword Search CLI
---
A search engine that matches a query to a document in a dataset of documents.

The keyword search is best used for queries that contain no semantics (i.e., "Purple dinosaur") and is ranked using the BM25 TF-IDF score.
##### BM25 Search (Best matching 25)
Takes a query for example "dinosaur" and outputs the top results. The number of top results can be set with `--limit` (default = 5).

Example:
```
cli/keyword_search_cli.py bm25search "purple dinosaur" --limit 3

Output:
	1. (ID: 1647) Lost River - Score: 12.63
	2. (ID: 3703) Anonymous Rex - Score: 11.56
	3. (ID: 54) Jurassic Park - Score: 11.32

```

Explanation:
The command uses a ranking algorithm called bm25, which stands for best matching 25. This algorithm uses the traditional term frequency inverse document frequency (TF-IDF) score with a scaled, normalized term-frequency such that a document is averaged to find relevancy rather than length from the following equation:
$$
\begin{equation}
TF(t,d) = \dfrac{f(t,d)}{f(t,d)+k_{1}\left(1 - b + b\left( \frac{\text{length(d)}}{\text{avg}(d)} \right)\right)},
\label{eq:TF}
\end{equation}
$$
where $t$ is a term in the query, $d$ is the document, $f(q,d)$ is the number of times the query term $t$ is in the document $d$ (the frequency of $q$ in $d$), $k_{1}$ is a term-frequency scaling parameter, $b$ is the document length normalization parameter, length($d$) is the length of the document, and avg($d$) is the average length of the document with respect to the document dataset. 

With $TF(q,d)$, the high counts of the same term is saturated and contribute less to the score.

The importance of a term can be determined by how rare that term shows up in a document. For example, the term 'is' is quite common and will have a very high chance of appearing in a given document, while the term 'thunder' will has smaller odds of appearing in a given document. Across all documents in a dataset, we want to find the rare terms to account and normalize for importance. This can be calculated using the inverse document frequency (IDF) with:
$$
IDF(t) = \log\left(\frac{N - n_{t}+0.5}{n_{t}+0.5}\right),
$$
where $N$ is the total number of documents in the document dataset and $n_{t}$ is the number of documents containing the query term $q$.

Using both the term frequency (TF) and the inverse document frequency (IDF), the BM25 score is calculated using:
$$
\text{score}(q, d) = \sum_{t \in q} IDF(t)\times TF(t,d),$$
which is a sum of all the term scores for a given document $d$ and query $q$.

##### BM25 Term Frequency
Takes a document id and a term and outputs the term frequency with a saturation by taking into account the average length of a document. 

Optional arguments include the tuneable parameters `k` (default = 1.5) and `b` (default = 0.75).

Example: 
```
Input:
	cli/keyword_search_cli.py bm25tf 54 "dinosaur" 2 0.5

Output:
	BM25 TF score of 'dinosaur' in document '54': 2.53
```
where `document id = 54` is "Jurassic Park", `term = "dinosaur"`, `k = 2`, and `b = 0.75`.

##### BM25 Inverse Document Frequency
Takes a term and outputs the BM25 inverse document frequency score.

Example:
```
Input:
	cli/keyword_search_cli.py bm25idf "character"

Output:
	BM25 Inv-DF score of 'character' is: 5.99

```

##### Term Frequency-Inverse Document Frequency (TF-IDF)
Takes a document id and a term and outputs the TF-IDF score.

Example:
```
Input:
	cli/keyword_search_cli.py tfidf 3142 "gun" 

Output:
	TF-IDF score of 'gun' in document '3142': 6.16
	
```
where `document_id = 3142` is "The Matrix".

##### Inverse Document Frequency
Takes a term and outputs the inverse document frequency score across the document dataset.

Example:
```
Input:
	cli/keyword_search_cli.py idf "character"

Output:
	Inverse document frequency of 'character': 5.95
	
```

Explanation:
The classical inverse document frequency, which is calculated with:
$$
\text{IDF}(t) = \log\left(\frac{N}{n_{t}}\right),
$$
where $t$ is the term, $N$ is the number of documents in the document dataset, and $n_{t}$ is the number of documents that contain the term. 

This formula has a major error in that the denominator can be 0. To fix this we add one to $n_{t}$, such that the denominator becomes $n_{t} + 1$.

The BM25 rank algorithm fixes this with a smoothing (see: BM25 IDF).
##### Term Frequency
Takes a document id and a term and outputs the term frequency.

Example:
```
Input:
	cli/keyword_search_cli.py tf 54 "dinosaur"
	
Output:
	'dinosaur' has frequency: 10 for movie: 'Jurassic Park'
	
```

Explanation:
This command calculates the classical term frequency, which is prone to giving relevancy to longer documents and less relevancy to shorter documents. This is due to the term having a higher chance of being in a longer document and a lower chance of being in shorter document. 

The BM25 rank algorithm fixes this by normalizing with respect to the document length and average document length in a given document dataset (see: BM25 TF).
##### Build
Builds an inverted index for movies and caches the index mapping and document mapping.

Example:
```
Input:
	cli/keyword_search_cli.py build
	
Output:

```

##### Search
Takes a query and outputs **first** 5 movie titles and their respective id.

Example:
```
Input:
	cli/keyword_search_cli.py search "purple dinosaur"
	
Output:
	Title: Gnomeo & Juliet ID: 221
	Title: Eternal Darkness: Sanity's Requiem ID: 341
	Title: Trespass ID: 474
	Title: Sybil ID: 667
	Title: The Sandlot 2 ID: 1060
	
```

Explanation:
A classical keyword search which does not have a score to rank results; it will simply output the **first** five results, which is not very helpful when using a very general term. 

The BM25 search should be used instead for ranking.