# Project name

One or two sentences on what this project does, and who it's for.

## Getting started

<!-- How to install, run and test the project. -->

## How we work

This project follows the [Chronos Space contributing guide](https://github.com/chronos-space/.github/blob/main/CONTRIBUTING.md):

- **`main` only changes through pull requests.** Work on a branch, open a pull request, get a review. Direct pushes to `main` are undone automatically by the `main-guard` workflow.
- **No secrets in the code.** Every push is scanned by the `secret-scan` workflow. Keep keys in environment variables or an ignored `.env` file.
- **Install the git hooks once per machine.** They catch both problems before anything leaves your laptop. See [guardrails](https://github.com/chronos-space/.github/tree/main/guardrails).
