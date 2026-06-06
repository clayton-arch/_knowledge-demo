---
tags: [concept, youtube, thumbnails, ai-workflow, growth]
sources: [Claude Code killed video editors?!.md]
created: 2026-06-06
updated: 2026-06-06
---

# Thumbnail Optimization Workflow

A sub-pipeline for generating high-performing YouTube thumbnails using AI, on the
premise that "thumbnails kill more videos than scripts do."

## Steps (from the source)

1. Pick five YouTubers whose thumbnails you admire.
2. Connect the [[Apify]] MCP server to [[Claude Code]].
3. Ask Claude to scrape every thumbnail from those five channels.
4. Have Claude analyze the patterns across the top performers — face position, expression, font choice, colour blocks, text length.
5. Upload a photo of yourself.
6. Generate thumbnail variations using the [[Gemini API]].

Claude reports the format that wins in your niche. The author's rule: generate
three variations, A/B test them, ship.

## Related

- [[Apify]] — scrapes competitor thumbnails.
- [[Gemini API]] — generates the variations.
- [[AI Content Pipeline]] — the final stage of the larger pipeline.
- Source: [[Claude Code Killed Video Editors?!]]
