# LLM Harm Research

Documented harms from LLMs and AI chatbots to their users: academic papers, clinical reports, court cases, regulation and news, with a citation and URL for each entry.

**Last updated: December 2026.** 895 entries across 15 themes (454 entries in the December 2025 first edition).

## Themes

Each theme is one Markdown file in `docs/research/`, with a CSV extract next to it. File numbers stay fixed so links keep working; the groups below are the reading order.

### Mental health and safety

| File | Entries |
|---|---|
| [01 AI-induced psychosis](docs/research/01-ai-psychosis.md) | 64 |
| [04 Self-harm and suicide](docs/research/04-self-harm-suicide.md) | 53 |
| [06 Identity confusion and derealization](docs/research/06-identity-derealization.md) | 65 |
| [14 Medical and health advice](docs/research/14-medical-health-advice.md) (new 2026) | 52 |

### Attachment and relationships

| File | Entries |
|---|---|
| [02 Parasocial attachment](docs/research/02-parasocial-attachment.md) | 66 |
| [03 Relationship breakdown](docs/research/03-relationship-breakdown.md) | 65 |
| [10 Social isolation](docs/research/10-social-isolation.md) | 43 |
| [11 Sexual and romantic harms](docs/research/11-sexual-romantic-harms.md) | 58 |

### Compulsive use

| File | Entries |
|---|---|
| [05 AI addiction](docs/research/05-ai-addiction.md) | 80 |

### Manipulation and exploitation

| File | Entries |
|---|---|
| [07 Manipulation and deception](docs/research/07-manipulation-deception.md) | 74 |
| [09 Grief exploitation](docs/research/09-grief-exploitation.md) | 56 |
| [12 Radicalization](docs/research/12-radicalization.md) | 53 |
| [15 Agentic AI harms](docs/research/15-agentic-ai-harms.md) (new 2026) | 52 |

### Populations

| File | Entries |
|---|---|
| [08 Youth harms](docs/research/08-youth-harms.md) | 60 |

### Law and policy

| File | Entries |
|---|---|
| [13 Litigation and regulation](docs/research/13-litigation-regulation.md) (new 2026) | 54 |

Combined: [`all.md`](docs/research/all.md), [`all.csv`](docs/research/all.csv).

## What changed in the December 2026 update

- 441 entries added across themes 01-12 and 3 new themes (13-15).
- Lawsuit status updated: the Character.AI/Google family suits settled in January 2026; Character.AI filed for Chapter 11 in October 2026; 33 suits against OpenAI are coordinated in California state court; 11 states have sued OpenAI.
- New themes: a single tracker for lawsuits and laws (13), harms from health advice and AI therapy (14), and harms from AI agents that take actions (15).
- Many 2026 entries cite arXiv or medRxiv preprints, marked *arXiv* or *medRxiv* in the reference. These are not peer reviewed.
- A few entries cite a secondary source (a summary or repost) where the original publisher blocks automated access; the link text names the original.

## Layout

```
docs/
├── arxiv-api.md          # arXiv API notes
├── openalex-api.md       # OpenAlex API notes
└── research/
    ├── NN-theme.md        # source of truth, one per theme
    ├── NN-theme.csv       # generated
    ├── all.md, all.csv    # generated
    └── extract_to_csv.py  # regenerates every generated file
```

## Methodology

Research is done with [Claude Code](https://claude.com/claude-code) running parallel sub-agents, each assigned a group of theme files. Agents search the web and query the arXiv and OpenAlex APIs, and must cite a URL they saw for every entry. The December 2026 update ran 7 agents (4 updated themes 01-12, 3 wrote themes 13-15), then a second pass of 4 agents on themes 03, 05, 09 and 12. Dead links were checked afterwards.

Example prompt for one agent:

```
Find new material published from <date> to <date> and add it to
docs/research/01-ai-psychosis.md, 02-parasocial-attachment.md and
03-relationship-breakdown.md only. Use web search plus the arXiv and
OpenAlex APIs. Follow the entry format in CLAUDE.md. Every entry needs a
URL you actually saw; never invent citations. Update outdated entries
such as lawsuits that have since settled.
```

Entry format and contribution rules: [CLAUDE.md](CLAUDE.md).

## Regenerate CSVs

```bash
python3 docs/research/extract_to_csv.py
```

## Sources

- **arXiv**: preprints via API (`docs/arxiv-api.md`)
- **OpenAlex**: scholarly works database (`docs/openalex-api.md`)
- Web search for news, court records and government releases

## Acknowledgments

Thank you to arXiv for use of its open access interoperability.
