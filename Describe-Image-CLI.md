Takes an image path and a query and returns a rewritten query to better match the image for search.

Arguments:

--image:
	The file path for the image to be embedded.
	
--query:
	The query to be embedded.

Example:
```bash
Input:
	cli/describe_image_cli.py --image data/paddington.jpeg --query 'bear in London'
	
Output:
	Rewritten query: Paddington Bear movie science in London
	
```
