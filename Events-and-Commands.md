# Events and Commands

Stable, user-addressable contract for app interaction. Commands are what a user
triggers (buttons, shortcuts, and other configurable gestures); events are what
the app reports happened.

Canonical document:
[docs/events-taxonomy.md](https://github.com/brandon-james-dev/web-media-manager/blob/master/docs/events-taxonomy.md)

## Naming scheme

```text
wmm.<domain>.<action>
```

Domains align with the Open Subsonic domains used across `core/`: system,
browsing, searching, scanning, library, metadata, media, playlists, playback,
jobs, sync, ui.

## Command vs event

| | Command | Event |
| --- | --- | --- |
| Kind | `wmm.playback.togglePause` | `wmm.playback.paused` |
| Meaning | "do this" (user intent) | "this happened" (state change) |
| Issued by | User gesture / config binding | The app (core/providers) |
| Consumed by | App logic | UI reactive views |
| Gesture-addressable | Yes — a button click fires a command | No — UI binds to react to these |

A user gesture *issues* commands; it must never emit "events", which would fake
state the app does not hold.

```mermaid
flowchart LR
  G["user gesture<br/>button · shortcut · theme"] --> CMD["command<br/>wmm.playback.togglePause"]
  CMD --> REG{"registry lookup"}
  REG -->|"unknown name"| REJ["rejected"]
  REG -->|"known name"| H["handler registered by a provider"]
  H --> S["app state changes"]
  S --> EV["event<br/>wmm.playback.paused"]
  EV --> UI["reactive views"]
```

## The registry is the security boundary

User-provided configuration references command names; the parse layer maps them
only through this registry. Unknown names are rejected. The registry is the
closed set of everything a user can trigger — it cannot invoke arbitrary code.
That is what makes user-defined interactions safe.

## Stability

These names are user-facing configuration identifiers. Renaming one is a
breaking change for any user layout or shortcut that references it.

## Where the code lives

- `src/events/taxonomy.ts` — `APP_COMMANDS` / `APP_EVENTS`, the app-inherent
  records.
- `src/modules/<id>/events/` — a module owns its own records.
- `src/modules/taxonomy.ts` — spreads module records into `WMM_COMMANDS` /
  `WMM_EVENTS`. Add a module command there, not in the app record.
- `src/events/` — the `WmmBus` (RxJS), dispatch, job and notification wiring.

`connectCommandDispatch()` (called once in `App.tsx`) links `bus.invoke()` to
handlers registered by providers and UI. `src/events/job-notifications.ts` and
`playlist-import-events.ts` are side-effect modules imported for their
subscriptions.

## Keyboard shortcuts

A separate, small registry in `src/lib/keyboard-shortcuts/`:
`registerDefaultShortcuts()` binds ids to combos and actions, `handleKey` is
the single `keydown` listener, and `usesCommandMeta` maps `ctrl: true` to Cmd
on macOS. Shortcut actions either push onto `keyShortcut$` or invoke a bus
command.
