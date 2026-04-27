# Agent 1 — X/Twitter handles + automation options

Research output, 2026-04-24.

## (A) Follow list

*Note on anchors: "@karandalal" doesn't map to Zoo — Zoo's CEO is Jessie Frazelle (@jessfraz); @karansdalal is a Stanford ML researcher (test-time training), not Zoo. Used @jessfraz for the Zoo anchor and kept @karansdalal as broader AI. "@ZooHQ" appears to actually be @zoodotdev. "@autodesk_news" exists but is corporate; prioritized humans.*

### 1. Text-to-CAD
- @jessfraz — CEO/co-founder, Zoo — built KittyCAD/Zoo, ships Zookeeper conversational CAD agent (https://zoo.dev/research/zookeeper)
- @zoodotdev — Zoo company account; ship notes for Zoo Design Studio + Zookeeper
- @makewithadam — Adam (YC W25), $4.1M seed for AI CAD copilot (https://techcrunch.com/2025/10/31/yc-alum-adam-raises-4-1m-to-turn-viral-text-to-3d-tool-into-ai-copilot/)
- @theojaffee — a16z New Media partner; podcast covers AI scaling, sometimes CAD/hardware (https://a16z.com/author/theo-jaffee/)
- @_faezahmed — MIT MechE, runs DeCoDE Lab; bridges text-to-CAD research and bike/structural generation
- @ccmccomb — CMU, Human+AI Design Initiative director; LLM-assisted CAD work

### 2. Generative / topology design
- @bradrothenberg — nTop CEO/founder
- ToffeeX leadership — Marco Pietropaoli, Francesco Montomoli, Audrey Gaymann (LinkedIn-active, no strong X presence)
- @Design_for_AM (CDFAM / Duann Scott) — computational design symposium; the de facto generative-design watering hole
- @linkayser — Hyperganic founder/CEO; algorithmic engineering for AM
- @Jousefm2 — Engineered-Mind podcast host, Monolith AI; deep generative + simulation interviews
- @ntopcom — vendor account but technically rich; lattice / field-driven content

### 3. CAD kernels & formats as AI substrate
- @openusd — Pixar/AOUSD official; OpenUSD is the emerging engineering interchange
- @jessfraz — Zoo's KCL DSL + engine layer is a kernel-substrate bet
- @zalo_ — built CascadeStudio (OCCT to WASM, browser CAD kernel)
- @PTC — Onshape AI Advisor announcements; Parasolid stewards
- @nvidiaomniverse — OpenUSD evangelism + USD-as-engineering-substrate
- *Gap: kernel devs cluster on GitHub/dev.opencascade.org, not X; this cluster is the thinnest in 2026.*

### 4. Simulation-AI (FEA/CFD surrogates, neural operators, PINNs, FNO)
- @AnimaAnandkumar — Caltech/NVIDIA; FNO, PINO co-author
- @ZongyiLiCaltech — Caltech, FNO lead author
- @adityagrover_ — UCLA MINT lab; generative AI for scientific/PDE
- @physicsx_ai — PhysicsX corporate; LGM-Aero with Siemens
- @Jousefm2 — strong simulation-AI interview pipeline
- Robin Tuluie — PhysicsX founder; LinkedIn-active, X presence limited
- @MonolithAI — AI-for-test-engineering vendor

### 5. Manufacturing-knowledge AI (DFM, CAM AI, mfg data)
- @cloudncltd — CloudNC/CAM Assist; AI CAM ships into Fusion / Mastercam / NX
- @HadrianInc — Hadrian; precision-machining factory data + automation
- @chrisrpower — Chris Power, Hadrian CEO (verify handle; LinkedIn-dominant)
- @ralfgulde — Sereact CEO; vision-action models for manufacturing/warehouse robotics
- @autodesk — Fusion + CAM Assist integration announcements
- *Note: SimonDuque/CloudNC could not be confirmed as an active 2026 X handle — CloudNC's center of gravity is LinkedIn.*

### 6. Design theory + AI (academic)
- @ccmccomb — CMU, Human+AI Design Initiative
- @kosagl — Kosa Goucher-Lambert, UC Berkeley MechE / Co-Design Lab
- @_faezahmed — MIT DeCoDE Lab
- @lilylihou — CMU SCS senior lecturer, human-AI interaction context
- Jonathan Cagan — CMU MechE head, NAE 2026; X presence weak
- @AIatCMU — CMU AI department feed
- Daniel Selva — Cornell SEAK Lab, generative AI for design-space exploration; no strong X presence

### 7. Industrial-AI market thesis (VC + operator commentary)
- @KTmBoyle — Katherine Boyle, a16z; American Dynamism co-founder
- @packyM — Packy McCormick, Not Boring; Hadrian/Varda/American Dynamism essays
- @pmarca — Marc Andreessen, a16z
- @levie — Aaron Levie, Box CEO; widely-read enterprise-AI commentary
- @karpathy — broader AI tide that lifts CAD-AI boats
- @karansdalal — Stanford ML (test-time training, video gen)
- @a16z — institutional but the Dynamism 50 + AD Summit content is load-bearing
- @sourceryvc / Molly O'Shea

## (B) Automation options (2026)

### snscrape
Effectively dead for X. Last meaningful commit months ago, 200+ open issues; X login walls + endpoint changes break it on a near-monthly basis. **Verdict: don't build on it.**

### Nitter mirrors
Public instances are largely decommissioned in 2026 due to X's mandatory-auth + rate-limit regime. Self-hosting via Docker with rotated tokens can work but requires proxy/account hygiene. Cost: ~$10–30/mo. ToS: high risk. Freshness: real-time when working, fragile.

### rss-bridge with X module (TwitterV2)
Functional but requires you bring your own X API Bearer token. Free tier is write-only; you need Basic minimum. Effectively a thin wrapper on the paid X API.

### X API v2
Major shift Feb 2026: new signups default to **pay-per-use** ($0.01/post created, $0.005/post read, capped at 2M reads/mo before forced Enterprise). Legacy fixed plans (Basic $200/mo for 10K reads, Pro $5,000/mo for 1M, Enterprise $42–50K+/mo) remain only for existing subscribers. Reliability: highest. ToS: clean.

### Headless Playwright + burner account
Works in 2026 but harder. Real account cookies (tokens expire ~6h), residential proxies (~$15/GB), and constant adaptation. Direct ToS violation; X has filed lawsuits against scrapers since 2023. Reliability brittle.

### Third-party services (the 2026 default)
- **TwitterAPI.io**: $0.15/1K tweets pay-as-you-go, no auth, ~99.99% SLA, ~800ms response. Standout pick.
- **Apify** Tweet Scraper: $0.15–$0.40/1K tweets with proxy rotation + S3/BigQuery exports.
- **Bright Data** for the largest historical archives.
- **SociaVault** ~$99/mo for ~3 high-volume accounts.

### Recommendation
Track ~50 handles cheaply: **TwitterAPI.io pay-as-you-go**, hit each timeline once or twice daily, pipe results into a static-site JSON or RSS file via cron. 50 handles × 2/day × ~10 tweets ≈ 30K tweets/month → ~$4.50/mo. Free fallback: self-hosted Nitter behind a single burner-account session token, but don't depend on it. Avoid official X API (Basic at $200/mo is overkill; pay-per-use reads at $0.005 each are ~10× more than TwitterAPI.io). Avoid Playwright DIY unless you enjoy maintaining anti-bot evasion.

## Sources
- https://zoo.dev/research/zookeeper
- https://github.com/JustAnotherArchivist/snscrape/issues
- https://devcommunity.x.com/t/announcing-the-launch-of-x-api-pay-per-use-pricing/256476
- https://twitterapi.io/pricing
- https://apify.com/apidojo/tweet-scraper
- https://www.netrows.com/blog/top-twitter-x-data-api-providers-2026
