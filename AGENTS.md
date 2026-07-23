<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-07-23 | Updated: 2026-07-23 -->

# .github (org profile repo)

## Purpose
This is the BeeGuardians GitHub organization's special `.github` repository (repo name literally `.github`, referred to internally as `.public`). GitHub renders the `profile/README.md` inside it as the organization's public profile page on `github.com/BeeGuardians`. It documents the whole BeeGuardians project (team, architecture, tech stack, frontend walkthrough, backend/DB, infra, CI/CD, monitoring) for an external audience, pulling in images from the sibling `bee-assets` repo.

## Key Files
| File | Description |
|------|-------------|
| `README.md` | Minimal placeholder (`# .public`) for the repo itself, not the org profile |
| `profile/README.md` | The actual org profile page — full project writeup (team, problem statement, architecture diagrams, tech stack, feature tour, CI/CD pipeline, infra, monitoring, ERD) rendered on the BeeGuardians GitHub org homepage |

## Subdirectories
| Directory | Purpose |
|-----------|---------|
| `profile/` | Contains the special `README.md` GitHub renders as the org profile |

## For AI Agents

### Working In This Directory
- This repo is documentation-only; there is no application code here.
- `profile/README.md` is long and image-heavy (links to `bee-assets`) — when editing, preserve the anchor-linked table of contents and section numbering (`# 1. 프로젝트 개요` … `# 8. ...`) since internal links depend on the exact Korean headings.
- Content is primarily Korean; keep terminology and tone consistent with the rest of the doc when editing.

### Testing Requirements
- None — verify by previewing the rendered markdown (e.g. GitHub preview) since it relies on HTML (`<img>`, `<div style>`) mixed with markdown.

### Common Patterns
- Uses GitHub-flavored markdown alert callouts (`> [!NOTE]`, `> [!IMPORTANT]`, `> [!TIP]`) and raw `githubusercontent.com` image URLs pointing at `BeeGuardians/bee-assets`.

## Dependencies

### Internal
- Images are hotlinked from the `bee-assets` repo (see `../bee-assets/AGENTS.md`).

### External
- None (static markdown only).

<!-- MANUAL: Any manually added notes below this line are preserved on regeneration -->
