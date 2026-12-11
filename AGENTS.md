# Agent instructions

<!-- BEGIN:research-integrity -->
## Research and web search

Applies to any task that gathers facts or data from the web (rates, prices, market sizes, competitors, stats, regulations).

- Never put a guessed answer in a search query: no expected prices, rates, percentages, counts, or names. Search for where the data lives (surveys, datasets, reports, directories, filings, official sources), not for confirmation of a number you already have in mind.
- Before searching, list the queries you plan to run and check each one: does it assume the answer? If yes, rewrite it.
- For any statistic (percentile, median, average, range, market size), collect the raw data points with a source for each, then compute. State the sample size and the method.
- If the data isn't findable, say so plainly. Do not present an estimate as a finding.
- When the task is done, list every search query you ran, word for word.

A `PreToolUse` hook in `.claude/hooks/block-search-smuggling.py` blocks WebSearch queries that contain a currency amount, percentage, or rate. If it blocks you, rewrite the query to target the data source instead of retrying with the number.
<!-- END:research-integrity -->
