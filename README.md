<img src="https://cdn.jsdelivr.net/gh/Ajaysingh-2003/Ajaysingh-2003@af9abcb9a15799f335a5cb3905ae7a6b196fab0e/assets/header.svg" alt="Ajay Singh — software engineer building AI/ML & LLM systems, open-source contributor" width="100%">

I'm a software engineer working on AI/ML and LLM systems: the models, the retrieval and evaluation around them, and the software that keeps them running in production. I like the bugs that hide where those meet, like a training run that resumes from the wrong weights, a vector store that never builds its index, or an export that returns one row more than the search it came from. I track those down in open source and build products on the same stack.

**What I work on**

- **LLM applications:** LLM-as-judge grading calibrated against golden sets, AI agents and personas red-teamed for prompt injection, structured outputs, model routing, cost budgets and tracing
- **Retrieval and vector search:** embeddings, pgvector, HNSW indexing
- **Machine learning and vision:** YOLO training pipelines, OCR, CLIP zero-shot classification
- **Software engineering:** FastAPI, Postgres and PostGIS, Temporal workflows, Next.js and React, Docker

## Open source

Fixes merged into projects people depend on:

| | Project | What I fixed | |
|:-:|---|---|:-:|
| <img src="https://github.com/ultralytics.png?size=64" width="28" alt=""> | **[ultralytics](https://github.com/ultralytics/ultralytics)**<br><img src="https://img.shields.io/github/stars/ultralytics/ultralytics?style=flat-square&label=%E2%98%85&color=30363d" alt="stars"> | [Resumed training silently reloaded the original pretrained weights](https://github.com/ultralytics/ultralytics/pull/25816) over the checkpoint, while the optimizer and epoch still came from it | <img src="https://img.shields.io/github/pulls/detail/state/ultralytics/ultralytics/25816?style=flat-square&label=" alt="merged"> |
| <img src="https://github.com/kestra-io.png?size=64" width="28" alt=""> | **[kestra](https://github.com/kestra-io/kestra)**<br><img src="https://img.shields.io/github/stars/kestra-io/kestra?style=flat-square&label=%E2%98%85&color=30363d" alt="stars"> | [CSV export of executions returned rows the search hid](https://github.com/kestra-io/kestra/pull/17938): both paths now build the same query | <img src="https://img.shields.io/github/pulls/detail/state/kestra-io/kestra/17938?style=flat-square&label=" alt="merged"> |
| <img src="https://github.com/mindee.png?size=64" width="28" alt=""> | **[docTR](https://github.com/mindee/doctr)**<br><img src="https://img.shields.io/github/stars/mindee/doctr?style=flat-square&label=%E2%98%85&color=30363d" alt="stars"> | [Square pages lost their corners when straightened](https://github.com/mindee/doctr/pull/2242) at non-right angles; they are now expanded before rotating | <img src="https://img.shields.io/github/pulls/detail/state/mindee/doctr/2242?style=flat-square&label=" alt="merged"> |

In review:

| | Project | What it fixes | |
|:-:|---|---|:-:|
| <img src="https://github.com/topoteretes.png?size=64" width="28" alt=""> | **[cognee](https://github.com/topoteretes/cognee)**<br><img src="https://img.shields.io/github/stars/topoteretes/cognee?style=flat-square&label=%E2%98%85&color=30363d" alt="stars"> | [PGVector never built an ANN index](https://github.com/topoteretes/cognee/pull/4375), so every similarity search in this AI-agent memory layer was a sequential scan; adds HNSW without truncating `limit=None` reads | <img src="https://img.shields.io/github/pulls/detail/state/topoteretes/cognee/4375?style=flat-square&label=" alt="status"> |
| <img src="https://github.com/bentoml.png?size=64" width="28" alt=""> | **[BentoML](https://github.com/bentoml/BentoML)**<br><img src="https://img.shields.io/github/stars/bentoml/BentoML?style=flat-square&label=%E2%98%85&color=30363d" alt="stars"> | [Removes a dead example link](https://github.com/bentoml/BentoML/pull/5687) from the README and docs | <img src="https://img.shields.io/github/pulls/detail/state/bentoml/BentoML/5687?style=flat-square&label=" alt="status"> |

## Projects

<p>
  <a href="https://github.com/Ajaysingh-2003/devgrill"><img src="https://cdn.jsdelivr.net/gh/Ajaysingh-2003/Ajaysingh-2003@af9abcb9a15799f335a5cb3905ae7a6b196fab0e/assets/devgrill.svg" alt="DevGrill: a flight simulator for on-call engineers, with AI teammates" width="49%"></a>
  <a href="https://github.com/Ajaysingh-2003/CivicLens"><img src="https://cdn.jsdelivr.net/gh/Ajaysingh-2003/Ajaysingh-2003@af9abcb9a15799f335a5cb3905ae7a6b196fab0e/assets/civiclens.svg" alt="CivicLens: report local civic issues on a live map" width="49%"></a>
</p>

**[DevGrill](https://github.com/Ajaysingh-2003/devgrill)** puts engineers on call for a live, broken system in the browser. They investigate, mitigate and fix the root cause, then a verify step replays traffic and runs chaos probes to prove the fix holds. AI teammates in the war room answer questions without giving the answer away, and an LLM judge grades the postmortem. The judge is calibrated against a hand-scored golden set and checked by eval suites for prompt injection, persona leaks, latency and cost per attempt.

**[CivicLens](https://github.com/Ajaysingh-2003/CivicLens)** lets people report a pothole or a broken streetlight with a photo. CLIP sorts the report into a category zero-shot and screens out selfies, memes and explicit images in the same pass. A PostGIS query flags duplicates within 50 m, and the issue lands on a live map of the city, where neighbours' votes set its priority and officials track it to resolution. It runs as an Expo mobile app and a React map dashboard on a FastAPI backend.

## Toolbox

<img src="https://skillicons.dev/icons?i=py,pytorch,fastapi,postgres,redis,docker,githubactions,ts,react,nextjs,tailwind,vite,supabase,linux&theme=dark&perline=7" alt="Python, PyTorch, FastAPI, Postgres, Redis, Docker, GitHub Actions, TypeScript, React, Next.js, Tailwind, Vite, Supabase, Linux">

<img src="https://img.shields.io/badge/OpenAI-Responses_API-161b22?style=for-the-badge" alt="OpenAI Responses API"> <img src="https://img.shields.io/badge/Hugging_Face-Transformers-161b22?style=for-the-badge&logo=huggingface&logoColor=FFD21E" alt="Hugging Face Transformers"> <img src="https://img.shields.io/badge/CLIP-zero--shot-161b22?style=for-the-badge" alt="CLIP"> <img src="https://img.shields.io/badge/pgvector-HNSW-161b22?style=for-the-badge&logo=postgresql&logoColor=white" alt="pgvector"> <img src="https://img.shields.io/badge/Langfuse-tracing-161b22?style=for-the-badge" alt="Langfuse"> <img src="https://img.shields.io/badge/LLM-evals-161b22?style=for-the-badge" alt="LLM evals">

## Activity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://cdn.jsdelivr.net/gh/Ajaysingh-2003/Ajaysingh-2003@output/snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://cdn.jsdelivr.net/gh/Ajaysingh-2003/Ajaysingh-2003@output/snake-light.svg">
  <img alt="My contribution graph, eaten by a snake" src="https://cdn.jsdelivr.net/gh/Ajaysingh-2003/Ajaysingh-2003@output/snake-light.svg" width="100%">
</picture>
