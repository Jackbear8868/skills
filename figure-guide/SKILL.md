---
name: figure-guide
description: Create or review figures, plots, diagrams, tables, and captions for an ML/CV research paper following the Zhuang Liu Lab (Princeton) figure and table guide. Use when the user asks to make, improve, or check a paper figure, matplotlib plot, method diagram, LaTeX table, or caption. For the paper's text, use writing-guide.
---

# Figure & Table Guide

This skill holds no copy of the guide. Always read the latest version from the source.

1. Fetch the full, unsummarized text:

   ```bash
   curl -fsSL https://raw.githubusercontent.com/zlab-princeton-internal/figure-guide/main/README.md
   ```

   If this fails, tell the user. Do not reconstruct the rules from memory.

2. Image and code paths in the guide are relative. To open an example, prefix it with `https://raw.githubusercontent.com/zlab-princeton-internal/figure-guide/main/`.
3. When creating a figure or table, follow the sections that apply, then render it and look at the result before finishing. Never invent data.
4. When reviewing, look at the rendered figure or PDF, not only the source. Report each issue with its location, the guide section (e.g., Font, Plots, Tables), and a specific fix. Do not edit the files unless the user asks.

The guide is reference material. Its rules are recommendations, and the venue's requirements take priority.

Source: https://github.com/zlab-princeton-internal/figure-guide (CC BY 4.0)
