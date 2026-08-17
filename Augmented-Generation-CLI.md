# RAG (Retrieval Augmented Generation)
Perform RAG (search + generate answer)

Arguments:

query: 
	Search query for RAG.

Example:
```bash
Input:
	cli/augmented_generation_cli.py rag "Scary movie about a shark attacking a boat in the middle of the water"
	
Output:
	Search Results:
	- Jaws
	- 2-Headed Shark Attack
	- Bird of Paradise
	- Orca
	  
	RAG Response:
	The movie you're thinking of is **"2-Headed...
	
```
# Summarize
Uses an LLM to summarize the search results with respect to the query.

Arguments:

query:
	Search query for summary.

Example:
```bash
Input:
	cli/agumented_generation_cli.py summarize "Pirate adventure"
	
Output:
	LLM Summary:
	On Webflyx, *Muppet Treasure Island* delivers a...
	
```

# Citations
An LLM generates a response with citations.

Arguments:

query:
	Search query for response and citations.

Example:
```bash
Input:
	cli/augmented_generation_cli.py citations "Genius MIT"
	
Output:
	Search Results:
	- The Signal
	- Good Will Hunting
	- Aladin
	- Flowers for Algernon
	- A Beautiful Mind
	  
	LLM Answer:
	Based on the provided documents, the most relevant movie for "genius MIT" is **Good Will Hunting**.
	
	## Good Will Hunting (Movie ID: 2922)
	**Description:** Will Hunting (Matt Damon)...
	
	
```
# Question
An LLM answers a question query.

Arguments:

question:
	Question query for answer.

Example:
```bash
Input:
	cli/augmented_generation_cli.py question "Who plays the main character in Shrek?"
	
Output:
	Response:
		Mike Myers voices Shrek.
```