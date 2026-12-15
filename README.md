# Tensorleaf

Tensorleaf is a planned local-first desktop workspace for AI models on Windows. The project direction is to bring local model discovery, model management, and later inference into one desktop application.

> **Status: early planning.** This public repository currently contains project documentation and GitHub templates only. The application source, installers, and downloadable builds are not published here. There is no runnable application in this repository, and the ideas below should not be read as implemented features.

## Project direction

- A Windows desktop application for local AI models.
- Model discovery and user-controlled downloads, with clear information about formats, licenses, and system requirements.
- Local language-model runtimes, with a shared adapter interface; `llama.cpp` is one candidate for an early integration.
- A future media workflow area; ComfyUI is under consideration as an image-generation integration.
- Portable chat history and, later, file/tool workflows with explicit permission controls.
- Separate review of third-party software, model weights, workflows, LoRAs, and custom nodes before redistribution.

All items above are project direction, not a promise that a feature is implemented or available to download.

## Development and contributions

The application code is not included in this public repository yet, so it cannot currently be built or run from a clone of this repository. Build prerequisites and commands will be documented when source code is ready to publish. For now, use GitHub Issues to discuss bugs in the published repository materials or propose changes to the project direction. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Privacy and project boundaries

The intended product is local-first. Any future local service should bind to loopback by default; LAN access, if ever implemented, must be explicit and disabled by default. Remote access over the public internet is not part of the current project direction.

Do not commit credentials, personal data, private chat histories, model weights, or other user data. Do not upload application binaries or source to this repository until the project is ready for public development.

When existing prototype code is prepared for publication, preserve compatibility and migration for the old `ai-studio-*` browser settings, the `AI_STUDIO_PYTHON` developer override, and former `AI-Studio` / `AI Studio` data directories. Do not remove these references without a reviewed migration plan for user settings and downloaded data.

## License

The project's own code and materials are intended to use the GNU General Public License, version 3 or (at your option) any later version (`GPL-3.0-or-later`). [`LICENSE`](LICENSE) is the unmodified GNU GPL version 3 text and must remain verbatim. Third-party components and assets may have separate licenses; see [DEPENDENCIES.md](DEPENDENCIES.md) and [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
