# meeting-prep-agent

A pre-call research brief generator for B2B sales reps. Give it a company domain and the prospect's name; get back a one-page markdown brief with recent news, funding, open roles, the prospect's background and competitive framing.

> **Status: scaffold.** Today this is a deterministic planner loop over five tools that return fixture data, plus a markdown template. It makes no LLM or network calls yet. Next steps are real data sources for the tools and a Claude call to write the TL;DR and talk tracks. See [Roadmap](#roadmap).

## The GTM problem this solves

Thirty minutes before every demo, a rep does the same fifteen Google searches in a different order and copy-pastes the results into a Notion doc. The brief that results is the same shape every time. The goal is to make that prep a single command that produces a brief formatted for skimming on a phone before the call.

## Quick start

```bash
pip install -r requirements.txt
pip install -e .
python -m meetingprep.cli prep --domain notion.so --prospect "Sara Patel"
```

The fixture data covers one example company and one example person. It is invented for testing: the headlines, people and figures are not real.

## Architecture

```mermaid
flowchart LR
    A[CLI / API call] --> B[Planner node]
    B --> C{What do I still need?}
    C -->|news| D[news_search tool]
    C -->|jobs| E[jobs_fetch tool]
    C -->|funding| F[funding_lookup tool]
    C -->|people| G[people_lookup tool]
    D --> C
    E --> C
    F --> C
    G --> C
    C -->|enough| H[Writer node]
    H --> I[Markdown brief]
```

The planner is currently a plain Python loop that calls each tool once and stops. `docs/ADR-001-langgraph-vs-raw-orchestration.md` weighs moving to LangGraph once tools run in parallel or need conditional branches.

## Tools the agent has

| Tool | Purpose |
|---|---|
| `news_search` | Recent news headlines for a company |
| `jobs_fetch` | Open roles from the company's careers page |
| `funding_lookup` | Last funding round and valuation |
| `people_lookup` | Title, tenure, recent moves for a person |
| `competitor_compare` | Two-sentence framing vs each known competitor |

All five tools return fixture data, so the repo runs end-to-end without API keys or network access.

## Layout

```
src/meetingprep/
  agent.py        Planner loop: pick next tool -> call it -> repeat until done
  tools.py        Tool definitions + mock implementations
  writer.py       Markdown brief template
  cli.py
docs/
  ADR-001-langgraph-vs-raw-orchestration.md
tests/
```

## Roadmap

1. Real sources behind the tools (news search API, careers-page fetch, funding data).
2. A Claude call that writes the TL;DR and three talk tracks from the fetched evidence, citing which tool result each claim came from.
3. Parallel tool calls, and the LangGraph decision in ADR-001 revisited at that point.

MIT.
