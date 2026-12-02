# Internationalization

Never hardcode user-facing text. Every string is a key in a registry, and every
language is a two-column CSV generated from that registry.

Canonical document:
[docs/resources-i18n.md](https://github.com/brandon-james-dev/web-media-manager/blob/master/docs/resources-i18n.md)

## Where text lives

| Scope | Location |
| --- | --- |
| App-wide | `src/i18n/resources/<namespace>.ts` and `src/i18n/en-US/<namespace>.ts` |
| A module's own namespace | `src/modules/<id>/i18n/` — `resources.ts`, `en-US.ts`, `es-MX.csv`, `index.ts` |

A module registers its namespace in `src/i18n/moduleResources.ts` through three
spreads: `MODULE_RESOURCE_DESCRIPTORS`, `MODULE_EN_US_TEXT` and
`MODULE_I18N_NAMESPACES`.

## Packs

`src/i18n/resources.ts` is the registry of every key, with a description per
key. `en-US.ts` is the typed default pack. Every other language is a
two-column CSV in `src/i18n/locales/` (`key,<lang>`), discovered by
`import.meta.glob` and bundled with `?raw`.

## Adding a string

1. Add the key and its description to the registry.
2. Add the English text to the typed pack.
3. Run `npm run i18n:sync` to regenerate the locale CSVs.
4. Fill the language column for each locale.

`locales/csv.test.ts` fails when a CSV is out of sync with the registry.

## Gotchas

- Module i18n files must import descriptors relatively
  (`../../../i18n/resources/descriptors`) because the sync script runs through
  jiti, which does not resolve `@/`.
- Import `I18nProvider` from `@/i18n/I18nProvider`, not `@/i18n`. A barrel that
  re-exports a `.tsx` module pulls `/@react-refresh` in dev, which reads
  `window` and kills every web worker at boot.
