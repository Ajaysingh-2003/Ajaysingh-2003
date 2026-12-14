<img src="assets/header.svg" alt="Ajay Singh — AI/ML & backend engineer, open-source contributor" width="100%">

I build backend and ML systems, and I like the bugs that hide in them: a training run that resumes from the wrong weights, an export that returns one row more than the search it came from, a rotation that crops the corners off a page. Most of my week goes into tracking those down in open source, and into [DevGrill](https://github.com/Ajaysingh-2003/devgrill), a place to practise exactly that kind of debugging.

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
| <img src="https://github.com/topoteretes.png?size=64" width="28" alt=""> | **[cognee](https://github.com/topoteretes/cognee)**<br><img src="https://img.shields.io/github/stars/topoteretes/cognee?style=flat-square&label=%E2%98%85&color=30363d" alt="stars"> | [PGVector never built an ANN index](https://github.com/topoteretes/cognee/pull/4375), so every similarity search was a sequential scan; adds HNSW without truncating `limit=None` reads | <img src="https://img.shields.io/github/pulls/detail/state/topoteretes/cognee/4375?style=flat-square&label=" alt="status"> |
| <img src="https://github.com/bentoml.png?size=64" width="28" alt=""> | **[BentoML](https://github.com/bentoml/BentoML)**<br><img src="https://img.shields.io/github/stars/bentoml/BentoML?style=flat-square&label=%E2%98%85&color=30363d" alt="stars"> | [Removes a dead example link](https://github.com/bentoml/BentoML/pull/5687) from the README and docs | <img src="https://img.shields.io/github/pulls/detail/state/bentoml/BentoML/5687?style=flat-square&label=" alt="status"> |

## Projects

<p>
  <a href="https://github.com/Ajaysingh-2003/devgrill"><img src="assets/devgrill.svg" alt="DevGrill: a flight simulator for on-call engineers" width="49%"></a>
  <a href="https://github.com/Ajaysingh-2003/CivicLens"><img src="assets/civiclens.svg" alt="CivicLens: report local civic issues on a live map" width="49%"></a>
</p>

## Toolbox

<img src="https://skillicons.dev/icons?i=py,pytorch,fastapi,postgres,redis,docker,githubactions,ts,react,nextjs,tailwind,vite,supabase,linux&theme=dark&perline=7" alt="Python, PyTorch, FastAPI, Postgres, Redis, Docker, GitHub Actions, TypeScript, React, Next.js, Tailwind, Vite, Supabase, Linux">

## Activity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Ajaysingh-2003/Ajaysingh-2003/output/snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Ajaysingh-2003/Ajaysingh-2003/output/snake-light.svg">
  <img alt="My contribution graph, eaten by a snake" src="https://raw.githubusercontent.com/Ajaysingh-2003/Ajaysingh-2003/output/snake-light.svg" width="100%">
</picture>
