# Plugins

A plugin is a ZIP containing `manifest.json` at its root. Nothing else is
required: a declarative plugin ships a manifest and no code.

The normative specification lives in the repository:

[docs/plugins/](https://github.com/brandon-james-dev/web-media-manager/tree/master/docs/plugins)

## The contract in one page

- `manifest.json` is the single source of truth. The host lists, validates,
  loads and configures a plugin from it and never guesses from file names.
  Unknown fields are ignored, so an older app can install a newer manifest.
- Two shapes of plugin:
  - **Executable** (`kind: "visualizer"`) names a `runtime` and an `entry`
    file, and the host mounts that code.
  - **Declarative** (`kind: "lyrics"`, `kind: "source"`, `kind: "metadata"`)
    names no runtime and no entry. It describes what it contributes through a
    `provider` descriptor, and the host drives the requests itself. An
    installed declarative plugin never runs third-party code.
- One install, validate, store and remove pipeline serves every kind. The
  manager filters by `kind` for display; storage is shared.
- A plugin can never shadow a built-in provider id. The registry refuses the
  duplicate and the built-in keeps answering.
- The user can always get back to a working app: removing a plugin unregisters
  its providers, and a failed refresh leaves the built-in providers registered.

## Install pipeline

```mermaid
flowchart TB
  ZIP["plugin ZIP"] --> MAN["manifest.json"]
  MAN --> VAL["validateManifest<br/>issue codes"]
  VAL -->|"invalid"| ISSUE["install refused"]
  VAL -->|"valid"| STORE["Dexie plugins + pluginFiles"]
  STORE --> KIND{"kind"}
  KIND -->|visualizer| RT["createRuntimeHost<br/>ShaderHost · CanvasHost"]
  KIND -->|lyrics| LY["PluginLyricsService"]
  KIND -->|source| SR["PluginSourceStrategy"]
  KIND -->|metadata| MD["PluginMetadataService"]
  RT --> RUN["host mounts the entry"]
  LY --> REG["provider registry"]
  SR --> REG
  MD --> REG
  REG -->|"id already built in"| REFUSE["duplicate refused"]
```

## Kinds

| `kind` | Executable | Contributes | Host |
| --- | --- | --- | --- |
| `visualizer` | yes | a rendering runtime | `src/lib/visualizers` |
| `lyrics` | no | a lyrics provider | `src/lib/lyrics-providers/plugin` |
| `source` | no | a music source kind | `src/lib/sources/plugin` |
| `metadata` | no | an online metadata provider | `src/lib/metadata-providers/plugin` |
| `theme` | no | a theme package | `src/lib/themes` |
| `layout` | no | a theme layout | `src/lib/themes` |

`theme` and `layout` are carried by the theme pipeline and specified in
[docs/themes/](https://github.com/brandon-james-dev/web-media-manager/tree/master/docs/themes);
they share the manifest and the store but not the provider descriptors.

## Where the code lives

| Path | Contents |
| --- | --- |
| `src/core/visualizers/contracts` | `PluginManifest`, `PluginProvider`, `InstalledPlugin` |
| `src/core/visualizers/manifest` | `validateManifest` and its issue codes |
| `src/core/visualizers` | framework-free `PluginManager` (inspect, install, list, remove, load, settings), fflate ZIP reader with path and size limits, `AnalyserFrameSource` |
| `src/components/plugin-manager` | the kind-filtered dialog shared by every kind |
| `src/lib/visualizers` | `ShaderHost` (WebGL), `CanvasHost` (ES module from a Blob URL) |

`createRuntimeHost` is the only runtime switch.

## Visualizer runtimes

`ShaderHost` provides the WebGL uniforms `uTime`, `uResolution`, `uBass`,
`uMid`, `uTreble`, `uVolume`, `uFFT[256]` and `uWaveform[256]`.

`CanvasHost` loads an ES module from a Blob URL, with TypeScript stripped by a
lazily imported sucrase.

## Boot

`initializePlugins()` runs at boot: it registers the lyrics and metadata
provider registries and their built-ins synchronously, seeds the bundled
examples, then reconciles every plugin registry with the installed set. Each
later step is isolated. Installing or removing a plugin refreshes that kind's
registry immediately.

## Specification documents

| Document | Covers |
| --- | --- |
| [01 Package and manifest](https://github.com/brandon-james-dev/web-media-manager/blob/master/docs/plugins/01-package-and-manifest.md) | ZIP layout, `manifest.json`, kinds, settings, validation codes, archive limits |
| [02 Lyrics providers](https://github.com/brandon-james-dev/web-media-manager/blob/master/docs/plugins/02-lyrics-providers.md) | `kind: "lyrics"`, the `provider.search` descriptor, ranking |
| [03 Music sources](https://github.com/brandon-james-dev/web-media-manager/blob/master/docs/plugins/03-music-sources.md) | `kind: "source"`, the `provider.library` / `provider.stream` descriptor, the WebDAV example |
| [04 Visualizers](https://github.com/brandon-james-dev/web-media-manager/blob/master/docs/plugins/04-visualizers.md) | `kind: "visualizer"`, runtimes, entry files, shader uniforms |
| [05 Metadata providers](https://github.com/brandon-james-dev/web-media-manager/blob/master/docs/plugins/05-metadata-providers.md) | `kind: "metadata"`, `provider.search` and `provider.auth`, the registry |

## Installing

Settings → Extensibility installs a plugin ZIP. Example plugins live in
`examples/visualizers`, `examples/sources` and `examples/metadata`; rebuild the
packages in `public/plugins/` with:

```bash
npm run build:plugins
```
