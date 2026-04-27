# School-leaf-page brief — for Codex

Author: Douglas McGowan (UC Berkeley, ASME IDETC 2026 paper on tacit DFM).
Site: `C:/Users/dougl/My Drive (douglaspmcgowan@gmail.com)/UC Berkeley/Research/Claude Research Folder/ai-in-design-map/site/`
Live URL: https://ai-in-design-map.vercel.app

## Goal

Convert the 34 stub pages at `site/schools/*.html` into full leaf pages, each with: synthesis essay, voices, reading list, "where it goes next." Each leaf is a thesis WITHIN a topic — 3+ independent voices required.

## Pilot scope (5 pages)

Start with these five — they span all topics and let Doug verify quality before the remaining 29:

1. `site/schools/discourse-mining.html` — parent: `topics/manufacturing-knowledge.html` — anchor: forum-based DFM extraction, tacit knowledge as discourse. **This is Doug's home turf — write it well.**
2. `site/schools/neural-text-to-cad.html` — parent: `topics/text-to-cad.html` — anchor: end-to-end neural models that emit CAD construction sequences directly.
3. `site/schools/surrogate-models.html` — parent: `topics/simulation-ai.html` — anchor: ML surrogates for FEA/CFD that replace solver runs.
4. `site/schools/cad-is-a-wedge.html` — parent: `topics/market-thesis.html` — anchor: VC argument that AI CAD is the wedge into the larger PLM/manufacturing TAM.
5. `site/schools/open-kernels-text-native.html` — parent: `topics/cad-kernels.html` — anchor: argument that open kernels (CadQuery, Build123d, OpenSCAD) become AI-native faster than closed ones.

After Doug greenlights, proceed to the remaining 29:

- `agentic-kernel-cad`, `multimodal-grounding-cad`, `program-first-cad` (text-to-cad parents)
- `physics-first-generative`, `implicit-field-computational`, `foundation-models-to`, `llm-planner-generative`, `architected-materials` (generative-topology)
- `closed-kernels-open-apis`, `brep-native-learning`, `formats-as-interop` (cad-kernels)
- `neural-operators`, `differentiable-physics`, `physics-informed`, `foundation-model-physics` (simulation-ai)
- `rule-first-dfm`, `knowledge-graph-ontology`, `corpus-llm`, `closed-loop-mfg-intelligence` (manufacturing-knowledge)
- `ai-as-collaborator`, `human-centered-evaluation`, `design-cognition`, `workflow-integration`, `governance-epistemic` (design-theory)
- `manufacturing-pre-aws`, `american-dynamism`, `simulation-eats-saas`, `services-as-software`, `vertical-ai-wins` (market-thesis)

## Template (use exactly)

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>[School name] — AI in Engineering Design</title>
<link rel="stylesheet" href="../css/styles.css">
</head>
<body>

<header class="site">
  <div class="brand"><span class="accent">AI</span> in Engineering Design</div>
  <nav><a href="../index.html">Home</a></nav>
</header>

<div class="container">
  <div class="crumb"><a href="../index.html">Home</a> &rsaquo; <a href="../topics/[PARENT-SLUG].html">[Parent topic]</a> &rsaquo; [School name]</div>
  <h1>[School name]</h1>
  <p class="lead">[The thesis in 1–2 sentences. Take from the parent topic page's cat-card description as seed; refine.]</p>

  <div class="synth">

    <h2>What's at stake</h2>
    <p>[Paragraph 1 — what does this school argue, why does it matter for engineering design.]</p>
    <p>[Paragraph 2 — where it pushes back against alternatives within the same topic.]</p>
    <p>[Paragraph 3 — current state of evidence: is the thesis winning, contested, niche.]</p>

    <h2>Voices</h2>
    <div class="comp-list">

      <div class="comp">
        <div class="comp-head">
          <div class="comp-logo">[2-letter initials, e.g. "JF"]</div>
          <div class="comp-title">
            <h3>[Voice name — paper, person, or org]</h3>
            <div class="maker">[Author or affiliation]</div>
          </div>
          <div class="comp-tags"><span class="tag accent">[role: paper / lab / product / VC]</span></div>
        </div>
        <div class="comp-body">
          <p>[1–2 sentences: what they argue, in their own framing.]</p>
          <blockquote>[Optional: short verbatim quote or thesis sentence — only if you have a real one.]</blockquote>
          <div class="comp-links">
            <a href="[URL]" target="_blank" rel="noopener">link</a>
          </div>
        </div>
      </div>

      <!-- 2–4 more voices. Minimum 3 voices total. -->

    </div>

    <h2>Reading list</h2>
    <ul class="reading-list">
      <li><a href="[URL]" target="_blank" rel="noopener">[paper / post title]</a> <span class="by">— [author], [date]</span><span class="desc">[one-line: what it argues]</span></li>
      <!-- 5–10 entries -->
    </ul>

    <h2>Where it goes next</h2>
    <p>[Open questions, frontier directions, who to watch. 1–2 paragraphs.]</p>

  </div>

  <p class="small" style="margin-top: 48px;">Parent topic: <a href="../topics/[PARENT-SLUG].html">[Parent topic name]</a></p>
</div>

<footer class="site">AI in Engineering Design — a living research map.</footer>
</body>
</html>
```

## Content rules

1. **Length**: 600–1000 words of body text per page (synthesis + voices + reading-list descriptions).
2. **Voices**: minimum 3, maximum 6. Each voice = a paper, a person+lab, a product, or a public statement (blog post, talk). Mix academic and practitioner where the school spans both.
3. **Reading list**: 5–10 entries. Each entry: URL + author + date + one-line "what it argues." Include arxiv preprints, conference papers, blog posts, talks, GitHub repos as appropriate.
4. **Cite real URLs only**. If you can't verify a URL, don't include it. Do web research before writing each page.
5. **Adversarial framing**: each "What's at stake" should explicitly state what this school pushes back against — not just what it asserts.
6. **No filler**. Zero LLM-style hedge phrases ("it's important to note that...", "a multifaceted approach"). Direct sentences.

## Source materials in this repo

Read these before writing:

- `result-1-geometry.md`, `result-2-research.md`, `result-3-market-channels.md`, `result-4-product-taxonomy.md` — Doug's seed research.
- `research/agent-1-x-handles-automation.md`, `research/agent-2-newsletters-communities.md`, `research/agent-3-tools-conferences.md`, `research/agent-4-academic-taxonomy.md` — recent research with URLs and labs.
- `site/topics/*.html` — each parent topic's existing cat-card descriptions are the seed leads.
- `site/schools/_stub.html` — the existing stub format to overwrite.

Especially **`research/agent-4-academic-taxonomy.md`** — that maps research areas to labs to sample papers; use it heavily for academic schools.

## Verification

- Each page validates as HTML5.
- Each page uses `<link rel="stylesheet" href="../css/styles.css">` (relative path correct).
- Each page has the four H2 sections in order: "What's at stake", "Voices", "Reading list", "Where it goes next".
- Each page links to its parent topic in both the breadcrumb and the footer "Parent topic" line.
- Open each page in a browser (or run `python -m http.server` in `site/`) and confirm it renders.

## Out of scope

- Don't change `css/styles.css`.
- Don't change topic pages (`topics/*.html`).
- Don't change `index.html`.
- Don't add new schools — only fill the 34 listed slugs.
