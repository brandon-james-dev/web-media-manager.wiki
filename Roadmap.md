# Roadmap

## Project goals

- A modern replacement for legacy media managers
- First-class classic iPod support
- High-performance media library management
- Extensible synchronization architecture
- Cross-platform operation
- Large-library performance at scale

## Status

### Core application

```text
React application shell
Library browsing (songs, albums, artists, playlists)
Track management
Playlist management
Search and filtering
Sorting infrastructure
Right sidebar for playlists and the sync queue
```

### Playback

```text
Web Audio playback
Queue management
Timing optimization
Gain control
Playback state management
Buffering indicator
Timed lyrics view in the lyrics tab
```

### Music sources

```text
Local folder, Subsonic, and sync-device kinds
Capability flags per source
Silent startup resync
Background refresh job
```

### Device support

```text
Classic iPod synchronization (nano 3G-7G, classic, photo, video, mini, shuffle, touch)
Zune synchronization over MTPZ
Generic MTP / mass-storage devices
iTunesDB read/write — Apple-compatible 5-section layout (4,1,3,2,5)
ArtworkDB read/write — per-format thumbnails (RGB565/RGB555/UYVY/I420)
Device detection from SysInfo / model number / USB product id
Transactional sync (Itdb): atomic save, .tmp + rename, iTunesDB committed last
Device-keyed checksums — hash58 (HMAC-SHA1) + hash72 (AES-128-CBC signature)
Byte-preserving round-trips of Apple-accepted databases
Browser + Node + Tauri runtimes (pure-ArrayBuffer core, pure-JS AES-ECB)
```

The iPod core lives in `packages/itunesdb-ts` — parse/write iTunesDB and
ArtworkDB, device detection, artwork processing, and the high-level `Itdb` sync
engine. The app's sync flow (add device → scan → choose folder → sync songs →
artwork + audio + DB in one transaction) is functional end to end.

```text
Verified so far
  - Device add flow (USB picker -> folder picker -> scan -> persist)
  - Reader: tracks / albums / playlists / artwork, per-format thumbnails
  - Writer: Apple-compatible section order, master-in-both-sections,
    shared id counter, fresh-track constants (type1/type2, unk144,
    dbid2, filesize2, library-id mirror), byte-identical round-trips
    of Apple-accepted DBs (0 diffs outside checksum)
  - hash58 + hash72 validity on device DBs; HashInfo pair persistence
  - Sync-time cleanup: stale MP3s + orphaned thumbnail/ithmb files
  - Playlist hygiene: OTG list drop, "Videos"-style duplicate dedupe
Open item
  - Apple Music / Finder occasionally still flag "restore" after an
    app-written DB; the library bytes round-trip identically and the
    checksums verify, but Apple's daemon validation is stricter — see
    the Apple Compatibility Notes in the package README for the
    byte-level facts established so far.
```

### Offline caching

```text
Per-song cache in the offlineAudio table
Worker download job with per-song batch progress
Cache-first byte resolution during playback
Offline state in the song table, album ring, and sidebar queue
```

### Visualizers

```text
ZIP plugin installation
Canvas and shader runtime hosts
Per-plugin settings and file records
Example plugin seeded when the plugin is absent
```

### Themes

```text
Theme spec 1.0 (docs/themes)
Package checks, theme.xml and layout validators, Theme IR compiler
Dexie theme store, install from ZIP, keep-or-revert trial, safe mode
Palette, font and color scheme tokens with a localStorage first-paint mirror
Layout renderer for desktop, tablet, mobile and TV layouts
Stylesheet builder for button, slider and panel styles and their states
18 theme widgets, each a definition.ts plus a component
Widgets built only on the src/modules/themes public API (guard test enforced)
Example themes: Classic Blue (desktop), Tonal (desktop + mobile), Sage (palette only)
```

### Performance

```text
Memoized table rendering
Parent-controlled state
Virtualization-ready architecture
Stable object identity optimization
React render reduction
```

## Near term

```text
- Smart playlist rule decoding
- Library import improvements
- Gapless metadata (mp4g) writing for synced files
```

## Long term

```text
- Full iTunes-session sync handshake parity
- Additional portable media devices
- Enhanced metadata tools
- Native application packaging
```
