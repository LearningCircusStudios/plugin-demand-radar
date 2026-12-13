# Demand score (0 to 100)

| Component | Weight | How to score |
|---|---|---|
| Claude installs or category rank | 30 | Percentile of unique_installs within its category. Tools not on Claude score this from the best equivalent's gap (0 if no equivalent, which favors BUILD). |
| Package downloads | 25 | npm or PyPI weekly downloads on a log scale: 100 = 0.3, 1k = 0.5, 10k = 0.7, 100k+ = 1.0, times 25. |
| GitHub momentum | 20 | Stars on a log scale (10 points max) plus recent activity (pushed in last 30 days = 5, 90 days = 3) plus visible star growth (up to 5). |
| Cross-assistant presence | 15 | 5 points per other assistant platform where an equivalent is listed (ChatGPT, Gemini / Antigravity, other), max 15. |
| Freshness and fit | 10 | Recent releases and a clear, specific user need. Explain the judgment in one line. |

Always show the component breakdown next to the total. When a component has no data, score it 0 and say so; do not redistribute weight silently.
