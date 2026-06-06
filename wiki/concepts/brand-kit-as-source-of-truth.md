---
tags: [concept, branding, consistency, ai-workflow]
sources: [Claude Code killed video editors?!.md]
created: 2026-06-06
updated: 2026-06-06
---

# Brand Kit as Source of Truth

The practice of dropping a single **brand file** into an AI project so the agent
treats it as the authoritative reference for colors, fonts, and visual rules on
every output. The source calls it "the most important file in the pipeline."

You don't write anything new — you give the AI what you already have. Acceptable
forms named in the source:

1. A brand guide as a PDF
2. A few past designs
3. A website URL the AI pulls style from
4. A short markdown file of colours and fonts

[[Claude Code]] reads this file before writing a single line of
[[HTML-to-Video Rendering|HTML]], so every render snaps to the same colours and
fonts. The point: it stops the **brand drift** that comes from editing each video
by hand. Set it up once; every future video reads from it.

## Related

- [[AI Content Pipeline]] — where the brand kit lives.
- [[HyperFrames]] — renders against the brand kit.
- [[Claude Code]] — treats the file as source of truth.
- Source: [[Claude Code Killed Video Editors?!]]
