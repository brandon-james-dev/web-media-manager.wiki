# Using the App

The live build is at https://brandon-james-dev.github.io/web-media-manager/.
Everything below runs entirely in the browser; there is no account and no
server.

## Adding a library

Settings → Sources → **Add source**. Three kinds are available:

| Kind | Needs | Notes |
| --- | --- | --- |
| Local folder | File System Access API (Chromium) | grants a directory handle; the app reads tags and artwork from it |
| Subsonic-compatible server | URL, user, password | credentials go to the encrypted secrets store, not the app database |
| Sync device | a connected device | the device's library becomes a browsable, read-only source |

A source declares capability flags — streaming, browsing, searching, metadata
write, library scanning, offline, playlist write, sync write — and the UI hides
what a source cannot do.

After the first import, a silent background resync keeps the library current.
User-initiated work reports progress through notifications; the startup resync
stays quiet.

## Browsing

Routes: `/` (songs, or the TV tile grid), `/songs`, `/albums`, `/artists`,
`/playlists`, `/sync`, `/settings`, plus `/tv/*` detail routes.

- Multi-column sorting and grouping.
- An alphabet scrubber with letter snapping for long lists.
- A shared search panel across playlists and the sync queue that groups
  matches by genre, artist, album, then song.
- The right sidebar holds playlists and the sync queue, and accepts drag and
  drop from the library.

## Playback

The player bar carries the seek bar, time labels and transport controls. The
album detail sheet is non-modal: it opens beside the player rather than over
it, and switches to a side-by-side layout in phone landscape.

Playback is Web Audio based, with gapless scheduling, queue management, volume
and gain control, and a buffering indicator. Offline songs resolve bytes from
the cache first.

## Playlists

Create, rename and reorder playlists; drag tracks in from the library or the
sidebar; import playlists from a supported device. Smart playlist rule
decoding is on the roadmap.

## Editing metadata and artwork

The advanced edit form covers tags, artwork and lyrics. Bulk operations run as
a background job. Album artwork can be replaced per album, and a missing
artwork placeholder is drawn consistently everywhere.

## Lyrics

The lyrics dialog has two tabs:

- **Fetch** searches an online provider and ranks results by title, artist,
  album and proximity to the track length.
- **Timed** opens the timed-lyrics editor: a waveform scrubber with a
  video-style playhead, selectable placement markers and per-line re-timing.
  Click or shift-click lines in the static lyrics to place one or more at the
  scrubbed moment, and shift a whole set of timings in 0.1 s, 0.5 s or 1 s
  steps.

Timed lyrics must remain a subsequence of the static lyrics, so the two fields
cannot drift apart. During playback the lyrics tab rolls through the timings
when they exist and falls back to the static text otherwise.

The lyrics provider application id is configured in Settings.

## Offline caching

Per-song audio is cached in IndexedDB by a background download job with batch
progress. Offline state shows per row, per album ring and in the sidebar queue.
Local and sync-device songs count as available without a cache entry.

## Devices

Add a device, scan it, choose a folder, then sync songs, artwork, audio and the
database in one transaction.

```mermaid
sequenceDiagram
  autonumber
  participant UI as Sync page
  participant Sync as SyncService
  participant Dev as Device transport
  participant Job as Device Sync job
  participant Db as Dexie wmm.music

  UI->>Sync: add device (USB picker, folder picker, scan)
  Sync->>Db: persist device and library index
  UI->>Job: enqueue sync
  Job->>Dev: write audio and artwork
  Job->>Dev: commit iTunesDB last (.tmp + rename)
  Job-->>UI: progress and result
```

- Classic iPod over iTunesDB, with ArtworkDB thumbnails.
- Zune over MTPZ.
- Generic MTP or mass-storage devices.

Per-track and multi-select removal sits behind a **Manage** toggle and a
confirmation dialog.

## Themes and plugins

Settings → Extensibility installs theme and plugin ZIPs. A theme switch runs a
15-second keep-or-revert trial bar. `?theme=default` starts in safe mode.

See [Themes](Themes) and [Plugins](Plugins) for the package formats.

## Keyboard shortcuts

Shortcuts are a small registry (`src/lib/keyboard-shortcuts/`): ids bound to
combos and actions, one `keydown` listener, and `ctrl: true` mapped to Cmd on
macOS. Shortcut actions either push onto `keyShortcut$` or invoke a bus
command from the [event taxonomy](Events-and-Commands).
