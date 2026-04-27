# AI-in-Design Map — Research Index

Durable record of the research scan that seeds this site. Survives conversation compaction.

## Site structure (agreed 2026-04-21)

Four-level hierarchy:
1. **Field** — AI in engineering design
2. **Topic** — card (e.g. Text-to-CAD, Simulation-AI)
3. **Approaches / strategies** — schools of thought within a topic (3+ independent voices)
4. **Examples / projects / papers** — specific instances under each approach

Plus a parallel **product/tool taxonomy** section modeled on `ai-industry-map`:
- Level 1: category of tool
- Level 2: specific products under it

Plus cross-cutting reference pages:
- Researchers / labs / companies / conferences index
- Channels of Updating (monitoring playbook as a card)

## Topics (field-map side)

| # | Topic | Prompt file | Result file | Codex task ID | Status |
|---|---|---|---|---|---|
| 1a | Text-to-CAD | prompt1-geometry.txt | result-1-geometry.md | task-mo91a7d6-cr5wk1 | running (fired 2026-04-21) |
| 1b | Generative & Topology Design | prompt1-geometry.txt | result-1-geometry.md | task-mo91a7d6-cr5wk1 | running |
| 1c | CAD Kernels & Formats as AI Substrate | prompt1-geometry.txt | result-1-geometry.md | task-mo91a7d6-cr5wk1 | running |
| 2a | Simulation-AI | prompt2-research.txt | result-2-research.md | task-mo91ah7l-molhe3 | running |
| 2b | Manufacturing-Knowledge AI | prompt2-research.txt | result-2-research.md | task-mo91ah7l-molhe3 | running |
| 2c | Design Theory + AI | prompt2-research.txt | result-2-research.md | task-mo91ah7l-molhe3 | running |
| 3a | Industrial AI Market Thesis | prompt3-market-channels.txt | result-3-market-channels.md | task-mo91aqxt-2qv8jn | running |
| 3b | Channels of Updating | prompt3-market-channels.txt | result-3-market-channels.md | task-mo91aqxt-2qv8jn | running |

## Product taxonomy (market-map side)

| # | Topic | Prompt file | Result file | Codex task ID | Status |
|---|---|---|---|---|---|
| 4 | Product/tool taxonomy (15+ categories) | prompt4-product-taxonomy.txt | result-4-product-taxonomy.md | task-mo91dea1-1pdblp | running (fired 2026-04-21) |

## How to check progress

```bash
CLAUDE_PLUGIN_ROOT="C:/Users/dougl/.claude/plugins/marketplaces/openai-codex/plugins/codex" \
  node "C:/Users/dougl/.claude/plugins/marketplaces/openai-codex/plugins/codex/scripts/codex-companion.mjs" \
  status <task-id>
```

Or retrieve final output:

```bash
CLAUDE_PLUGIN_ROOT="C:/Users/dougl/.claude/plugins/marketplaces/openai-codex/plugins/codex" \
  node "C:/Users/dougl/.claude/plugins/marketplaces/openai-codex/plugins/codex/scripts/codex-companion.mjs" \
  result <task-id>
```

## Next steps after research returns

1. Read all four result files.
2. Verify codex claims (fetch URLs it cited; grep for cited papers). Never accept codex output wholesale — per CLAUDE.md.
3. Build `researchers-labs-companies-conferences-index.md` by aggregating across all four results.
4. Scaffold `ai-in-design-map/` site folder mirroring `ai-schools-of-thought-explorer` structure.
5. One card per topic (8 field cards + N product-taxonomy cards + Channels card + Who/Where index).
