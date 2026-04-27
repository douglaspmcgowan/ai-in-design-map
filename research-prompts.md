# AI-in-Design Field Map — Research Prompts

Three deep-research prompts for populating 8 cards on a site that mirrors the `ai-schools-of-thought-explorer` pattern (topic → school → voice). Each prompt is designed for a `/codex:rescue` invocation (45+ min bounded investigation) or a general-purpose agent dispatch.

---

## Prompt 1 — Geometry Stack (Text-to-CAD · Generative/Topology · CAD Kernels)

Deep landscape scan for three cards of an AI-in-engineering-design field map. Target audience: UC Berkeley design-research PhD student (Douglas McGowan) with ASME IDETC 2026 paper on tacit DFM from manufacturing-forum discourse. Site pattern = topic → school → voice, same shape as his existing `ai-schools-of-thought-explorer` repo.

**Three topic cards to populate:**

### Card 1 — Text-to-CAD
Natural-language / prompt / code → parametric CAD. Focus on engineering CAD (mechanical parts, assemblies), NOT consumer image-to-3D or Gaussian splats.

### Card 2 — Generative & Topology Design
Topology optimization, lattice/implicit gen-design, shape grammars, LLM-driven generative design for engineering products.

### Card 3 — CAD Kernels & Formats as AI Substrate
OCCT (Open Cascade), Parasolid, ACIS, STEP, USD, glTF, BRepGraph. How geometry kernels & formats are being refactored / re-exposed to be AI-accessible.

**For EACH of the three topics, return:**

1. **One-paragraph topic summary** (~60 words): what the topic is, why it matters, what's at stake right now.

2. **3–5 named "schools" / live debates** — a school is a position with 3+ independent voices advocating it. Name by the thesis, not by a person. For each: 1-paragraph description + the counter-position. Example shape (NOT content): "neural-only text-to-CAD" vs "neural + classical-kernel" vs "spec-driven / LLM-as-planner."

3. **10–15 key players/companies/open-source projects** per topic, with:
   - Name + URL
   - One-line position ("Zoo: neural-CAD company with KCL, a code-first parametric language")
   - Which school they sit in

4. **10–15 key academic papers/preprints (2024–2026 preferred)** per topic:
   - Title, arXiv ID or DOI, authors' primary affiliation
   - One-line thesis
   - Venue (SIGGRAPH, ICLR, NeurIPS, CVPR, 3DV, CAD'XX, IDETC)

5. **Benchmarks / datasets** where they exist (DeepCAD, Fusion360 Gallery, ABC, SketchGraphs, CAD-Recode, VoMP, etc.) — name, URL, task.

6. **5–10 "voices"** — named individuals (people with consistent public positions), with their primary platform (Substack, blog, Twitter/X) and a one-line take.

**Scope boundaries — do NOT include:**
- Simulation-AI (surrogates, differentiable physics, PINNs)
- Manufacturing-knowledge extraction / tacit DFM (user's own work — separate card)
- Design theory / HCI-in-design (separate card)
- Pure consumer image-to-3D, video gen, NeRF/Gaussian splat research
- VC industry maps (separate card)

**Discipline rules:**
- Every claim must have a URL you actually fetched. No extrapolation from names.
- When you don't know, say "unknown" — don't guess.
- Name companies/papers by their canonical name (check their own site for the preferred casing).
- Include DOI or arXiv ID for papers, not just titles.

**Output format:** Markdown with H2 per topic, H3 per section (Summary / Schools / Players / Papers / Benchmarks / Voices). Tables OK for players/papers. Aim for ~3500–5000 words total across the three topics — depth over breadth.

**Time budget:** ~45 minutes of investigation. If you hit dead ends on a sub-area, flag it and move on.

---

## Prompt 2 — Research Stack (Simulation-AI · Manufacturing-Knowledge · Design Theory)

Deep landscape scan for three cards of an AI-in-engineering-design field map. Target audience: UC Berkeley design-research PhD student (Douglas McGowan) with ASME IDETC 2026 paper on tacit DFM from manufacturing-forum discourse. Site pattern = topic → school → voice.

**Three topic cards to populate:**

### Card 1 — Simulation-AI
ML for physics simulation: FEA/CFD surrogates, differentiable physics, PINNs, graph neural operators, Fourier neural operators. Focus on engineering simulation (structural, fluid, thermal, EM), not scientific ML in general.

### Card 2 — Manufacturing-Knowledge AI
Extracting, representing, and reasoning over manufacturing knowledge — tacit or explicit. Includes: knowledge graphs of DFM, LLMs trained on manufacturing corpora, discourse mining from forums (user's own work), rule-based DFM, process knowledge in CAM. User's thesis: AI as sensemaker, not generator, for DFM knowledge from unstructured discourse.

### Card 3 — Design Theory + AI
The academic design-research community studying human-AI collaboration in engineering/product design. Focus: Chris McComb (CMU), Faez Ahmed (MIT), Kosa Goucher-Lambert (UC Berkeley), Scarlett Miller (Penn State), Jonathan Cagan (CMU), Jessica Menold (Penn State). Venues: IDETC, ASME DTM, CHI, Design Studies, DCC, CDFAM.

**For EACH of the three topics, return:**

1. **One-paragraph topic summary** (~60 words).

2. **3–5 named "schools" / live debates.** A school is a position with 3+ independent voices. Name by thesis, not author. Include counter-position. Example shape: for Simulation-AI: "surrogate-model school" vs "differentiable-physics school" vs "physics-informed NN school."

3. **10–15 key players per topic** — for Simulation-AI this is mostly companies (Neural Concept, PhysicsX, BeyondMath, ToffeeX, Luminary Cloud, SimScale AI, Ansys AI+, Altair, Monolith AI, etc.); for Manufacturing-Knowledge and Design Theory, mostly research labs + a few applied-industry players (Hadrian, Machina Labs, Palantir mfg). Name + URL + one-line position + which school.

4. **10–15 key academic papers/preprints (2024–2026 preferred)** per topic:
   - Title, arXiv ID or DOI, primary affiliation
   - One-line thesis
   - Venue (ICLR, NeurIPS, SIGGRAPH, IDETC, ASME DTM, Design Studies, CHI, DCC, CAD'XX)
   For Manufacturing-Knowledge include McGowan & Goucher-Lambert DETC2026-194799 as a voice.

5. **Key academic labs / research centers** (for Manufacturing-Knowledge and Design Theory especially): CMU DeCoDe Lab, MIT DeCoDe/Ahmed Lab, Berkeley Jacobs + Co-Design Lab, Penn State Miller/Menold, Stanford CDR, TU Delft ID, ETH Zurich pd|z, EPFL. Name + URL + 2-line focus.

6. **5–10 voices** — individuals with consistent public positions. Platform + one-line take.

**Scope boundaries — do NOT include:**
- Text-to-CAD (separate card)
- Generative/topology design (separate card)
- CAD kernels/formats (separate card)
- VC industry maps (separate card)
- Pure ML/AI methods papers with no engineering-design application

**Discipline rules:**
- Every claim must have a URL you actually fetched. No extrapolation from names.
- When you don't know, say "unknown."
- Papers: include DOI or arXiv ID, not just titles.

**Output format:** Markdown, H2 per topic, H3 per section. Tables for players/papers OK. Aim for ~3500–5000 words total across the three cards.

**Time budget:** ~45 minutes. Flag dead ends and move on.

---

## Prompt 3 — Market & Channels (Industrial AI Thesis · Channels of Updating)

Deep landscape scan for two cards of an AI-in-engineering-design field map. Target audience: UC Berkeley design-research PhD student (Douglas McGowan) with ASME IDETC 2026 paper on tacit DFM. Site pattern = topic → school → voice.

**Two topic cards to populate:**

### Card 1 — Industrial AI Market Thesis
The VC / investor / operator arguments about what's happening in industrial AI, manufacturing AI, American Dynamism, CAD-as-SaaS disruption. Thesis pieces, not product launches. Key funds: a16z American Dynamism, Sequoia, Construct Capital, Contrary, Founders Fund, Lux Capital, 8VC. Key operators writing publicly: Edward Mehr (Machina Labs), Chris Power (Hadrian), Bradley Rothenberg (nTop), Jessie Frazelle (Zoo), Palmer Luckey, Austin Russell, Matt Ocko (DCVC).

### Card 2 — Channels of Updating (THE MONITORING PLAYBOOK, AS A SITE CARD)
A curated, high-signal source list for someone monitoring AI-in-engineering-design. Not a raw dump — a prioritized, cadence-aware directory. Douglas's existing playbook classifies sources into 6 channel types: (A) practitioner/founder commentary, (B) academic research drops, (C) open-source tooling/kernel updates, (D) conferences & symposiums, (E) VC/market thesis pieces, (F) industry outlets & aggregators. Use this same 6-channel structure but vet and extend.

**For Card 1 (Industrial AI Market Thesis), return:**

1. **One-paragraph topic summary** (~60 words).
2. **4–6 named schools/thesis positions.** Examples of the shape: "manufacturing-is-pre-AWS", "services-as-software", "American Dynamism / re-industrialization", "CAD-is-a-wedge-not-a-product", "simulation-eats-SaaS", "vertical-AI-wins-over-horizontal." Each: 1-para + counter-position.
3. **~15 key thesis pieces (2024–2026)** with: title, URL, author/org, date, 1-line thesis, which school.
4. **~10 key VC funds / investors** with URL + 1-line thesis + representative portfolio companies.
5. **~10 operator voices** — founders/execs publishing publicly. Name, company, platform, 1-line position.

**For Card 2 (Channels of Updating), return the full source list organized by channel type A–F, then within each, prioritized by signal density. For each source:**

- Name + URL
- Channel type (A–F)
- Cadence (daily / weekly / monthly / rolling / conference-timed)
- Format (email newsletter / RSS / Substack / podcast / GitHub releases / conference site / arXiv category / Twitter list / Reddit sub)
- Signal-density rating: ★ (low), ★★ (medium), ★★★ (high)
- One-line of what you actually get from it
- Verified: does the URL resolve? (confirm by fetching)

**Specific sources to verify and include:**

Practitioner/founder: Jessie Frazelle blog (zoo.dev/blog), Bradley Rothenberg (nTop), Adam Hibble / @Algomancer, Dmitrii Pasukhin (Open Cascade), Edward Mehr (Machina Labs), Michael Rosam (Quix), Moritz Rietschel (Raven AI), Thomas Rees (ToffeeX), Max Gaedtke (nTop), Wesley Essink (Siemens), Shahroz Khan (Compute Maritime), Nico Haag (PhysicsX).

Newsletters/Substacks: The Built Future, Engineer's Codex, Construction Physics, The Next Byte, Import AI (Jack Clark), Interconnects (Nathan Lambert), Latent Space, Stratechery, Every.to.

Academic feeds: arXiv cs.GR, cs.CV, cs.CE, cs.LG with topic filters; Hugging Face Papers daily; alphaXiv; Kesen Huang SIGGRAPH list (kesen.realtimerendering.com); Awesome-CAD forks (bertjiazheng archived; mlightcad active).

Conferences: CDFAM (Barcelona/DC/Tokyo/Amsterdam/NYC), nTop Summit, SIGGRAPH + Asia, Formnext, RAPID+TCT, ASME IDETC, Develop3D LIVE, ICLR, NeurIPS, CVPR, 3DV.

VC/thesis: a16z American Dynamism, Sequoia, Construct Capital, Contrary, Stratechery, The Information.

Aggregators: cdfam.com, drafterinc.com/toolbox, github.com/mlightcad/awesome-cad, github.com/joylarkin/Awesome-AI-Market-Maps, huggingface.co/papers, alphaxiv.org.

GitHub orgs to watch (releases + issues): zoo.dev, Open Cascade, nTop, Autodesk Research, NVIDIA Omniverse, build123d, CadQuery, OpenOrion.

Forums/discourse (relevant to user's tacit-DFM thesis): Eng-Tips, Practical Machinist, Reddit r/MechanicalEngineering / r/CAD / r/FEA, Zoo Discord if public, Open Cascade dev forum.

**Also identify and add any high-signal sources the user's list is missing.**

**Discipline rules:**
- Every URL must be fetched to verify it resolves. Flag dead ones.
- When you don't know cadence, say "unknown" — don't guess.
- If you find a source the user's list is missing, mark it ⭐ NEW.

**Output format:** Markdown, H2 per card, H3 per section. Tables for sources OK. Aim for ~3000–4500 words total.

**Time budget:** ~45 minutes. Flag and move on when blocked.
