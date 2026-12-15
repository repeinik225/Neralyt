# Contributing to Tensorleaf

Thanks for your interest in contributing. The project is in early development; discuss a substantial feature or architecture change in an issue before investing in implementation.

## Development setup

On Windows, install Node.js LTS, Rust 1.92+ with the MSVC toolchain, WebView2 Runtime, and Python 3.11+ with the `py` launcher. From `apps/desktop`:

```powershell
npm install
npm run setup:backend
npm run tauri dev
```

The backend setup command creates `apps/backend/.venv` and installs the local API. It needs access to the Python package index.

## Before opening a pull request

- Keep changes focused and explain user-visible effects and limitations.
- Run `npm run build` from `apps/desktop` for frontend changes.
- Run `python -m unittest discover -s tests -v` from `apps/backend` for backend changes.
- For Rust/Tauri changes, run `cargo fmt --check` and `cargo check --locked` from `apps/desktop/src-tauri` when the host platform/toolchain supports them. If a check cannot run, say so rather than claiming it passed.
- Run `git diff --check` and inspect the final diff.
- Update documentation and dependency/third-party registers when behavior, setup, dependencies, or redistribution changes.
- Do not commit credentials, user data, chat histories, local databases, model weights, or downloaded runtimes.
- Preserve old settings/data migration behavior unless a reviewed migration replaces it.

## Pull requests

Use the pull-request template. Include a concise summary, rationale, verification results, and known limitations. For UI changes, attach a screenshot when practical. For dependency changes, include the lockfile and a license/notice review.
