# Architecture

A single-page React application with no backend. Everything — library index,
artwork, playlists, job state, installed themes and visualizers, offline audio
— lives in the browser. Long-running work runs in a web worker pool, and the
app installs as an offline PWA.

The code is deliberately split so the domain layer can later run on a server.

```mermaid
flowchart TB
  UI["React UI<br/>components · pages · providers"]
  CORE["src/core<br/>transport-neutral domain API"]
  PORTS["src/core/ports<br/>provider slots"]
  PLATFORM["src/platform<br/>browser · tauri · server"]
  LIB["src/lib<br/>Dexie · taglib · sources · sync · themes · workers"]
  KERNEL["src/kernel<br/>artwork · contracts · metadata · repository"]

  UI -->|"commands and hooks"| CORE
  CORE -->|"ports and contracts only"| PORTS
  PLATFORM -.->|"registers at boot"| PORTS
  PORTS --> LIB
  CORE --> KERNEL
  LIB --> KERNEL
```

The rule that keeps this honest: **`src/core` may not import `src/lib`
implementations, browser globals, or RxJS.** It reaches the platform only
through the port getters in `src/core/ports`.

Canonical document:
[ARCHITECTURE.md](https://github.com/brandon-james-dev/web-media-manager/blob/master/ARCHITECTURE.md)

## Layers

### `src/core` — public domain API

One folder per Open Subsonic domain, each with a barrel, re-exported as a
namespace from `src/core/index.ts`:

| Namespace | Responsibility |
| --- | --- |
| `system` | ping, scan status, store init, `WMM_VERSION` / `WMM_BUILD_TIME` / `WMM_COMMIT_HASH` |
| `browsing` | album lists, album songs, music folders, genres, song lookup |
| `searching` | local search plus online lookup |
| `scanning` | folder add, library scan, clear library, playlist import |
| `media` | cover art and per-song artwork |
| `metadata` | tag read/write, rename, bulk tag reads |
| `playlists` | play queue, favorites, playlist read/write |
| `playback` | scrobble rule and tracker |
| `jobs` | job contract, progress aggregation, `IJobRunner` port |
| `features` | module registration |
| `format` | byte-size and duration formatters |
| `offline` | offline audio cache, download job, per-song predicates |
| `sources` | music-source strategy registry and config shapes |
| `sync` | device detection, sync service, prompt orchestrator |
| `themes` | install/apply/uninstall, trial, crash guard, widget kit |
| `visualizers` | plugin manager, manifest validation, analyser frame source |
| `ui` | now-playing UI state commands |
| `events` | re-export of `src/events` |

`src/core/contracts/` holds the ID3-aligned JSON view types (`Child`,
`AlbumID3`, `MusicFolder`), the `MusicSource` union, and the mappers that turn
tag data into a `Song`. `src/core/ports/` holds the portable interfaces.

### `src/kernel` — the bottom layer

The kernel imports nothing from `src` except itself, so every other layer can
depend on it without a cycle:

| Module | Responsibility |
| --- | --- |
| `artwork` | `ArtworkType`, `IPicture` |
| `contracts` | `IAudioProperties`, `IMetadata`, `IMetadataReader`, `IMetadataWriter`, `ITagData` |
| `metadata` | `Metadata`, `AUDIO_PROPERTY_KEYS`, `MetadataRating` |
| `repository` | `IRepository<T>`, `QueryOptions<T>`, `DataSourceResult<T>` |

`IMetadataStore` and `IMetadataWriteStrategy` name `Song`, so they live in
`src/core/ports` instead — the kernel may not depend on a model.

### `src/core/ports` — the platform seam

Each port is a provider slot with a getter and a setter:

```ts
setStoreProvider(provider); // getStore()      catalog: songs, albums, playlists
setSourcesProvider(provider); // getSourcesStore()
setMetadataReaderProvider(); // getMetadataReader()
setPlaylistStoreProvider(); // getPlaylistStore()
setPlaylistWriteProvider(); // getPlaylistWriteAdapter()
setPlayHistoryStoreProvider();
setVisualizerPluginStoreProvider();
setThemeStoreProvider();
setLyricsSettingsStoreProvider();
```

`src/lib/persistence/browser/*` supplies the browser bindings, registered once
at module scope in `src/App.tsx` before any provider or component can call into
core. A future Tauri or Hono server binding registers its own implementations
and core is unchanged.

```mermaid
sequenceDiagram
  autonumber
  participant Shell as App.tsx
  participant Platform as src/platform
  participant Ports as src/core/ports
  participant Lib as src/lib/persistence/browser
  participant Db as Dexie wmm.music

  Shell->>Platform: registerPlatformBindings()
  Platform->>Lib: build browser binding set
  Platform->>Ports: setStoreProvider, setThemeStoreProvider, …
  Note over Ports: slots filled, core can resolve them
  Shell->>Ports: getStore()
  Ports->>Lib: provider from the slot
  Lib->>Db: getWmmMusicDb()
  Db-->>Lib: opened, markDbOpened()
```

### `src/platform` — which implementation set is registered

The port slots are filled by one platform object, so the app shell names no
implementation:

```ts
registerPlatformBindings({ plugins, themes }); // browser set by default
registerPlatformBindings({ plugins, themes }, tauriBindings); // a desktop entry
```

`src/platform/browser.ts` is the only module that names the `registerBrowser*`
bindings. `src/architecture.test.ts` enforces both halves: the shell imports no
`@/lib`, and nothing outside the platform set names a `registerBrowser*`
binding (module manifests excepted, since a module registers its own).

### `src/lib` — implementations

| Folder | Contents |
| --- | --- |
| `persistence/` | `IRepository`, `MemoryStore`, `QueryOptions`, `dexie/`, `file/`, `browser/` |
| `metadata/` | taglib-wasm reader, write strategies, ID3v2.3 conversion, artwork extraction |
| `metadata-providers/` | online enrichment upstreams — pure `fetch`, server-reusable |
| `sources/` | one `IMusicSourceStrategy` per kind, plus `resync`, `config`, `source-ui.tsx` |
| `sync/` | device detectors, `SyncService`, per-device writers, USB/MTP transports |
| `themes/` | `componentModel/`, `parser/`, `validator/`, `issues/`, `ir/`, `pipeline/`, `render/`, `runtime/`, `testing/` |
| `visualizers/` | `ShaderHost` (WebGL), `CanvasHost` (ES module from a Blob URL), palette store, seeding |
| `background-jobs/` | `BackgroundService`, `BrowserJobRunner`, cancellation, persistence, resume |
| `keyboard-shortcuts/` | registry, `handleKey`, default bindings, platform modifier detection |
| `offline/` | IndexedDB audio cache and the download job |
| `secrets/` | `createEncryptedSecretStore` (AES-GCM, IndexedDB master key + localStorage envelope) |
| `lyrics/`, `lyrics-providers/` | LRC model, LRCLIB provider, result ranking |
| `waveform/` | peak extraction for the timed-lyrics editor |
| `tv/` | TV detection, spatial navigation, ordering |
| `ui/` | now-playing UI store |

### `src/events` — commands and events

One RxJS `Subject` carrying a discriminated `WmmMessage`. The taxonomy is the
closed registry of names (`wmm.<domain>.<action>`) with per-name payload types;
`invoke()` and `publish()` reject unknown names. See
[Events and Commands](Events-and-Commands).

### `src/providers` — React state

`SongProvider` (library queries), `PlaybackProvider` (Web Audio engine, queue),
`SyncProvider` (devices and sync queue), `VisualizerProvider` (plugin cache and
active plugin). They wrap the app below `ThemeProvider` and above the routes,
because the header reads playback state.

### `src/components` and `src/pages`

Feature components are one folder per concept with a barrel. `ui/` holds the
shadcn primitives (`base-nova` over `@base-ui/react`, lucide icons,
`class-variance-authority`). `theme-widgets/` holds the widgets a theme layout
can render.

`MainLayout` is the built-in shell. When a theme with layouts is active,
`builtinUi` goes false and `ThemedShellRoute` renders the theme instead, while
`/settings` always keeps host chrome.

## Request flow

A library query never touches Dexie directly. It goes through the domain API,
which resolves the store from a port slot:

```mermaid
sequenceDiagram
  autonumber
  participant View as SongTable
  participant Core as core.browsing
  participant Port as getStore()
  participant Store as CombinedMetadataStore
  participant Db as Dexie wmm.music

  View->>Core: getAlbumList2(query)
  Core->>Port: resolve store
  Port-->>Core: IMetadataStore
  Core->>Store: query(options)
  Store->>Db: fan out per source, merge by priority
  Db-->>Store: rows
  Store-->>Core: DataSourceResult
  Core-->>View: mapped contracts
```

The same shape holds for metadata writes, playlists and themes: the caller
names a command, core resolves a port, and only the binding knows which
platform it is on.

## Where a change belongs

| Change | Location |
| --- | --- |
| New library query or domain operation | `src/core/<domain>/`, exposed through its barrel |
| New storage table | `WmmMusicDb.ts` + a `Dexie*Store` class + a port in `src/core/ports` |
| New user-triggerable action | name it in `src/events/taxonomy.ts`, handle it in a provider, bind it in `registerDefaultShortcuts` if it needs a key |
| New source kind | a class in `src/lib/sources/`, registered in both strategy lists, UI in `source-ui.tsx` |
| New long-running operation | a `run*` body in `src/workers/shared/`, dispatched through the pool |
| New screen | `src/pages/`, a route in `App.tsx`, a path in `NAVIGATE_PATHS` |
| New theme widget | `src/components/theme-widgets/<area>/<Name>/` with a `definition.ts` using `defineWidget` |
| New user-facing string | `src/i18n/resources.ts` + `en-US.ts`, then `npm run i18n:sync` |
| New UI primitive | `src/components/ui/`, shadcn `base-nova` conventions |
| Missing-artwork placeholder | `NoArtworkDisc` in `src/components/ui/no-artwork-disc.tsx` |

## Background jobs and workers

`WorkerPool` owns `metadata.worker.ts` instances; `BrowserWorkerAdapter`
rejects a job on `worker.onerror` instead of hanging. Job bodies live in
`src/workers/shared/` (`runBulkImport`, `runBulkEdit`, `runArtworkProcess`,
`runDeviceSync`, `runDeviceRemove`, `runSourceRemove`, `runOfflineDownload`).
`BackgroundService` tracks lifecycle, publishes progress to the bus, and
persists state so `resumeInterruptedJobs()` can restore what a previous session
left unfinished.

## Music sources

One class per source kind implementing `IMusicSourceStrategy`: `add`, `sync`,
`removeSource`, `updateSource?`, `collectSongs`, `resolvePictureBytes`,
`getSecret?`, plus declarative `configFields`, `requiresConfig`, `isAvailable`
and capability flags. Two registries in `src/lib/sources/index.ts`:

- `musicSourceStrategies` — user-addable kinds (local folder, Subsonic).
- `allMusicSourceStrategies` — every kind including sync devices, used for
  dispatch by `kind`.

Strategies are `.ts`, UI-free and worker-safe; per-kind icons and badges live
in `source-ui.tsx`. Config and credentials are resolved on the main thread and
threaded into job payloads, because workers cannot read IndexedDB secrets.

A plugin source is a third kind, `kind: "plugin"`: `PluginSourceStrategy` reads
a declarative descriptor from an installed source plugin, so the host issues
the listing request and streams the bytes without running plugin code. Plugin
sources are read-only and resolve through `pluginSourceRegistry` rather than
the built-in registries.

The bulk import does real set logic: upsert collected songs, delete library
songs for that `sourceId` that were no longer collected, then save — in that
order. Startup resync is silent; user-initiated work is loud.

## Build, PWA and deploy

`vite.config.ts` injects the version, build timestamp and 7-character commit
hash as defines, sets the base path per mode, and configures the PWA
(`registerType: "prompt"`, precached shell, network-first runtime cache for
`/subsonic` and `/art/`). The service worker is disabled in dev.

`__APP_VERSION__`, `__APP_BUILD_TIME__` and `__APP_COMMIT_HASH__` are declared
in `src/global.d.ts` and injected by `vite.config.ts`. `vitest.config.ts` must
define them too or tests fail to resolve. Read them through `system.WMM_*` in
`@/core`, not the globals.

## Layering

`src/index.css` defines the z-index scale as `@theme` tokens, which Tailwind
maps to `z-*` utilities:

| Utility | Value | Role |
| --- | --- | --- |
| `z-sticky` | 10 | sticky headers inside a scroll container |
| `z-raised` | 20 | in-panel overlays, sheet backdrops |
| `z-sheet` | 30 | non-modal sheets (album detail) |
| `z-chrome-row` | 40 | in-flow player controls and bottom nav |
| `z-overlay` | 100 | now playing, album fullscreen, themed overlay |
| `z-chrome` | 110 | floating player bar, host settings button |
| `z-modal` | 200 | dialogs and drawers, with their backdrops |
| `z-popover` | 300 | popover, menu, select, tooltip |
| `z-toast` | 400 | toasts |

Pick the layer by role, not by what a surface must beat. The album detail sheet
is `modal={false}` and offsets itself above the player bar with
`bottom-(--sheet-offset,9.5rem)`, so it deliberately sits below `z-chrome-row`
and `z-chrome`; raising it to the modal layer puts it over the nav and player
bar. In-component stacking (coverflow depth, slider thumbs, gradient overlays)
stays local and does not use these tokens.
