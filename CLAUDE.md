# CLAUDE.md - Project Context for Claude Code

## Project Overview

**code-review-graph** (v2.3.5) is a persistent, incrementally updated, local-first knowledge graph for token-efficient code review through MCP and the CLI. It parses codebases using Tree-sitter and targeted fallbacks, builds a structural graph in SQLite, and exposes compact context to AI coding tools including Claude Code, Codex, Cursor, Windsurf, Zed, Continue, OpenCode, Gemini CLI, Qwen, Kiro, Qoder, and GitHub Copilot.

## Graph Tool Usage (Token-Efficient)
When using code-review-graph MCP tools, follow these rules:
1. First call: `get_minimal_context(task="<description>")` — costs ~100 tokens, gives you the full picture.
2. All subsequent calls: use `detail_level="minimal"` unless you need more.
3. Prefer `query_graph` with a specific target over broad `list_*` calls.
4. The `next_tool_suggestions` field in every response tells you the optimal next step.
5. Target: ≤5 tool calls per task, ≤800 total tokens of graph context.

## Architecture

- **Core Package**: `code_review_graph/` (Python 3.10+)
  - `parser.py` — Tree-sitter multi-language AST parser plus targeted fallbacks for broad source-language and notebook support
  - `graph.py` — SQLite-backed graph store (nodes, edges, BFS impact analysis)
  - `tools/` — 30 MCP tool implementations split by domain (analysis_tools, build, community_tools, context, docs, flows_tools, query, refactor_tools, registry_tools, review)
  - `main.py` — FastMCP server entry point, registers 30 tools + 5 prompts
  - `incremental.py` — Git-based change detection, file watching
  - `embeddings.py` — Optional vector embeddings (local sentence-transformers, OpenAI-compatible endpoints, Google Gemini, MiniMax)
  - `visualization.py` — D3.js interactive HTML graph generator
  - `exports.py` — Additional export formats: GraphML (Gephi/yEd/Cytoscape), Neo4j Cypher, Obsidian vault, SVG
  - `cli.py` — CLI entry point (build, update, postprocess, watch, status, visualize, serve/mcp, wiki, detect-changes, register, unregister, repos, eval, embed, daemon)
  - `daemon.py` — Multi-repo watch daemon; reads `~/.code-review-graph/watch.toml`, manages child `watch` processes
  - `daemon_cli.py` — `crg-daemon` entry point (separate script)
  - `flows.py` — Execution flow detection and criticality scoring
  - `communities.py` — Community detection (Leiden algorithm or file-based grouping) and architecture overview
  - `search.py` — FTS5 hybrid search (keyword + vector)
  - `changes.py` — Risk-scored change impact analysis (detect-changes)
  - `refactor.py` — Rename preview, dead code detection, refactoring suggestions
  - `hints.py` — Review hint generation
  - `analysis.py` — Hub detection, bridge nodes, knowledge gaps, surprise scoring, suggested questions
  - `postprocessing.py` — Shared post-build pipeline (signatures, FTS5 rebuild, flows, communities); keeps MCP/CLI/watch in sync
  - `enrich.py` — PreToolUse hook enrichment: intercepts Grep/Glob/Bash/Read calls and injects graph context (callers, flows, community, test coverage)
  - `context_savings.py` — Estimated context-savings helpers (4 chars/token approximation)
  - `memory.py` — Persist Q&A results for graph enrichment feedback loop
  - `graph_diff.py` — Graph snapshot diffing (compare graph state over time)
  - `jedi_resolver.py` — Post-build Jedi enrichment for Python call resolution (resolves method calls on typed variables)
  - `rescript_resolver.py` — Post-build ReScript cross-module reference resolver
  - `spring_resolver.py` — Post-build Spring DI call resolver (Java @Inject chains)
  - `temporal_resolver.py` — Post-build Temporal workflow/activity call resolver (Java)
  - `token_benchmark.py` — Token reduction benchmark (graph query vs naive file reading)
  - `constants.py` — Shared constants (SECURITY_KEYWORDS, etc.)
  - `prompts.py` — 5 MCP prompt templates (review_changes, architecture_map, debug_issue, onboard_developer, pre_merge_check)
  - `wiki.py` — Markdown wiki generation from community structure
  - `skills.py` — Multi-platform install/config generation and shipped skill metadata
  - `registry.py` — Multi-repo registry helpers
  - `migrations.py` — Database schema migrations (v1-v9)
  - `tsconfig_resolver.py` — TypeScript path alias resolution
  - `eval/` — Evaluation framework (runner, scorer, reporter, token_benchmark, benchmarks/, configs/)

- **VS Code Extension**: `code-review-graph-vscode/` (TypeScript)
  - Separate subproject with its own `package.json`, `tsconfig.json`
  - Reads from `.code-review-graph/graph.db` via SQLite
  - `SUPPORTED_SCHEMA_VERSION` must stay in sync with Python's `migrations.py` (CI enforces this)

- **Database**: `.code-review-graph/graph.db` (SQLite, WAL mode)

## Key Commands

```bash
# Development
uv run pytest tests/ --tb=short -q          # Run tests
uv run ruff check code_review_graph/        # Lint
uv run mypy code_review_graph/ --ignore-missing-imports --no-strict-optional

# Build & test
uv run code-review-graph build              # Full graph build
uv run code-review-graph update             # Incremental update
uv run code-review-graph update --brief     # Incremental update + Token Savings panel
uv run code-review-graph status             # Show stats
uv run code-review-graph serve              # Start MCP server
uv run code-review-graph wiki               # Generate markdown wiki
uv run code-review-graph detect-changes     # Risk-scored change analysis
uv run code-review-graph detect-changes --brief  # With Token Savings panel
uv run code-review-graph embed              # Compute vector embeddings for semantic search
uv run code-review-graph register <path>    # Register repo in multi-repo registry
uv run code-review-graph repos              # List registered repos
uv run code-review-graph eval               # Run evaluation benchmarks

# Daemon (multi-repo watch)
uv run code-review-graph daemon start       # Start background daemon
uv run code-review-graph daemon stop        # Stop daemon
uv run code-review-graph daemon status      # Show daemon and watcher status
uv run code-review-graph daemon logs        # View daemon logs
uv run code-review-graph daemon add <path>  # Add a repo to watch
uv run code-review-graph daemon remove <path_or_alias>  # Remove a repo

# Separate daemon entry point
crg-daemon                                  # Equivalent to 'code-review-graph daemon'
```

## Code Conventions

- **Line length**: 100 chars (ruff)
- **Python target**: 3.10+
- **SQL**: Always use parameterized queries (`?` placeholders), never f-string values
- **Error handling**: Catch specific exceptions, log with `logger.warning/error`
- **Thread safety**: `threading.Lock` for shared caches, `check_same_thread=False` for SQLite
- **Node names**: Always sanitize via `_sanitize_name()` before returning to MCP clients
- **File reads**: Read bytes once, hash, then parse (TOCTOU-safe pattern)
- **Post-build steps**: Always go through `postprocessing.py` pipeline — never call FTS/flows/communities directly

## Security Invariants

- No `eval()`, `exec()`, `pickle`, or `yaml.unsafe_load()`
- No `shell=True` in subprocess calls
- `_validate_repo_root()` prevents path traversal via repo_root parameter
- `_sanitize_name()` strips control characters, caps at 256 chars (prompt injection defense)
- `escH()` in visualization escapes HTML entities including quotes and backticks
- SRI hash on D3.js CDN script tag
- API keys only from environment variables, never hardcoded

## Test Structure

- `tests/test_parser.py` — Parser correctness, cross-file resolution
- `tests/test_graph.py` — Graph CRUD, stats, impact radius
- `tests/test_tools.py` — MCP tool integration tests
- `tests/test_main.py` — FastMCP server registration and tool wiring
- `tests/test_visualization.py` — Export, HTML generation, C++ resolution
- `tests/test_incremental.py` — Build, update, migration, git ops
- `tests/test_integration_v2.py` — v2 pipeline integration test
- `tests/test_integration_git.py` — Git-backed incremental update integration
- `tests/test_multilang.py` — Broad language parsing tests, including SFCs, notebooks, SQL, Perl XS, and modern systems/web languages
- `tests/test_notebook.py` — Jupyter/Databricks notebook parsing
- `tests/test_embeddings.py` — Vector encode/decode, similarity, store
- `tests/test_flows.py` — Execution flow detection and criticality
- `tests/test_communities.py` — Community detection, architecture overview
- `tests/test_changes.py` — Risk-scored change analysis
- `tests/test_refactor.py` — Rename preview, dead code, suggestions
- `tests/test_search.py` — FTS5 hybrid search
- `tests/test_fts_sync.py` — FTS5 index synchronization
- `tests/test_hints.py` — Review hint generation
- `tests/test_prompts.py` — MCP prompt template tests
- `tests/test_wiki.py` — Wiki generation
- `tests/test_context_savings.py` — Estimated context-savings metadata
- `tests/test_skills.py` — Install/config generation and shipped skill metadata
- `tests/test_registry.py` — Multi-repo registry
- `tests/test_migrations.py` — Database migrations
- `tests/test_eval.py` — Evaluation framework
- `tests/test_tsconfig_resolver.py` — TypeScript path resolution
- `tests/test_enrich.py` — PreToolUse hook enrichment
- `tests/test_postprocessing.py` — Shared post-build pipeline
- `tests/test_daemon.py` — Multi-repo watch daemon
- `tests/test_cli.py` — CLI command integration
- `tests/test_cli_install.py` — CLI install/config generation
- `tests/test_transactions.py` — SQLite transaction correctness
- `tests/fixtures/` — Sample files for each supported language

## CI Pipeline

- **lint**: ruff on Python 3.10
- **type-check**: mypy
- **security**: bandit scan
- **schema-sync**: verifies Python `migrations.py` `LATEST_VERSION` matches `SUPPORTED_SCHEMA_VERSION` in `code-review-graph-vscode/src/backend/sqlite.ts`
- **test**: pytest matrix (3.10, 3.11, 3.12, 3.13) with 65% coverage minimum


<!-- BEGIN BEADS INTEGRATION v:1 profile:minimal hash:ca08a54f -->
## Beads Issue Tracker

This project uses **bd (beads)** for issue tracking. Run `bd prime` to see full workflow context and commands.

### Quick Reference

```bash
bd ready              # Find available work
bd show <id>          # View issue details
bd update <id> --claim  # Claim work
bd close <id>         # Complete work
```

### Rules

- Use `bd` for ALL task tracking — do NOT use TodoWrite, TaskCreate, or markdown TODO lists
- Run `bd prime` for detailed command reference and session close protocol
- Use `bd remember` for persistent knowledge — do NOT use MEMORY.md files

## Session Completion

**When ending a work session**, you MUST complete ALL steps below. Work is NOT complete until `git push` succeeds.

**MANDATORY WORKFLOW:**

1. **File issues for remaining work** - Create issues for anything that needs follow-up
2. **Run quality gates** (if code changed) - Tests, linters, builds
3. **Update issue status** - Close finished work, update in-progress items
4. **PUSH TO REMOTE** - This is MANDATORY:
   ```bash
   git pull --rebase
   bd dolt push
   git push
   git status  # MUST show "up to date with origin"
   ```
5. **Clean up** - Clear stashes, prune remote branches
6. **Verify** - All changes committed AND pushed
7. **Hand off** - Provide context for next session

**CRITICAL RULES:**
- Work is NOT complete until `git push` succeeds
- NEVER stop before pushing - that leaves work stranded locally
- NEVER say "ready to push when you are" - YOU must push
- If push fails, resolve and retry until it succeeds
<!-- END BEADS INTEGRATION -->

<!-- code-review-graph MCP tools -->
## MCP Tools: code-review-graph

**IMPORTANT: This project has a knowledge graph. ALWAYS use the
code-review-graph MCP tools BEFORE using Grep/Glob/Read to explore
the codebase.** The graph is faster, cheaper (fewer tokens), and gives
you structural context (callers, dependents, test coverage) that file
scanning cannot.

### When to use graph tools FIRST

- **Exploring code**: `semantic_search_nodes_tool` or `query_graph_tool` instead of Grep
- **Understanding impact**: `get_impact_radius_tool` instead of manually tracing imports
- **Code review**: `detect_changes_tool` + `get_review_context_tool` instead of reading entire files
- **Finding relationships**: `query_graph_tool` with callers_of/callees_of/imports_of/tests_for
- **Architecture questions**: `get_architecture_overview_tool` + `list_communities_tool`

Fall back to Grep/Glob/Read **only** when the graph doesn't cover what you need.

### Key Tools

| Tool | Use when |
|------|----------|
| `get_minimal_context_tool` | **Start here** — full picture in ~100 tokens |
| `detect_changes_tool` | Reviewing code changes — gives risk-scored analysis |
| `get_review_context_tool` | Need source snippets for review — token-efficient |
| `get_impact_radius_tool` | Understanding blast radius of a change |
| `get_affected_flows_tool` | Finding which execution paths are impacted |
| `query_graph_tool` | Tracing callers, callees, imports, tests, dependencies |
| `traverse_graph_tool` | BFS/DFS traversal from a seed node |
| `semantic_search_nodes_tool` | Finding functions/classes by name or keyword |
| `get_architecture_overview_tool` | Understanding high-level codebase structure |
| `list_communities_tool` | List detected code communities |
| `get_community_tool` | Inspect a single community |
| `list_flows_tool` | List detected execution flows |
| `get_flow_tool` | Inspect a single execution flow |
| `refactor_tool` | Planning renames, finding dead code |
| `apply_refactor_tool` | Apply a rename across the codebase |
| `get_hub_nodes_tool` | Most-connected nodes (highest degree) |
| `get_bridge_nodes_tool` | Nodes connecting otherwise-disconnected clusters |
| `get_knowledge_gaps_tool` | Files/functions with no tests or docs |
| `get_surprising_connections_tool` | Unexpected cross-community edges |
| `get_suggested_questions_tool` | Context-aware questions to explore next |
| `build_or_update_graph_tool` | Full build or incremental update via MCP |
| `run_postprocess_tool` | Re-run post-build pipeline without rebuild |
| `embed_graph_tool` | Compute vector embeddings for semantic search |
| `list_graph_stats_tool` | Node/edge counts, language breakdown |
| `find_large_functions_tool` | Functions exceeding a line-count threshold |
| `generate_wiki_tool` | Generate a Markdown wiki from communities |
| `get_wiki_page_tool` | Retrieve a specific wiki page |
| `get_docs_section_tool` | Retrieve a section from bundled LLM docs |
| `list_repos_tool` | List registered multi-repo registry entries |
| `cross_repo_search_tool` | Search across all registered repositories |

### Workflow

1. The graph auto-updates on file changes (via hooks or `crg-daemon`).
2. Use `get_minimal_context_tool` as the first call for any task.
3. Use `detect_changes_tool` for code review.
4. Use `get_affected_flows_tool` to understand impact.
5. Use `query_graph_tool` pattern="tests_for" to check coverage.
