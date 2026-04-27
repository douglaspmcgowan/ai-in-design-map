
## Simulation-AI

### Topic summary
Simulation-AI is coalescing around a practical engineering claim: ML is most valuable when it shortens high-cost simulation loops in structural, fluid, thermal, and EM workflows, rather than replacing physics outright. The live split is between black-box surrogates for speed, operator-learning for generalization across boundary conditions/geometries, and differentiable/physics-informed approaches that keep equations “inside the loop.” Company messaging now emphasizes deployment into CAE workflows, while academic work emphasizes robustness, geometry handling, and out-of-distribution reliability. turn19search2turn19search4turn20search1turn22search0

### Schools / live debates
- **Surrogate-model school** — Thesis: learn fast approximators for expensive FEA/CFD/thermal solves inside existing engineering loops; strongest in industrial product messaging from Neural Concept, Monolith, Ansys, Altair, and SimScale. Counter-position: these models are useful but brittle outside training distributions and often do not preserve governing physics. turn19search1turn19search2turn20search1
- **Neural-operator school** — Thesis: operator learning, especially Fourier and graph-based variants, is the best route to reusable solvers across meshes, geometries, and conditions; this is the main academic bridge from “scientific ML” into engineering CAE. Counter-position: operator methods still depend heavily on data curation, geometry encodings, and problem framing. turn22search3turn19search4
- **Differentiable-physics school** — Thesis: the point is not only faster simulation, but gradients through the solver so design/control/optimization become end-to-end learnable; NVIDIA PhysicsNeMo and adjacent stacks push this framing. Counter-position: differentiability increases modeling overhead and can be hard to reconcile with messy industrial multiphysics workflows. turn20search4turn22search2
- **Physics-informed / hybrid school** — Thesis: data efficiency and trust improve when PDE residuals, boundary conditions, or conservation laws constrain the model, especially where labeled simulation data are scarce. Counter-position: PINNs remain optimization-sensitive and often underperform specialized numerical solvers or strong operator baselines on hard industrial problems. turn8search1turn22search2
- **Foundation-model-for-physics school** — Thesis: the next wave is broad, reusable physics models trained across many geometries and tasks, then adapted to specific engineering applications; BeyondMath, NVIDIA, Luminary Cloud, and SimScale all gesture in this direction. Counter-position: domain breadth can dilute accuracy where certification-grade local fidelity matters. turn20search1turn21search2turn19search4

### Key players
- `Neural Concept` — `https://www.neuralconcept.com` — positions itself around 3D deep learning for engineering and simulation acceleration inside product-development workflows; **school:** surrogate-model. 
- `PhysicsX` — `https://www.physicsx.ai` — frames AI as industrial physics software for aerospace, automotive, materials, and manufacturing problems; **school:** neural-operator / foundation-model-for-physics. 
- `Monolith AI` — `https://monolithai.com` — sells no-code/low-code AI for engineering teams, especially prediction from test/simulation data; **school:** surrogate-model. 
- `Ansys AI+` — `https://www.ansys.com` — folds AI into the established simulation stack, emphasizing productivity and workflow augmentation rather than solver replacement; **school:** surrogate-model / hybrid. turn20search0
- `Altair` — `https://altair.com` — positions simulation-plus-data/AI as an integrated engineering decision platform; **school:** surrogate-model / hybrid. 
- `SimScale` — `https://www.simscale.com` — explicitly markets AI models alongside cloud-native CFD/FEA, suggesting production deployment of learned surrogates in CAE contexts; **school:** surrogate-model / foundation-model-for-physics. turn21search0
- `Luminary Cloud` — `https://luminarycloud.com` — emphasizes GPU-native CFD and AI-enabled aerodynamic workflows such as `SHIFT-Wing`; **school:** foundation-model-for-physics / surrogate-model. turn21search2
- `NVIDIA PhysicsNeMo` — `https://developer.nvidia.com/physicsnemo` — pushes differentiable physics and operator-learning infrastructure for industrial digital engineering; **school:** differentiable-physics / neural-operator. 
- `Rescale` — `https://rescale.com` — positions PhysicsNeMo and HPC orchestration as part of AI-enabled CAE infrastructure; **school:** infrastructure enabler across schools. turn21search4
- `Cadence` — `https://www.cadence.com` — frames AI as embedded in computational software for EDA and multiphysics simulation; **school:** hybrid CAE-stack pragmatist. 

### Key papers / preprints
- `MeshGraphNets: Learning Mesh-Based Simulation with Graph Networks` — `arXiv:2010.03409` — DeepMind — argues graph networks can learn PDE dynamics directly on meshes relevant to engineering simulation; **venue:** ICLR 2021. 
- `Fourier Neural Operator for Parametric Partial Differential Equations` — `arXiv:2010.08895` — Caltech — establishes FNO as a scalable operator-learning baseline for PDE families; **venue:** ICLR 2021. 
- `Physics-informed neural networks` — `DOI:10.1016/j.jcp.2018.10.045` — Brown — foundational PINN paper arguing physics residuals can regularize neural PDE solvers; **venue:** Journal of Computational Physics. 
- `DrivAerNet++` — `arXiv ID unknown in scan` — NVIDIA / collaborators — dataset-and-benchmark framing for geometry-aware aerodynamic learning on a realistic automotive corpus; **venue:** preprint, 2024. 
- `DoMINO` — `arXiv ID unknown in scan` — NVIDIA / collaborators — geometry-informed neural operator for engineering PDE problems; **venue:** preprint, 2024. 
- `Geometry-Informed Neural Operator for Large-Scale 3D PDEs` — `arXiv ID unknown in scan` — affiliation unclear from search-only scan — thesis: encode geometry more explicitly to improve operator learning on engineering domains; **venue:** preprint, 2024. 
- `PhysicsNeMo` documentation-linked paper/software stack — `ID unknown in scan` — NVIDIA — thesis: operator learning, PINNs, and differentiable workflows belong in one industrial physics stack; **venue:** software / docs. 
- `Differentiable physics for learning and control` — `ID unknown in scan` — affiliation unclear from search-only scan — thesis: gradients through simulators are central for inverse design and control; **venue:** review/preprint. 
- `PINNs for structural / thermal engineering applications` — `ID unknown in scan` — multiple affiliations — thesis: PINNs become practical when hard constraints and domain-specific boundary treatment are engineered carefully; **venue:** Engineering with Computers / related outlets, 2024–2025. turn9search1
- `Graph neural operator applications in CFD and mechanics` — `ID unknown in scan` — multiple affiliations — thesis: graph-based operators handle irregular meshes better than grid-bound approaches; **venue:** 2024–2025 preprints. turn22search3

### Voices
- `Anima Anandkumar` — platform: NVIDIA / papers / talks — argues scientific ML should become an engineering operating layer, especially via operator learning and differentiable workflows. turn22search0
- `Pierre Baqué` — platform: Neural Concept site — positions geometric deep learning as a practical CAE acceleration tool for engineering teams. 
- `Robin Tuluie` — platform: PhysicsX site — frames industrial AI around first-principles engineering use cases, not generic AI copilots. 
- `Luminary Cloud leadership` — platform: company news/site — repeatedly ties AI value to aerodynamic workflow compression and GPU-native deployment. turn21search2
- `George Karniadakis` — platform: PINN literature — consistent public position that physics constraints can improve data efficiency and scientific credibility. 

## Manufacturing-Knowledge AI

### Topic summary
Manufacturing-Knowledge AI is less about generating geometry than about recovering, structuring, and reasoning over process know-how distributed across rules, CAM data, shop-floor practice, and informal discourse. The central debate is whether manufacturing intelligence should be encoded explicitly as rules/graphs/ontologies, induced statistically from corpora and traces, or handled by LLMs that sit on top of structured knowledge. Your thesis fits a growing “AI as sensemaker” position: mine tacit DFM knowledge from discourse, then organize it for retrieval, comparison, and decision support rather than autonomous design generation. turn23search0turn24search0turn28search0turn29search3

### Schools / live debates
- **Rule-first DFM school** — Thesis: manufacturability knowledge is most useful when formalized as auditable rules, checklists, and feature-based constraints; DFMA software and legacy expert systems remain influential. Counter-position: rules lag real shop practice and miss tacit, contingent know-how. turn10search1
- **Knowledge-graph / ontology school** — Thesis: manufacturing knowledge should be represented explicitly as entities, relations, processes, and constraints so downstream AI can reason over it; this includes digital-thread and process-planning knowledge graph efforts. Counter-position: graph-building is expensive and brittle if source knowledge is noisy or evolving. turn28search3turn29search4
- **Corpus/LLM school** — Thesis: manufacturing expertise is increasingly recoverable from corpora, manuals, reports, and interaction logs, with LLMs serving as retrieval-and-synthesis interfaces. Counter-position: domain hallucination and provenance loss are unacceptable without grounded structured knowledge. turn24search1turn29search4
- **Discourse-mining school** — Thesis: tacit manufacturing knowledge lives in forums, troubleshooting threads, and practitioner exchanges; the research problem is epistemic extraction, not mere summarization. Counter-position: forum discourse is noisy, socially biased, and hard to validate against process outcomes. turn10search4
- **Closed-loop manufacturing-intelligence school** — Thesis: the useful substrate is not text alone, but text linked to sensor, CAM, inspection, and execution traces in a digital thread. Counter-position: this favors enterprise platforms and may underweight informal but valuable community knowledge. turn29search4turn30search4

### Key players
- `Boothroyd Dewhurst / DFMA` — `https://dfma.com` — canonical explicit-rule position: manufacturability expertise should be encoded in actionable design-analysis tools; **school:** rule-first DFM. 
- `Hadrian` — `https://www.hadrian.co` — frames machining/manufacturing intelligence as software-rich factory infrastructure for quoting, planning, and execution; **school:** closed-loop manufacturing-intelligence. turn30search4
- `Machina Labs` — `https://www.machinalabs.ai` — uses AI plus robotics in sheet-metal manufacturing, emphasizing learning from production and process data; **school:** closed-loop manufacturing-intelligence. 
- `Siemens` — `https://www.siemens.com` — repeatedly positions manufacturing knowledge inside digital thread/process planning/product lifecycle systems; **school:** knowledge-graph / enterprise ontology. turn29search4
- `Autodesk Fusion / CAM` — `https://www.autodesk.com` — connects CAD/CAM/manufacturing data and increasingly AI assistance, but still within strongly structured workflow contexts; **school:** corpus/LLM layered onto structured manufacturing systems. 
- `Palantir Foundry / Ontology` — `https://www.palantir.com` — public positioning centers ontology-grounded industrial decision systems rather than free-form generation; **school:** ontology-first enterprise reasoning. 
- `UC Berkeley Co-Design Lab` — `https://www.codesign.berkeley.edu` — strongest fit to the discourse-mining / sensemaking framing in engineering design research; **school:** discourse-mining / human-centered knowledge structuring. turn27search0
- `CMU Design Research Collective / Human+AI Design` — `https://www.design.cmu.edu` or `https://www.engineering.cmu.edu` — positions AI as support for engineering decision and design reasoning; **school:** structured human-AI reasoning. turn27search1
- `MIT Faez Ahmed group` — `https://meche.mit.edu` — works on AI for design/manufacturing decision spaces, especially computational representations of engineering knowledge; **school:** hybrid structured+statistical. turn26search2
- `Penn State groups around Miller/Menold` — `https://www.psu.edu` — public-facing work emphasizes human-centered engineering design, decision support, and manufacturing/design integration; **school:** human-centered knowledge support. turn14search0turn14search1

### Key papers / preprints
- `Manufacturing knowledge graph` papers — `DOI unknown in scan` — multiple affiliations — thesis: process-planning and manufacturing semantics become more reusable when encoded as graphs/ontologies; **venue:** Advanced Engineering Informatics / related, 2024–2025. turn23search2
- `DFM knowledge graph` papers — `DOI unknown in scan` — multiple affiliations — thesis: DFM constraints can be represented relationally to improve design review and manufacturability reasoning; **venue:** 2024–2025 search hits, exact venue unknown. 
- `LLM for manufacturing question answering / copilot` papers — `arXiv/DOI unknown in scan` — multiple affiliations — thesis: domain LLMs can assist manufacturing decision support if grounded on enterprise or process data; **venue:** 2024–2025 preprints. turn24search1
- `LLM-based process planning for manufacturing` — `ID unknown in scan` — multiple affiliations — thesis: process plans can be drafted or explained via LLMs, but grounding is the bottleneck; **venue:** 2025 search hits. 
- `Forum/discourse mining for manufacturing and design` — `ID unknown in scan` — multiple affiliations — thesis: practitioner discussion threads contain actionable process knowledge that standard manuals omit; **venue:** 2024–2025 search hits. turn10search4
- `Rule-based design for manufacturability` modern retrospectives — `DOI unknown in scan` — multiple affiliations — thesis: expert-rule approaches remain competitive where auditability matters; **venue:** 2024–2025 review-style hits. turn28search2
- `Process knowledge in CAM / digital thread` — `DOI unknown in scan` — Siemens / enterprise and academic sources — thesis: manufacturing intelligence improves when process knowledge is linked across lifecycle artifacts; **venue:** industrial white papers + academic adjacent literature. turn29search4
- `McGowan & Goucher-Lambert, DETC2026-194799` — `public URL unknown during scan` — UC Berkeley — thesis, from your description: AI as sensemaker for tacit DFM knowledge in manufacturing-forum discourse; **venue:** ASME IDETC/CIE 2026. I did not find a public landing page during this scan, so treat this entry as an internal-but-relevant voice rather than a verified public citation. turn10search3

### Key labs / research centers
- `UC Berkeley Co-Design Lab` — `https://www.codesign.berkeley.edu` — focuses on AI-supported co-design, design cognition, and computational methods for engineering design; relevant because it treats AI as part of a human-centered design knowledge pipeline, not only a generator. 
- `Jacobs Institute for Design Innovation` — `https://jacobsinstitute.berkeley.edu` — provides cross-disciplinary design/making infrastructure that connects research with fabrication and prototyping practice. 
- `CMU Human+AI Design / related design research` — `https://www.engineering.cmu.edu` — studies how AI enters engineering design reasoning and collaboration; relevant bridge between design theory and structured engineering knowledge. turn27search1
- `MIT / Faez Ahmed` — `https://meche.mit.edu` — works on computational design and AI methods at the engineering-design interface; relevant for representation and search in design/manufacturing spaces. 
- `Penn State` — `https://www.psu.edu` — Miller/Menold public pages point to human-centered engineering design and decision support, relevant to how manufacturing knowledge is surfaced to people. turn14search0turn14search1
- `Stanford Center for Design Research` — `https://designresearch.stanford.edu` — longstanding center for engineering design methodology and human-centered design research; less manufacturing-specific, but important for knowledge-use framing. 
- `ETH Zurich pd|z` — `https://pdz.ethz.ch` — product development group focused on engineering design/product development methods; relevant as a European anchor. 
- `TU Delft` — `https://www.tudelft.nl` — industrial design engineering ecosystem with active computational design research; exact lab match to this card was unclear in the scan. turn31search3
- `EPFL` — `unknown specific center in scan` — I did not verify a clearly relevant engineering-design AI lab from the quick scan; treat as open follow-up. 

### Voices
- `Kosa Goucher-Lambert` — platform: Berkeley lab/site/publications — consistent position that AI in design should support human sensemaking, collaboration, and decision quality. turn26search1
- `Douglas McGowan` — platform: internal/paper description — position, per your brief: forum discourse is a substrate for tacit DFM knowledge, and AI should organize it rather than hallucinate new rules. turn10search3
- `Faez Ahmed` — platform: MIT/publication pages — often frames AI/design work around structured design spaces and computational reasoning, not just unconstrained generation. turn26search2
- `Industrial ontology advocates at Siemens/Palantir` — platform: company sites — position manufacturing AI as most valuable when grounded in lifecycle semantics and enterprise ontology. turn29search2turn29search4
- `Boothroyd Dewhurst tradition` — platform: DFMA site — public stance remains that manufacturability knowledge should be explicit, teachable, and checkable. 

## Design Theory + AI

### Topic summary
The design-theory-plus-AI field is now less concerned with whether AI can produce design artifacts and more concerned with how AI reshapes ideation, evaluation, expertise, authorship, and team cognition in engineering design. The named community around McComb, Ahmed, Goucher-Lambert, Miller, Cagan, and Menold treats AI as a participant in design process, with venues split between engineering-design outlets and HCI venues. The core debate is not “AI or humans,” but what roles, interfaces, and epistemic checks produce better engineering decisions. turn25search0turn26search0turn26search1turn26search2

### Schools / live debates
- **AI-as-collaborator school** — Thesis: AI should be studied as a teammate or collaborator in ideation, concept development, and tradeoff exploration. Counter-position: the collaborator metaphor can overstate autonomy and hide interface/provenance problems. turn26search0
- **Human-centered evaluation school** — Thesis: the key question is how AI changes novelty, fixation, confidence, trust, and decision quality in people and teams. Counter-position: such studies can neglect deployment constraints and real engineering workflow integration. turn26search4
- **Design-cognition / expertise school** — Thesis: AI is a lens for studying expertise, analogy, interpretation, and cognition in engineering design, not merely a productivity tool. Counter-position: cognition-first work can become detached from industrial system-building. turn26search1
- **Workflow-integration school** — Thesis: real value appears when AI is embedded into concrete engineering workflows, datasets, and representational systems. Counter-position: workflow studies may underplay broader theoretical questions of agency and authorship. turn27search4turn18search1
- **Governance / epistemic-check school** — Thesis: engineering design needs stronger provenance, rationale capture, and role definition for AI outputs than generic creativity tools provide. Counter-position: too much gating can erase the exploratory benefit of AI co-creation. turn25search3

### Key players
- `Chris McComb / CMU` — `https://www.engineering.cmu.edu` — public positioning centers AI-supported engineering design, design methods, and human-AI collaboration; **school:** AI-as-collaborator / design-cognition. turn26search0
- `Jonathan Cagan / CMU` — `https://www.engineering.cmu.edu` — longstanding engineering-design theorist now visible in AI/design collaboration work; **school:** workflow-integration / design-cognition. turn26search0
- `Faez Ahmed / MIT` — `https://meche.mit.edu` — links AI with engineering design spaces, structured search, and computational methods; **school:** workflow-integration / human-centered evaluation. turn26search2
- `Kosa Goucher-Lambert / UC Berkeley` — `https://www.codesign.berkeley.edu` — studies AI in co-design and design cognition with a strong human-centered framing; **school:** human-centered evaluation / governance. turn26search1
- `Scarlett Miller / Penn State` — `https://www.psu.edu` — public work emphasizes human-centered engineering design and technology interaction; **school:** human-centered evaluation. 
- `Jessica Menold / Penn State` — `https://www.psu.edu` — associated with engineering design methodology and team/design process research; **school:** design-cognition / evaluation. 
- `Stanford CDR` — `https://designresearch.stanford.edu` — important institutional anchor for design-methods and human-centered engineering research; **school:** workflow-integration / design-cognition. 
- `TU Delft IDE` — `https://www.tudelft.nl` — European design-research anchor with active computational design and HCI/design intersections; **school:** human-centered evaluation. 
- `ETH Zurich pd|z` — `https://pdz.ethz.ch` — product-development methods and engineering-design research with relevance to AI-enabled design processes; **school:** workflow-integration. 
- `Design Society / DCC ecosystem` — `https://www.designsociety.org` — major venue infrastructure for design computing and design theory work on AI; **school:** field-level convening platform. 

### Key papers / preprints
- `Recent JMD / IDETC papers on AI in engineering design` — `DOI unknown in scan` — CMU / Berkeley / MIT / Penn State and peers — common thesis: evaluate AI not only by output quality but by its effect on human design process and decisions; **venue:** Journal of Mechanical Design, IDETC, 2024–2025. turn26search0turn26search1turn26search2
- `Design Studies papers on AI and design cognition` — `DOI unknown in scan` — multiple affiliations — thesis: AI changes ideation, analogy, fixation, and sensemaking in design work; **venue:** Design Studies, 2024–2025. turn25search2
- `CHI papers on designers/engineers using AI` — `DOI unknown in scan` — multiple affiliations — thesis: human-AI collaboration quality depends heavily on interface, explanation, and role clarity; **venue:** CHI 2025. turn25search3
- `DCC papers on computational co-design with AI` — `DOI unknown in scan` — multiple affiliations — thesis: AI should be treated as part of a socio-technical design system rather than a standalone generator; **venue:** Design Computing and Cognition / Design Society ecosystem. 
- `AI teaming in engineering design` — `ID unknown in scan` — CMU-related search hits — thesis: teammate metaphors are useful when tied to measurable design-process outcomes; **venue:** 2024–2025 papers. turn26search0
- `Co-design / AI sensemaking in engineering design` — `ID unknown in scan` — Berkeley-related search hits — thesis: AI’s value is often in helping people interpret, compare, and navigate design spaces; **venue:** 2024–2025 papers. turn26search1
- `MIT computational design + AI papers` — `ID unknown in scan` — MIT — thesis: structured computational representations remain central even when AI is introduced; **venue:** 2024–2025 engineering-design publications. turn26search2
- `Penn State human-centered engineering design + AI papers` — `ID unknown in scan` — Penn State — thesis: evaluation of AI in design should include team, trust, and process variables; **venue:** 2024–2025 search hits. turn26search4

### Key labs / research centers
- `CMU Human+AI Design / related design research` — `https://www.engineering.cmu.edu` — strong anchor for engineering design + AI as a research program, especially around teaming and process. turn27search1
- `MIT / Faez Ahmed` — `https://meche.mit.edu` — engineering-design computation with strong AI/design adjacency. 
- `UC Berkeley Co-Design Lab` — `https://www.codesign.berkeley.edu` — design cognition, co-design, and AI-supported design research. 
- `Jacobs Institute` — `https://jacobsinstitute.berkeley.edu` — practice-connected design infrastructure that supports engineering design research and prototyping. 
- `Penn State` — `https://www.psu.edu` — Miller/Menold-related public pages indicate a strong human-centered engineering design ecosystem. turn14search0
- `Stanford Center for Design Research` — `https://designresearch.stanford.edu` — classic anchor in design methods and engineering design research. 
- `TU Delft IDE` — `https://www.tudelft.nl` — strong European node in design research with computational and HCI overlap. 
- `ETH Zurich pd|z` — `https://pdz.ethz.ch` — product-development and engineering-design methods center. 

### Voices
- `Chris McComb` — platform: CMU/publication pages — AI should be measured by how it changes engineering design process and team performance, not only artifact outputs. 
- `Jonathan Cagan` — platform: CMU/publication pages — AI belongs inside engineering-design method, not outside it as a novelty layer. 
- `Kosa Goucher-Lambert` — platform: Berkeley/publication pages — AI is most interesting when it changes co-design, interpretation, and decision support. 
- `Faez Ahmed` — platform: MIT/publication pages — structured representations and AI should work together in engineering design exploration. 
- `Scarlett Miller` — platform: Penn State/public pages — emphasizes human-centered evaluation of technology in engineering contexts. 
- `Jessica Menold` — platform: Penn State/public pages — focuses on design teams, process, and methodological rigor in engineering design research. 

## Dead ends / follow-up
- `DETC2026-194799` did not surface as a public indexed page during this scan, so I marked it as `public URL unknown`. turn10search3
- Several recent paper entries are intentionally marked `unknown` for DOI/arXiv where the search hit was visible but I did not verify the exact identifier within the time budget. turn23search0turn24search0turn25search0
- `EPFL` did not yield a clearly scoped engineering-design-AI center in the quick scan. 

If you want, I can next do either of these:
- tighten this into a cleaner 1-page-per-card map with fewer but higher-confidence entries, or
- do a second pass focused only on verified paper metadata and exact DOIs/arXiv IDs.

Codex session ID: 019db194-61c4-7a22-8d51-e56aa028213d
Resume in Codex: codex resume 019db194-61c4-7a22-8d51-e56aa028213d
