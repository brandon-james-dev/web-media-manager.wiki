# Persistence

`WmmMusicDb` (Dexie, database `wmm.music`) declares one table per repository.
App-wide tables live in `CORE_TABLES`; a module adds its own by declaring
`tables` in its manifest, which `registerAppModules()` merges into
`version(1).stores({...})`.

## Tables

```mermaid
flowchart LR
  subgraph CORE["CORE_TABLES — app-owned"]
    direction TB
    A["sources · songs · songArtwork · playlists"]
    B["jobs · playHistory · songAnalysis"]
    C["plugins · pluginFiles · pluginSettings"]
    D["offlineAudio · hiddenTracks"]
    E["themes · themeFiles · themeSettings"]
    F["appSettings"]
  end

  subgraph MOD["module tables — manifest tables field"]
    G["none declared today"]
  end

  CORE --> V1["version(1).stores({ ...CORE_TABLES, ...moduleTables })"]
  MOD --> V1
  V1 --> DB["wmm.music"]
```

A module table name that collides with a core table keeps the core spec.

## Schema versioning

The schema is **version 1 and edited in place** — the app is unreleased, so
there are no upgrade steps. Changing a store definition requires deleting the
`wmm.music` database in the browser so it is recreated at the new shape.

Start versioning once the app ships.

## Query surface

`IRepository` + `QueryOptions` give every store the same query surface
(sorting, selectors, `compareDiscThenTrack`). `MemoryStore` is the in-memory
implementation used by tests. `CombinedMetadataStore` fans a query across
sources and merges by source priority.

## Preferences

Small preferences (volume, active visualizer, language, hidden-song flags,
seeded-example flags) live in `localStorage` behind
`src/lib/persistence/browser/safeStorage.ts`. Safari private mode throws on
`localStorage`, so all access goes through that guard.

## Secrets

Credentials never enter the application database. They are stored separately
under the `wmm.secrets.<namespace>` naming convention:
`lib/secrets/encryptedSecretStore.ts` gives each source kind its own namespace
(AES-GCM, IndexedDB master key + localStorage envelope). Secrets are deleted
with the source and on Clear DB.

## Bootstrap order

`registerAppModules()` must run before `registerBrowserStoreProvider()` and
before `ensureFavorites`, `resumeInterruptedJobs` and `initializePlugins`,
because those reach `getStore()` → `getMetadataStore()` → `getWmmMusicDb()`,
which opens Dexie and calls `markDbOpened()`. A later `registerDbTables()`
throws. `src/bootstrapOrder.test.ts` pins the order.

```mermaid
sequenceDiagram
  autonumber
  participant Boot as App.tsx
  participant Mods as registerAppModules()
  participant Ports as src/core/ports
  participant Db as Dexie wmm.music
  participant Jobs as resumeInterruptedJobs()
  participant Plug as initializePlugins()

  Boot->>Mods: register modules
  Mods->>Db: registerDbTables() before open
  Boot->>Ports: registerBrowserStoreProvider()
  Ports->>Db: getWmmMusicDb() → markDbOpened()
  Boot->>Jobs: resume interrupted jobs
  Boot->>Plug: initialize plugins
  Note over Mods,Db: a late registerDbTables() throws
```

See also: [Architecture](Architecture) · [Modules](Modules)
