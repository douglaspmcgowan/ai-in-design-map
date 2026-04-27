# LinkedIn paste inbox

Drop LinkedIn posts you want triaged into a dated file in this directory:
`YYYY-MM-DD.md` (one file per day, or per session).

## Format inside the file

Just paste raw. No structure required. Each post separated by a blank line is fine. Include the post URL if you have it; otherwise paste author + content + any links.

Example:

```
--- Post 1 ---
Author: Karan Dalal (Zoo)
URL: https://linkedin.com/posts/...
Just shipped Zoo's new STEP-aware text-to-CAD endpoint. ~30% improvement on
benchmark X. We're going to talk about it on Friday's stream...

--- Post 2 ---
Author: Faez Ahmed (MIT)
Some thoughts on why DFM rule-engines keep getting beaten by RAG over forum
data: ...
```

## How to process

Run the slash command `/process-linkedin-inbox` (or ask Claude to "process my LinkedIn inbox"). It will:

1. Read every `.md` file in this directory not in `processed/`.
2. Categorize each post by topic cluster (text-to-CAD, generative, kernels, simulation-AI, manufacturing-knowledge, design theory, market thesis).
3. Pull out useful links — papers, products, blog posts, threads.
4. Propose diffs to:
   - **schools/** pages — if a post adds evidence for a school of thought
   - **who.html** — if a post names a new key player
   - **channels.html** — if a post names a new channel/source
   - **products/** — if a post names a new tool
5. Write a session report to `inbox/linkedin/processed/YYYY-MM-DD-report.md`.
6. Move processed inbox files into `processed/`.

The goal is "Doug pastes posts, Claude turns them into site updates."
