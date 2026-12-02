# Project name

One or two sentences on what this project does, and who it's for.

## Getting started

<!-- How to install, run and test the project. -->

## How we work

This project follows the [Chronos Space contributing guide](https://github.com/chronos-space/.github/blob/main/CONTRIBUTING.md):

- **`main` only changes through approved pull requests.** Work on a branch, open a pull request, and wait for an approver to approve it: the `approval` check on the pull request turns green. Direct pushes to `main`, and pull requests merged without an approval, are undone automatically by the `main-guard` workflow.
- **No secrets in the code.** Every push is scanned by the `secret-scan` workflow. Keep keys in environment variables or an ignored `.env` file.
- **Set up your laptop once.** The git hooks catch both problems before anything leaves your laptop. See [Set up your laptop](https://github.com/chronos-space/.github/blob/main/CONTRIBUTING.md#set-up-your-laptop-once).
