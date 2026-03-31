---
name: clawhub-publisher-stats
description: Fetch live ClawHub publisher metrics for a specific user, including published skills, author rank, total downloads, stars, current installs, all-time installs, comments, and top-skill breakdowns. Use when users ask for a ClawHub/OpenClaw author's published skill data, marketplace performance, install counts, download counts, star counts, or a per-skill metrics report.
---

# ClawHub Publisher Stats

Use this skill when the user wants marketplace data for a ClawHub publisher.

## Workflow

1. Run the bundled script:

```bash
python3 skills/clawhub-publisher-stats/scripts/fetch_clawhub_publisher_stats.py --user <handle> --limit 20 --format markdown
```

2. Use `--include-skill-pages` when the user needs per-skill install counts or comment counts:

```bash
python3 skills/clawhub-publisher-stats/scripts/fetch_clawhub_publisher_stats.py --user <handle> --limit 20 --include-skill-pages --format markdown
```

3. Use `--format json` when the user wants machine-readable output.

## Output Rules

- Always report the author aggregate block first when available:
  - rank
  - published skill count
  - total downloads
  - total stars
- Then report per-skill metrics for the returned skills.
- Call out source limitations explicitly:
  - the searchable API may return fewer skills than the aggregate author total
  - ClawHub public pages expose stars and comments, but may not expose a separate user rating field
- If skill-page fetches fail for some rows, keep the search API values and mark install/comment fields as unavailable.

## Notes

- Data is fetched live from public pages on each run.
- The script filters results to the exact publisher handle to avoid mixed search matches.
- Read `references/sources.md` only if you need to explain where the numbers come from.
