# AGENT INSTALL — dsh-custom-background 1.1.2（DSH 0.2.2-rc.5）

This folder is the **no-EXE** distribution: no installer binary, no build tooling. It is meant
to be dropped into the workspace and installed by an agent (Claude / Codex / DSH itself) that
has shell access. It is already adapted to DSH `0.2.2-rc.5` — see `ADAPTED.md` for what that
means; nothing needs to be built or transpiled (`client.js` is the file the host serves as-is).

## Package contents

| File | Role |
|---|---|
| `client.js` | the whole web half (2,227 lines) — served by `dsh-client-modules` via `exports["./client"]` |
| `index.js` | host half: `export const name = 'custom-background'; export const inject = []; export function apply() {}` |
| `icon.png` | plugin-page icon, declared by `package.json.icon` (relative path, must stay inside the package, SVG/PNG/JPEG/WebP ≤ 256 KiB) |
| `package.json` | `name` (`@local/dsh-custom-background_by_nagisa`), `version`, `exports["./client"]`, `dsh.bundle.patch`, `dsh.client` |
| `cordis.patch.yml` | the bundle patch that inserts the `custom-background` row |
| `install.ps1` / `uninstall.ps1` | junction + profile `package.json` bookkeeping (no `pnpm install`) |
| `locale/en.json`, `locale/zh.json` | plugin-page display title (`dsh-custom-background`) and Chinese description; `meta.detail` picks the detail document |
| `README.md` / `README.zh.md` | English / Chinese user docs (the plugin detail page picks one by UI language) |
| `ADAPTED.md` | adaptation record |
| `SHA256SUMS.txt` | checksums of every file above |

> After an install, `client.js` no longer matches its checksum by exactly the two bytes of the
> baked `INSTALLED_LANG` marker (`'zh'` vs `'auto'`) — that is the only expected difference.
> The plugin page shows `dsh-custom-background` with a Chinese description because of
> `locale/en.json` + `locale/zh.json`; the detail page shows `README.zh.md` for a Chinese UI and
> `README.md` otherwise.

## What the agent must do

1. Locate the DSH profile directory:

   ```
   %USERPROFILE%\.dsh\profiles\desktop
   ```

   If the user has a non-default profile, ask which one.

2. Run the bundled installer from this folder:

   ```powershell
   powershell -NoProfile -ExecutionPolicy Bypass -File .\install.ps1
   ```

   Optional switches:

   | Switch | Meaning |
   |---|---|
   | `-Profile <name>` | profile id, default `desktop` |
   | `-Lang <code>` | bake the default UI language: `auto`, `zh`, `zh-Hant`, `en`, `ja`, `ko`, `es`, `fr`, `de`, `ru`, `pt` |
   | `-Target <path>` | copy the plugin there first, then link that copy |

3. Ask the user to **restart DeepSeek Harness**. The client bundle is read from disk on every
   request, so a page reload (`Ctrl+R`) usually picks up a new `client.js`; a restart is the
   guaranteed path, and is required the first time the profile `package.json` changes.

## Optional: verify the package before touching the profile

```powershell
node -e "const p=require('./package.json'),fs=require('fs');const m=fs.readFileSync('client.js','utf8').match(/id:\s*'([^']+)'/);console.log('name',p.name,'version',p.version,'client',p.exports['./client'],fs.existsSync(p.exports['./client']),'bundle',p.dsh.client.platform,'bundleId',m&&m[1])"
```

`name` must equal `bundleId` — that is the one invariant the loader enforces (a mismatch shows
up as `entry did not activate … import failed`). `client true` means the file the host will
serve actually exists.

4. Verify after restart: **Settings › General › Background** should show
   `背景`.

## What the script changes (be ready to explain or undo it)

- writes `link:<this folder>` into `<profile>/package.json` → `dependencies`
- adds `@local/dsh-custom-background_by_nagisa` to `<profile>/package.json` → `dsh.profile.bundles`
- backs that file up to `package.json.bak` first, writes **without a BOM**, and restores the
  backup automatically if the result does not parse
- creates a junction `<profile>/node_modules/@local/dsh-custom-background_by_nagisa`
  pointing at this folder
- does **not** run `pnpm install` — that deliberately avoids touching other plugins' versions

## Undo

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\uninstall.ps1
```

then delete the folder. `uninstall.ps1` removes both the dependency entry and the bundle
entry, restoring `package.json.bak` first if anything looks wrong.

## Troubleshooting for the agent

| Symptom | Cause | Fix |
|---|---|---|
| Shell shows `Unexpected token '﻿'` on startup | `package.json` was written with a UTF-8 BOM | rewrite it without a BOM: `[System.IO.File]::WriteAllText($p, ([System.IO.File]::ReadAllText($p)).TrimStart([char]0xFEFF), (New-Object System.Text.UTF8Encoding($false)))` |
| `entry did not activate … import failed` | the client bundle's `id` does not match the package name | check the first line of `client.js`: `id: '@local/dsh-custom-background_by_nagisa'` |
| Plugin not visible after install | DSH was not restarted | restart the app |

## Do not

- do not run `pnpm install` in the profile to "fix" things — resolve the actual error instead;
- do not copy this folder into the profile's `node_modules` by hand; use the junction the
  script creates;
- do not rename `package.json`'s `name` or `client.js`'s `id` independently — they must match.

## Troubleshooting the setup exe

The windowed setup reports the last failure reason inline and always writes a transcript.

| exit | meaning | what to do |
|---|---|---|
| `0` | installed | restart DSH, then Settings › General › Background |
| `1` | an exception escaped (the log names the stage: `target`/`extract`/`language`/`patch`/`link`) | read `log :` line |
| `2` | files copied, but the profile under `%USERPROFILE%\.dsh` is not writable — Windows started the exe at low integrity because it sits in a sandboxed folder (the DSH workspace is one) | move the exe to Desktop or Downloads and run it again; it reuses the copied files |
| `3` | the chosen install folder cannot be created or written | pick Desktop, Downloads, or a drive root |
| `4` | the exe itself is running at low integrity (it was started from a sandboxed folder such as the DSH workspace), so it refuses before touching anything | copy the exe to Desktop or Downloads and run it there |

Transcript location: `%LOCALAPPDATA%\dsh-custom-background-setup\setup-<yyyyMMdd-HHmmss>.log`
(silent mode prints the path as `log     : …`; `/log <file>` adds a second copy).
