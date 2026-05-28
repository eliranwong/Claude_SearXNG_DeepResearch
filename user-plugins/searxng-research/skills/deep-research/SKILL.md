---
name: deep-research
description: Conduct comprehensive research on a topic using SearXNG and WebFetch to gather, analyze, and synthesize information
version: 1.0.0
---

# Deep Research Skill

Use this skill when the user requests thorough research, comprehensive analysis, or in-depth investigation of a topic. This skill combines SearXNG for discovery with WebFetch for detailed content analysis.

## Usage

Invoke this skill for:
- "research X thoroughly"
- "do a deep dive into Y"
- "investigate Z comprehensively"
- "I need detailed information about X"
- "give me a comprehensive analysis of Y"

## Parameters

- **topic** (required): The research topic or question
- **depth** (optional): Research depth level
  - `quick` (default): 1 search loop, 3-5 sources, ~5-10 minutes. Useful for quick fact-checking and summaries.
  - `medium`: 2 search loops (discovery + 1 gap analysis loop), 5-10 sources, ~10-20 minutes. Useful for balanced overviews.
  - `deep`: 3+ search loops (discovery + 2+ recursive deepening and contradiction-resolution loops), 10-15+ sources, ~20+ minutes. Useful for highly comprehensive and rigorous research.
- **focus** (optional): Specific aspects to focus on (e.g., "technical details", "recent developments", "historical context")
- **exclude** (optional): Domains, sources, or specific subtopics to avoid

## Research Process

### Phase 1: Initial Discovery (Search)

1. **Formulate advanced search queries** based on the topic, focus, and exclusions:
   - Generate a primary search query and 2-3 specific supplementary queries targeting different facets of the topic.
   - Use search engine syntax and SearXNG parameters where relevant:
     - Categories: `&categories=news` (for current events), `&categories=science` (for academic papers), or `&categories=it` (for tech/code).
     - Target exact phrasing: `"exact match phrase"`.
     - Exclusions: `-site:unreliable.com`.
     - Use SearXNG API: `curl -s "http://localhost:4000/search?q={query}&format=json"`
2. **Filter and prioritize results**:
   - Parse JSON response to extract URLs, titles, and snippets.
   - Grade and prioritize authoritative, reliable sources (e.g., official docs, academic publications, verified research reports, primary sources) over secondary or opinion-based blogs.
   - Filter results based on the `exclude` parameter and recency.
   - Select top N URLs based on the requested depth level.

### Phase 2: Content Extraction (Fetch)

3. **Fetch detailed content** from selected URLs using the `WebFetch` tool:
   - Use targeted prompts to extract high-value information:
     - "Extract key findings, data points, statistics, and direct quotes relevant to [topic]."
     - "Note the publication date, author affiliations, and any potential funding sources or conflicts of interest."
   - Handle extraction issues dynamically:
     - If a site is paywalled or blocked, attempt to search for an archive version (e.g., Wayback Machine) or fetch a mirrored source.
     - If a page is too long, first scan for sections/headers and target specific parts to manage context window efficiency.

### Phase 3: Recursive Deepening & Conflict Resolution

4. **Perform Structured Gap Analysis**:
   - Synthesize the initial batch of information and identify "knowledge gaps," "unanswered questions," or "missing timelines."
   - Identify conflicting claims or contradictions between different sources (e.g., source A states X happened in 2024, source B states it happened in 2025).
5. **Execute Follow-Up Search & Verification Loops**:
   - For `medium` and `deep` modes, formulate target queries addressing specific gaps/conflicts:
     - For contradictions: search for third-party verification (e.g., query: `"source A claim" vs "source B claim" timeline`).
     - For gaps: query specific subtopics found in the first phase.
   - Fetch and analyze follow-up sources. Repeat until gaps/conflicts are resolved or depth-specific loop limits are reached.

### Phase 4: Synthesis & Analysis

6. **Draft a structured, professional report** incorporating:
   - Strict inline numerical citations (e.g., `[1]`, `[2]`) mapping directly to the **Sources** section at the bottom.
   - Cross-source validation: highlight consensus and explicitly discuss remaining debates or contradictions.
   - A timeline of key events (rendered as a markdown table) for historical or fast-evolving topics.
   - A comparison matrix (rendered as a markdown table) when comparing multiple products, technologies, or viewpoints.
7. **Perform Quality Check**:
   - Check that every factual assertion, statistic, and quote has an inline citation.
   - Evaluate the bias and credibility of the sources, noting caveats where appropriate.

## Output Format

The research report must be output directly as standard markdown format. 

> [!IMPORTANT]
> Do NOT wrap the entire report in a markdown code block (i.e., do not start with ```markdown and end with ```). Output raw markdown directly so it renders correctly in the terminal/UI.

Structure the research report as follows:

# Research Report: [Topic]

**Research Depth**: [quick/medium/deep]
**Completed**: [timestamp]
**Sources Consulted**: [N]

## Executive Summary

[2-3 paragraphs synthesizing the key findings and providing high-level context]

## Key Findings

- [Major point 1]
- [Major point 2]
- [Major point 3]
...

## Comparison & Timeline Matrix (If Applicable)

| Aspect / Event | Source / Date | Description / Key Details |
| :--- | :--- | :--- |
| [e.g., Release Date] | [1], [3] | [Details on the event/specification] |

## Detailed Analysis

### [Theme/Subtopic 1]

[Detailed discussion with inline citations e.g., "According to [1], X is defined as... however [2] suggests Y..."]

### [Theme/Subtopic 2]

[Detailed discussion with inline citations]

...

## Recent Developments & Evolving Trends

[Latest information, dates, and current trends]

## Areas of Uncertainty & Contradictions

[What's debated, conflicting claims between sources, or requires further research]

## Sources

1. [[Title]](URL) - Brief description of the source, publication date (if available), and credibility notes.
2. [[Title]](URL) - Brief description of the source, publication date (if available), and credibility notes.
...

## Best Practices

1. **Source Diversity**: Aim for variety in source types (news, academic, technical docs, forums).
2. **Recency**: For current topics, prioritize recent content and filter by date.
3. **Verification**: Cross-reference important claims across multiple sources.
4. **Attribution**: Always cite specific sources for claims using numerical citations.
5. **Transparency**: If sources conflict, present both sides objectively.
6. **Efficiency**: For quick research, don't over-fetch; adjust depth appropriately.

## Error Handling

- If SearXNG is down: inform user and suggest alternatives.
- If WebFetch fails repeatedly: note the failure and continue with available sources.
- If no good sources found: expand search terms or inform user of limited information.
- If topic is too broad: ask user to narrow focus or break into multiple research sessions.

## Advanced Features

- **Comparative research**: Compare multiple topics side-by-side.
- **Temporal analysis**: Track how information has changed over time.
- **Citation network**: Identify frequently cited sources as authoritative.
- **Multi-lingual**: Use SearXNG's language features for non-English research.

## Example Queries

- "deep-research quantum computing recent advances depth:deep"
- "deep-research Claude AI models focus:technical architecture depth:medium"
- "deep-research sustainable agriculture exclude:opinion-sites"
