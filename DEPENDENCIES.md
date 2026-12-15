# Dependency and asset register

This repository contains application source and dependency manifests. It does not vendor model weights, checkpoints, or third-party runtime installations. Exact resolved JavaScript/Rust versions are recorded in `apps/desktop/package-lock.json` and `apps/desktop/src-tauri/Cargo.lock`; Python version ranges are recorded in `apps/backend/pyproject.toml`.

## Direct application dependencies

| Area | Direct dependencies | Version source | Notes |
| --- | --- | --- | --- |
| Desktop host | `tauri`, `tauri-plugin-opener`, `tauri-plugin-dialog`, `tauri-build` | `apps/desktop/src-tauri/Cargo.toml` and `Cargo.lock` | Rust/Tauri native application and plugins. |
| Frontend runtime | `@tauri-apps/api`, `@tauri-apps/plugin-dialog`, `@tauri-apps/plugin-opener`, `react`, `react-dom`, `react-markdown`, `rehype-raw`, `rehype-sanitize`, `remark-gfm` | `apps/desktop/package.json` and `package-lock.json` | Tauri bridge, React UI, and sanitized Markdown/model-card rendering. |
| Frontend tooling | `@tauri-apps/cli`, `@vitejs/plugin-react`, TypeScript, Vite, React type packages | `apps/desktop/package.json` and `package-lock.json` | Development and build tools; not runtime model engines. |
| Local API | FastAPI, `uvicorn[standard]`, `psutil` | `apps/backend/pyproject.toml` and `requirements.txt` | Python API, local ASGI server, and system information. |
| External service | Hugging Face public model repository API | API/repository metadata at request time | Used for public model discovery and downloads. No API key is required by the current catalog flow. |

The manifests and lockfiles are the authoritative source for dependency versions. Resolve each direct and transitive package's exact license from its published package metadata before preparing a redistributable release; do not infer a release's complete license obligations from this summary.

## Runtime assets and integrations

No model weights, checkpoints, LoRAs, workflows, ComfyUI installation, or language-model runtime binaries are included in the source repository. The current engine browser detects selected local runtimes; it does not install or redistribute them. Any future downloader or bundled runtime requires a separate version, provenance, integrity, license, and redistribution review.

## Review procedure

Before adding a dependency or asset:

1. Review direct and transitive packages, platform-specific binaries, source, maintainer, and license terms.
2. Record the dependency in its manifest and lockfile; record separately downloaded assets in the notice register.
3. Check redistribution, attribution, source-offer, and notice obligations for the actual delivery format.
4. Preserve required license/copyright texts and include a verified SBOM with a release.
5. Audit the contents of the actual release archive/installer, not only the source tree.

See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). This register is not legal advice and is not a substitute for release-specific review.
