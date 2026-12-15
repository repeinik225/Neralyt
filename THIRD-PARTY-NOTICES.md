# Third-party notices

The source repository contains dependency manifests and lockfiles for Tauri/Rust, JavaScript, and Python packages. Development and production builds resolve third-party software from those manifests; a redistributable build may therefore contain or link third-party components even though this repository does not vendor their source trees or runtime binaries.

No model weights, model checkpoints, LoRAs, workflows, ComfyUI installation, or language-model engine binaries are currently registered as bundled release assets. The model catalog can access public Hugging Face repositories at runtime; users are responsible for reviewing a model's license and terms before use or redistribution.

| Component / asset | Version / commit | Source | License and required notices | Included in release |
| --- | --- | --- | --- | --- |
| Rust/Tauri dependencies | Resolved versions in `apps/desktop/src-tauri/Cargo.lock` | Cargo registries and declared sources | Review package metadata and preserve required notices for each release | Not applicable; no release artifact registered |
| JavaScript dependencies | Resolved versions in `apps/desktop/package-lock.json` | npm registry and declared sources | Review package metadata and preserve required notices for each release | Not applicable; no release artifact registered |
| Python dependencies | Ranges in `apps/backend/pyproject.toml`; resolved at installation | Python package indexes and declared sources | Review package metadata and preserve required notices for each release | Not applicable; no release artifact registered |
| Model weights, runtimes, workflows, LoRAs, custom nodes | None registered | External/user-selected | Must be reviewed individually; Tensorleaf's license does not apply automatically | No |

Before publishing a binary or source release, replace “no release artifact registered” with an artifact-specific inventory, verify all component licenses and notices, and audit the actual package. Consult [DEPENDENCIES.md](DEPENDENCIES.md) for the review procedure. This file is a tracking document, not a substitute for required third-party license texts.
