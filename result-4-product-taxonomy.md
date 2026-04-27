- Scope note: this is a market map, not a school-of-thought map; categories are organized by what the tool does for the user. I kept thin or immature categories explicitly marked as such. Verified URLs are shown in backticks. Unknown fields are left as `unknown`. Some companies appear in multiple categories where they ship multiple relevant products. 

## Text-to-CAD / prompt-to-parametric-model generators
### What it is
This category turns natural-language or chat-like intent into editable geometry or parametric modeling steps. The key boundary is editability: these are not just mesh concept tools, and they are not just copilots inside incumbent CAD. **Thin category — may not be a real market yet.** 

### Products
- `Zoo Design Studio` — `https://zoo.dev/` — commercial — browser-based design environment with AI-assisted modeling workflows; access: freemium / API-led; traction: unknown; year: unknown; also appears in `CAD copilots & assistants`. 
- `Zoo Text-to-CAD` — `https://zoo.dev/text-to-cad` — research-preview / commercializing — natural language to editable CAD pipeline; access: waitlist / API-oriented; traction: unknown; year: unknown; also appears in `AI-native CAD kernels / geometry infrastructure`. 
- `Zookeeper` — `https://zoo.dev/zookeeper` — commercial — AI assistant for editing and generating KCL/CAD in the Zoo stack; access: unknown; traction: unknown; year: unknown; also appears in `CAD copilots & assistants`. 

### Adjacent categories
- Closest to `CAD copilots & assistants` and `AI-native CAD kernels / geometry infrastructure`: this category starts from prompts; copilots help inside workflows; infrastructure sells the geometry layer/API underneath.

### Dead / pivoted / acquired
- No clean dead product surfaced in this quick scan; the main risk is that many entries are still preview-stage. turn1search5

## CAD copilots & assistants
### What it is
These tools help users model, review, or edit faster, but they are not themselves the CAD system of record. In practice, this category is still fuzzy: many offerings are “adjacent copilots” rather than deeply embedded assistants inside SolidWorks/Fusion/NX/Creo-class products. **Thin category — may still be converging.** turn5search6

### Products
- `Zookeeper` — `https://zoo.dev/zookeeper` — commercial — chat-style assistant around KCL and CAD editing in Zoo; access: unknown; traction: unknown; year: unknown. 
- `CoLab AutoReview` — `https://www.colabsoftware.com/` — commercial — AI review assistant for engineering review workflows rather than direct geometry authoring; access: enterprise / demo-led; traction: public customer logos and manufacturing positioning; year: unknown; also appears in `Design-review / design-intelligence AI`. 
- `Duro` — `https://durolabs.co/` — commercial — AI-native hardware data layer that sits beside CAD/PDM/PLM workflows, helping teams reason over product data; access: enterprise; traction: public positioning around hardware teams; year: unknown; also appears in `PLM / data-layer AI`. 

### Adjacent categories
- Closest to `Text-to-CAD` and `Design-review / design-intelligence AI`: copilots accelerate a workflow; text-to-CAD originates geometry; design-review AI critiques and routes design artifacts.

### Dead / pivoted / acquired
- None confirmed from fetched sources.

## Generative / topology-design platforms
### What it is
These platforms generate geometry through optimization, implicit modeling, lattice generation, or topology optimization. They differ from text-to-CAD because the engine is objective-function and simulation-driven rather than prompt-driven, and from AI-CAE because the output is geometry, not just predicted performance. 

### Products
- `nTop` — `https://www.ntop.com/` — commercial — implicit-first engineering design platform for lattices, DfAM, and topology-heavy workflows; access: commercial / enterprise; traction: `450+` engineering teams on the homepage; year: unknown. 
- `Altair Inspire` — `https://altair.com/inspire` — commercial — generative design and topology-optimization environment for lightweighting and concept exploration; access: commercial; traction: unknown; year: unknown. 
- `Autodesk Fusion Generative Design` — `https://www.autodesk.com/products/fusion-360/generative-design` — commercial — cloud generative design inside Fusion workflows; access: commercial; traction: unknown; year: unknown. 
- `Oqton / 3DXpert` — `https://www.oqton.com/` — commercial — additive manufacturing workflow stack that includes build prep, optimization, and process planning; access: commercial / enterprise; traction: public AM software positioning; year: unknown; also appears in `CAM + DFM AI tools` and `Manufacturing-intelligence platforms`. 

### Adjacent categories
- Closest to `Simulation surrogate platforms / AI-CAE` and `CAM + DFM AI tools`: generative platforms output candidate geometry; AI-CAE predicts physics; CAM/DFM tools evaluate manufacturability or generate process plans.

### Dead / pivoted / acquired
- No dead products confirmed here from fetched sources.

## Simulation surrogate platforms / AI-CAE
### What it is
This category replaces some expensive solver runs with learned surrogates, reduced-order models, or foundation-model-like predictors for engineering performance. The user is typically an analyst or design engineer trying to compress iteration loops for FEA/CFD/thermal-type questions. 

### Products
- `Neural Concept` — `https://www.neuralconcept.com/` — commercial — 3D AI platform for engineering design and simulation acceleration; access: enterprise; traction: public customer references on site; year: unknown. 
- `Monolith` — `https://monolithai.com/` — commercial — self-learning engineering models and surrogate modeling for design/performance prediction; access: enterprise; traction: public case-study positioning; year: `2016`; note: acquired by CoreWeave. turn8search10
- `PhysicsX` — `https://www.physicsx.ai/` — commercial — AI platform focused on industrial engineering and physics-heavy design problems; access: enterprise; traction: unknown; year: unknown. 
- `Ansys SimAI` — `https://www.ansys.com/products/ai/simai` — commercial — cloud-native AI tool for simulation prediction and design-space exploration; access: commercial; traction: Ansys enterprise distribution; year: unknown. 
- `SimScale` — `https://www.simscale.com/` — commercial — cloud simulation platform pushing AI simulation and foundation-model workflows; access: freemium / commercial; traction: public `700,000+` engineers claim in search snippet; year: unknown; also appears in `Simulation-as-a-service / cloud-CAE with AI` and `3D / shape foundation models`. turn7search4
- `Luminary Cloud` — `https://luminarycloud.com/` — commercial — cloud simulation platform positioning AI and GPU-native CFD workflows; access: enterprise / demo-led; traction: unknown; year: unknown; also appears in `Simulation-as-a-service / cloud-CAE with AI`. 

### Adjacent categories
- Closest to `Differentiable-physics / physics-ML infrastructure` and `Simulation-as-a-service / cloud-CAE with AI`: AI-CAE is sold as an end-user engineering product; infra sells developer libraries; cloud-CAE sells hosted solver workflows, sometimes with AI on top.

### Dead / pivoted / acquired
- `Monolith` now sits under CoreWeave rather than as an independent company. 

## Differentiable-physics / physics-ML infrastructure
### What it is
These are developer-facing frameworks for PINNs, operator learning, differentiable simulation, or scientific ML. They differ from AI-CAE products because the buyer is usually a technical team building its own models, not an engineer buying an application. turn0view12turn0view13turn0view14turn0view15

### Products
- `NVIDIA PhysicsNeMo` — `https://developer.nvidia.com/physicsnemo` — commercial / developer platform — framework for physics-ML and industrial digital-physics workflows; access: developer access; traction: NVIDIA ecosystem; year: unknown. 
- `DeepXDE` — `https://deepxde.readthedocs.io/` — open-source — PINN and scientific ML library; access: free OSS; traction: academic/industrial OSS usage; year: unknown. 
- `PhiFlow` — `https://tum-pbs.github.io/PhiFlow/` — open-source — differentiable PDE and fluid simulation toolkit; access: free OSS; traction: research-community adoption; year: unknown. 
- `SciML` — `https://sciml.ai/` — open-source / ecosystem — scientific machine learning stack centered on differential equations and differentiable programming; access: free OSS; traction: broad Julia ecosystem; year: unknown. 
- `JAX-FEM` — `https://deepmodeling.github.io/jax-fem/` — open-source — differentiable finite-element methods in JAX; access: free OSS; traction: research/open-source; year: unknown. 

### Adjacent categories
- Closest to `Simulation surrogate platforms / AI-CAE` and `3D / shape foundation models`: infra is for builders; AI-CAE is for end users; foundation-model products package pretrained models rather than the whole dev stack.

### Dead / pivoted / acquired
- None confirmed from fetched sources.

## AI-native CAD kernels / geometry infrastructure
### What it is
This layer sells the geometry substrate: kernels, code-first CAD interfaces, or APIs designed to be scriptable and LLM-accessible. The user may be a platform builder, AI-CAD startup, or advanced design automation team rather than a mainstream CAD seat-holder. 

### Products
- `Zoo / KittyCAD` — `https://zoo.dev/` — commercial — AI-accessible geometry stack and KCL-based design environment; access: API-led / commercial; traction: unknown; year: unknown. 
- `Open CASCADE Technology (OCCT)` — `https://www.opencascade.com/open-cascade-technology/` — open-core / commercial support — foundational geometry kernel and modeling library; access: open-core + services; traction: broad CAD/CAM ecosystem use; year: unknown. 
- `CadQuery` — `https://cadquery.readthedocs.io/` — open-source — Python-based parametric CAD for programmable geometry generation; access: free OSS; traction: strong developer adoption; year: unknown. 
- `build123d` — `https://build123d.readthedocs.io/` — open-source — Python CAD framework building on OCCT-style geometry workflows; access: free OSS; traction: open-source community; year: unknown. 
- `replicad` — `https://replicad.xyz/` — open-source — browser/JS-oriented parametric CAD built on OCCT; access: free OSS; traction: open-source community; year: unknown. 

### Adjacent categories
- Closest to `Text-to-CAD` and `CAD copilots & assistants`: infrastructure supplies primitives and APIs; text-to-CAD is a user-facing generator; copilots sit above the modeling layer.

### Dead / pivoted / acquired
- None confirmed from fetched sources.

## Manufacturing-intelligence platforms
### What it is
These platforms reason over production data, quality signals, shop-floor workflows, and factory execution. The difference from CAM/DFM is scope: manufacturing-intelligence tools look across lines, cells, and operational data, not just a single part or toolpath. 

### Products
- `Tulip` — `https://tulip.co/` — commercial — frontline operations platform for apps, workflows, and manufacturing data capture; access: enterprise / commercial; traction: public manufacturing-market presence; year: unknown. 
- `Instrumental` — `https://www.instrumental.com/` — commercial — manufacturing AI for visual inspection, defect discovery, and line intelligence; access: enterprise; traction: public customer stories; year: unknown; also appears in `Inspection / metrology / QA AI`. 
- `Oqton` — `https://www.oqton.com/` — commercial — manufacturing software platform spanning additive workflow, MES/MOS-like functions, and production orchestration; access: enterprise; traction: public industrial positioning; year: unknown. 
- `Bright Machines` — `https://www.brightmachines.com/` — commercial — software-defined automation / microfactory platform for electronics-style manufacturing cells; access: enterprise; traction: public industrial deployments; year: unknown; also appears in `Robotics-for-manufacturing AI`. 

### Adjacent categories
- Closest to `CAM + DFM AI tools` and `Robotics-for-manufacturing AI`: manufacturing intelligence reasons over operations and data; CAM/DFM reasons over parts; robotics sells physical cell autonomy.

### Dead / pivoted / acquired
- No dead products confirmed here.

## CAM + DFM AI tools
### What it is
These tools work at the part and process-plan level: machining strategy, toolpath generation, fixture/jaw generation, quoting, or manufacturability checks. The distinction from manufacturing-intelligence is that the unit of work is usually a part, setup, or program. turn4search15turn0view8turn5search7

### Products
- `CloudNC CAM Assist` — `https://www.cloudnc.com/cam-assist` — commercial — AI-assisted feature recognition and CAM programming inside machining workflows; access: commercial; traction: public install-base messaging; year: unknown. 
- `CloudNC Soft Jaw Designer` — `https://www.cloudnc.com/softjaw-designer` — commercial — automatic machinable soft-jaw generation for fixtures; access: commercial; traction: unknown; year: unknown. 
- `Protolabs` — `https://www.protolabs.com/` — commercial — instant manufacturability analysis and quoting from uploaded CAD; access: transaction-based / commercial; traction: large public digital-manufacturing business; year: unknown. 
- `CoLab AutoReview` — `https://www.colabsoftware.com/` — commercial — AI review assistant that can catch design and process-review issues before release; access: enterprise; traction: public customer stories; year: unknown. 
- `Oqton / 3DXpert` — `https://www.oqton.com/` — commercial — additive build preparation and manufacturing engineering workflow tooling; access: commercial; traction: public AM focus; year: unknown. 

### Adjacent categories
- Closest to `Generative / topology-design platforms` and `Manufacturing-intelligence platforms`: CAM/DFM decides how to make a part; generative design decides what geometry to make; manufacturing intelligence watches the whole factory.

### Dead / pivoted / acquired
- None confirmed from fetched sources.

## Inspection / metrology / QA AI
### What it is
This category uses vision, images, point clouds, or process signatures to detect defects and support quality assurance. The strongest current market evidence is visual inspection and document QA; full “metrology foundation models” still look immature. **Thin category.** 

### Products
- `Instrumental` — `https://www.instrumental.com/` — commercial — visual inspection and defect analysis for manufacturing lines; access: enterprise; traction: public hardware-manufacturing customers; year: unknown. 
- `CoLab AI Drawing Review` — `https://www.colabsoftware.com/` — commercial — AI checking of engineering drawings and review artifacts; access: enterprise; traction: public industrial positioning; year: unknown; also appears in `Design-review / design-intelligence AI`. 
- `Path Robotics` — `https://path-robotics.com/` — commercial — robotic welding stack that uses perception and process intelligence to validate execution quality; access: enterprise; traction: public deployments; year: unknown; also appears in `Robotics-for-manufacturing AI`. 

### Adjacent categories
- Closest to `Manufacturing-intelligence platforms` and `Robotics-for-manufacturing AI`: QA AI decides whether output is good; manufacturing intelligence watches operational patterns; robotics executes the physical process.

### Dead / pivoted / acquired
- None confirmed from fetched sources.

## Robotics-for-manufacturing AI
### What it is
These products pair AI software with robotic cells for welding, assembly, pick/place, or other production tasks. Unlike manufacturing-intelligence tools, they directly close the loop with actuators, cell planning, and real-time execution. turn0view9

### Products
- `Path Robotics` — `https://path-robotics.com/` — commercial — autonomous welding cells using perception and AI planning; access: enterprise / capital sale; traction: public customer and funding signals; year: unknown. 
- `Bright Machines` — `https://www.brightmachines.com/` — commercial — software-defined automation and microfactory systems for assembly/manufacturing; access: enterprise; traction: public deployment claims; year: unknown. 
- `Oqton` — `https://www.oqton.com/` — commercial — not a robot-cell vendor first, but adjacent manufacturing orchestration software can sit in robotic production environments; access: enterprise; traction: public AM/manufacturing positioning; year: unknown. 

### Adjacent categories
- Closest to `Manufacturing-intelligence platforms` and `Inspection / metrology / QA AI`: robotics is action; intelligence is monitoring/orchestration; QA is acceptance.

### Dead / pivoted / acquired
- None confirmed from fetched sources.

## PLM / data-layer AI & CAD-data extraction
### What it is
This layer extracts, structures, and reasons over CAD files, drawings, BOMs, and product records. The buyer is usually a hardware team trying to unify fragmented engineering data rather than generate geometry or run physics. 

### Products
- `Duro Design` — `https://durolabs.co/` — commercial — hardware PLM / change-management environment for engineering records and product data; access: enterprise; traction: public hardware-team positioning; year: unknown. 
- `Duro Drive` — `https://durolabs.co/` — commercial — CAD/PDM-style document and file layer in the Duro stack; access: enterprise; traction: unknown; year: unknown. 
- `CoLab` — `https://www.colabsoftware.com/` — commercial — engineering file review layer with AI across CAD, drawings, and review knowledge; access: enterprise; traction: public industrial users; year: unknown. turn5search7

### Adjacent categories
- Closest to `Design-review / design-intelligence AI` and `Generative BOM / supply-chain AI for hardware`: PLM/data-layer AI structures the source-of-truth data; design-review AI critiques artifacts; BOM/supply-chain AI uses structured product data downstream.

### Dead / pivoted / acquired
- `Duro` now operates as part of Altium rather than as a standalone company. 

## Simulation-as-a-service / cloud-CAE with AI
### What it is
These are hosted simulation products where cloud delivery is core and AI is layered into meshing, solving, summarization, or surrogate prediction. The distinction from AI-CAE is commercial packaging: cloud-CAE sells managed simulation as the delivery model. turn7search7turn7search8turn7search11

### Products
- `SimScale` — `https://www.simscale.com/` — commercial — browser-native cloud simulation with active AI/foundation-model positioning; access: freemium + paid; traction: `700,000+` engineers claim in public materials; year: unknown. turn7search7
- `Luminary Cloud` — `https://luminarycloud.com/` — commercial — GPU/cloud simulation platform with AI-oriented workflow messaging; access: enterprise / demo-led; traction: unknown; year: unknown. 
- `Ansys SimAI` — `https://www.ansys.com/products/ai/simai` — commercial — cloud-native AI simulation prediction product in the Ansys stack; access: commercial; traction: enterprise distribution; year: unknown. 

### Adjacent categories
- Closest to `Simulation surrogate platforms / AI-CAE` and `Differentiable-physics / physics-ML infrastructure`: cloud-CAE is a delivery model; AI-CAE is the application outcome; infra is the developer toolkit.

### Dead / pivoted / acquired
- None confirmed from fetched sources.

## Design-review / design-intelligence AI
### What it is
These tools summarize, lint, route, and critique engineering artifacts during reviews. The job-to-be-done is governance and throughput: catching drawing issues, surfacing lessons learned, and shortening review cycles before release. turn5search7

### Products
- `CoLab AI Drawing Review` — `https://www.colabsoftware.com/` — commercial — AI checker for engineering drawings; access: enterprise; traction: public industrial positioning; year: unknown. 
- `CoLab AI CAD Review` — `https://www.colabsoftware.com/` — commercial — AI review assistance over CAD review workflows; access: enterprise; traction: unknown; year: unknown. 
- `CoLab AutoReview` — `https://www.colabsoftware.com/` — commercial — automated review assistant for design review flow; access: enterprise; traction: public customer references; year: unknown. 
- `Duro` — `https://durolabs.co/` — commercial — adjacent product-data intelligence for hardware review and release workflows; access: enterprise; traction: public hardware-team positioning; year: unknown. 

### Adjacent categories
- Closest to `PLM / data-layer AI` and `CAD copilots & assistants`: design-intelligence critiques and routes artifacts; PLM stores/structures them; copilots help create or edit them.

### Dead / pivoted / acquired
- No dead products confirmed from fetched sources.

## 3D / shape foundation models (engineering-oriented)
### What it is
This is the most speculative bucket. The credible product evidence today skews toward physics or process foundation models rather than a mature market of geometry foundation models for engineering CAD. **Thin category — may not yet be a real market.** turn2search6turn6search0

### Products
- `SimScale Foundation AI Model` — `https://www.simscale.com/` — commercial / preview — public messaging around a centrifugal-pump foundation model for simulation workflows; access: unknown; traction: unknown; year: unknown. 
- `Path Robotics Obsidian` — `https://path-robotics.com/` — commercial — foundational AI language on the robotics/process side rather than pure geometry; access: enterprise; traction: public company traction; year: unknown. 
- `NVIDIA PhysicsNeMo` — `https://developer.nvidia.com/physicsnemo` — developer platform — pretrained/reference physics AI components adjacent to engineering foundation-model workflows; access: developer; traction: NVIDIA ecosystem; year: unknown. 

### Adjacent categories
- Closest to `Simulation surrogate platforms / AI-CAE` and `Differentiable-physics / physics-ML infrastructure`: today’s evidence is mostly physics-model packaging, not robust geometry-model products.

### Dead / pivoted / acquired
- None confirmed from fetched sources.

## Generative BOM / supply-chain AI for hardware
### What it is
This would mean tools that actively generate or optimize BOMs, sourcing options, and supply-chain choices for hardware teams. I found adjacent products, but not a strong standalone market with 3+ clean category leaders. **Thin category — may not be a real market yet.** 

### Products
- `Duro` — `https://durolabs.co/` — commercial — structured hardware data, BOM, and change-management substrate; access: enterprise; traction: public hardware-team positioning; year: unknown. 
- `Protolabs` — `https://www.protolabs.com/` — commercial — instant quote/DFM tooling that informs sourcing and manufacturing decisions, but is not a full BOM generator; access: commercial; traction: large public business; year: unknown. 
- `CoLab` — `https://www.colabsoftware.com/` — commercial — review-layer intelligence that touches release and supplier-facing workflows, but is not a dedicated generative supply-chain engine; access: enterprise; traction: public customer base; year: unknown. 

### Adjacent categories
- Closest to `PLM / data-layer AI` and `CAM + DFM AI tools`: the former structures BOM/product data; the latter informs manufacturability; a true market here would optimize sourcing choices downstream.

### Dead / pivoted / acquired
- None confirmed from fetched sources.

## Cross-cutting reference list
### Companies
- `Ansys` — `https://www.ansys.com/` — primary category: `Simulation surrogate platforms / AI-CAE`. 
- `Bright Machines` — `https://www.brightmachines.com/` — primary category: `Robotics-for-manufacturing AI`. 
- `CloudNC` — `https://www.cloudnc.com/` — primary category: `CAM + DFM AI tools`. turn4search15
- `CoLab Software` — `https://www.colabsoftware.com/` — primary category: `Design-review / design-intelligence AI`. turn5search7
- `Duro` — `https://durolabs.co/` — primary category: `PLM / data-layer AI & CAD-data extraction`. 
- `Instrumental` — `https://www.instrumental.com/` — primary category: `Inspection / metrology / QA AI`. 
- `Luminary Cloud` — `https://luminarycloud.com/` — primary category: `Simulation-as-a-service / cloud-CAE with AI`. 
- `Monolith` — `https://monolithai.com/` — primary category: `Simulation surrogate platforms / AI-CAE`. 
- `Neural Concept` — `https://www.neuralconcept.com/` — primary category: `Simulation surrogate platforms / AI-CAE`. 
- `nTop` — `https://www.ntop.com/` — primary category: `Generative / topology-design platforms`. 
- `Oqton` — `https://www.oqton.com/` — primary category: `Manufacturing-intelligence platforms`. 
- `Path Robotics` — `https://path-robotics.com/` — primary category: `Robotics-for-manufacturing AI`. 
- `PhysicsX` — `https://www.physicsx.ai/` — primary category: `Simulation surrogate platforms / AI-CAE`. 
- `Protolabs` — `https://www.protolabs.com/` — primary category: `CAM + DFM AI tools`. 
- `SimScale` — `https://www.simscale.com/` — primary category: `Simulation-as-a-service / cloud-CAE with AI`. 
- `Tulip` — `https://tulip.co/` — primary category: `Manufacturing-intelligence platforms`. 
- `Zoo / KittyCAD` — `https://zoo.dev/` — primary category: `Text-to-CAD / prompt-to-parametric-model generators`. 

### Open-source projects
- `build123d` — `https://build123d.readthedocs.io/` — repo/docs: `build123d` docs — primary category: `AI-native CAD kernels / geometry infrastructure`. 
- `CadQuery` — `https://cadquery.readthedocs.io/` — repo/docs: `CadQuery` docs — primary category: `AI-native CAD kernels / geometry infrastructure`. 
- `DeepXDE` — `https://deepxde.readthedocs.io/` — repo/docs: `lululxvi/deepxde` docs — primary category: `Differentiable-physics / physics-ML infrastructure`. 
- `JAX-FEM` — `https://deepmodeling.github.io/jax-fem/` — repo/docs: `deepmodeling/jax-fem` — primary category: `Differentiable-physics / physics-ML infrastructure`. 
- `Open CASCADE Technology` — `https://www.opencascade.com/open-cascade-technology/` — repo/docs: OCCT ecosystem — primary category: `AI-native CAD kernels / geometry infrastructure`. 
- `PhiFlow` — `https://tum-pbs.github.io/PhiFlow/` — repo/docs: `tum-pbs/PhiFlow` — primary category: `Differentiable-physics / physics-ML infrastructure`. 
- `replicad` — `https://replicad.xyz/` — repo/docs: replicad docs/site — primary category: `AI-native CAD kernels / geometry infrastructure`. 
- `SciML` — `https://sciml.ai/` — repo/docs: SciML ecosystem — primary category: `Differentiable-physics / physics-ML infrastructure`. 

### Research labs
- `NVIDIA Developer / PhysicsNeMo` — `https://developer.nvidia.com/physicsnemo` — ships developer-facing physics-AI infrastructure and reference workflows. 
- `TUM Physics-Based Simulation Group` — `https://tum-pbs.github.io/PhiFlow/` — ships `PhiFlow` as a usable open-source differentiable-physics tool. 
- `DeepModeling` — `https://deepmodeling.github.io/jax-fem/` — ships `JAX-FEM` as product-like infrastructure for differentiable engineering simulation. 

### Key conferences & trade shows
- `Formnext` — `https://formnext.mesago.com/frankfurt/en.html` — annual — strongest for `Generative / topology-design`, `CAM + DFM`, `Manufacturing-intelligence`, and additive-heavy geometry/process tools. 
- `IMTS` — `https://www.imts.com/` — biennial — strongest for `CAM + DFM AI`, `Manufacturing-intelligence`, `Inspection / metrology`, and `Robotics-for-manufacturing AI`. 

**Status**
- I could not save this to `ai-in-design-map/result-4-product-taxonomy.md` because the environment is read-only.
- If you want, I can do a second pass that tightens this into stricter tables and expands the thin categories with another web sweep.

Codex session ID: 019db196-3b36-7810-aef7-1844b27c605a
Resume in Codex: codex resume 019db196-3b36-7810-aef7-1844b27c605a
