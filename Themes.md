# Themes

A theme is a ZIP package that can restyle the built-in UI or replace its
layout entirely. The normative specification lives in the repository:

[docs/themes/](https://github.com/brandon-james-dev/web-media-manager/tree/master/docs/themes)

## The contract in one page

- A theme is a **ZIP** containing `manifest.json` and `theme.xml` (required),
  and optionally `layouts/desktop.xml`, `layouts/tablet.xml`,
  `layouts/mobile.xml`, `layouts/tv.xml`, `assets/` and `previews/`.
- A theme with no layout files is a **palette swap**: the built-in UI keeps its
  layout and takes the theme's colors and fonts. Button, slider and panel
  styles only affect themed layouts.
- A theme is **data, not code**. No scripting, no expressions, no raw CSS, no
  HTML, and no way to name an arbitrary component. Each element and attribute
  has a closed, typed grammar.
- A theme can **reference** application contracts but never redefine them: i18n
  resource keys for all text, commands restricted to the theme-invokable
  subset, and widgets from a fixed registry.
- `theme.xml` holds **design tokens and styles**; layout files hold
  **structure**.
- The host compiles a validated package into an immutable **Theme IR**. The
  renderer only ever consumes the IR, never XML. That boundary is what lets
  future spec versions coexist.
- The user can always get back to a working app: Settings stays reachable, a
  safe-mode start ignores the active theme, and trying a new theme reverts on
  its own unless the user confirms it.

## Version 1 boundaries

V1 supports colors, fonts, images, layouts, button styling, panel styling, text
styling and widget placement. V1 deliberately excludes bindings, event
triggers, animations, templates and per-widget scripting.

## Pipeline

```mermaid
flowchart LR
  ZIP["theme ZIP"] --> PKG["package checks<br/>archive · manifest · limits"]
  PKG --> XML["theme.xml<br/>+ per-form-factor layouts"]
  XML --> VAL["validator<br/>stage codes"]
  VAL -->|"invalid"| ISSUE["issue list<br/>install refused"]
  VAL -->|"valid"| IR["Theme IR<br/>immutable"]
  IR --> STORE["Dexie themes + themeFiles"]
  STORE --> MIRROR["first-paint mirror<br/>localStorage"]
  STORE --> RENDER["renderer<br/>layout · stylesheet · assets"]
  MIRROR --> UI["themed shell"]
  RENDER --> UI
```

- `src/lib/themes/parser` (saxes, no DOCTYPE/PI), `validator` (stage codes),
  `ir` (compile + palette derivation), `pipeline` (package checks).
- `src/lib/themes/render` — layout renderer, stylesheet builder, asset cache,
  form-factor resolution, `browser/` React host.
- `src/lib/themes/runtime` — token runtime and the first-paint mirror that
  avoids a flash of the default UI.
- `src/core/themes` is the public API only: `ThemeManager`, `ActiveTheme`,
  trial, crash guard, navigation handler, attribute helpers,
  `getWidgetMinSize`. Lower-level types stay in `src/lib/themes`.
- Widget definitions import `defineWidget` from `@/core/themes/widgetKit` — a
  cycle-safe leaf that never re-exports the theme API barrel.

## Safety

No CSS, JS or HTML from authors; SVG is sanitized; a 15-second keep-or-revert
trial bar guards every switch; `?theme=default` starts in safe mode; Settings
always keeps host chrome.

## Form factors

The form factor is picked from the viewport. Phone-width screens always get the
mobile layout, even when the TV override is stored.

## Example themes

- **Classic Blue** — flat desktop layout in the style of a 2000s desktop media
  player.
- **Tonal** — tonal light and dark surfaces with a phone layout: top app bar,
  bottom navigation bar, mini-player card.
- **Sage** — palette only, light and dark sage-green palettes, no layouts.

Rebuild the packages in `public/themes/` after editing `examples/themes/`:

```bash
npm run build:themes
```

## Authoring guides

| Document | Covers |
| --- | --- |
| [00 Principles and scope](https://github.com/brandon-james-dev/web-media-manager/blob/master/docs/themes/00-principles.md) | goals, non-goals, safety model, glossary |
| [01 Package and manifest](https://github.com/brandon-james-dev/web-media-manager/blob/master/docs/themes/01-package-and-manifest.md) | package structure, `manifest.json` |
| [02 theme.xml](https://github.com/brandon-james-dev/web-media-manager/blob/master/docs/themes/02-theme-xml.md) | colors, fonts, images, brushes, styles |
| [03 Layouts](https://github.com/brandon-james-dev/web-media-manager/blob/master/docs/themes/03-layouts.md) | layout files, form factor detection, primitives, controls, widgets |
| [04 Conventions and schema](https://github.com/brandon-james-dev/web-media-manager/blob/master/docs/themes/04-conventions-and-schema.md) | naming conventions, XSD strategy |
| [05 Validation](https://github.com/brandon-james-dev/web-media-manager/blob/master/docs/themes/05-validation.md) | validation model, limits, issue codes |
| [06 Versioning and upgrades](https://github.com/brandon-james-dev/web-media-manager/blob/master/docs/themes/06-versioning-and-upgrades.md) | versioning, upgrade strategy, reserved syntax |
| [07 Installation, runtime and SDK](https://github.com/brandon-james-dev/web-media-manager/blob/master/docs/themes/07-installation-runtime-sdk.md) | install workflow, runtime architecture, SDK |
| [08 Example: Classic Blue](https://github.com/brandon-james-dev/web-media-manager/blob/master/docs/themes/08-example-classic-blue.md) | a complete theme |
| [09 Generating with AI](https://github.com/brandon-james-dev/web-media-manager/blob/master/docs/themes/09-generating-with-ai.md) | copy-paste prompt and the install-and-fix loop |
| [10 Creating a widget](https://github.com/brandon-james-dev/web-media-manager/blob/master/docs/themes/10-creating-widgets.md) | adding a widget, guard tests, AI prompt |

## Installing

Settings → Extensibility installs a theme ZIP. Every package is validated
(archive, manifest, XML, layouts, references, ranges) and compiled to a Theme
IR before it is stored. Themes paint on first load from a local mirror, without
flashing the default UI.
