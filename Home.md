# Web Media Manager

A browser-based music library manager and device sync app. It indexes a local
library, plays it through the Web Audio API, syncs it to portable players, and
lets you replace the entire interface with a theme package.

No backend, no install: the library index, artwork, playlists, job state,
themes, plugins and offline audio all live in the browser (IndexedDB via Dexie,
plus `localStorage` for small preferences). Long-running work runs in a web
worker pool, and the app installs as an offline PWA.

**Live demo:** https://brandon-james-dev.github.io/web-media-manager/

## Start here

| Page | Read it when you want to |
| --- | --- |
| [Getting Started](Getting-Started) | run, build, test or debug the app locally |
| [Using the App](Using-the-App) | add a library, sync a device, edit lyrics, cache offline |
| [Architecture](Architecture) | understand the layers and find where a change belongs |
| [Modules](Modules) | add a feature slice, or drop one for a run |
| [Persistence](Persistence) | work with the Dexie schema, secrets or preferences |
| [Events and Commands](Events-and-Commands) | add a user-triggerable action or a state event |
| [Themes](Themes) | author a theme package or a theme widget |
| [Plugins](Plugins) | author a visualizer, lyrics, source or metadata plugin |
| [Internationalization](Internationalization) | add user-facing text or a language pack |
| [Contributing](Contributing) | match the repo's conventions before opening a PR |
| [Roadmap](Roadmap) | see what is finished and what is next |

## What it does

**Library** — scan and import local media, browse songs, albums, artists,
genres and playlists, edit metadata and artwork, search and filter client-side,
sort and group across multiple columns.

**Sources** — local folders (File System Access API), Subsonic-compatible
servers, sync devices exposed as browsable sources, and declarative plugin
sources. Each source carries capability flags for streaming, browsing,
searching, metadata write, library scanning, offline, playlist write and sync
write. A silent background resync keeps a source current without blocking the
UI.

**Devices** — classic iPod over iTunesDB, Zune over MTPZ, and generic MTP or
mass-storage devices, with artwork database support, playlist and metadata
sync, and per-track removal behind a confirmation dialog.

**Playback** — Web Audio engine with gapless playback, queue management, gain
control, and cache-first byte resolution for offline songs.

**Lyrics** — online search ranked by title, artist, album and track-length
proximity; a timed-lyrics editor with a waveform scrubber, placement markers
and per-line re-timing; playback rolls through the timings when they exist and
falls back to static lyrics otherwise.

**Themes** — ZIP packages holding a `manifest.json`, a `theme.xml` and optional
per-form-factor layouts. A theme with no layouts is a palette swap. Every
package is validated and compiled to a Theme IR before it is stored, and a
15-second keep-or-revert trial guards every switch.

**Plugins** — one install, validate, store and remove pipeline for visualizers,
lyrics providers, music sources and metadata providers. Declarative plugins
never run third-party code.

**Offline** — per-song audio cached in IndexedDB by a background job, with
offline state surfaced per row, per album ring and in the sidebar queue.

## Stack

React 19 · TypeScript · Vite (via `vite-plus`) · Tailwind CSS v4 · Dexie ·
Web Audio API · Node 26

## Repository

Source, issues and the full contract documents live at
[brandon-james-dev/web-media-manager](https://github.com/brandon-james-dev/web-media-manager).

The wiki is a map, not a second copy. Where a contract already exists in the
repository — the theme spec, the plugin spec, the event taxonomy, the i18n
contract — the page here summarises it and links to the canonical file, so the
two cannot drift apart.
