# site-speed

**Agent skill for auditing and fixing website speed** - Core Web Vitals (LCP, INP, CLS, FCP, TBT, TTFB) and 69 checks, ranked by real seconds saved.

סקיל לבדיקה ושיפור מהירות של אתרים ואפליקציות: מודד, מדרג לפי שניות שנחסכות, ונותן תיקון מדויק לכל ממצא.

## What it does
- Measures the site (PageSpeed / Lighthouse, an in-page collector, and a server-side scan).
- Finds where the site is really served from and what the distance to the visitors' country costs.
- Runs all 69 checks: server location, rendering, JavaScript, third parties, images, video, fonts, caching, CDN, navigation, interaction, animation and monitoring.
- Writes a report in three tiers - **Critical**, **Should improve**, **Optional** - each item with its estimated gain and a ready-to-paste fix prompt.
- In fix mode, applies the chosen fixes safely and re-measures before/after.

## Works with
- Sites built with AI builders: Lovable, Claude, Base44, Bolt, v0, Replit, Cursor.
- React / Next.js / Vue apps, Supabase / SQL and API latency.
- WordPress (plugin settings and snippets).

## Modes
| Mode | When | What happens |
|------|------|--------------|
| **Audit** | "check / audit my site" | Measure and report only. Nothing on the site is changed. |
| **Fix** | "fix these items" / "speed it up" | Small reversible changes, build/tests, re-measure, before/after report. |

## Install
Copy the folder into your skills directory:

```bash
git clone https://github.com/openforge-lab/site-speed.git /tmp/site-speed && cp -r /tmp/site-speed/site-speed ~/.claude/skills/
```

Or upload the folder as a skill in Claude (Settings → Capabilities → Skills).

## Usage
Ask in plain words, for example:
- "Check the speed of https://example.com"
- "Why is my site slow?"
- "בדיקת מהירות לאתר שלי לפני השקה"

## Contents
```
SKILL.md                     Skill instructions (entry point)
references/
  checklist.md               The 69 checks: detect, impact, tier, fix prompt
  impact-analysis.md         Ranking by seconds saved and the report template
  server-location.md         Where the site is served from and the latency cost
  principles.md              Why each check matters
  platforms.md               AI builders: what can and can't be changed
  wordpress.md               The checks applied to WordPress
  fixing.md                  Fix mode: safety rules and verification
scripts/
  scan.py                    Server-side scan (redirects, TTFB, CDN, --psi, --from IL)
  lighthouse_runs.mjs        Repeated Lighthouse runs, median and budget check
assets/
  collect.js                 In-page collector (run in the browser console)
  budget.json                Performance budget
  safelist-*.txt, *.php      WordPress helpers
```

## Requirements
- Python 3 (standard library only) for `scan.py`.
- Node 18+ and Chrome/Chromium for `lighthouse_runs.mjs` (optional).

## License
MIT - see [LICENSE](LICENSE).
