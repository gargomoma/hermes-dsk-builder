# hermes-dsk-builder

Builds unsigned, **portable** Hermes Desktop clients from
[`NousResearch/hermes-agent`](https://github.com/NousResearch/hermes-agent) and
publishes them as GitHub Releases in **this** repository.

This is a desktop-client builder, not the full-stack release pipeline:

- **Windows x64** — portable ZIP (`HermesLight-portable-win32-x64-<sha>.zip`)
- **Linux x64** — AppImage + `tar.gz` (glibc 2.35+: Ubuntu 22.04 / Debian 12+)
- **Linux arm64** — AppImage + `tar.gz` (glibc 2.39+: Ubuntu 24.04 / Debian 13+)
- `SHA256SUMS` for every asset

The default build is **Hermes Light**: the remote-only desktop shell with no
bundled Python or agent runtime. Connect it to a `hermes serve` backend you host.

## Run it

Actions → **Hermes portable desktop** → **Run workflow**.

Or from the command line:

```sh
gh workflow run desktop-portable.yml \
  --repo gargomoma/hermes-dsk-builder \
  -f source_ref=main
```

### Inputs

| Input | Default | Meaning |
|---|---|---|
| `source_repository` | `NousResearch/hermes-agent` | Repository to build. Set this to your fork to ship your own changes. |
| `source_ref` | `main` | Branch, tag, or full commit SHA. |
| `variant` | `light` | `light` = remote-only Hermes Light; `default` = the normal Hermes identity (still no bundled runtime). |

## What happens

1. **Resolve** turns `source_ref` into one exact commit and reads the Node/pnpm
   pins from `pm/lock.json`.
2. **build-windows** checks out that exact commit, builds the desktop app, packages
   the unpacked app, zips it, and verifies the install stamp.
3. **build-linux** runs once per architecture. Each arch uses its matching
   userland so the AppImage keeps that arch's glibc floor, then verifies the stamp,
   audits glibc, and extracts the AppImage to prove it contains `AppRun`.
4. **publish** downloads every artifact and creates **one** release with all of
   them, plus `SHA256SUMS`.

The release title and notes show the source repository, ref, full commit, commit
date, and commit subject. Building `main` shows the exact commit that was built.
Re-running the same commit updates the existing release instead of creating a
duplicate.

Example tag: `portable-light-main-730cec4`.

## Requirements

- **Repository permissions:** Settings → Actions → General → Workflow permissions
  → **Read and write permissions** (the publish job creates the release).
- **Linux arm64:** `ubuntu-24.04-arm` runners must be available to the repository.
- **Network:** the build downloads Electron, pnpm, and electron-builder's packaging
  tools.
- **No local Hermes install is needed.** The workflow builds from the source
  checkout and produces a client that connects to a remote backend.

## Using the artifacts

Windows:

```text
Extract HermesLight-portable-win32-x64-<sha>.zip
Run "Hermes Light.exe"
Choose "Connect to existing Hermes"
Enter your hermes serve URL
```

Linux x64 / arm64:

```sh
chmod +x HermesLight-<sha>-linux-<arch>.AppImage
./HermesLight-<sha>-linux-<arch>.AppImage
```

If FUSE is unavailable:

```sh
./HermesLight-<sha>-linux-<arch>.AppImage --appimage-extract-and-run
```

Or extract the matching `tar.gz` and run the binary inside it.

The backend must be running as `hermes serve` on the host you connect to, for
example:

```sh
hermes serve --host 0.0.0.0 --port 9119
```

## Caveats

- **Unsigned.** Windows SmartScreen may warn about an unknown publisher; users
  can choose to run it anyway.
- **Portable means no installer**, not no state. Hermes writes to
  `%LOCALAPPDATA%\hermes` / `~/.hermes` unless `HERMES_HOME` is set.
- **Windows is x64 only.** Linux is x64 + arm64.
- **The release tag lives in this repository.** The notes link to the exact
  upstream commit; the tag itself points at this repository's default branch.
- **Linux sandbox note:** on distributions that restrict unprivileged user
  namespaces, an AppImage may need `--no-sandbox` (weaker security) or the
  `tar.gz` fallback.
