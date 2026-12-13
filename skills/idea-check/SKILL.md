---
name: idea-check
description: This skill should be used when the user asks "is there demand for a plugin that does X", "should I build a plugin for X", "does a Claude plugin for X already exist", "check my plugin idea", or wants one plugin idea validated against public install, download and GitHub data.
---

# Plugin Idea Check

Validate a single plugin idea in a few minutes.

1. Restate the idea in one line and pick 3 to 5 search terms for it.
2. Fetch the Claude install stats file (see the demand-radar skill's `references/data-sources.md`) and search the official directory at https://claude.com/plugins for existing plugins that cover the idea. List each match with its installs.
3. Search npm, PyPI, GitHub and the MCP registries for open-source tools doing the same job. Record downloads, stars and last update for the top 3.
4. Note whether equivalents are listed for ChatGPT apps or Gemini / Antigravity (presence only, no invented numbers).
5. Score the idea with the demand-radar `references/scoring.md` weights.
6. Give a verdict: **BUILD** (demand, no Claude equivalent), **BEAT** (Claude equivalent exists but is weak or stale; name what to do better), or **SKIP** (already well served; name the plugin to use instead).

Keep the answer short: verdict and score first, then the evidence table with source links, then the WHY in two or three sentences. Use only retrieved numbers.
