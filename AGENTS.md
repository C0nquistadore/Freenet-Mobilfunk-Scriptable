# AGENTS.md

## What this is

iOS [Scriptable](https://scriptable.app/) widgets and scripts for freenet Mobilfunk (German mobile carrier). Code runs inside the Scriptable iOS app, not as a standalone project.

## Structure

- `widgets/` — Widget scripts (symlinked into iCloud via `scriptable.sh import`)
- `sources/` — Other scripts + live debug output (**gitignored**, symlinked to iCloud Documents)
- `modules/` — Scriptable modules (currently empty)
- `index.d.ts` — Vendored Scriptable type definitions (fetched from upstream, not npm)
- `scriptable.sh` — Helper for managing iCloud symlinks

## Key quirks

- `sources/` is gitignored and contains live session data (`session.json`), debug logs (`output.log`, `last-*.json`). Never commit anything from it.
- Scripts persist OAuth sessions in iCloud-backed `FileManager`. File writes must delete-then-write (iOS does not overwrite files — see `replaceFileContents`).
- Top-of-file flags `debug` and `logToFile` control runtime behavior. `debug: true` throws raw errors; `debug: false` shows user-friendly widget errors.
- `index.d.ts` is vendored — update with `./scriptable.sh upgradeTypes`.

## Run scripts

Use the VS Code task (Cmd+B) which runs: `open 'scriptable:///run/${fileBasenameNoExtension}'`. This launches the script in the Scriptable macOS app on this machine.

Alternatively, open and run scripts directly in the Scriptable macOS app.

`./scriptable.sh list` to see scripts in iCloud, `./scriptable.sh import <name>` to symlink a script into `widgets/`.

## Syncing widgets/ to sources/

When you change a widget in `widgets/`, the same logical changes must also be applied to the matching file in `sources/` (e.g. `widgets/freenet Mobilfunk.js` → `sources/freenet Mobilfunk.js`). However, **do not wholesale replace** the sources file — the live version in `sources/` may have user-specific values (e.g. `debug = true`, different `clientId`/`clientSecret`). Diff the two files and surgically apply only the changed logic.

## Editing guidelines

- Scriptable runs in a JavaScript runtime with no bundler. All code in a `.js` file must be self-contained.
- Match existing code style: `2-space indent`, `camelCase`, single quotes, no semicolons.
- The `///<reference path='../index.d.ts' />` directive at the top enables IntelliSense — keep it in files that need type checking.
