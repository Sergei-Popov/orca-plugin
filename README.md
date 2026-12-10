# Orca plugins by Sergei Popov

Plugins for [Orca](https://orca.dev), and the Orca catalog that lists them.

| Plugin                                                                  | What it does                                                                                                  |
| ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| [Media Viewer](https://github.com/Sergei-Popov/orca-media-viewer)        | Video and audio in Orca's editor tabs: plays `.mkv`, adds a full player view to `.mp4`, `.mov`, `.mp3`, `.flac`… |
| [Archive Viewer](https://github.com/Sergei-Popov/orca-archive-viewer)    | `.zip`, `.jar`, `.tar.gz` and other archives in Orca's editor tabs: a file tree, previews inside, saving single files. |
| [Font Viewer](https://github.com/Sergei-Popov/orca-font-viewer)          | `.ttf`, `.otf`, `.woff`, `.woff2` fonts in Orca's editor tabs: sample text, every character, variable axes, details. |
| [HAR Viewer](https://github.com/Sergei-Popov/orca-har-viewer)            | `.har` and `.har.zip` network recordings: request list and waterfall, known secrets masked, a digest for your agent. |
| [Class File Viewer](https://github.com/Sergei-Popov/orca-class-viewer)  | Compiled `.class` files and `.jar`/`.jmod` archives: declarations, bytecode like javap, structure, constant pool. |
| [Image Viewer](https://github.com/Sergei-Popov/orca-image-viewer)        | Image formats Orca can't show: TIFF, HEIC, PSD, EXR, HDR, TGA, DDS, QOI, ICNS, RAW previews; pages, layers, exposure, EXIF. |
| [API Spec Viewer](https://github.com/Sergei-Popov/orca-api-spec-viewer) | OpenAPI 3.x, Swagger 2.0, AsyncAPI 2/3, Arazzo and Overlay files: operations, schemas, code samples, search, problems. |
| [Project Workflows](https://github.com/Sergei-Popov/orca-project-workflows) | Validate OpenSpec changes, track BMAD stories, and hand work to Codex or Claude Code in the selected worktree. |
| [Test Results](https://github.com/Sergei-Popov/orca-test-results) | Inspect failures in local JUnit XML reports, open the test source, and prepare an editable summary for a coding agent. |
| [Terminal Backend](https://github.com/Sergei-Popov/orca-terminal-backend) | Run Orca's terminals and agents in Rex or tmux instead of Orca's built-in terminal, with a setup panel and guide. |

## Install

In Orca: **Settings → Plugins → ⋯ → Catalog sources…**, add

```
https://github.com/Sergei-Popov/orca-plugin.git
```

with ref `main`, then install a plugin from the list. Orca checks every release against the
commit and content hash pinned in [`orca-catalog.json`](orca-catalog.json).

## Layout

- `orca-catalog.json` — the catalog (format 2).
- `assets/<plugin-id>/` — each plugin's icon, cover and screenshots for the catalog listing, copied
  from its latest release by `scripts/release-plugin.sh`.
- `plugins/<name>` — each plugin as a git submodule of its own repository, pinned to its latest
  release. Clone with `git clone --recurse-submodules`.
- `scripts/` — creating, releasing and protecting plugin repositories.
- `.claude/skills/` — instructions for Claude Code working in this repository.

## Contributing

The repositories are public to read and fork, but only the maintainers push and open pull
requests. Every repository uses git-flow: `main` holds tagged releases, `develop` integrates
`feature/*` branches, and releases go through `release/x.y.z`.

## License

MIT, see [LICENSE](LICENSE). Each plugin carries its own license file.
