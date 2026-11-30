# Shell

This copy of Silvertrail's docs holds only what applies to Kirby. The other platforms have their own, listed in https://silvertrail.marcwieland.name/llms.txt.

The shell shows what is active and where each value comes from, so a person or an agent can check their own work. Its output is written to be read by both.

The commands need [Kirby CLI](https://github.com/getkirby/cli).

| Command | What it does |
| --- | --- |
| `kirby silvertrail:validate` | Lists what the config gets wrong, or says it is fine. Run it after each change until it reports no problem. |
| `kirby silvertrail:services` | Lists the services with their group, consent and hosts. |
| `kirby silvertrail:settings` | Lists every setting with its value and its source: `code`, `panel` or `default`. |
| `kirby silvertrail:ask-again` | Asks every visitor again on their next page view, prints the new revision and empties the page cache. Silvertrail does this by itself whenever the set of services changes. |
| `kirby silvertrail:styling-brief` | Prints a brief for an AI to write `site/silvertrail/silvertrail.css`, with this site's layout, tokens and current file. Add the look you want at its end. |
| `kirby silvertrail:html-check` | Lists what the HTML of each page loads from other hosts before consent, without running JavaScript. The [Leak check](leak-check.md#on-the-shell) describes it. |
| `kirby silvertrail:records export --file=records.csv` | Exports the consent records as CSV, to the standard output without `--file`. |
| `kirby silvertrail:records prune` | Drops the records past `retention_days` at once. |

