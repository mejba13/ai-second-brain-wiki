# AI Second Brain Wiki

<div align="center">

<img src="https://img.shields.io/badge/AI-Second_Brain-8B5CF6?style=for-the-badge&logo=brain&logoColor=white" alt="AI Second Brain" />
<img src="https://img.shields.io/badge/Pattern-LLM_Wiki-06B6D4?style=for-the-badge&logo=bookstack&logoColor=white" alt="LLM Wiki" />
<img src="https://img.shields.io/badge/Powered_by-Claude_AI-F59E0B?style=for-the-badge&logo=anthropic&logoColor=white" alt="Claude AI" />
<img src="https://img.shields.io/badge/Format-Obsidian_Markdown-7C3AED?style=for-the-badge&logo=obsidian&logoColor=white" alt="Obsidian" />

**A persistent, compounding knowledge base where AI handles all the bookkeeping — and you just think.**

[What is This?](#what-is-this) | [How It Works](#how-it-works) | [Quick Start](#quick-start) | [Architecture](#architecture) | [Use Cases](#use-cases)

</div>

---

## What is This?

The **AI Second Brain** is a long-term research wiki built using the **LLM Wiki pattern**:

- **You** curate sources, ask questions, and direct the analysis
- **AI** does the summarizing, cross-referencing, filing, and maintenance

Unlike traditional note-taking (where you do the bookkeeping and eventually stop) or RAG (where knowledge is re-derived from scratch every query), this wiki is a **persistent, compiled artifact**. The synthesis is already done. The cross-references are already in place. The contradictions have already been flagged.

It gets richer with every source ingested and every question asked.

### Why Not Just Use ChatGPT / RAG / Notion?

| | Traditional Notes | RAG | LLM Wiki |
|---|---|---|---|
| **Who maintains it?** | You (and you stop) | Nobody (re-derived each query) | AI (persistent) |
| **Cross-references?** | Manual | None | Automatic via [[wikilinks]] |
| **Contradictions flagged?** | Never | Never | Always |
| **Compounds over time?** | No | No | Yes |
| **Synthesis pre-computed?** | No | No | Yes |

---

## How It Works

### The Core Loop

```
                    +-----------+
                    |  You drop |
                    |  a source |
                    +-----+-----+
                          |
                          v
                   +------+------+
                   |   INGEST    |
                   | AI reads,   |
                   | summarizes, |
                   | connects    |
                   +------+------+
                          |
            +-------------+-------------+
            |             |             |
            v             v             v
      +---------+   +---------+   +---------+
      | Source   |   | Entity  |   | Concept |
      | Summary  |   | Pages   |   | Pages   |
      +---------+   +---------+   +---------+
            |             |             |
            +------+------+------+------+
                   |             |
                   v             v
            +----------+  +-----------+
            |  Index   |  |  Overview  |
            | Updated  |  |  Updated   |
            +----------+  +-----------+
```

**One source can create 10-15 wiki pages.** That's not a bug — it's the whole point. Knowledge compounds through connections.

### Four Operations

| Operation | Trigger | What Happens |
|-----------|---------|--------------|
| **INGEST** | Drop source + say "ingest" | AI reads fully, creates source summary + entity + concept pages, cross-references everything, updates index |
| **QUERY** | Ask a question | AI reads relevant pages, synthesizes answer with [[wikilink]] citations, optionally saves as analysis page |
| **LINT** | Say "health check" | AI audits for contradictions, broken links, orphan pages, missing concepts; fixes what it can |
| **UPDATE** | Correct something | AI fixes it everywhere, checks downstream references, logs the change |

---

## Quick Start

### Prerequisites

- [Claude Code](https://claude.ai/code) (CLI or Desktop) or any LLM with file system access
- A text editor (VS Code, Obsidian, or any Markdown editor)

### Setup (5 minutes)

1. **Clone this repo:**
   ```bash
   git clone https://github.com/mejba13/ai-second-brain-wiki.git
   cd ai-second-brain-wiki
   ```

2. **Review the schema:**
   Read `CLAUDE.md` — this is the operating manual that tells the AI how to behave. Customize the scope and domains for your use case.

3. **Drop your first source:**
   Place any document (article, paper, report, notes) into the `raw/` folder.

4. **Open Claude Code and say:**
   ```
   ingest raw/your-article.md
   ```
   (Specify the filename so the AI knows which source to process.)

5. **Watch the wiki build itself.** A single source typically generates:
   - 1 source summary page
   - 3-8 entity pages (people, companies, products)
   - 5-15 concept pages (ideas, frameworks, methods)
   - Updated index, overview, and log

6. **Ask questions:**
   ```
   What do we know about [topic]?
   ```
   The AI synthesizes answers from the wiki with [[wikilink]] citations.

7. **Run health checks periodically:**
   ```
   lint
   ```

---

## Architecture

### Directory Structure

```
ai-second-brain-wiki/
|
|-- raw/                    # Source documents (immutable - never modified)
|   |-- assets/             # Images and attachments from sources
|   |-- article-one.md
|   |-- article-two.md
|
|-- wiki/                   # AI-generated wiki pages
|   |-- sources/            # One summary per ingested source
|   |-- entities/           # People, organizations, products, places
|   |-- concepts/           # Ideas, theories, frameworks, methods
|   |-- analysis/           # Saved query results and syntheses
|   |-- index.md            # Master catalog of all pages
|   |-- overview.md         # High-level narrative summary
|   |-- log.md              # Chronological operation record
|
|-- CLAUDE.md               # The schema - AI operating manual
|-- README.md               # This file
```

### Page Types

| Type | Location | Purpose | Example |
|------|----------|---------|---------|
| **Source Summary** | `wiki/sources/` | Structured summary of one ingested document | `ai-2027.md` |
| **Entity Page** | `wiki/entities/` | Everything known about a person, org, or product | `daniel-kokotajlo.md` |
| **Concept Page** | `wiki/concepts/` | Explanation of an idea, framework, or method | `intelligence-explosion.md` |
| **Analysis Page** | `wiki/analysis/` | Saved synthesis from a query | `comparison-of-x-vs-y.md` |
| **Overview** | `wiki/overview.md` | Big-picture narrative of the whole wiki | — |
| **Index** | `wiki/index.md` | Master catalog with one-line summaries | — |

### The Schema (CLAUDE.md)

The entire system runs on a single file: `CLAUDE.md`. This defines:

- **Page types** and their frontmatter structure
- **Operations** (ingest, query, lint, update) with step-by-step procedures
- **Behavioral rules** (never modify sources, link generously, flag contradictions)
- **Wikilink conventions** (Obsidian-compatible `[[Page Title]]` format)

Change the schema, change the wiki's behavior. It co-evolves with your needs.

---

## What You Can Build With This

The schema is domain-agnostic. Some examples:

- **AI Research Tracking** — Ingest papers, forecasting reports, safety analyses. The wiki automatically connects concepts across sources.
- **Competitive Intelligence** — Drop competitor announcements, product launches, pricing changes. Entity pages build comprehensive profiles over time.
- **Content Library** — Every article you write becomes a source. The wiki tracks what you've covered, what you've claimed, and what contradicts what.
- **Domain Learning** — Pick any topic. Ingest 10 sources. Get a structured, cross-referenced understanding with overview, key concepts, and important entities.
- **Team Knowledge Base** — Share the repo. Multiple people add sources. The AI maintains consistency across all contributions.

> **Note:** The author's personal instance tracks AI research, autonomous agents, trading automation, and design systems across 6 sources, 13 entities, and 30 concepts — all built in a single day. Your wiki starts empty and grows with your sources.

---

## Use Cases

### For Researchers
Track papers, connect findings across sources, automatically flag contradictions, build a structured understanding of any domain.

### For Content Creators
Every article becomes a source. The wiki remembers what you've covered, what you've claimed, and cross-references across your content library.

### For Competitive Intelligence
Drop competitor announcements, product launches, pricing changes. Entity pages build comprehensive profiles over time.

### For Learning Any Domain
Ingest 10 sources on a topic. Get a structured, cross-referenced understanding with an overview, key concepts, and important entities — no manual organization required.

### For Teams
Share the wiki as a repo. Multiple people can add sources. The AI maintains consistency and cross-references across all contributions.

---

## Key Design Principles

1. **Sources are immutable** — `raw/` files are never modified. They're the ground truth.
2. **Link generously** — Cross-references are the wiki's primary value. If a concept has a page, link it.
3. **Flag contradictions** — When sources disagree, note it explicitly. Don't flatten disagreements.
4. **One concept per page** — Pages are cheap. Don't merge distinct ideas.
5. **Prefer updates over new pages** — If a page exists, update it rather than creating a duplicate.
6. **Preserve nuance** — The wiki should reflect uncertainty, not just conclusions.
7. **Date everything** — ISO 8601 dates in all frontmatter and log entries.

---

## Obsidian Compatibility

All wiki pages use Obsidian-compatible `[[wikilinks]]` and YAML frontmatter. To use with Obsidian:

1. Open the `wiki/` folder as an Obsidian vault
2. All cross-references render as clickable links
3. Graph view shows the knowledge network visually
4. Tags from frontmatter are searchable

---

## Tech Stack

| Component | Technology |
|-----------|------------|
| **AI Engine** | Claude AI (Sonnet / Opus) via Claude Code |
| **Format** | Markdown with YAML frontmatter |
| **Linking** | Obsidian-compatible [[wikilinks]] |
| **Schema** | CLAUDE.md (plain text operating manual) |
| **Storage** | Local filesystem (Git-friendly) |
| **Infrastructure** | None required — no databases, no APIs, no servers |

---

## Contributing

This is a personal knowledge base, but the **pattern** is reusable:

1. Fork or clone this repo
2. Create the directories: `mkdir -p raw/assets wiki/sources wiki/entities wiki/concepts wiki/analysis`
3. Create starter files: `wiki/index.md`, `wiki/overview.md`, `wiki/log.md`
4. Customize `CLAUDE.md` for your domain and preferences
5. Drop your first source into `raw/` and say "ingest"

The schema is the product. Adapt it to your needs.

---

## License

MIT License

---

## Developed By

<div align="center">

<img width="380" height="420" alt="engr-mejba-ahmed" src="https://github.com/user-attachments/assets/83e72c39-5eaa-428a-884b-cb4714332487" />


### **Engr Mejba Ahmed**

**AI Developer | Software Engineer | Entrepreneur**

[![Portfolio](https://img.shields.io/badge/Portfolio-mejba.me-10B981?style=for-the-badge&logo=google-chrome&logoColor=white)](https://www.mejba.me)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/mejba)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/mejba13)

</div>

---

## Hire / Work With Me

I build AI-powered applications, mobile apps, and enterprise solutions. Let's bring your ideas to life!

| Platform | Description | Link |
|----------|-------------|------|
| **Fiverr** | Custom builds, integrations, performance optimization | [fiverr.com/s/EgxYmWD](https://www.fiverr.com/s/EgxYmWD) |
| **Mejba Personal Portfolio** | Full portfolio & contact | [mejba.me](https://www.mejba.me) |
| **Ramlit Limited** | Software development company | [ramlit.com](https://www.ramlit.com) |
| **ColorPark Creative Agency** | UI/UX & creative solutions | [colorpark.io](https://www.colorpark.io) |
| **xCyberSecurity** | Global cybersecurity services | [xcybersecurity.io](https://www.xcybersecurity.io) |

---

*Prepared by: Engr Mejba Ahmed | Software Engineer | AI Developer | Cloud DevOps Engineer | [mejba.me](https://mejba.me)*
