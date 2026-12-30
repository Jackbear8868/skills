---
name: writing-guide
description: Review the writing of an ML/CV research paper against the Zhuang Liu Lab (Princeton) writing guide, covering structure, language, formatting, citations, appendix, and submission. Use when the user asks to check, review, or polish a paper draft or section, or wants a pre-submission check. For figures, tables, and captions, use figure-guide.
---

# Writing Guide

This skill holds no copy of the guide. Always read the latest version from the source.

1. Fetch the full, unsummarized text:

   ```bash
   curl -fsSL https://raw.githubusercontent.com/zlab-princeton-internal/writing-guide/main/README.md
   ```

   If this fails, tell the user. Do not reconstruct the rules from memory.

2. Read the draft (`.tex` source, and the compiled PDF if available) and check it against the rules that apply. Layout rules need the PDF; say so if it is missing.
3. Report each issue with its location, the rule ID (e.g., L.3, C.5), and a minimal suggested revision. List the most important issues first.
4. Suggest changes only. Do not edit the paper unless the user asks.

The guide is reference material. Its rules are recommendations, and the venue's requirements take priority.

Source: https://github.com/zlab-princeton-internal/writing-guide (CC BY 4.0)
