# Dependency and asset register

The public repository currently contains documentation and GitHub templates, but no application source, dependency manifests, vendored libraries, or runtime assets. There are therefore no application dependencies or third-party assets registered as included in this repository at this time.

The project direction mentions potential future integrations such as local language-model runtimes and ComfyUI. Those are plans only; they are not dependencies shipped or installed by this public repository.

Before application source or a release is published:

1. Add dependency manifests and lockfiles with the source code; treat those files as the authoritative version record.
2. Review direct and transitive components, platform-specific binaries, maintainers, sources, and license terms.
3. Record separately downloaded runtimes and assets with exact version/commit, source, hash, license, and redistribution terms.
4. Preserve required license and copyright notices; audit the contents of each actual release artifact.
5. Generate and publish a verified Software Bill of Materials (SBOM) for redistributable releases.

Model weights, checkpoints, LoRAs, workflows, and custom nodes require separate provenance and rights review. Tensorleaf's own license does not automatically apply to third-party material. See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). This register is not legal advice.
