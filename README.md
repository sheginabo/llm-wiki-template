# LLM Wiki Template

A reusable template for building personal knowledge bases using LLMs.

Instead of traditional RAG (re-deriving answers from raw documents every time), the LLM **incrementally builds and maintains a persistent wiki** — a structured, interlinked collection of markdown files. Knowledge compounds over time. Cross-references are built once and kept current.

> Inspired by [Andrej Karpathy's LLM Wiki concept](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f).

## How it works

You curate sources, ask questions, and direct the analysis. The LLM does the summarizing, cross-referencing, filing, and bookkeeping. The wiki is the persistent artifact that gets richer with every source you add and every question you ask.

### Three layers

1. **Raw sources** (`raw/`) — Your curated collection. Immutable. The LLM reads but never modifies.
2. **The wiki** (`wiki/`) — LLM-generated markdown pages. The LLM owns this entirely.
3. **The schema** (`CLAUDE.md` + `.claude/skills/`) — Tells the LLM how the wiki is structured and what workflows to follow.

### Four operations

| Operation | What it does |
|-----------|-------------|
| **Ingest** | Process a raw source into wiki pages, update index and cross-references |
| **Query** | Search the wiki, synthesize an answer with citations |
| **Lint** | Health-check: find contradictions, orphans, stale content, missing links |
| **Save** | File a valuable answer back into the wiki as a new page |

> **Note on provenance.** `Ingest`, `Query`, and `Lint` come from [Karpathy's original LLM Wiki concept](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f). `Save` is a template extension — the original describes filing good answers back into the wiki as a byproduct of `Query`; this template promotes it to an explicit skill for clarity. `/query` is also manually invoked only (see [Multi-IDE support](#multi-ide-support) below).

### Architecture

```mermaid
graph TD
    subgraph AutoLoad [Auto-loaded schema layer]
        CLAUDE["CLAUDE.md"]
        CursorRule[".cursor/rules/wiki-operations.mdc"]
        WindsurfRule[".windsurf/rules/wiki-operations.md"]
    end

    subgraph Skills [Operation logic - single source of truth]
        Ingest[".claude/skills/ingest/SKILL.md"]
        Query[".claude/skills/query/SKILL.md"]
        Lint[".claude/skills/lint/SKILL.md"]
        Save[".claude/skills/save/SKILL.md - extension"]
    end

    subgraph Data [Content layer]
        Raw["raw/ - immutable"]
        Wiki["wiki/ - LLM-owned"]
    end

    CLAUDE -->|"Claude Code auto-discovers"| Skills
    CursorRule -->|"progressive disclosure"| Skills
    WindsurfRule -->|"progressive disclosure"| Skills

    Ingest -->|read| Raw
    Ingest -->|write| Wiki
    Query -->|read| Wiki
    Lint -->|read/write| Wiki
    Save -->|write| Wiki
```

Auto-loaded schema files are thin pointers; the real workflow always lives in `.claude/skills/*/SKILL.md`, so operation logic is maintained in exactly one place regardless of which IDE you use.

## Directory structure

```
llm-wiki-template/
├── CLAUDE.md                          # Project knowledge (wiki structure, conventions, domain)
├── .claude/
│   └── skills/                        # Claude Code slash commands (operation logic)
│       ├── ingest/SKILL.md            # /ingest <path>
│       ├── query/SKILL.md             # /query <question>
│       ├── lint/SKILL.md              # /lint
│       └── save/SKILL.md              # /save <title>
├── .cursor/
│   └── rules/
│       └── wiki-operations.mdc        # Cursor rules (thin pointer → .claude/skills/)
├── .windsurf/
│   └── rules/
│       └── wiki-operations.md         # Windsurf rules (thin pointer → .claude/skills/)
├── raw/                               # Immutable source documents
│   └── assets/                        # Images and attachments
├── wiki/                              # LLM-generated wiki pages
│   ├── index.md                       # Content catalog
│   ├── log.md                         # Activity timeline
│   └── overview.md                    # Domain synthesis
├── .gitignore
└── README.md
```

## Getting started

### 1. Create your wiki from this template

Click **"Use this template"** on GitHub, or:

```bash
git clone https://github.com/YOUR_USERNAME/llm-wiki-template.git my-wiki
cd my-wiki
```

### 2. Define your domain

Edit the `## Domain` section in `CLAUDE.md` to describe what this wiki is about:

```markdown
## Domain

Machine learning research: papers on attention mechanisms, transformer
architectures, and training techniques. Focus on practical insights
and implementation details.
```

### 3. Add your first source

Drop a markdown file (or any text document) into `raw/`:

```bash
cp ~/Downloads/article.md raw/
```

### 4. Ingest it

Tell your LLM agent to process the source. The exact command depends on your tool:

| Tool | Command |
|------|---------|
| Claude Code CLI | `/ingest raw/article.md` |
| Cursor | "ingest raw/article.md" |
| Windsurf | "ingest raw/article.md" |

### 5. Query, lint, repeat

Ask questions, run health checks, and save valuable analyses:

```
/query What are the key differences between X and Y?
/lint
/save comparison-of-x-and-y
```

## Multi-IDE support

Operation logic lives in `.claude/skills/` — a single source of truth. Each IDE loads it differently:

| IDE | Auto-loaded | Operation logic |
|-----|-------------|-----------------|
| **Claude Code CLI** | `CLAUDE.md` | `.claude/skills/` (real `/slash` commands) |
| **Cursor** | `.cursor/rules/wiki-operations.mdc` | Progressive disclosure → `.claude/skills/` |
| **Windsurf** | `.windsurf/rules/wiki-operations.md` | Progressive disclosure → `.claude/skills/` |
| **Claude Desktop** | Paste `CLAUDE.md` into Project Knowledge | Reference `.claude/skills/` manually |

### Design principle

Only maintain operation logic once. Cursor and Windsurf rules are thin pointers (~20 lines) that tell the agent "this is a wiki project" and direct it to read the appropriate SKILL.md when an operation is triggered.

### Manual invocation

All four operations are manually invoked. In particular, `/query` does **not** auto-run on every conversational question you ask the agent — that would append a log entry to `wiki/log.md` for each casual message and quickly make the log useless. Use `/query <question>` in Claude Code, or in Cursor/Windsurf say something like "query the wiki about X" or "run /query for X", when you want a cited answer recorded in the log.

## Obsidian integration

The `wiki/` folder is designed to work as an Obsidian vault:

- Pages use `[[wikilinks]]` — native Obsidian syntax
- YAML frontmatter enables [Dataview](https://github.com/blacksmithgu/obsidian-dataview) queries
- Graph View visualizes the knowledge network
- Set `raw/assets/` as attachment folder path in Obsidian settings
- Use [Obsidian Web Clipper](https://obsidian.md/clipper) to quickly capture web articles into `raw/`

## Tips

- **Ingest one source at a time** and stay involved — read the summaries, guide emphasis
- **Save good answers** — comparisons and analyses shouldn't disappear into chat history
- **Run lint periodically** — it suggests new questions and sources to explore
- **This is just a git repo** — you get version history, branching, and collaboration for free

## License

MIT
