---
tags: [concept, workflow, content-creation, ai, automation]
sources: [Claude Code killed video editors?!.md]
created: 2026-06-06
updated: 2026-06-06
---

# AI Content Pipeline

A workflow pattern where raw input (footage, ideas) goes in and a finished,
on-brand deliverable comes out, with an AI agent doing the production work in
between. In the source, [[Charlie Hills]] calls it his "content machine" —
footage in, finished video and thumbnail out.

## The pipeline described in the source

1. Record and do the editorial cut in [[Tella]] (or [[video-use]]).
2. Hand the cut to [[Claude Code]] with a short prompt ("Edit this video").
3. Claude reads the [[Brand Kit as Source of Truth|brand kit]] and writes the [[HTML-to-Video Rendering|HTML]] composition.
4. Refine in the [[HyperFrames]] browser preview — click-to-edit for small fixes, natural language for big changes.
5. Render to MP4 (`npx hyperframes render`).
6. Generate the thumbnail via the [[Thumbnail Optimization Workflow]].

The whole pipeline runs in **10–30 minutes**, most of it the final render. The
author extends the same pattern to all his content — LinkedIn infographics,
carousels, and YouTube — and packages a pre-configured version as a product.

## Key principles from the source

- Keep human effort at the editorial stage (the cut), automate production.
- Set up reusable assets (brand kit, catalogue) once per project.
- Edit before rendering, since rendering is the slow step.

## Related

- [[Claude Code]] — the agent running the pipeline.
- [[HyperFrames]] — the rendering framework.
- [[Brand Kit as Source of Truth]] — the consistency mechanism.
- [[Thumbnail Optimization Workflow]] — the final stage.
- Source: [[Claude Code Killed Video Editors?!]]
