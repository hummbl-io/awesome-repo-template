# AGENTS.md — {{REPO_NAME}}

## Project

**{{REPO_NAME}}** — {{DESCRIPTION}} [![Awesome](https://awesome.re)](https://awesome.re)

## Scope

- In scope: List content (README), contribution guidelines, community health files, and CI for {{REPO_NAME}}.
- Out of scope: Unreviewed upstream changes, links to private or paywalled resources, direct pushes to main.

## Governance & Behavioral DNA

This repository adheres to the HUMMBL Agent Fleet governance standards:
- Canonical agent contracts and governance rules derive from `.agents` and `apex-nexus`.
- Agents operating in this repository must follow the Crab Protocol and Bus Protocol where applicable.
- No runtime data or credentials in git: keep history, caches, and auth tokens out of version control.
- Conventional Commits required for all commits (`feat:`, `fix:`, `chore:`, `docs:`, etc.).
- Work must be performed on dedicated branches; direct pushes to `main` without review are prohibited.

## Conventions

- Branch naming: `type/agent/short-desc` (e.g., `chore/agent/governance-baseline`).
- Adhere to the zero-drift policy: keep configuration and contract copies synchronized with canonical definitions.
- **Public-surface rule**: this is a public-facing list. Entries link to publicly accessible artifacts only — no private repos, internal hostnames, local paths, or fleet-internal tooling. Run the `admission-gate` skill before publishing any content derived from fleet artifacts.
