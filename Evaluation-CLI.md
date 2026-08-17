Compares $n$ search results (from `rrf-search`) to a 'golden' dataset, where $n$ is set by the optional argument `--limit` (default = 5), and calculates the precision, recall, and F1 score. Outputs the test-case query, precision, recall, F1 score, the retrieved documents, and the relevant documents set by the golden dataset.

Example:
```
Input:
	cli/evaluation_cli.py --limit 4
	
Output:
	k=4
	- Query: cute british bear marmalade
	  - Precision@4: 0.25
	  - Recall@4: 1.00
	  - F1 Score: 0.40
	  - Retrieved: ['Paddington', 'The Duchess', ...]
	  - Relevant: ['Paddington']
	- Query: talking teddy bear comedy
	  - Precision@4: 0.50
	  - Recall@4: 1.00
	  - F1 Score: 0.67
	  - Retrieved: ['Ted', 'Ted 2', ...]
	  - Relevant: ['Ted', 'Ted 2']
	...
	
```