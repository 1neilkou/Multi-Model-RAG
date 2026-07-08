# Multi-Model-RAG

This repository tracks the upstream RAG frameworks requested for local checkout:

- [LightRAG](https://github.com/HKUDS/LightRAG) (`main`)
- [RAG-Anything](https://github.com/HKUDS/RAG-Anything) (`main`)

## Pull the upstream projects

```bash
git clone https://github.com/HKUDS/LightRAG.git LightRAG
git clone https://github.com/HKUDS/RAG-Anything.git RAG-Anything
```

If the directories already exist, update them with:

```bash
git -C LightRAG pull --ff-only origin main
git -C RAG-Anything pull --ff-only origin main
```

> Note: in this execution environment, direct `git`/`curl` access to GitHub was blocked by the configured proxy with HTTP 403, so the repositories could not be materialized here. The commands above are the intended pull commands for an environment with GitHub access.
