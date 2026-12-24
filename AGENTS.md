# hagicode-vsc-extensions agent notes

## Root Configuration

Inherits all behavior from `/AGENTS.md` at the monorepo root. Local rules extend or override the root file for this repository.

## Project Context

VS Code extensions for HagiCode. One extension ships today: `extensions/hagicode`, which contributes the `hagicode.openDashboard` command. It opens the URL in the `hagicode.dashboardUrl` setting in the browser; the default is `http://localhost:36556`. The extension is a single `extension.js` with no runtime dependencies.

## Working Directory

Run commands from the repository root.

## Key Commands

```bash
scripts/install-local.sh              # package every extension and install it into local VS Code
scripts/install-local.sh hagicode     # one extension, by folder name
```

- `CODE_CMD` selects the VS Code command (default `code`). `VSCE_SPEC` selects the vsce package (default `@vscode/vsce@4.1.1`).
- Needs `npx` (the script says Node.js 22 or later).
- The script installs into the user's VS Code. Run it only when the user asks for a local install.
- Debugging: open the repository root in VS Code and press F5. The `Run HagiCode Extension` launch configuration in `.vscode/launch.json` opens an Extension Development Host. Run `HagiCode: Open Dashboard` from the Command Palette there.
- There is no test, lint or build script in the repository or in `extensions/hagicode/package.json`.

## Key Paths

- `extensions/<name>/`: one folder per extension. It holds `package.json`, `extension.js`, `README.md`, `LICENSE` and `images/icon.png`.
- `extensions/hagicode/package.json`: the manifest. `main` is `./extension.js`, `engines.vscode` is `^1.74.0`, `extensionKind` is `ui`, and `files` lists what goes into the `.vsix`.
- `extensions/hagicode/extension.js`: `activate` registers the command. `getDashboardUri` accepts only `http` and `https` URLs.
- `scripts/install-local.sh`: packages and installs extensions locally.
- `scripts/release-version.mjs`: stamps the Marketplace version into `extensions/hagicode/package.json` (`stable <vX.Y.Z>` or `preview <run>`).
- `.github/workflows/publish.yml`: publishes to the Visual Studio Marketplace.
- `.github/workflows/release-draft.yml`: drafts the next stable GitHub release.
- `.vscode/launch.json`: the debug configuration.

## Release

- The `version` in `extensions/hagicode/package.json` in git (`0.0.1`) is not the release version. CI stamps it with `scripts/release-version.mjs`.
- A push to `main` that touches `extensions/hagicode/**`, `scripts/release-version.mjs` or `publish.yml` publishes a pre-release. Its version is `X.Y.(1000+run)`, based on the latest reachable stable tag.
- A published, non-prerelease GitHub release `vX.Y.Z` publishes a stable version `X.Y.Z`.
- `release-draft.yml` only drafts the release. Publishing the draft is a manual step, and it creates the `vX.Y.Z` tag that starts `publish.yml`. The workflow never publishes a release itself.
- Both publish paths use `vsce` with `--oidc` (trusted publishing), so no Marketplace token is stored in the repository.
- Keep the file name `publish.yml`. The header comment says the Marketplace trusted-publishing policy depends on it.
- `publish.yml` runs Node.js 24; `release-draft.yml` sets up no Node.js. `VSCE_SPEC` is pinned in both the workflow and the local script.

## Conventions

- Each extension folder needs a `README.md` that covers the use case, installation, and how to run and debug it in VS Code. Add an `images/icon.png` of at least 128x128 px, and reference it from the `icon` field in `package.json`. The root `README.md` states these rules.
- Anything the extension needs at runtime must be listed in `files` in `package.json`, or it will not be in the `.vsix`.
- `*.vsix` is git-ignored. Do not commit packages.
- Keep `extension.js` as CommonJS (`require('vscode')`, `module.exports`), as it is now.
- Keep the dashboard URL check in `getDashboardUri`. Non-HTTP(S) values must still produce the error message.
- Feature requests and problem reports go to this repository's Issues, as the root `README.md` says.

## Git Workflow

- This repository uses the `local-hub-source` form (`metadata.workflow` in the MonoSpecs manifest). `origin` is the local NAS Gitea hub; `github` is the public GitHub repository.
- Commit on `main` and run `git push origin main`. Do not push to the `github` remote yourself, and do not force-push.
- `.gitea/workflows/sync-main.yml` fast-forwards GitHub's `main` to the hub's `main` on push and every 30 minutes. It fails instead of overwriting when GitHub's `main` has diverged, so do not commit only on GitHub.

## References

- `README.md`: repository overview and development steps.
- `extensions/hagicode/README.md`: the extension's own usage and install notes.
- `extensions/hagicode/package.json`: contributed command and configuration.
- `.github/workflows/publish.yml` and `release-draft.yml`: release rules.
