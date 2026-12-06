# CLAUDE.md

Research collection on documented harms from LLMs and AI chatbots to users. Public repo: `baobab-tech/research-ai-harms`.

## Layout

- `docs/research/NN-topic.md`: one file per theme, the source of truth. Edit these by hand or with agents.
- `docs/research/NN-topic.csv`, `all.md`, `all.csv`: generated. Never edit; regenerate.
- `docs/research/extract_to_csv.py`: parses the numbered MD files and writes every generated file.
- `docs/research/mit_taxonomy.json`: maps each theme and `##`/`###` heading to MIT AI Risk Repository subdomain codes, written to the `mit_subdomain` CSV column. When you add or rename a heading, add it here if the theme default code does not fit.
- `docs/arxiv-api.md`, `docs/openalex-api.md`: API notes for finding papers.
- `README.md`: theme list grouped by category, methodology, last update date.

## Regenerate generated files

Run after any change to a numbered MD file:

```bash
python3 docs/research/extract_to_csv.py
```

## Entry format

The script parses bullets by these markers. Keep each bullet on one line, one blank line between bullets.

- Academic: `- <finding with numbers>. **Reference:** Author A et al. (2026). "Exact Title." *Journal*. [Link](url)`
- Case or news: `- <factual description with date and place>. **Source:** [Headline - Publication](url)`

Bullets without `**Reference:**` or `**Source:**` (risk factors, research gaps) are kept in the MD and skipped in the CSV.

## Rules for adding research

- Every entry needs a URL that was seen in search results or fetched. Never invent authors, titles, numbers or outcomes.
- Prefer primary sources: journal page, arXiv abstract page, court docket, government release.
- Check for duplicates by URL and title before adding.
- When a lawsuit or statistic changes, update the existing bullet or add a follow-up bullet; do not leave stale status.
- No self-harm methods, dosing details or working exploit payloads.
- Keep file numbers and names stable: external links point to them. Add new themes as new numbers.

## Updating

Parallel sub-agents work well: one agent per group of theme files, each told to edit only its own files. Regenerate and update the date in `README.md` after they finish.
