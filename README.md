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

## Related work

| Project | What it holds | How this repo relates |
|---|---|---|
| [MIT AI Risk Repository](https://airisk.mit.edu/risks) | Over 1,600 risks extracted from 65 published frameworks, classified by a causal taxonomy and a domain taxonomy of 7 domains and 24 subdomains | Every entry here carries an `mit_subdomain` code from that domain taxonomy |
| [MIT AI Incident Tracker](https://airisk.mit.edu/ai-incident-tracker) | Over 1,300 news-reported incidents from the AI Incident Database, classified by an LLM by risk domain, cause and harm severity | Counts incidents across all AI risks; this repo holds the studies, clinical reports and legal status behind one slice of them |
| [MIT AI Governance Map](https://airisk.mit.edu/ai-governance) | AI laws, policies and standards mapped to MIT risk categories | Theme 13 tracks lawsuits and laws on chatbot harms specifically, with current case status |
| [AI Incident Database](https://incidentdatabase.ai/) | Crowd-submitted reports of AI incidents | Source for the MIT tracker; news case reports here may also appear there |

Scope of this repo: harms to the people who use conversational AI, AI companions and AI agents, with every entry sourced. Use the MIT resources for the wider risk landscape and for incident counts.

### MIT subdomain codes

[`mit_taxonomy.json`](docs/research/mit_taxonomy.json) maps each theme and section heading to MIT subdomains; the generator writes them to the `mit_subdomain` column of every CSV. Codes are set per section, not per entry, so an entry can carry a code that fits its section better than the entry itself. Codes in use:

| Code | MIT subdomain | Entries |
|---|---|---|
| 1.2 | Exposure to toxic content | 267 |
| 2.1 | Compromise of privacy by obtaining, leaking or correctly inferring sensitive information | 6 |
| 2.2 | AI system security vulnerabilities and attacks | 11 |
| 3.1 | False or misleading information | 124 |
| 3.2 | Pollution of information ecosystem and loss of consensus reality | 63 |
| 4.1 | Disinformation, surveillance, and influence at scale | 60 |
| 4.3 | Fraud, scams, and targeted manipulation | 103 |
| 5.1 | Overreliance and unsafe use | 701 |
| 5.2 | Loss of human agency and autonomy | 309 |
| 7.1 | AI pursuing its own goals in conflict with human goals or values | 14 |
| 7.2 | AI possessing dangerous capabilities | 5 |
| 7.3 | Lack of capability or robustness | 43 |

Taxonomy source: MIT AI Risk Repository, CC BY 4.0.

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
    ├── mit_taxonomy.json  # theme/heading -> MIT subdomain codes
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
