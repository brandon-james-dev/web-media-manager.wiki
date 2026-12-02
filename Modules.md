# Modules

A feature lives in one vertical slice under `src/modules/<id>/`. The slice
mirrors the `src` root, so a developer moving into a module finds the same
places to put code they already know.

A module's `index.ts` is its only public API: outside code imports
`@/modules/<id>` and nothing deeper.

```mermaid
flowchart LR
  OUT["outside code"] -->|"@/modules/{id}"| IDX

  subgraph M["src/modules/{id}/"]
    direction TB
    IDX["index.ts<br/>only public API"]
    CORE["core/{method}.ts<br/>command + implementation"]
    LIB["lib/<br/>platform bindings only"]
    COMP["components/"]
    HOOKS["hooks/"]
    I18N["i18n/"]
    EV["events/"]
    WK["workers/"]
  end

  IDX --> CORE
  CORE --> LIB
  COMP --> CORE
  HOOKS --> CORE
  WK --> LIB
```

`lib` never appears in the barrel. A lib-only module exposes a curated
`core/index.ts` facade instead, and `modules.test.ts` fails a core file that
only re-exports lib.

## The boot list

`src/modules/registry.ts` holds `APP_MODULES`, the boot list. Commenting out an
entry drops that feature for the run — no code deletion, no build flag, no
runtime toggle to reset.

```ts
export const APP_MODULES: readonly Manifest[] = [
  manifests.lyricsModule,
  manifests.metadataProvidersModule,
  manifests.offlineModule,
  manifests.pluginsModule,
  manifests.syncModule,
  manifests.themesModule,
  manifests.visualizersModule,
];
```

The array reads its manifests from the `src/modules/manifests.ts` namespace, so
a commented-out line leaves no unused import behind.

```mermaid
flowchart TB
  MAN["src/modules/manifests.ts"] --> REG["APP_MODULES<br/>src/modules/registry.ts"]
  REG --> RAM["registerAppModules()"]
  RAM --> T["registerDbTables()<br/>module tables into Dexie v1"]
  RAM --> W["registerWorkerStrategies()<br/>job bodies"]
  RAM --> R["module register()<br/>port factories"]
  T --> DB["getWmmMusicDb()"]
  W --> POOL["WorkerPool"]
```

Current modules: `lyrics`, `metadata-providers`, `offline`, `plugins`, `sync`,
`themes`, `visualizers`.

## Adding a module

Scaffold it first:

```bash
npm run new:module podcasts                      # module.ts, index.ts, both registry lines
npm run new:module podcasts core,components      # also create and declare folders
npm run new:module -- podcasts --plan            # print the plan, write nothing
```

The script refuses an id that already exists, rejects a folder a module may not
own, and writes only what the boundary tests require, so the result passes
`npx tsc -b && npm test && npm run lint` immediately.

The steps below are what it writes, and what to do by hand when a module needs
more.

### 1. Create the folder

`src/modules/<id>/`, using only folders that exist at the root of `src`:
`assets`, `components`, `core`, `dto`, `events`, `hooks`, `i18n`, `kernel`,
`layout`, `lib`, `models`, `pages`, `providers`, `styles`, `workers`.

A folder you create but do not declare fails the boundary test, and a name
outside that list fails `defineModule` at load.

### 2. Declare it

```ts
import { defineModule } from "@/modules/defineModule";

export const podcastsModule = defineModule({
  id: "podcasts",
  folders: ["components", "core", "hooks", "i18n", "lib"],
});
```

Optional fields:

| Field | Use when | Example |
| --- | --- | --- |
| `tables` | it adds Dexie tables | `[{ name: "podcastEpisodes", schema: "songId, publishedAt" }]` |
| `workers` | it owns job bodies | `syncModule` — `{ "Device Sync": { run, resume: fromCheckpoint } }` |
| `register` | it binds ports at boot | `syncModule` — `setSyncServiceFactory(...)` |

### 3. Add the public API

`src/modules/<id>/index.ts`. `lib` must not appear here. A lib-only module gets
a curated `core/index.ts` facade and does `export * from "./core"`; list the
specific names, because a wholesale `export * from "../lib"` fails the curated
surface test.

Give each public method its own `core/<method>.ts` holding the implementation,
so browsing `core/` finds both the command and its code without opening `lib/`.
`lib/` keeps only the platform bindings (Dexie stores, worker bodies,
detectors). `modules.test.ts` fails a core file that only re-exports lib.

### 4. Add i18n, only if the module owns a namespace

`src/modules/<id>/i18n/` with `resources.ts`, `en-US.ts`, `es-MX.csv` and
`index.ts`. Then add three spreads in `src/i18n/moduleResources.ts`
(`MODULE_RESOURCE_DESCRIPTORS`, `MODULE_EN_US_TEXT`, `MODULE_I18N_NAMESPACES`)
and run `npm run i18n:sync`.

Module i18n files must import descriptors relatively
(`../../../i18n/resources/descriptors`) because the sync script runs through
jiti, which does not resolve `@/`.

### 5. Add events, only if it has commands or events

`src/modules/<id>/events/index.ts` exporting `<ID>_COMMANDS` / `<ID>_EVENTS`
as `as const`, then spread them in `src/modules/taxonomy.ts`. The name unions
and payload maps derive automatically.

### 6. Register it

Export the manifest from `src/modules/manifests.ts` and add one line to
`APP_MODULES` in `src/modules/registry.ts`.

### 7. Verify

```bash
npx tsc -b && npm test && npm run lint && npm run build
```

`src/modules/modules.test.ts` and `src/architecture.test.ts` catch undeclared
folders, a missing `index.ts`, cross-module deep imports, `lib` in a barrel,
wholesale lib re-exports and folder cycles.

## Two things not to do

**Infrastructure is not a module.** `persistence`, `sources` and `metadata`
stay in `src/lib`, because sources and metadata are core to the application and
the kernel sits around those boundaries. A module depends on them; they never
depend on a module.

**`registerAppModules()` must stay at the top of bootstrap.** It runs before
`registerBrowserStoreProvider()` and before `ensureFavorites`,
`resumeInterruptedJobs` and `initializePlugins`, because those reach
`getStore()` → `getMetadataStore()` → `getWmmMusicDb()`, which opens Dexie and
calls `markDbOpened()`. A later `registerDbTables()` throws.
`src/bootstrapOrder.test.ts` pins the order.

## Ports

A port lives in `src/core/ports` when core or several modules use it, and in
`modules/<id>/core/ports/` when only that module does. A barrel export does not
exempt a single-module port: `modules.test.ts` attributes imports from the
`@/core/ports` barrel to the port that exports the symbol, so reaching a
private port through the barrel still fails.

Ports that exist to keep core from importing a module (`syncService`,
`tagWriter`) must stay in core — moving them into the module recreates the
cycle they break.

## Worker jobs

A module contributes its worker job bodies through `workers` on the manifest,
mapping a job type to a `WorkerStrategy` (`run` + `resume`).
`registerAppModules()` merges them through `registerWorkerStrategies` in
`src/core/jobs`, so a module owns its job without editing
`workers/shared/workerStrategies.ts`:

```ts
export const syncModule = defineModule({
  id: "sync",
  folders: ["components", "core", "hooks", "lib", "providers", "workers"],
  workers: {
    "Device Sync": { run: runDeviceSync, resume: fromCheckpoint },
    "Device Remove": { run: runDeviceRemove, resume: fromCheckpoint },
  },
  register: () => setSyncServiceFactory(() => new SyncService()),
});
```

`workerStrategies` is a proxy over the core table plus the registered entries,
so a module registered during bootstrap is visible to jobs enqueued afterwards.
