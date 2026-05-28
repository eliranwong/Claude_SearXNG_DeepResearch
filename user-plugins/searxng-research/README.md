# SearXNG Research Plugin

Privacy-focused web search and deep research using local SearXNG instance.

## Skills Included

### `/web-search` - Quick Web Search
Search the web using your local SearXNG instance for privacy-respecting results.

**Usage:**
```
/web-search <query>
```

**Example:**
```
/web-search Claude AI models 2026
```

### `/deep-research` - Comprehensive Research
Conduct in-depth research combining SearXNG search with WebFetch content analysis.

**Usage:**
```
/deep-research <topic> [depth:quick|medium|deep] [focus:"specific aspect"]
```

**Examples:**
```
/deep-research quantum computing
/deep-research machine learning depth:deep
/deep-research climate change focus:"recent policy changes"
```

**Depth Levels:**
- `quick`: 3-5 sources, ~5-10 minutes
- `medium`: 5-10 sources, ~10-20 minutes  
- `deep`: 10-15+ sources, ~20+ minutes

## Requirements

- SearXNG instance running at `http://localhost:4000`
- Test with: `curl http://localhost:4000/search?q=test&format=json`

## Installation

This plugin is already installed. After restarting Claude Code, the skills will be available as:
- `/web-search`
- `/deep-research`

## Privacy Features

- All searches go through your local SearXNG instance
- No tracking or profiling
- Results aggregated from multiple search engines
- Complete control over data

## Version

1.0.0
