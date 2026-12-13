# Public data sources

| Signal | Endpoint | Notes |
|---|---|---|
| Claude plugin installs | https://raw.githubusercontent.com/anthropics/claude-plugins-official/refs/heads/stats/stats/plugin-installs.json | All-time unique installs for the official marketplace. Refreshed about daily. |
| Claude plugin directory | https://claude.com/plugins | Names, descriptions, categories. |
| npm weekly downloads | https://api.npmjs.org/downloads/point/last-week/<package> | Scoped packages keep the @scope/name form. |
| npm 30-day trend | https://api.npmjs.org/downloads/range/last-month/<package> | Compare first and last week for velocity. |
| PyPI downloads | https://pypistats.org/api/packages/<package>/recent | last_day, last_week, last_month. |
| GitHub repo | https://api.github.com/repos/<owner>/<repo> | stargazers_count, forks_count, pushed_at. Unauthenticated limit is 60 requests per hour; batch carefully. |
| Official MCP registry | https://registry.modelcontextprotocol.io/v0/servers?search=<term> | Presence and version. |
| Smithery | https://smithery.ai/search?q=<term> | Presence and any usage figure shown. |

Rules:
- Use only numbers actually retrieved. Mark anything else "not available".
- Record the retrieval date next to every number.
- ChatGPT apps, Gemini / Antigravity extensions and Grok do not publish install counts. Record presence (listed or not, featured or not) only.
