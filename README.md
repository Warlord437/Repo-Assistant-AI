<div align="center">

![Repo That Talks Back: ask any GitHub repo a question and get answers with file and line citations](assets/banner.svg)

**Point it at a GitHub repo. Ask how something works. Get an answer that cites the exact file and lines, or an honest "not enough evidence".**

[![Live demo](https://img.shields.io/badge/live%20demo-try%20it-22C55E?style=for-the-badge&labelColor=0F172A)](https://repo-assistant-ai.onrender.com/)

[![ci](https://github.com/Warlord437/Repo-Assistant-AI/actions/workflows/ci.yml/badge.svg)](https://github.com/Warlord437/Repo-Assistant-AI/actions/workflows/ci.yml)
[![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-3776AB?logo=python&logoColor=white)](pyproject.toml)
[![FastAPI](https://img.shields.io/badge/FastAPI-web%20UI-009688?logo=fastapi&logoColor=white)](rtalk/server.py)
[![Groq optional](https://img.shields.io/badge/LLM-Groq%20(optional)-F55036)](https://console.groq.com/keys)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

[Live demo](https://repo-assistant-ai.onrender.com/) · [Quick start](#quick-start) · [How it works](#how-it-works) · [Architecture](docs/architecture.md) · [Roadmap](#roadmap)

</div>

<img width="1465" height="831" alt="Repo That Talks Back web UI" src="https://github.com/user-attachments/assets/31a8aa1b-148c-45bc-81b9-08301d625cd9" />

## Why

Opening a new codebase usually means an hour of clicking through folders before you know where anything lives. Chatbots that "read your repo" answer fast, but you can't tell which parts they made up.

Repo That Talks Back indexes a repository and answers questions only from what it can point to. Every claim comes with a `file:start-end` citation. When the evidence isn't there, it says so instead of guessing.

## Features

| | Feature | What you get |
| --- | --- | --- |
| 💬 | **Ask** | Grounded answers with `file:line` citations, or a refusal when evidence is thin |
| 🗺️ | **Map** | Dependency graph with folder drill-down, file treemap, architecture sunburst and risk heatmap. Click a file for AI context on just that file |
| 🧭 | **Guide** | Type any topic and get a step-by-step reading path through the code |
| 💥 | **Impact** | Risk score, dependents, entry points and tests for one file, or the top high-impact files by folder |
| 📖 | **Explain** | A structured overview of the repo, with views for PMs, engineers, UX and researchers |
| 🐞 | **Issues** | Open GitHub issues for the repo, grouped by label |
| 🔌 | **Works offline** | Indexing, search, graph and impact run locally with no API key. A free Groq key adds AI answers |

<table>
<tr>
<td width="50%"><img src="assets/screenshots/map-sunburst.png" alt="Architecture sunburst of this repo in the Map tab"></td>
<td width="50%"><img src="assets/screenshots/impact.png" alt="Top high-impact files in the Impact tab"></td>
</tr>
<tr>
<td align="center"><sub>Map: this repo as an architecture sunburst (size = lines of code)</sub></td>
<td align="center"><sub>Impact: the riskiest files to change, with dependents and test counts</sub></td>
</tr>
</table>

<sub>Screenshots taken from the live demo indexing this repository.</sub>

## Quick start

Needs Python 3.11 or newer.

```bash
git clone https://github.com/Warlord437/Repo-Assistant-AI.git
cd Repo-Assistant-AI
pip install -e ".[dev]"

python -m rtalk serve          # web UI at http://127.0.0.1:8000
```

In the browser, paste a local path or a GitHub URL, press **Index Repo**, then try the tabs. For AI answers, paste a free key from [console.groq.com/keys](https://console.groq.com/keys) into the Repository panel.

Or run the whole tour from the terminal, no key needed:

```bash
bash scripts/demo.sh           # index, graph, explain, guide and impact on this repo
```

### CLI

```bash
python -m rtalk index   --repo https://github.com/owner/repo        # or a local path
python -m rtalk graph   --index .rtalk/index.jsonl
python -m rtalk ask     --index .rtalk/index.jsonl "How does search work?"
python -m rtalk explain --index .rtalk/index.jsonl
python -m rtalk guide   --index .rtalk/index.jsonl --query "How does retrieval rank results?"
python -m rtalk impact  --index .rtalk/index.jsonl --file rtalk/retrieval.py
python -m rtalk impact  --index .rtalk/index.jsonl --top 15 --folder rtalk
```

Add `--ai-key gsk_...` to `ask`, `guide` or `explain` for Groq synthesis.

<details>
<summary>Example: <code>ask</code> with no API key, run on this repo</summary>

```text
$ python -m rtalk ask --index .rtalk/index.jsonl "How does TF-IDF scoring work?"
Query: How does TF-IDF scoring work?

Summary: Found 5 relevant snippet(s) across 4 files matching tf, idf, scoring, work.

Evidence:
  [3] rtalk/retrieval.py:1-80 (score=0.733, toc)
      """Retrieval engine with lexical (TF-IDF) and exact search over the index.
  ...
```

</details>

## How it works

```mermaid
flowchart LR
    A[Repo path or GitHub URL] --> B[Index<br/>files, chunks, AST symbols]
    B --> C[Table of contents tree]
    B --> D[Import graph<br/>and PageRank]
    Q[Your question] --> R{Retrieve}
    C --> R
    B --> R
    R -->|TOC + TF-IDF + exact match| E[Evidence with file:line]
    E --> F{Groq key?}
    F -->|yes| G[LLM answer citing the evidence]
    F -->|no| H[Evidence-only answer]
    D --> M[Map, Impact, Guide]
```

### Why vectorless RAG

Retrieval is lexical (a table-of-contents tree, TF-IDF and exact search) instead of embeddings.

| | Vectorless (this project) | Embedding based |
| --- | --- | --- |
| **Cost** | No embedding model or API. The index is plain JSONL | Embedding calls or a local model, plus a vector DB |
| **Offline** | Core retrieval works fully offline | Usually needs an API or GPU |
| **Debugging** | Easy to see why a chunk matched | Similarity scores are hard to explain |
| **Synonyms** | Weaker: "auth" won't match "authentication" on its own | Strong |

It works well on code, where exact names, paths and symbols matter. For synonyms it uses filename hints (`_FILENAME_HINTS` in `rtalk/retrieval.py`) and, with a key, an LLM tree search over the table of contents. Details: [docs/architecture.md](docs/architecture.md) and [docs/logic.md](docs/logic.md).

### What gets indexed

`.py`, `.md`, `.txt`, `.yml`, `.yaml`, `.toml` and `.json` files. Python files also get AST symbol extraction, so it works best on Python repos today.

## API

The web UI talks to a FastAPI server you can call directly.

| Method | Path | What it does |
| --- | --- | --- |
| POST | `/index` | Index a repo (local path or GitHub URL) |
| POST | `/auto-build` | Index and build the graph in one call |
| POST | `/graph` | Build the dependency graph |
| POST | `/search` | Search for evidence snippets |
| POST | `/answer` | Grounded answer with citations |
| POST | `/explain` | Structured repo overview |
| POST | `/guide` | Query-driven guided investigation |
| POST | `/impact` | Impact for one file or the top N |
| POST | `/node-context` | AI context for one file in the Map |
| POST | `/issues` | Open GitHub issues grouped by label |

## Project layout

```
rtalk/
  __main__.py      CLI: index, graph, ask, explain, guide, impact, serve
  clone.py         GitHub URL detection and shallow clone
  index.py         File scanner, chunker, AST symbol extractor
  toc.py           Table-of-contents tree (PageIndex style)
  retrieval.py     TOC + TF-IDF + exact search
  answer.py        Citation-grounded answers
  generation.py    LLM tree search, extract, synthesize
  graph.py         Import graph, call graph, PageRank
  guide.py         Guided investigation
  impact.py        Change impact
  explain.py       Repo overview by persona
  issues.py        GitHub issues fetcher
  groq_client.py   Groq client (llama-3.3-70b-versatile, falls back to llama-3.1-8b-instant)
  server.py        FastAPI server
web/index.html     The web UI
tests/             pytest suite
docs/              Architecture, logic and development notes
```

## Deploy your own

The repo ships with a `render.yaml` and a `Procfile`, so it deploys to Render's free tier as is. Or run `uvicorn rtalk.server:app --host 0.0.0.0 --port $PORT` on any host.

## Running tests

```bash
pytest -q
```

## Roadmap

- [ ] tree-sitter parsing for JavaScript, TypeScript, Go and Rust
- [ ] Local LLM support through the LLM adapter interface
- [ ] GitHub Action that runs impact analysis on pull requests
- [ ] Live file watching and incremental re-indexing

Ideas and pull requests are welcome. Open an issue to start a discussion.

## License

[MIT](LICENSE)
