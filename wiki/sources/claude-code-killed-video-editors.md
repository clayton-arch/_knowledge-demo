---
tags: [claude-code, video-editing, content-creation, youtube, ai-workflow, hyperframes]
sources: [Claude Code killed video editors?!.md]
created: 2026-06-06
updated: 2026-06-06
---

# Claude Code Killed Video Editors?!

**Source:** Claude Code killed video editors?!.md
**Date ingested:** 2026-06-06
**Type:** article (newsletter)
**Author:** [[Charlie Hills]]
**Published:** 2026-05-30 (charliehills.substack.com)

## Summary

A how-to walkthrough of [[Charlie Hills]]'s end-to-end YouTube video editing
pipeline built on [[Claude Code]]. The author records footage, hands the edit to
Claude, and publishes a finished video plus thumbnail with minimal manual work.

The pipeline is a six-step process:

1. **Install the tool** — install [[Claude Code]], then `npx skills add heygen-com/hyperframes`, then scaffold a project with `npx hyperframes init my-video`.
2. **Drop in the brand kit** — a single brand file ([[Brand Kit as Source of Truth|brand kit]]) becomes Claude's source of truth.
3. **Drop in the catalogue** — install [[HyperFrames]]'s 80+ pre-built blocks (one-off per project).
4. **Record and edit** — cut footage in [[Tella]] (or the open-source [[video-use]]), then prompt Claude with "Edit this video."
5. **Preview, then render** — refine in a visual browser editor (`npx hyperframes preview`), then `npx hyperframes render` to output MP4.
6. **Generate the thumbnail** — scrape competitor thumbnails via the [[Apify]] MCP server, analyze winning patterns, generate variations with the [[Gemini API]].

The whole pipeline runs in 10–30 minutes, most of it the final render. Hills
claims it took his channel from 0 to 3k subscribers and 350k+ views, and that
all his content (LinkedIn infographics, carousels, YouTube) now runs through
this system.

## Key Claims

- [[HyperFrames]] is [[HeyGen]]'s open framework for turning HTML into video.
- The brand kit is "the most important file in the pipeline" — it stops brand drift across videos.
- The edit instruction to Claude is genuinely three words: "Edit this video."
- Click-to-edit in the browser preview handles the "last 10%" without writing prompts.
- The full pipeline runs in 10–30 minutes on a MacBook; the render is the slow step.
- Thumbnails "kill more videos than scripts do"; generate three variations and A/B test.
- The pipeline took the channel from zero to 3k subscribers and 350k+ views.

## Entities Mentioned

- [[Charlie Hills]] — author; runs the MarTech AI newsletter.
- [[Claude Code]] — the agent driving the whole pipeline.
- [[HyperFrames]] — HTML-to-video framework at the core of the workflow.
- [[HeyGen]] — company behind HyperFrames.
- [[Tella]] — browser-based screen/camera recorder used to cut footage.
- [[video-use]] — free open-source repo for cutting footage with Claude.
- [[Apify]] — MCP server used to scrape competitor thumbnails.
- [[Gemini API]] — used to generate thumbnail variations.

## Concepts Covered

- [[HTML-to-Video Rendering]] — writing HTML that a renderer converts into video.
- [[AI Content Pipeline]] — footage-in, finished-asset-out content machine.
- [[Brand Kit as Source of Truth]] — one brand file that keeps every render on-brand.
- [[Thumbnail Optimization Workflow]] — scrape, analyze, generate, A/B test.

## Notes

The article closes with promotional content (a "Claude Content Engine" waitlist
and a sponsored mention of Stanley, a LinkedIn posting tool). These are
advertising and are recorded here only as minor mentions.
