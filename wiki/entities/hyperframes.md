---
tags: [product, framework, video, html, open-source]
sources: [Claude Code killed video editors?!.md]
created: 2026-06-06
updated: 2026-06-06
---

# HyperFrames

An open framework from [[HeyGen]] for **turning HTML into video**. The workflow:
you write a brief, [[Claude Code]] reads it and writes the HTML, and HyperFrames
renders the output as a video (MP4).

## Usage

- Install as a Claude skill: `npx skills add heygen-com/hyperframes`
- Scaffold a project: `npx hyperframes init my-video` — produces a starter folder with `CLAUDE.md`, `AGENTS.md`, a sample `index.html`, meta files (`hyperframes.json`, `meta.json`), and `package.json`.
- Open the visual browser editor: `npx hyperframes preview` — a window with a timeline, layers, and a design panel, supporting both natural-language edits and click-to-edit.
- Render the final video: `npx hyperframes render` — the slow step, a few minutes.

HyperFrames ships a public catalogue of **80+ pre-built blocks and components**
that can be installed into a project as a one-off setup.

## Related

- [[HeyGen]] — the company behind HyperFrames.
- [[HTML-to-Video Rendering]] — the core concept it implements.
- [[Brand Kit as Source of Truth]] — the brand file HyperFrames renders against.
- Source: [[Claude Code Killed Video Editors?!]]
