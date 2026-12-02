# Contributing

Read [AGENTS.md](https://github.com/brandon-james-dev/web-media-manager/blob/master/AGENTS.md)
first — it is the source of truth for commands and conventions. This page is
the short version.

## Before you report done

All four must be clean for the views you touched:

```bash
npm run lint      # oxlint, zero warnings
npx tsc -b        # project references
npm test          # vitest, node environment
npm run build     # tsc -b && vp build
```

Plus the browser console. Fix the cause; do not suppress.

## Conventions

- Import through the `@/*` alias, never deep relative paths across top-level
  folders. Every folder has an `index.ts` barrel.
- `src/core` is the public API. Components and theme widgets call core
  commands, not `@/lib` internals. The only component-level `@/lib` exceptions
  are the theme render host and shadcn utils; `architecture.test.ts` enforces a
  zero-import budget.
- A feature lives in one module slice. Outside code imports `@/modules/<id>`
  and nothing deeper. See [Modules](Modules).
- Never hardcode user-facing text. See
  [Internationalization](Internationalization).
- Tests are `*.test.ts` colocated with the source, `environment: "node"`, and
  cover pure logic only. There is no DOM test setup, so a `.test.tsx` would not
  even be collected.
- Public modules carry JSDoc with `@example` blocks. Enums are `const` objects,
  not TS `enum`.
- Commit messages are capitalized past tense with no prefix: `Added song-hiding
  feature`, `Fixed all artists view render timing`.
- Do not name commercial products in code comments; describe the behavior.

## Formatting

Formatting is oxc's Oxfmt, run through `vp fmt` (check with `vp fmt --check`),
not Prettier. The `.prettierrc` in the repo is vestigial.

There is no Oxfmt config file, so `vp fmt` falls back to its defaults
(100-column print width) and reformats the whole file away from the repo's
80-column style. Do not run it over existing files until a config exists;
format only new files, or add the config first.

## Gotchas

- **Worker safety.** `src/workers/shared/*` and the `@/lib/sources` barrel are
  imported by web workers. A barrel they reach must not re-export a `.tsx`
  module — in dev that pulls `/@react-refresh`, which reads `window` and kills
  every worker at boot.
- **No `using` declarations anywhere in `src`.** Safari has never shipped
  explicit resource management; it is a parse error there. Use `const` +
  `try/finally` + `Symbol.dispose()`.
- **Dexie schema is version 1 and edited in place.** Adding a table means
  deleting the `wmm.music` database in the browser. See [Persistence](Persistence).
- **Bootstrap order is load-bearing.** `registerAppModules()` must run before
  `registerBrowserStoreProvider()` and before `ensureFavorites`,
  `resumeInterruptedJobs` and `initializePlugins`. `src/bootstrapOrder.test.ts`
  pins the order.
- **Feature-detect browser APIs.** WebUSB (`"usb" in navigator`) is
  Chrome-only; File System Access is absent in Safari and Firefox. Both must be
  gated, and `localStorage` access goes through the safe-storage guard.
- `vite.config.ts` suppresses "externalized for browser compatibility"
  warnings for `itunesdb-ts`, `taglib-wasm`, `sharp` and `detect-libc`. Those
  Node paths are never called in the browser; do not "fix" them.
- `dist/` is build output. `public/plugins/*.zip` and `public/themes/*.zip` are
  generated from `examples/`.

## UI

- Primitives live in `src/components/ui` (shadcn `base-nova` on
  `@base-ui/react`, lucide icons). A `Button` rendered as an anchor needs
  `nativeButton={false}` or Base UI logs a console error.
- z-index comes from the named scale in `src/index.css`. Pick the layer by
  role; never add a raw number or a per-call-site override. See
  [Architecture](Architecture#layering).
- Verify UI changes in a real browser. Passing gates did not catch past white
  screens and silently failing imports in the source and worker layers.

## Pull requests

Keep a change inside one module or layer where possible. If a change crosses a
boundary, say why in the description. Include the commands you ran and their
result.
