# Agent Instructions

## Canonical repository

This project is version-controlled in the following GitHub repository:

- Repository: https://github.com/biagolini/ChatGptPluginAwsCertificationAssistant
- Git remote: https://github.com/biagolini/ChatGptPluginAwsCertificationAssistant.git
- Default branch: `main`

This repository is the **canonical source of truth** for project files. The Plugin Creator release is the published runtime artifact; it is not a replacement for this repository.

## Instructions for future AI coding sessions

Whenever you are asked to inspect, edit, extend, debug, or release this project:

1. Start by opening this `AGENTS.md` file and the repository `README.md`.
2. Use the GitHub repository above as the source of truth. Do not assume that files or details from a previous chat are available in the current session.
3. Inspect the current repository state and relevant files on the default branch before making changes. Confirm the latest commit and avoid overwriting newer work.
4. Make requested changes in the repository, preserving existing project structure and unrelated content.
5. For each meaningful change, create a clear Git commit with a concise message. Do not claim a change is version-controlled until the commit succeeds.
6. When preparing a plugin release, synchronize the relevant source files and manifests with Plugin Creator, update the version according to semantic versioning, and record the release in `CHANGELOG.md`.
7. Report the files changed, commit SHA, and any Plugin Creator release/version information. If a GitHub or Plugin Creator operation cannot be completed, state that explicitly.

## Change management

- Do not create a separate repository or change the canonical remote unless explicitly instructed.
- Do not force-push, rewrite history, or discard existing changes without explicit authorization.
- Do not commit credentials, access tokens, private keys, personal data, or other secrets.
- Keep the GitHub source and the published Plugin Creator artifact consistent when a release is requested.
