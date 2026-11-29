# AGENTS.md

## How the site is built

1. `main.py` fetches data from external APIs and web pages (SSB, OECD, Norges Bank, NBIM) and writes CSV files to `sources/<provider>/`. These CSV files are gitignored.
2. `npm run sources` loads the CSV files into Evidence.
3. `npm run build:strict` builds the static site from the Markdown files in `pages/` into `build/`.

CI (`.github/workflows/ci.yml`) runs pre-commit, `main.py`, `npm clean-install`, `npm run sources` and `npm run build:strict`. Netlify deploys with `build.sh`. Run the same steps locally to test a change.

## Conventions

- Use Node.js and npm, not Bun. Bun reads the `trim@<0.0.3` override in `package.json` differently across versions, which broke frozen installs in CI.
- Prefer explicit command names over abbreviations, for example `npm clean-install` rather than `npm ci`.
- When adding or bumping a GitHub Action, check its latest major version instead of going from memory.
- Prefer fixing the root cause over working around a tool's quirks.

## Scraped data is fragile

External sources change without notice, so `main.py` is the most common thing to break.

- NBIM: `parse_petroleum_fund_data` reads the fund's value from the `<script type="application/json" data-highchart>` blocks on the fund value page. It picks the chart with both a "Total" and an "Inflows (after management costs)" series. Dates are epoch milliseconds. The current year is left out, since its value is a year-to-date valuation rather than a year-end one.
- SSB: table 03013 is deprecated. CPI combines table 03013 before 2026 with table 14700 from 2026 onwards.

When a source breaks, compare the parsed output with the existing CSV in `sources/` to check that historical values are unchanged.
