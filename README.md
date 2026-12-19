# Bewahra Gate

Gate assesses the change risk of every pull request and reports its findings on the pull request, with the evidence behind them and a recommended next action.

This repository is where you get it: the Gate action for GitHub Actions, and downloads of the `bewahra` command-line tool.

> Releases numbered `0.x` are unstable: behaviour, inputs and output may change from one to the next. `1.0.0` will be the first stable release.

## Add Gate to a repository

Run `bewahra init` in the repository. It writes the Gate workflow to `.github/workflows/bewahra.yml`.

To add the workflow by hand, copy [`templates/github-actions/bewahra-gate.yml`](templates/github-actions/bewahra-gate.yml) into `.github/workflows/` in your repository.

The workflow runs Gate on pull requests into `main` and on pushes to `main`. It asks for three permissions:

| Permission | Why Gate needs it |
| --- | --- |
| `contents: read` | To read the repository and its history. |
| `id-token: write` | To identify the run to Bewahra with GitHub's workflow identity. You do not store a secret. |
| `issues: write` | To post its findings as a comment on the pull request. |

## Choose a version

```yaml
- uses: bewahra/gate@v0
```

`v0` follows the newest `0.x` release, so the workflow picks up each new release without being edited. While releases are unstable, that includes changes in behaviour.

To stay on one release, use its version tag instead, for example `bewahra/gate@v0.1.0`. The [releases page](https://github.com/bewahra/gate/releases) lists every version. A version tag always runs the Gate binary of that same version.

A release marked *Pre-release* is a release candidate. `v0` never points at one, and does not exist until the first `0.x` release is published; to try a release candidate, use its own tag.

## Install the command-line tool

Each release has installers for the `bewahra` command-line tool, with the command to run them in its release notes:

- a shell installer for Linux and macOS;
- a PowerShell installer for Windows.

Archives are also attached for Linux, macOS and Windows, on x86-64 and ARM64, if you prefer to install by hand.

## Check a download

Every archive has a SHA-256 checksum beside it, and `sha256.sum` lists them all. The installers check the archive they download before installing anything. To check an archive yourself, compare its SHA-256 digest with the published one.

## Licensing

| What | Terms |
| --- | --- |
| The `bewahra` command-line tool, the workflow template and this README | Apache License 2.0: [`LICENSE`](LICENSE) and [`NOTICE`](NOTICE) |
| The Gate action (`action.yml`) and the `bewahra-gate` binary | All rights reserved: [`LICENSE-RESERVED`](LICENSE-RESERVED) |

Each release archive contains the terms that apply to the binary inside it.

## Help

Write to [support@bewahra.dev](mailto:support@bewahra.dev).
