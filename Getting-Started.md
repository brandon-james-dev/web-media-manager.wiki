# Getting Started

## Requirements

- Node 26 or newer (`.nvmrc` pins it)
- A Chromium-based browser for the File System Access API and WebUSB features;
  the app itself runs in any modern browser, with those features gated off
  where the API is missing

## Install and run

```bash
npm install
npm run dev
```

The dev server runs with the PWA service worker disabled, so a reload always
picks up the current source.

## Commands

| Command | Does |
| --- | --- |
| `npm run dev` | Vite dev server, service worker off |
| `npm run build` | `tsc -b && vp build` — the gate that matters |
| `npm run build:github` | same, with base path `/web-media-manager/` |
| `npm run lint` | `vp lint` (oxlint); zero warnings expected |
| `npx vp fmt` | format with oxc's Oxfmt |
| `npx vp check` | format + lint + type checks in one pass |
| `npx tsc -b` | typecheck only, project references |
| `npm test` | `vitest run`, node environment |
| `npm run i18n:sync` | regenerate locale CSVs from the resource registry |
| `npm run new:module` | scaffold a module slice |
| `npm run build:plugins` | pack `examples/visualizers` into `public/plugins` |
| `npm run build:themes` | pack `examples/themes` into `public/themes` |

`npm run build` runs `tsc -b` first, so a type error fails before Vite starts.

Run a single test file:

```bash
npx vitest run src/core/contracts/combine.test.ts
```

## Safe mode

A broken or half-installed theme can always be bypassed:

```text
http://localhost:5173/?theme=default
```

That starts the built-in UI and ignores the active theme. Settings stays
reachable in every mode, so a theme can also be uninstalled from there.

## Debugging in VS Code

`F5` starts the Vite dev server, launches Edge and attaches the debugger.

`.vscode/launch.json`:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Debug Vite App",
      "type": "msedge",
      "request": "launch",
      "url": "http://localhost:5173",
      "webRoot": "${workspaceFolder}",
      "preLaunchTask": "vite",
      "postDebugTask": "terminate all tasks"
    }
  ]
}
```

`.vscode/tasks.json`:

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "vite",
      "type": "npm",
      "script": "dev",
      "isBackground": true,
      "problemMatcher": {
        "owner": "vite",
        "pattern": { "regexp": "." },
        "background": {
          "activeOnStart": true,
          "beginsPattern": ".",
          "endsPattern": "ready in"
        }
      }
    },
    {
      "label": "terminate all tasks",
      "type": "shell",
      "command": "${command:workbench.action.tasks.terminate}",
      "args": ["vite"]
    }
  ]
}
```

## Resetting local state

The Dexie database is `wmm.music`, currently at schema version 1 and edited in
place. There are no upgrade steps yet, so after a schema change you must delete
the database in the browser (Application → IndexedDB → `wmm.music`) and let it
be recreated at the new shape.

Credentials are not in that database. They live under the
`wmm.secrets.<namespace>` naming convention and are removed with their source
and on Clear DB.

## Deploy

`.github/workflows/deploy.yml` runs on pushes to `master` that touch `src/`,
`public/`, `package.json`, `package-lock.json`, `vite.config.ts` or
`index.html`: install, `npm run build:github`, then `npm run deploy`
(`gh-pages`).

```mermaid
flowchart LR
  PUSH["push to master"] --> FILTER{"touched src, public,<br/>package files, vite.config, index.html"}
  FILTER -->|no| SKIP["workflow skipped"]
  FILTER -->|yes| INSTALL["npm ci"]
  INSTALL --> BUILD["npm run build:github<br/>base /web-media-manager/"]
  BUILD --> DEPLOY["npm run deploy<br/>gh-pages"]
  DEPLOY --> PAGES["GitHub Pages"]
```

See also: [Architecture](Architecture) · [Contributing](Contributing)
