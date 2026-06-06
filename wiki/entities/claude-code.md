---
tags: [product, tool, ai, agent, anthropic]
sources: [Claude Code killed video editors?!.md]
created: 2026-06-06
updated: 2026-06-06
---

# Claude Code

Anthropic's agentic coding tool, used in the source as the engine of a YouTube
video editing pipeline. In [[Charlie Hills]]'s workflow, Claude Code reads a
[[Brand Kit as Source of Truth|brand kit]], writes the HTML that [[HyperFrames]]
renders into video, and handles thumbnail generation.

## Role in the pipeline

- Installs the [[HyperFrames]] skill and project catalogue.
- Reads the brand kit and writes on-brand HTML compositions from a short prompt ("Edit this video").
- Makes natural-language edits inside the HyperFrames browser preview.
- Drives thumbnail creation: scraping via the [[Apify]] MCP server, pattern analysis, and generation via the [[Gemini API]].

The source frames Claude Code as capable of replacing manual video editing
entirely for the author's use case ("I record, Claude edits, I publish").

## Related

- [[HyperFrames]] — the framework Claude Code writes for.
- [[video-use]] — an alternative open-source cutter Claude Code can drive.
- [[AI Content Pipeline]] — the overall workflow pattern.
- Source: [[Claude Code Killed Video Editors?!]]
