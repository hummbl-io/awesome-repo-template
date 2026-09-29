# awesome-repo-template

Conventions and scaffolding for the HUMMBL `awesome-*` curated list series. Copy this tree, substitute placeholders, curate — done.

## Series members

| Repo | Remote | Status |
|------|--------|--------|
| awesome-stdlib | `hummbl-io/awesome-stdlib` | Public |
| awesome-python-reasoning | `hummbl-io/awesome-python-reasoning` | Private (staging) |
| awesome-hummbl | local | Local scaffold |
| awesome-mental-models | local | Local scaffold |

## How to scaffold a new list

1. Copy this directory to `PROJECTS/awesome-<topic>` (excluding `.git/`).
2. Rename `skeleton-README.md` → `README.md`.
3. Substitute placeholders (see table below).
4. Curate entries per the section criteria in `CONTRIBUTING.md`.
5. `git init && git add -A && git commit -m "feat: initial awesome-<topic> scaffold"`

### Placeholders

| Placeholder | Meaning | Example |
|-------------|---------|---------|
| `{{REPO_NAME}}` | Repo slug | `awesome-mental-models` |
| `{{TITLE}}` | Display name | `Awesome Mental Models` |
| `{{TAGLINE}}` | One-line pitch | *A latticework in which to hang experience* |
| `{{DESCRIPTION}}` | Scope sentence | `Curated list of mental models and thinking tools.` |

`REPO_NAME` appears in `AGENTS.md` and `SECURITY.md`; `TITLE`/`TAGLINE`/`DESCRIPTION` appear in `skeleton-README.md` and `CONTRIBUTING.md`.

## File inventory

| File | Purpose |
|------|---------|
| `skeleton-README.md` | List README skeleton — badge, TOC, sections, license, author block. Rename to `README.md`. |
| `CONTRIBUTING.md` | Inclusion criteria + entry format (`- [name](url) - description. ![Stars](badge)`). Adapt criteria to the topic. |
| `CODE_OF_CONDUCT.md` | Contributor Covenant 2.1 (verbatim, no placeholders). |
| `SECURITY.md` | Private advisory reporting flow. |
| `LICENSE` | CC0 1.0 (default for content-only lists; see License guidance). |
| `AGENTS.md` | Fleet governance boilerplate + public-surface rule. |
| `.gitignore` | Python/keys/fleet-internal exclusions. |
| `.gitattributes` | Canonical LF normalization (never normalize binaries). |
| `mlc_config.json` | markdown-link-check config (LinkedIn ignore). |
| `.github/workflows/ci.yml` | Link check on `ubuntu-24.04`, SHA-pinned actions. |
| `.gitea/workflows/ci.yml` | Link check for the Gitea mirror, tag refs. |

## Conventions (all series repos)

- **Runner**: GitHub CI uses ephemeral `ubuntu-24.04` — never self-hosted runners on repos that accept fork PRs (public-fork safety).
- **Action pinning**: SHA-pinned on GitHub (`sha_pinning_required`); tag refs acceptable on Gitea.
- **Entry format**: `- [name](url) - One-line description. ![Stars](https://img.shields.io/github/stars/owner/repo)` — sorted by stars descending; non-GitHub links omit the badge.
- **License**: CC0 1.0 for content-only lists (awesome.re convention). If the repo ships code, use Apache-2.0 or MIT OR Apache-2.0 per fleet convention.
- **Commits**: Conventional Commits, signed, no AI/vendor attribution in authorship or trailers.
- **Branches**: `type/agent/short-desc`; never push directly to `main`.
- **Remotes**: `origin` = `github.com:hummbl-io/<name>`, `gitea` = `anvil-gitea:hummbl-io/<name>` (dual-remote mirror pattern).

## Pre-publish checklist

Run in order before flipping public:

1. [ ] Placeholders substituted; no `{{...}}` remains (`grep -r "{{" .`)
2. [ ] **`admission-gate` pass** — mandatory: no local paths, machine names, tailnet/SSH identifiers, bus paths, or live fleet-directory references
3. [ ] markdown-link-check passes (`mlc_config.json`)
4. [ ] `gh repo create hummbl-io/<name> --private --source .` — stage PRIVATE first
5. [ ] `git remote add gitea anvil-gitea:hummbl-io/<name>.git` — mirror remote
6. [ ] Operator review of README content
7. [ ] `gh repo edit hummbl-io/<name> --visibility public --accept-visibility-change-consequences`
8. [ ] Optional: submit to `sindresorhus/awesome` index and newsletters (`newsletter-submit` skill)
