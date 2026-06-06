---
tags: [concept, video, html, rendering, ai-workflow]
sources: [Claude Code killed video editors?!.md]
created: 2026-06-06
updated: 2026-06-06
---

# HTML-to-Video Rendering

The approach of authoring video as **HTML compositions** that a renderer then
converts into a finished video file. Instead of editing on a timeline, you (or an
AI) write HTML/CSS describing scenes, layouts, and animations; the renderer turns
that markup into an MP4.

This is the core idea behind [[HyperFrames]], where the flow is: write a brief →
[[Claude Code]] writes the HTML → HyperFrames renders the output.

Because the video is "just" HTML, an LLM that already writes markup can produce
and edit video, and a [[Brand Kit as Source of Truth|brand kit]] can be applied
uniformly across every render.

## Related

- [[HyperFrames]] — a framework implementing this approach.
- [[Brand Kit as Source of Truth]] — applied during HTML authoring.
- [[AI Content Pipeline]] — the broader workflow this fits into.
- Source: [[Claude Code Killed Video Editors?!]]
