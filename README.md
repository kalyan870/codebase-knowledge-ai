# Codebase Knowledge AI

<!-- live-demo:start -->
[![Live Demo](https://img.shields.io/badge/LIVE_DEMO-Open_App-087F6D?style=for-the-badge)](https://kalyan870.github.io/codebase-knowledge-ai/)

🌐 **Live App:** [https://kalyan870.github.io/codebase-knowledge-ai/](https://kalyan870.github.io/codebase-knowledge-ai/)

<!-- live-demo:end -->


[![GitHub repository](https://img.shields.io/static/v1?label=GitHub&message=kalyan870%2Fcodebase-knowledge-ai&color=181717&style=flat-square&logo=github)](https://github.com/kalyan870/codebase-knowledge-ai) [![Primary language](https://img.shields.io/badge/Primary%20language-HTML-2563eb?style=flat-square)](https://github.com/kalyan870/codebase-knowledge-ai) [![Hosted preview](https://img.shields.io/badge/Hosted%20preview-Open-2ea44f?style=flat-square)](https://kalyan870.github.io/codebase-knowledge-ai/)

<p align="center"><strong>A project concept for asking questions about a software repository and receiving answers grounded in its files.</strong></p>

## Preview locally

This repository is a dependency-free static HTML concept. From the repository root, start Python's built-in web server:

```bash
python -m http.server 8000
```

Open <http://localhost:8000/>. The screenshots and architecture notes show the concept scope; planned flows are not connected backend features.

## Live preview

![Live screenshot of Codebase Knowledge AI](docs/screenshots/live-preview.png)

[Open the live app →](https://kalyan870.github.io/codebase-knowledge-ai/)

## Intended workflow

```mermaid
flowchart LR
  R[Repository files] --> I[Indexing and retrieval — planned]
  Q[Developer question] --> I
  I --> A[Answer with file references — planned]
  A --> D[Developer verification]
```

The repository description presents a full-stack AI assistant and includes a demo URL, but the GitHub repository currently contains only README, license, and ignore files. The runnable application source and setup instructions are not present here; the diagram describes the intended product, not verified internals.

## Before presenting it as reproducible

Commit the frontend/backend source or link clearly to its maintained source repository. Document indexing scope, supported languages, data retention, model configuration, and how answers cite their source files.


## Live concept preview

[Open the interactive prototype](https://kalyan870.github.io/codebase-knowledge-ai/). This is a static concept preview using sample data, not a production backend. See the limitation notice in the app.

## Architecture


![codebase-knowledge-ai architecture map](docs/images/codebase-knowledge-ai-architecture.png)

[Architecture notes](docs/architecture.md) · [Editable SVG](docs/images/codebase-knowledge-ai-architecture.svg)
