# Agent 3 — OSS tools + CDFAM/nTop talks

Research output, 2026-04-24.

## (A) Tools

### Zoo (formerly KittyCAD)
- URL: https://zoo.dev (KittyCAD survives as the Design API brand; flagship is Zoo Design Studio + Zookeeper agent)
- Open-source modern CAD platform with programmable geometry engine, ML-ephant API, text-to-CAD endpoint.
- Updates: Zoo blog https://zoo.dev/blog (active 2026); GitHub https://github.com/KittyCAD (modeling-app is flagship; text-to-cad-ui archived Jan 2026); Discord; X @zoodotdev; YouTube @zoodotdev.

### AdamCAD
- Marketing: https://www.adam-cad.com — Product: https://adam.new — YC W25 alum.
- Text-to-CAD editor + "Cursor for CAD" co-pilot ingesting CAD context for parametric edits.
- Updates: https://newsroom.adamcad.com; GitHub https://github.com/Adam-CAD/CADAM; LinkedIn (founder Zach Dive).

### Raven
- URL: https://www.raven.build — UC-Berkeley spinout.
- AI agent / chatbox for Rhino + Grasshopper; works natively with Grasshopper plugins.
- Updates: food4Rhino + Rhino Package Manager; YouTube @RavenCAD; Discord (200+ members); presented at CDFAM Barcelona 2026 (Moritz Rietschel).

### InfinitForm (note: one "e")
- URL: https://infinitform.com
- Gen-AI generative-engineering platform aimed at prismatic/manufacturable parts (CNC, casting, mold, AM, extrusion) with DFM-aware Co-Pilot.
- Updates: infinitform.com/news; DEVELOP3D coverage; LinkedIn.

### CDS / Cognitive Design Systems
- URL: https://www.cognitive-design-systems.com — Product: "Cognitive Design," v2.0.
- AI-powered concept exploration combining generative design, topology optimization, integrated simulation, with a Design Explorer.
- Updates: cognitive-design-systems.com /news; LinkedIn (most active); DEVELOP3D + 3D Printing Industry. Presented at CDFAM Barcelona 2026 (Rhushik Matroja).

### Generative Engineering (the company)
- URL: https://generative.engineering — London-based deep-tech (Joe Griston, Nick Arini, Laurence Cook, Nick Boultbee).
- CAE-in-parallel platform that generates, simulates, and tests thousands of design variants in parallel; €4M pre-seed.
- Updates: LinkedIn; DEVELOP3D + Bits-to-Atoms; conference talks (Laurence Cook at CDFAM Barcelona 2026).

### Spectral Labs
- URL: https://www.spectrallabs.ai
- SGS-1 (2025) — first generative model for structured CAD that outputs editable B-Rep STEP files; SGS-2 in development.

### Autodesk Fusion 360 AI
- URL: https://www.autodesk.com/products/fusion-360/ai-automation
- Autodesk Assistant (in-product LLM that writes/executes Fusion API scripts as of April 2026), generative design, neural-CAD foundation models announced at AU 2025.
- Updates: Fusion blog (monthly "What's New"); Autodesk University class catalog; adsknews.autodesk.com; Autodesk Research blog https://www.research.autodesk.com/blog; Fusion YouTube.

### Onshape AI (PTC)
- URL: https://www.onshape.com — Product: "Onshape AI Advisor."
- Embedded real-time design assistant; FeatureScript-generation agents; Isaac Sim integration.
- Updates: PTC newsroom https://www.ptc.com/en/news; Onshape Forum; PTC blog; DEVELOP3D / Digital Engineering 24/7; Onshape YouTube.

### SOLIDWORKS AI
- URL: https://www.solidworks.com — Headline AI: "Aura" (2026), with "Leo" mid-2026 and "Marie" later.
- Design Inspection (NL Q&A on models), xDesign PDF-to-sketch-to-parametric, BREP-to-parametric, AURA knowledge agent.
- Updates: SOLIDWORKS blog https://blogs.solidworks.com/solidworksblog (canonical "What's New"); 3DEXPERIENCE World annual; DEVELOP3D + Engineering.com; SOLIDWORKS YouTube.

### Ansys SimAI / GeomAI
- URL: https://www.ansys.com/products/ai/simai (split into "SimAI Premium SaaS" + "SimAI Pro" desktop; "GeomAI" sibling shipped in 2026 R1).
- AI-accelerated simulation; surrogate models trained on simulation data.
- Updates: Ansys blog https://www.ansys.com/blog; Ansys 2026 R1 webinar series; YouTube playlist; Ansys Innovation Conference. Cadence is twice-yearly (R1 / R2).

### Siemens NX AI
- URL: https://plm.sw.siemens.com/en-US/nx (NX X is the SaaS variant). AI features: Design Copilot NX, NX CAM Copilot, Make Machining Suggestion.
- Suite of NX-embedded AI features for natural-language design, generative CAM, DFM advice.
- Updates: Siemens NX Manufacturing blog https://blogs.sw.siemens.com/nx-manufacturing (most active); Siemens DI Software blog; Hannover Messe + SPS keynotes; Realize Live; Siemens YouTube.

### HuggingFace (AI-CAD specifically)
- DeepCAD dataset (178K models + construction sequences) — https://huggingface.co/papers/2105.09492
- Microsoft CADFusion — https://huggingface.co/microsoft/CADFusion (text-to-CAD on DeepCAD)
- Microsoft CAD-Editor — https://huggingface.co/microsoft/CAD-Editor (edit-from-prompt)
- Microsoft FlexCAD — https://huggingface.co/microsoft/FlexCAD (controllable generation)
- Text2CAD dataset (~170K models, 660K text annotations) — https://huggingface.co/datasets/SadilKhan/Text2CAD; paper https://huggingface.co/papers/2409.17106
- NURBGen — https://huggingface.co/papers/2511.06194 (text-to-CAD via NURBS, Nov 2025)
- CADLLM dataset — https://huggingface.co/datasets/lanlanguai/CADLLM
- **Update channel:** HF Daily Papers feed filtered to "CAD" is the single best signal; companion arXiv watching needed.

### Open-source kernels
- **OpenCascade (OCCT)** — https://github.com/Open-Cascade-SAS/OCCT/releases. V8.0.0 RC5 shipped March 2026; BRepGraph being introduced. Underlies CadQuery/Build123d/FreeCAD.
- **CadQuery** — https://github.com/CadQuery/cadquery + https://github.com/CadQuery/awesome-cadquery. AI signal: "Text-to-CadQuery" line (~69% exact-match). Discord linked from awesome-cadquery.
- **Build123d** — https://github.com/gumyr/build123d (single maintainer; active dev). Docs on readthedocs. AI integrates via PartCAD.
- **OpenSCAD** — https://github.com/openscad/openscad. **Caveat: no official release since 2021** (issue #6687 opened Feb 2026); nightly snapshots only. AI integration is third-party.
- **FreeCAD** — https://github.com/FreeCAD/FreeCAD (1.0 shipped late 2024, weekly dev builds). AI updates are addons (e.g. https://github.com/ghbalf/freecad-ai), not core.

## (B) Conference talks

### CDFAM (Computational Design Foundations and Manufacturing)
- Archive: https://cdfam.com/archive/ — Berlin 2024, NYC 2024, Amsterdam 2025, NYC 2025, Barcelona 2026.

#### CDFAM Barcelona 2026 (April 8–9, 2026)
33 talks. Highlights:
- Pablo Hermoso Moreno (NVIDIA) — "Accelerating CAE: AI Physics, Surrogate Models, and Agentic Workflows"
- Mike Frei (ARENA Physica) — "Artificial Intuition"
- Hao Zhang (Augmenta/SFU) — "Functional AI for 3D Design Automation"
- Quercus Hernández (Emmi AI) — "Large Engineering Models"
- Yuan Mu (Nike) keynote — "Textile, Rewritten"
- Moritz Rietschel (Raven) — "Raven AI: The future is in the spaghetti"
- Jon Wilde (SimScale) — "From Tools to Agents"
- Rhushik Matroja (Cognitive Design Systems)
- Wesley Essink (Siemens DI) — "Bridging Data to Geometry with Implicit Modeling"
- Max Gaedtke + Markus Lempke (nTop/Siemens Energy)
- Laurence Cook (Generative Engineering) — "Beyond Parametric"
- Nico Haag (PhysicsX) — "From Surrogates to Large Physics Models"
- Full list: https://cdfam.com/barcelona-2026/

#### CDFAM NYC 2025 (Oct 29–30, 2025, NewLab)
32 talks. Highlights:
- Markus J. Buehler (MIT) opening keynote — "Superintelligence for scientific discovery in the material world"
- Chris McComb (CMU) — "AI and the Battle for the Soul of Design"
- Ian Pegler (NVIDIA) keynote — "How NVIDIA is Accelerating Product Development"
- Mark Huntington (PhysicsX)
- Bradley Rothenberg (nTop)
- Sai Nelaturi (C-Infinity)
- Sherif Tarabishy (Foster + Partners)
- Pratap Ranade (ARENA-AI)
- Alexander Lavin (Pasteur Labs)
- Full schedule: https://cdfam.com/nyc-2025/

#### Videos
Public on YouTube @CDFAM (https://www.youtube.com/@CDFAM/playlists). Cadence "two per week after the event." Searchable index at https://cdfam.com/presentation-index/. Verified 2026 uploads: HDR "Design as Dialogue" (Nov 2025), Alloy Enterprises "Shaping Flow" (Dec 2025), Ian Pegler/NVIDIA keynote (Jan 2026).

### nTop Computational Design Summit (nCDS) / nTop Live
- Events: https://www.ntop.com/events/. 2026 successor: nTop Summit 2026 (https://www.ntop.com/ntop-summit-2026/).

#### nCDS 2025 (June 24, 2025, Los Angeles)
- Bradley Rothenberg (nTop) — "Computational Design & The Future of AI-Driven Engineering"
- Carlos Mendez (Lockheed Martin) — "ML in Computational Design"
- Michael Emory (Luminary Cloud) — "PhysicsAI for Inverse Design"
- Markus Lempke + Andrew Kappers (Siemens Energy) — "Turbo Machinery Design"
- Rishikesh Ranade (NVIDIA)
- Alexis George + Jan Vandenbrande (nTop / former DARPA) — "From Concept to Reality"
- Blake Courter (Gradient Control Labs) — "Why Implicits Are the Future of CAD"
- Fahad Khan + Todd McDevitt + Michael Emory — "The AI Playbook for Engineering Leaders"
- Closing A&D panel: Kumar G. Bhatia (ex-Boeing), George B. Irving (ex-Lockheed), Jan Vandenbrande, Steve Bleymaier (Ansys)
- Page: https://www.ntop.com/ncds-2025/

#### Videos
Summit 2025 playlist: https://m.youtube.com/playlist?list=PL7OoE0H101Udi9bTrDK7xXQFdKyD-GuSD
nTop YouTube uploads: https://www.youtube.com/playlist?list=UUvQBakwCIAG2YujJKYIJs7Q

### Adjacent worth tracking
- **Generate by Autodesk** folded into Autodesk University (AU). AU 2025 in Nashville; AI keynote (Mike Haley SVP Research, Raji Arasu CTO) announced "neural CAD" foundation models. AU class archive: https://www.autodesk.com/autodesk-university/.
- **Formnext** (annual, Frankfurt) — additive-manufacturing trade show. Talks on Formnext YouTube + Mesago press portal. Bits-to-Atoms newsletter curates relevant talks.
- **3DEXPERIENCE World** (Dassault, annual) — recordings via SOLIDWORKS YouTube + blogs.solidworks.com. 2026 was the SOLIDWORKS AI announcement event.
