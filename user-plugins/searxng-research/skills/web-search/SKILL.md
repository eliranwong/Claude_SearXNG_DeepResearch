---
name: web-search
description: Search the web using local SearXNG instance instead of built-in web search
version: 1.0.0
---

# Web Search Skill (SearXNG)

Use this skill when the user asks you to search the web, look up information online, or find current information. This skill uses a local SearXNG instance for privacy-respecting web search.

## Usage

This skill should be invoked for:
- "search for X"
- "look up Y online"
- "find information about Z"
- "what are the latest news about X"
- Any request requiring current web information

## Parameters

- **query** (required): The search query
- **num_results** (optional): Number of results to return (default: 10)
- **categories** (optional): SearXNG categories to search (general, news, images, videos, etc.)

## Instructions

When this skill is invoked:

1. **Execute the search** using the local SearXNG API at `http://localhost:4000/search`
   - Use `curl` with JSON format: `curl -s "http://localhost:4000/search?q={query}&format=json&pageno=1"`
   - Parse the JSON response to extract results

2. **Process results** from the JSON response:
   - Extract: title, url, content/snippet, engine
   - Handle potential errors (server down, no results, etc.)
   - Format results clearly with titles, URLs, and snippets

3. **Present findings** to the user:
   - Provide a brief summary answering their query
   - List relevant results with:
     - **Title** (bold)
     - URL (markdown link)
     - Snippet/description
   - Include a "Sources:" section at the end

4. **Error handling**:
   - If SearXNG is not responding, inform the user and suggest checking if the service is running
   - If no results found, try rephrasing the query or inform the user
   - If JSON parsing fails, show the raw response for debugging

## Example Flow

```bash
# Search query
curl -s "http://localhost:4000/search?q=Claude%20AI%20models&format=json&pageno=1"

# Parse JSON and extract: results[].title, results[].url, results[].content
# Present formatted results to user
```

## Notes

- SearXNG respects privacy and doesn't track users
- Results are aggregated from multiple search engines
- The local instance should be running at http://localhost:4000
- Supports various categories: general, images, videos, news, music, files, etc.
- Can handle special queries like site:example.com or date-based filters
