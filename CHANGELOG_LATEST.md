## GraphCraft v0.1.0 (2026-12-04)

- Pure-Rust Labeled Property Graph (`petgraph`) knowledge-graph, brainstorming, and network analysis studio (`L1 graphcraft-core` + `L2 graphcraft-mcp` + `L3 graphcraft-app`).
- Infinite GPU canvas (`eframe`/`egui` 0.37) with PageRank-scaled nodes, multi-line `Drawer` cards, Fruchterman-Reingold force physics, circular/grid layouts, Dijkstra weighted shortest path, 64-step undo/redo, and WCAG AAA Dark/Light themes.
- Shared `craft-ai-ui` LLM chat & `LLM Settings` panel (`~/.craft/ai_config.json`), `Ctrl+K` Command Palette, `F1` 6-tab Help, `English`/`Deutsch` locale, and bundled SQLite persistence (`rusqlite` 0.41).
- Multi-format export (JSON, Graphviz DOT, Mermaid flowchart, Gephi GEXF 1.3) plus CLI (`--json`) and 7-tool MCP `2026-07-28` stdio server sharing `Command::dispatch`.
- Tier 2 verification gate: 53 passing workspace tests, `#![forbid(unsafe_code)]`, green cross-platform CI.
