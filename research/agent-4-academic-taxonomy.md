# Agent 4 — Academic research sub-channel taxonomy

Research output, 2026-04-24.

## Generative Geometry for CAD

**Scope.** Models that synthesize CAD-native artifacts — parametric sketch-and-extrude programs, B-Rep solids, construction sequences, CadQuery/OpenSCAD code — from text, sketches, images, or partial geometry. In: text-to-CAD, B-Rep generation, CAD program induction, CAD code-LLMs. Out: free-form mesh/SDF generation aimed at graphics (covered in Generative 3D Shape & Graphics) and topology optimization (covered separately).

**Top venues.** NeurIPS, ICLR, ASME IDETC-CIE (CIE track), Computer-Aided Design (Elsevier), Journal of Computational Design and Engineering, arXiv cs.LG/cs.GR.

**Top labs.**
- Wojciech Matusik, MIT CSAIL Computational Design and Fabrication Group
- Karl D.D. Willis / Joseph Lambourne, Autodesk AI Research (Fusion 360 Gallery, neural-CAD foundation models)
- Faez Ahmed (DeCoDE Lab), MIT MechE — generative-CAD evaluation, GenCAD-Self-Repairing

**Sample papers (2024–26).**
- Khan et al., *Text2CAD: Generating Sequential CAD Models from Beginner-to-Expert Level Text Prompts*, NeurIPS 2024 — https://arxiv.org/abs/2409.17106
- *CADFusion: Text-to-CAD Generation Through Infusing Visual Feedback in LLMs*, 2025 — https://arxiv.org/abs/2501.19054
- *Text-to-CadQuery: A New Paradigm for CAD Generation*, 2025 — https://arxiv.org/abs/2505.06507
- *FlexCAD: Unified and Versatile Controllable CAD Generation*, ICLR 2025 — https://openreview.net/pdf/8bf7e6a8441599246a300b6bb3bfe4803067d083.pdf

## Generative 3D Shape & Graphics

**Scope.** Diffusion, autoregressive, and latent models for free-form 3D assets — meshes, point clouds, SDFs, neural fields, Gaussian splats — typically from images or text. In: ShapeGen-class models, GEM3D, image-to-3D, neural skeletons. Out: parametric/B-Rep CAD (above) and physics-conditioned generation (covered in Physics-Aware Generative Models).

**Top venues.** SIGGRAPH / SIGGRAPH Asia, CVPR, NeurIPS, ICCV, arXiv cs.GR/cs.CV.

**Top labs.**
- NVIDIA Toronto AI Lab (Sanja Fidler) — LION, latent point diffusion
- Leonidas Guibas, Stanford Geometric Computing
- Hao Su, UC San Diego — 3D generative + reasoning

**Sample papers (2024–26).**
- *ShapeGen: Towards High-Quality 3D Shape Synthesis*, SIGGRAPH Asia 2025 — https://dl.acm.org/doi/10.1145/3757377.3763812
- *PhysiOpt: Physics-Driven Shape Optimization for 3D Generative Models*, SIGGRAPH Asia 2025 — https://dl.acm.org/doi/10.1145/3757377.3763884
- GEM3D (topology-aware skeleton-based generative model), SIGGRAPH 2025
- Awesome-3D-diffusion repo: https://github.com/cwchenwang/awesome-3d-diffusion

## Topology Optimization & Generative Structural Design

**Scope.** Data-driven and generative approaches to structural layout: GAN/diffusion-based topology optimization, RL for design exploration, lattice/metamaterial inverse design, performance-conditioned latent samplers. In: TO acceleration, generative TO, lattice DfAM. Out: pure parametric optimization without learning, fluid/PDE solvers (in Surrogates).

**Top venues.** Structural and Multidisciplinary Optimization, Computer-Aided Design, Journal of Mechanical Design (ASME), IDETC, NeurIPS workshops on AI4Science.

**Top labs.**
- Faez Ahmed (DeCoDE), MIT — generative metrics, constrained generation
- Levent Burak Kara, CMU — TopologyGAN line of work
- Wei Chen, University of Maryland — performance-conditioned generative design

**Sample papers (2024–26).**
- *Generative Topology Optimization: Exploring Diverse Solutions in Structural Design (GenTO)*, 2025 — https://arxiv.org/abs/2502.13174
- *Generative AI in Lattice Structure Design for AM: A Critical Review*, 2025 — https://accscience.com/journal/ESAM/1/1/10.36922/ESAM025110006
- *Reinforcement learning-based topology optimization for generative designed lightweight structures*, 2025 — https://pmc.ncbi.nlm.nih.gov/articles/PMC12355488/
- Regenwetter & Ahmed, *Beyond Statistical Similarity: Rethinking Metrics for Deep Generative Models in Engineering Design*, CAD 2024 — https://arxiv.org/abs/2302.02913

## Physics-Aware Surrogates & Neural Operators

**Scope.** Learned solvers and surrogates that replace or accelerate FEA/CFD/multiphysics inside the design loop. In: PINNs, Fourier/Geo neural operators, GNN simulators, transformer-graph hybrids over CAD geometry. Out: pure scientific-ML benchmarking with no design-loop hookup; topology optimization (above).

**Top venues.** NeurIPS, ICML, ICLR, Journal of Computational Physics, Computer Methods in Applied Mechanics and Engineering (CMAME), Nature Machine Intelligence.

**Top labs.**
- George Em Karniadakis, Brown — PINNs, DeepONet, multiscale operators
- Anima Anandkumar, Caltech / NVIDIA — FNO, Geo-FNO, neural operators
- Levent Burak Kara, CMU — TAG U-Net (transformer-graph stress prediction over CAD)

**Sample papers (2024–26).**
- Chen, Yu, Karniadakis, *SyCo-PINN: Symbolic-Neural Collaboration for PDE Discovery*, AAAI 2025
- Anandkumar et al., *Neural Operators for Accelerating Scientific Simulations and Design* — https://arxiv.org/abs/2309.15325
- *Graph Network-based Structural Simulator (GNSS)*, 2025 — https://arxiv.org/html/2510.25683v1
- *Large-scale graph-ML surrogate models for 3D-flowfield prediction in external aerodynamics*, AMSES 2024 — https://amses-journal.springeropen.com/articles/10.1186/s40323-024-00259-1

## AI for Design-for-Manufacturing (DfM/DfAM)

**Scope.** Models that bridge geometry to *manufacturability* — feasibility, process choice, cost, tolerances, build-orientation, lattice infill, support generation. In: machinability prediction, AM process-window models, manufacturability-conditioned generation, capability learning from process data. Out: pure process-monitoring/quality-control on the shop floor; CAD generation that ignores process constraints.

**Top venues.** Journal of Manufacturing Systems, Journal of Intelligent Manufacturing, CIRP Annals / CIRP ICME, Additive Manufacturing (Elsevier), ASME JMD, IDETC DFMLC track.

**Top labs.**
- Wojciech Matusik, MIT CDFG — Fabrica dual-arm assembly, DfAM pipelines
- Christopher Williams, Virginia Tech DREAMS Lab — DfAM, design-process integration
- Bianca Maria Colosimo, Politecnico di Milano — AM process-model learning

**Sample papers (2024–26).**
- *Learning the manufacturing capabilities of machining and finishing processes using a deep neural network*, J. Intell. Manuf. 2024 — https://link.springer.com/article/10.1007/s10845-023-02134-z
- *Machine learning in design for additive manufacturing: a state-of-the-art discussion*, IJAMT 2025 — https://link.springer.com/article/10.1007/s00170-025-15273-9
- *Generative design strategies for additive manufacturing of lattice structures: A review*, 2026 — https://www.sciencedirect.com/science/article/pii/S0264127526000018
- *AI in Additive Manufacturing: smart materials, lattice optimization, process intelligence*, IJAMT 2026 — https://link.springer.com/article/10.1007/s00170-026-18072-y

## Human-AI Co-Design & Design Cognition

**Scope.** Empirical and HCI work on how engineers actually use AI: ideation with LLMs, trust calibration, prompting strategies, multi-agent design teams, neuroimaging/cognitive studies of designer behavior with AI. In: CHI/DIS studies, IDETC design-theory papers, co-creation frameworks. Out: pure NLP-on-design-docs (in Design Knowledge Representation).

**Top venues.** ACM CHI, ACM DIS, Design Studies, Design Science (Cambridge), AI EDAM, IDETC Design Theory & Methodology track.

**Top labs.**
- Kosa Goucher-Lambert, UC Berkeley Co-Design Lab
- Jonathan Cagan & Christopher McComb, CMU — Design Research Collective
- Maria Yang, MIT — Ideation Lab (designer behavior, sketching)

**Sample papers (2024–26).**
- Guo, Borghini, Goucher-Lambert, Baudoux, *Human-Gen AI Co-Design: Exploring Factors Impacting Trust Calibration*, IDETC 2025 — https://asmedigitalcollection.asme.org/IDETC-CIE/proceedings-abstract/IDETC-CIE2025/89244/V004T06A040/1225926
- Ma, Brubaker, Goucher-Lambert, *Simulating Design Theory Using LLM Agents: A Case Study of C-K Theory*, IDETC 2025
- Chong, Lo, Rayan, Dow, Ahmed, Lykourentzou, *Prompting for Products: Design Space Exploration Strategies for Text-to-Image Models*, Design Science 2025
- McComb & Cagan, *Expanding the Generative Power of LLMs for Design through Formal Design Grammars*, ASME JCISE 25(12), 2025

## Design Knowledge Representation & Reasoning

**Scope.** Structured representations of engineering knowledge — ontologies, knowledge graphs, function-behavior-structure models, teardown databases, recall datasets — and LLM/agent systems that reason over them. In: SBF/FBS modeling, ontology induction with LLMs, design-rationale capture, multimodal product datasets. Out: per-designer cognitive studies (above).

**Top venues.** AI EDAM, Journal of Mechanical Design, Advanced Engineering Informatics, Design Studies, IDETC CIE.

**Top labs.**
- Kosa Goucher-Lambert, Berkeley — knowledge graphs for teardowns, RECALL-MM
- Ying Liu, Cardiff — engineering ontology + LLM extraction
- L. Siddharth & Jianxi Luo, SUTD/HKUST — TechNet, patent-based design knowledge

**Sample papers (2024–26).**
- Bolaños, Ataei, Grandi, Goucher-Lambert, *RECALL-MM: A Multimodal Dataset of Consumer Product Recalls*, IDETC 2025
- Ying, Grandi, Groom, McComb, *Evaluating the Role of Model Size in Agentic AI for Expert-Like Material Selection*, IDETC 2025
- *Accelerating Knowledge Graph and Ontology Engineering with LLMs*, 2024 — https://arxiv.org/abs/2411.09601
- *Capturing Designers' Experiential Knowledge in Scalable Representation Systems: Knowledge Graphs for Product Teardowns*, IDETC 2022 (foundational, Goucher-Lambert)

## Inverse Design for Materials & Functional Composites

**Scope.** Generative models targeting material composition or microstructure conditioned on properties — polymers, alloys, architected/bioinspired composites, mechanical metamaterials. Distinct from structural TO because the design variable is *material*, not macro-geometry. Out: pure DFT/MD simulation acceleration without a design-selection objective.

**Top venues.** Nature / Nature Materials, Matter (Cell Press), npj Computational Materials, Advanced Materials, NeurIPS AI4Science workshop.

**Top labs.**
- Markus Buehler, MIT — bioinspired/biomateriomics generative AI
- Rampi Ramprasad, Georgia Tech — POLYT5 polymer generation
- Grace Gu, UC Berkeley — architected composites via deep learning

**Sample papers (2024–26).**
- Ghafarollahi & Buehler, *Autonomous Inorganic Materials Discovery via Multi-Agent Physics-Aware Scientific Reasoning*, 2025 — https://arxiv.org/abs/2508.02956
- *Researchers Create First AI for Generative Polymer Design (POLYT5)*, Georgia Tech, 2026
- *Has generative AI solved inverse materials design?*, Matter 2024 — https://www.cell.com/matter/fulltext/S2590-2385(24)00242-X
- *Navigating beyond the training set: Inverse design of architected composite materials*, EAAI 2025

## Gaps & whitespace (where Doug's thesis lives)

The clearest whitespace — and where Doug's thesis lives — is the **tacit-DFM gap between Generative Geometry for CAD and AI for Design-for-Manufacturing.** Generative-CAD work overwhelmingly optimizes geometric fidelity (Chamfer distance, exact-match) on datasets like Fusion 360 Gallery, ABC, and DeepCAD that contain *no manufacturing trace* — no tool paths, no fixturing, no post-processing, no machinist's heuristics about why a corner radius was changed. DfM work, conversely, mostly predicts manufacturability *given* a finished CAD file rather than steering generation. Almost nothing models the *unwritten* DfM rules a senior machinist or AM technologist applies (draft angles for casting, stress-relief for weldments, support-aware orientation reasoning), and there is no shared dataset of designer-machinist dialogue or rejected-and-revised parts.

Adjacent thin spots:
- (a) datasets capturing **design rationale and rejection** rather than just final artifacts;
- (b) **process-conditioned** generative CAD that is jointly trained with a manufacturability critic in the loop;
- (c) evaluation metrics for "manufacturable novelty" that go beyond Regenwetter & Ahmed's similarity/diversity/validity axes;
- (d) cognitive studies of how *expert* (not student) designers transfer tacit DFM heuristics to AI co-pilots.

Each is a defensible thesis chapter and none has more than a handful of papers as of mid-2026.
