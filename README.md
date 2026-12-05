# FastVideo Apps

Standalone repository for interactive applications and frontends built on top of [FastVideo](https://github.com/hao-ai-lab/FastVideo):

| App | Path | Description |
|---|---|---|
| **Dreamverse** | [`dreamverse/`](dreamverse/) | Realtime interactive video streaming ("vibe directing") backend + Next.js UI, Docker, and Modal deploy scripts |
| **FastVideo Studio** | [`fastvideo_studio/`](fastvideo_studio/) | Local studio web UI & job runner for inference and training |
| **Infinite Livestream** | [`infinite_livestream/`](infinite_livestream/) | Chat-driven FastH3 continuous broadcast server and web frontend |
| **Performance Dashboard** | [`performance_dashboard/`](performance_dashboard/) | Frontend dashboard for FastVideo performance benchmark tracking |

## Quickstart

Install `fastvideo` (from PyPI or an editable checkout of `hao-ai-lab/FastVideo`), then run any app from its subdirectory:

```bash
# Example: run infinite_livestream CPU unit tests
pytest infinite_livestream/infinite_livestream/tests -m "not gpu" -q

# Example: run fastvideo_studio output tests
pytest fastvideo_studio/tests/test_inference_output.py -q
```

See each app's `README.md` for full setup and deployment instructions.
CI helpers and deploy skills extracted from the monorepo live under `ci/` and `skills/`.
