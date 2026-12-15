# Tensorleaf

Tensorleaf is a local-first desktop workspace for exploring and managing local AI models. It is built with Tauri, React, TypeScript, Rust, and a small Python/FastAPI backend.

> **Project status:** Early development. The desktop shell, local system diagnostics, Hugging Face model discovery, and selected-file downloads are implemented. Local inference/chat, engine installation and lifecycle controls, network serving, and media workflows are still under development. Do not treat the current app as a production release.

## Run on Windows (development)

### Prerequisites

- Windows 10 or 11
- Node.js LTS and npm
- Rust 1.92 or newer, with the MSVC toolchain and Windows build tools
- WebView2 Runtime
- Python 3.11 or newer available through the Windows `py` launcher
- Internet access when installing dependencies or searching/downloading public Hugging Face files

### First-time setup

Open PowerShell in `apps/desktop` and run:

```powershell
npm install
npm run setup:backend
npm run tauri dev
```

`npm run setup:backend` creates `apps/backend/.venv` and installs the backend package and its dependencies. Run it once per project checkout, and again if backend dependencies change. If it fails, check `py --version`, confirm that Python 3.11+ is installed, and review the pip error shown in the terminal. Backend startup logs are written to the same terminal as Tauri.

### Useful development commands

```powershell
# From apps/desktop
npm run build
npm run tauri dev

# From apps/backend
.\.venv\Scripts\python.exe -m unittest discover -s tests -v
```

The application uses a local backend on `127.0.0.1:43821`; Vite proxies `/api` requests to that service while running in development. The backend is started by the Tauri application. Do not start a second backend on the same port unless you have changed the configuration intentionally.

## Current functionality and limitations

- Desktop shell with English and Russian interface, saved preferences, and migration of older saved settings.
- Local backend health and system information, including GPU inventory where supported by the host system.
- Public Hugging Face catalog search, repository metadata, model-file details, and downloads of files explicitly selected by the user.
- Model download directory selection and safe migration of the previous model/engine directories when the new Tensorleaf directory does not already exist.
- Engine detection is informational. Installation, update, registration of external engines, and start/stop controls are not implemented yet.
- Chat inference, network serving, and ComfyUI workflows are not implemented yet. The presence of their interface sections does not mean those services are running.

Model search sends the search query to Hugging Face. Chat history and API keys are not sent by the model browser. Repository README/model-card text is untrusted input: it is rendered as sanitized Markdown, and its code is not executed.

## Repository layout

```text
apps/
  backend/       Python API, package metadata, and backend tests
  desktop/       React/Vite UI and Tauri/Rust desktop host
.github/        GitHub issue and pull-request templates
```

See [CONTRIBUTING.md](CONTRIBUTING.md) for contribution and verification steps, [DEPENDENCIES.md](DEPENDENCIES.md) for direct dependencies, and [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for notice/release review requirements.

## Privacy and local data

The backend listens on loopback (`127.0.0.1`) and the network-access section is currently informational; no LAN or remote server is implemented. Model files and user settings are stored outside the source repository. Never commit model weights, personal chats, credentials, local databases, or other user data.

During the Tensorleaf rename, compatibility is intentionally retained for old `ai-studio-*` browser settings, the `AI_STUDIO_PYTHON` developer override, and former `AI-Studio` / `AI Studio` data directories. These old strings exist only to preserve/migrate user settings and downloaded data; do not remove them without a migration plan.

## License

Tensorleaf's own code is licensed under the GNU General Public License, version 3 or (at your option) any later version (`GPL-3.0-or-later`). The [`LICENSE`](LICENSE) file is the unmodified license text and must remain verbatim. Third-party code, model weights, workflows, LoRAs, and custom nodes may have separate licenses and terms; see the dependency and notice registers before redistributing them.
