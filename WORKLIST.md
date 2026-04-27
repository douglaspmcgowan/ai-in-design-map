# AI-in-Design-Map — Phase 2 worklist

Durable state for the "fix and finish" + 10-item gap pass. Last updated 2026-04-26.

Live URL: https://ai-in-design-map.vercel.app

## Status legend

- ✅ done
- 🟡 in flight (background agent or Codex)
- ⏳ pending (depends on agent output)

---

## 10 gaps + status

### 1. Practitioner / founder X follow list + automation plan
- ✅ Agent 1 research saved to `research/agent-1-x-handles-automation.md`
- ✅ `site/follow.html` built — 7 topic-cluster reading-lists of X handles + 6 automation comp-cards + TwitterAPI.io recommendation
- ⏳ Standalone X automation doc → `/AUTOMATION.md` if Doug picks an option

### 2. Newsletter explanations
- ✅ Agent 2 research saved
- ✅ `site/resources/newsletters.html` built — 18 newsletters across 3 buckets (Frontier AI tide / Industrial AI & American Dynamism / Strategy & macro)

### 3. 34 school / approach leaf pages (the big writing job)
- ✅ Brief written: `SCHOOLS-TEMPLATE-BRIEF.md`
- ✅ Pilot 5 pages LANDED (2026-04-26): discourse-mining, neural-text-to-cad, surrogate-models, cad-is-a-wedge, open-kernels-text-native
  - All 5 pass brief: 4 H2 sections in order, 4–5 voices each, 6–8 reading-list entries, real URLs, adversarial framing
  - neural-text-to-cad.html: restructured from pre-existing content (bak at .bak-pre-codex)
  - discourse-mining.html: Doug's home turf — written well, sharp thesis
- ⏳ **Doug greenlight needed** → then dispatch remaining 29 pages

### 4. Academic research as layered section with sub-channels
- ✅ Agent 4 research saved to `research/agent-4-academic-taxonomy.md`
- ✅ `channels.html` Section B restructured — 8 academic sub-channels (Generative Geometry for CAD; Generative 3D Shape & Graphics; Topology Optimization; Physics-Aware Surrogates; AI for DfM/DfAM; Human-AI Co-Design; Design Knowledge Representation; Inverse Design for Materials), with venues + lead labs + anchor papers + tacit-DFM whitespace note

### 5. Community / lab breadth
- ✅ Agent 2 research integrated
- ✅ `who.html` updated — 8 new labs added (CMU IDIG, MIT CDFG, MIT Ideation Lab, Stanford ME Design, GT DILab, ETH CRL, Imperial Dyson, TU Delft ADL); 4 entries canonicalized (DeCoDE, SEDI, Human+AI Initiative, etc.)
- ✅ `channels.html` Section D — added UIST 2026, CHI 2026, DCC 2026, ICED to conferences

### 6. OSS / tooling expansion
- ✅ Agent 3 research saved to `research/agent-3-tools-conferences.md`
- ✅ `products/text-to-cad.html` — added Spectral Labs SGS-1 + AdamCAD
- ✅ `products/cad-copilots.html` — added AdamCAD + Raven
- ✅ `products/generative-platforms.html` — added CDS 2.0 + Generative Engineering + InfinitForm

### 7. CDFAM + nTop summit talk-level tracking
- ✅ `site/conferences/cdfam.html` built — Barcelona 2026 (12 selected talks) + NYC 2025 (9 talks) + earlier events
- ✅ `site/conferences/ntop.html` built — nCDS 2025 LA (9 talks + closing panel) + YouTube playlists + Summit 2026 forward link
- ✅ `site/conferences/index.html` hub built

### 8. Tools vs Resources structural split
- ✅ `/resources/` section created — index.html + newsletters.html + stubs for aggregators/books/courses
- ✅ Tools = `/products/` (software/algorithms); Resources = aggregators/newsletters/books/courses

### 9. LinkedIn paste-and-categorize workflow
- ✅ `inbox/linkedin/README.md` workflow doc created
- ✅ `~/.claude/skills/process-linkedin-inbox/SKILL.md` skill installed (slash-command + 8-step workflow)

### 10. X automation plan
- ✅ Agent 1 research integrated into follow.html
- ⏳ Doug picks option (TwitterAPI.io recommended at ~$4.50/mo), Claude stands it up

---

## Codex jobs

- ✅ **schools-pilot-1**: 5 pages written and verified 2026-04-26.
- ⏳ **schools-batch-2**: remaining 29 pages. Dispatch after Doug greenlights pilot. Use `SCHOOLS-TEMPLATE-BRIEF.md` and the same Codex approach (foreground agent, not background).

## Final step

After Doug greenlights pilot + remaining 29 pages land:
- Spot-check 8 pages locally (`python -m http.server` in `site/`)
- `cd site && vercel --prod --yes`
- Update WORKLIST.md to fully ✅
