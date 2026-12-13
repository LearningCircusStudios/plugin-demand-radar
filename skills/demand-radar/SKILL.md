---
name: demand-radar
description: This skill should be used when the user asks "what plugins are most popular", "most installed Claude plugins", "what plugin should I build", "find plugin gaps", "run the demand radar", "trending MCP servers", or wants a ranked list of plugin or MCP tool ideas backed by install, download and GitHub data.
---

# Plugin Demand Radar

Produce a scored, evidence-backed report of plugin and MCP tool demand, ending in a BUILD / BEAT / SKIP gap list. Use public data only. Never sign in, install, submit or post anything.

## Step 1. Claude install numbers (the anchor)

1. Fetch `https://raw.githubusercontent.com/anthropics/claude-plugins-official/refs/heads/stats/stats/plugin-installs.json`. It returns `generated_at`, `metrics.total_plugins` and `plugins[]` with `plugin` (name@marketplace) and `unique_installs` (all-time).
2. Sort by `unique_installs`. Keep the top 50 (or the count the user asks for).
3. If the user has a previous radar report in the conversation or a file they point to, compute movement (installs gained, rank change). Otherwise state that this is a baseline run and movement starts next time.
4. Group plugins into categories (coding, design, data, marketing, sales, ops, docs, integrations, other) from their names and directory descriptions at `https://claude.com/plugins`.

## Step 1b. Find candidates that are not on Claude yet

BUILD ideas cannot come from the Claude list alone. Fetch the most popular MCP packages on npm (`https://registry.npmjs.org/-/v1/search?text=keywords:mcp-server&size=50&popularity=1.0`, and the same with `keywords:mcp`). Check each against the Claude stats file and directory. Any popular package with no matching Claude plugin is a BUILD candidate. To find which repository a Claude plugin points to, read its entry in `https://raw.githubusercontent.com/anthropics/claude-plugins-official/main/.claude-plugin/marketplace.json` (the file is large; read it in parts).

## Step 2. Cross-platform signals for each candidate

For the top candidates and any tool the user names, gather what is publicly available. Read `references/data-sources.md` for exact endpoints.

- npm weekly downloads and PyPI recent downloads for the tool's package or MCP server
- GitHub stars, forks, last push date, and stars gained in the last 30 days when visible
- MCP registry presence (official registry, Smithery, other directories)
- Whether the same tool exists for ChatGPT apps, Gemini / Antigravity, or other assistants (presence only; those stores do not publish install counts, so never invent numbers for them)

If a source is unreachable, record "not available" and continue. Never estimate a number that was not retrieved. Fetch tools may return a stored copy; when they report a retrieval date, use that date for the number, not today's date. Registry search results can repeat one server once per version: count each server name once.

## Step 3. Score

Score each tool 0 to 100 with the weights in `references/scoring.md`. Show the component scores so the user can audit the total.

## Step 4. Classify against the Claude directory

- **BUILD**: clear demand elsewhere (downloads, stars, presence on other assistants) and no equivalent Claude plugin.
- **BEAT**: a Claude plugin exists, but it has low installs relative to the category, is stale (no update in 6+ months), or covers the need poorly.
- **SKIP**: Claude is already well served by a high-install plugin.

## Step 5. Report

Write the report in this order:

1. **Summary**: 3 to 5 sentences. Top 3 opportunities and the single strongest signal behind each.
2. **Top 10 opportunities table**: Name | Class (BUILD/BEAT) | Score | Key evidence (numbers with source) | Why it is worth building.
3. **Claude leaderboard**: top installs with category, and the fastest movers if a previous run exists.
4. **Raw data**: every number with its source URL and retrieval date.
5. **Data gaps**: sources that failed or platforms with no public counts.

Every recommendation must say why: the demand evidence and what building it would capture. Date-stamp the report with the stats file's `generated_at` value. Offer to save it as a document the user can compare against next time.
