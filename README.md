<img src="https://cdn.jsdelivr.net/gh/Ajaysingh-2003/Ajaysingh-2003@d1257923b8fe1384601e7111cb31a5d56c53a02a/assets/header.svg" alt="Ajay Singh — software engineer building AI/ML & LLM systems, open-source contributor, AI expert on CNBC Awaaz and Zee Business" width="100%">

<p>
  <a href="https://www.linkedin.com/in/ajay-singh-977a94295/"><img src="https://cdn.jsdelivr.net/gh/Ajaysingh-2003/Ajaysingh-2003@741c4cb05884d737265cad60fdd9bd30f5898034/assets/badges/badge-linkedin-ajay-singh-0a66c2.svg" alt="LinkedIn"></a>
  <a href="https://www.youtube.com/watch?v=GGL3hhzM114"><img src="https://cdn.jsdelivr.net/gh/Ajaysingh-2003/Ajaysingh-2003@741c4cb05884d737265cad60fdd9bd30f5898034/assets/badges/badge-on-air-cnbc-awaaz-e5484d.svg" alt="On air: CNBC Awaaz"></a>
  <a href="https://www.youtube.com/watch?v=qI1jPdzcIhI&t=417s"><img src="https://cdn.jsdelivr.net/gh/Ajaysingh-2003/Ajaysingh-2003@741c4cb05884d737265cad60fdd9bd30f5898034/assets/badges/badge-on-air-zee-business-e5484d.svg" alt="On air: Zee Business"></a>
</p>

I'm a software engineer working on AI/ML and LLM systems: the models, the retrieval and evaluation around them, and the software that keeps them running in production. I like the bugs that hide where those meet, like a training run that resumes from the wrong weights, a vector store that never builds its index, or an export that returns one row more than the search it came from. I track those down in open source and build products on the same stack.

**What I work on**

- **LLM applications:** LLM-as-judge grading calibrated against golden sets, AI agents and personas red-teamed for prompt injection, structured outputs, model routing, cost budgets and tracing
- **Retrieval and vector search:** embeddings, pgvector, HNSW indexing
- **Machine learning and vision:** YOLO training pipelines, OCR, CLIP zero-shot classification
- **Software engineering:** FastAPI, Postgres and PostGIS, Temporal workflows, Next.js and React, Docker

## On air

Indian business news channels have invited me as an AI expert to explain what AI means for jobs and for markets.

<p>
  <a href="https://www.youtube.com/watch?v=GGL3hhzM114"><img src="https://cdn.jsdelivr.net/gh/Ajaysingh-2003/Ajaysingh-2003@c8e2e3b6ba43d13204b48f477e3e6cb776ecd6e6/assets/onair-cnbc-awaaz.svg" alt="On air: CNBC Awaaz, Sep 2026. Will AI take jobs, or create them? Watch the panel" width="49%"></a>
  <a href="https://www.youtube.com/watch?v=qI1jPdzcIhI&t=417s"><img src="https://cdn.jsdelivr.net/gh/Ajaysingh-2003/Ajaysingh-2003@c8e2e3b6ba43d13204b48f477e3e6cb776ecd6e6/assets/onair-zee-business.svg" alt="On air: Zee Business, Nov 2026. Is the AI bubble about to burst? Watch the panel" width="49%"></a>
</p>

## Open source

Fixes merged into projects people depend on:

| | Project | What I fixed | |
|:-:|---|---|:-:|
| <img src="https://github.com/ultralytics.png?size=64" width="28" alt=""> | **[ultralytics](https://github.com/ultralytics/ultralytics)**<br><img src="https://cdn.jsdelivr.net/gh/Ajaysingh-2003/Ajaysingh-2003@741c4cb05884d737265cad60fdd9bd30f5898034/assets/badges/stars-ultralytics-ultralytics.svg" alt="stars"> | [Resumed training silently reloaded the original pretrained weights](https://github.com/ultralytics/ultralytics/pull/25816) over the checkpoint, while the optimizer and epoch still came from it | <img src="https://cdn.jsdelivr.net/gh/Ajaysingh-2003/Ajaysingh-2003@741c4cb05884d737265cad60fdd9bd30f5898034/assets/badges/pr-ultralytics-ultralytics-25816.svg" alt="merged"> |
| <img src="https://github.com/embeddings-benchmark.png?size=64" width="28" alt=""> | **[mteb](https://github.com/embeddings-benchmark/mteb)**<br><img src="https://cdn.jsdelivr.net/gh/Ajaysingh-2003/Ajaysingh-2003@d1257923b8fe1384601e7111cb31a5d56c53a02a/assets/badges/stars-embeddings-benchmark-mteb.svg" alt="stars"> | [A Korean finance sentiment benchmark gave the same sentence conflicting labels](https://github.com/embeddings-benchmark/mteb/pull/6297) because it dropped the company being judged; `KorFin.v2` puts it back in the text and adds cross-validation | <img src="https://cdn.jsdelivr.net/gh/Ajaysingh-2003/Ajaysingh-2003@d1257923b8fe1384601e7111cb31a5d56c53a02a/assets/badges/pr-embeddings-benchmark-mteb-6297.svg" alt="merged"> |
| <img src="https://github.com/kestra-io.png?size=64" width="28" alt=""> | **[kestra](https://github.com/kestra-io/kestra)**<br><img src="https://cdn.jsdelivr.net/gh/Ajaysingh-2003/Ajaysingh-2003@741c4cb05884d737265cad60fdd9bd30f5898034/assets/badges/stars-kestra-io-kestra.svg" alt="stars"> | [CSV export of executions returned rows the search hid](https://github.com/kestra-io/kestra/pull/17938): both paths now build the same query | <img src="https://cdn.jsdelivr.net/gh/Ajaysingh-2003/Ajaysingh-2003@741c4cb05884d737265cad60fdd9bd30f5898034/assets/badges/pr-kestra-io-kestra-17938.svg" alt="merged"> |
| <img src="https://github.com/mindee.png?size=64" width="28" alt=""> | **[docTR](https://github.com/mindee/doctr)**<br><img src="https://cdn.jsdelivr.net/gh/Ajaysingh-2003/Ajaysingh-2003@741c4cb05884d737265cad60fdd9bd30f5898034/assets/badges/stars-mindee-doctr.svg" alt="stars"> | [Square pages lost their corners when straightened](https://github.com/mindee/doctr/pull/2242) at non-right angles; they are now expanded before rotating | <img src="https://cdn.jsdelivr.net/gh/Ajaysingh-2003/Ajaysingh-2003@741c4cb05884d737265cad60fdd9bd30f5898034/assets/badges/pr-mindee-doctr-2242.svg" alt="merged"> |
| <img src="https://github.com/sqlalchemy.png?size=64" width="28" alt=""> | **[alembic](https://github.com/sqlalchemy/alembic)**<br><img src="https://cdn.jsdelivr.net/gh/Ajaysingh-2003/Ajaysingh-2003@741c4cb05884d737265cad60fdd9bd30f5898034/assets/badges/stars-sqlalchemy-alembic.svg" alt="stars"> | [Autogenerate wrote invalid Python for `Column` objects in dialect kwargs](https://github.com/sqlalchemy/alembic/commit/2ddef1e4bd1b97f091038b782ee1de5fce0b1385) such as `postgresql_include`; they now render as column names | <img src="https://cdn.jsdelivr.net/gh/Ajaysingh-2003/Ajaysingh-2003@741c4cb05884d737265cad60fdd9bd30f5898034/assets/badges/badge-merged-blueviolet.svg" alt="merged"> |

In review:

| | Project | What it fixes | |
|:-:|---|---|:-:|
| <img src="https://github.com/topoteretes.png?size=64" width="28" alt=""> | **[cognee](https://github.com/topoteretes/cognee)**<br><img src="https://cdn.jsdelivr.net/gh/Ajaysingh-2003/Ajaysingh-2003@741c4cb05884d737265cad60fdd9bd30f5898034/assets/badges/stars-topoteretes-cognee.svg" alt="stars"> | [PGVector never built an ANN index](https://github.com/topoteretes/cognee/pull/4375), so every similarity search in this AI-agent memory layer was a sequential scan; adds HNSW without truncating `limit=None` reads | <img src="https://cdn.jsdelivr.net/gh/Ajaysingh-2003/Ajaysingh-2003@741c4cb05884d737265cad60fdd9bd30f5898034/assets/badges/pr-topoteretes-cognee-4375.svg" alt="status"> |
| <img src="https://github.com/bentoml.png?size=64" width="28" alt=""> | **[BentoML](https://github.com/bentoml/BentoML)**<br><img src="https://cdn.jsdelivr.net/gh/Ajaysingh-2003/Ajaysingh-2003@741c4cb05884d737265cad60fdd9bd30f5898034/assets/badges/stars-bentoml-bentoml.svg" alt="stars"> | [Removes a dead example link](https://github.com/bentoml/BentoML/pull/5687) from the README and docs | <img src="https://cdn.jsdelivr.net/gh/Ajaysingh-2003/Ajaysingh-2003@741c4cb05884d737265cad60fdd9bd30f5898034/assets/badges/pr-bentoml-bentoml-5687.svg" alt="status"> |

## Projects

<p>
  <a href="https://github.com/Ajaysingh-2003/devgrill"><img src="https://cdn.jsdelivr.net/gh/Ajaysingh-2003/Ajaysingh-2003@c8e2e3b6ba43d13204b48f477e3e6cb776ecd6e6/assets/devgrill.svg" alt="DevGrill: a flight simulator for on-call engineers, with AI teammates" width="49%"></a>
  <a href="https://github.com/Ajaysingh-2003/CivicLens"><img src="https://cdn.jsdelivr.net/gh/Ajaysingh-2003/Ajaysingh-2003@c8e2e3b6ba43d13204b48f477e3e6cb776ecd6e6/assets/civiclens.svg" alt="CivicLens: report local civic issues on a live map" width="49%"></a>
</p>

**[DevGrill](https://github.com/Ajaysingh-2003/devgrill)** puts engineers on call for a live, broken system in the browser. They investigate, mitigate and fix the root cause, then a verify step replays traffic and runs chaos probes to prove the fix holds. AI teammates in the war room answer questions without giving the answer away, and an LLM judge grades the postmortem. The judge is calibrated against a hand-scored golden set and checked by eval suites for prompt injection, persona leaks, latency and cost per attempt.

**[CivicLens](https://github.com/Ajaysingh-2003/CivicLens)** lets people report a pothole or a broken streetlight with a photo. CLIP sorts the report into a category zero-shot and screens out selfies, memes and explicit images in the same pass. A PostGIS query flags duplicates within 50 m, and the issue lands on a live map of the city, where neighbours' votes set its priority and officials track it to resolution. It runs as an Expo mobile app and a React map dashboard on a FastAPI backend.

## Toolbox

<img src="https://cdn.jsdelivr.net/gh/Ajaysingh-2003/Ajaysingh-2003@741c4cb05884d737265cad60fdd9bd30f5898034/assets/badges/toolbox-icons.svg" alt="Python, PyTorch, FastAPI, Postgres, Redis, Docker, GitHub Actions, TypeScript, React, Next.js, Tailwind, Vite, Supabase, Linux">

<img src="https://cdn.jsdelivr.net/gh/Ajaysingh-2003/Ajaysingh-2003@741c4cb05884d737265cad60fdd9bd30f5898034/assets/badges/badge-openai-responses-api-161b22.svg" alt="OpenAI Responses API"> <img src="https://cdn.jsdelivr.net/gh/Ajaysingh-2003/Ajaysingh-2003@741c4cb05884d737265cad60fdd9bd30f5898034/assets/badges/badge-hugging-face-transformers-161b22.svg" alt="Hugging Face Transformers"> <img src="https://cdn.jsdelivr.net/gh/Ajaysingh-2003/Ajaysingh-2003@741c4cb05884d737265cad60fdd9bd30f5898034/assets/badges/badge-clip-zero-shot-161b22.svg" alt="CLIP"> <img src="https://cdn.jsdelivr.net/gh/Ajaysingh-2003/Ajaysingh-2003@741c4cb05884d737265cad60fdd9bd30f5898034/assets/badges/badge-pgvector-hnsw-161b22.svg" alt="pgvector"> <img src="https://cdn.jsdelivr.net/gh/Ajaysingh-2003/Ajaysingh-2003@741c4cb05884d737265cad60fdd9bd30f5898034/assets/badges/badge-langfuse-tracing-161b22.svg" alt="Langfuse"> <img src="https://cdn.jsdelivr.net/gh/Ajaysingh-2003/Ajaysingh-2003@741c4cb05884d737265cad60fdd9bd30f5898034/assets/badges/badge-llm-evals-161b22.svg" alt="LLM evals">

## Activity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://cdn.jsdelivr.net/gh/Ajaysingh-2003/Ajaysingh-2003@output/snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://cdn.jsdelivr.net/gh/Ajaysingh-2003/Ajaysingh-2003@output/snake-light.svg">
  <img alt="My contribution graph, eaten by a snake" src="https://cdn.jsdelivr.net/gh/Ajaysingh-2003/Ajaysingh-2003@output/snake-light.svg" width="100%">
</picture>
