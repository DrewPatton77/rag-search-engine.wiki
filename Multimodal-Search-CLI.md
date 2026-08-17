# Image Search
Search for movie that best matches a prompted image.

Arguments:

image_path:
	Path of image to query and search on.

Example:
```bash
Input:
	cli/multimodal_search_cli.py image_search "data/paddington.jpeg"
	
Output:
	1. Paddington (similarity: 0.29)
	   Deep in the rainforests of Peru, a young bear...
	   
```

# Verify Image Embedding
Command to verify the image embedding

Arguments:

image_path:
	Path of image to query and search on.

Example:
```bash
Input:
	cli/multimodal_search_cli.py verify_image_embedding "data/paddington.jpeg"
	
Output:
	Embedding shape: 512 dimensions
	
```