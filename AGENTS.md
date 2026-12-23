# AGENTS.md

Design notes for `@formulavize/renderer-cytoscape-formulavize`. Read this before
changing the entry-point layout, the layout registry, or anything about the
headless path.

## Project overview

The Cytoscape.js renderer for formulavize, and the default renderer the editor
ships with. Extracted from `editor-formulavize`'s `src/renderers/cyDag/` with
its history intact (back to April 2022, through the old `src/common/` and
`src/compiler/` paths).

It implements `@formulavize/renderer-api-formulavize`. **All Cytoscape
vocabulary lives here** — property names, layout keys, selector maps, ELK option
prefixes. None of it belongs in the contract package or in the compiler, both of
which are renderer-neutral by design.

## Setup

Node >= 26, pnpm >= 12.

```sh
pnpm install
```

## Build and test commands

```sh
pnpm build         # run-s build:js build:types
pnpm build:js      # vite build (lib mode) -> dist/*.js
pnpm build:types   # vue-tsc -p tsconfig.build.json -> dist/*.d.ts
pnpm test          # vitest run
pnpm test:format   # prettier . --check
pnpm all           # run-s build test
```

## The three entry points are load bearing

| Entry         | Holds                                              | Must not import                                               |
| ------------- | -------------------------------------------------- | ------------------------------------------------------------- |
| `index.ts`    | `cytoscapePlugin` (descriptor + component)         | —                                                             |
| `meta.ts`     | `cytoscapeRendererMeta` (descriptor + completions) | `CytoscapeRenderer.vue`                                       |
| `headless.ts` | `cytoscapeHeadlessPlugin`, `renderDagToBytes`      | `CytoscapeRenderer.vue`; must never be imported by `index.ts` |

- **`meta.ts` exists so a node-side caller can describe and resolve this
  renderer without loading `CytoscapeRenderer.vue`**, which pulls in
  `cytoscape-svg` and reaches for `window` on import.
- **`headless.ts` exists so jsdom and the canvas backend never reach the browser
  bundle.** `index.ts` must not import it, and it must not import `index.ts`.
  Breaking either direction puts jsdom in the editor's bundle or `window` in the
  CLI.

If you add something a headless caller could need, it goes on the **descriptor**
(`meta.ts`), not the plugin.

## Architecture

| File                               | Holds                                                                     |
| ---------------------------------- | ------------------------------------------------------------------------- |
| `index.ts`                         | The plugin as the app consumes it                                         |
| `meta.ts`                          | The descriptor, component-free                                            |
| `headless.ts`                      | jsdom + canvas globals, then `renderDagToBytes`                           |
| `constants.ts`                     | `CYTOSCAPE_RENDERER_NAME`, `LAYOUT_PROPERTY`, `BACKGROUND_COLOR_PROPERTY` |
| `CytoscapeRenderer.vue`            | The drawing component, implementing `IRenderer`                           |
| `cyGraphFactory.ts`                | `Dag` → Cytoscape `ElementsDefinition`                                    |
| `cyStyleSheetsFactory.ts`          | fiz style properties → Cytoscape stylesheets                              |
| `cyDiffer.ts`                      | Incremental element updates between recompiles                            |
| `cyNodePositions.ts`               | Capturing/reapplying positions, for `manual` layout                       |
| `cyPopperExtender.ts`              | Description tooltips and ghost nodes                                      |
| `cyExport.ts`                      | `exportCyToBlob` — shared by the component and the headless path          |
| `cyLayout.ts`, `cyLayoutSchema.ts` | Directive strings → typed layout option bags                              |
| `cyLayoutExtensions.ts`            | Registers a layout's cytoscape extension, once per process                |
| `cyRendererDirectives.ts`          | This renderer's view of its `^cytoscape{ }` block                         |
| `completions.ts`                   | The editor vocabulary: ~170 style properties + per-layout directive keys  |
| `layouts/`                         | One module per layout provider, plus the registry and option parsers      |

### Load-bearing details

- **`cyLayoutExtensions.ts` takes the cytoscape module as an argument** rather
  than importing it. The CLI imports cytoscape only _after_ installing jsdom
  globals, so this module must not pull the library in as a side effect of being
  loaded. Do not "simplify" that parameter away.
- **Layout extensions load through dynamic `import()`** on the provider's
  `loadExtension`. That is what code-splits elkjs out of the editor's main
  bundle, and it survives packaging because the build externalizes every
  dependency. A static import here would put elkjs in everyone's bundle.
- **`cyExport.ts` is shared** by the component's download path and the headless
  path so an app export and a CLI export produce identical bytes.
- **`cyDiffer.ts`'s update must state the whole element, not just what
  changed.** Cytoscape's `ele.data()` merges and `ele.classes()` only replaces
  the list it is given, so an update that leaves a field out leaves the old
  value in place. That is why `NodeUpdate`/`EdgeUpdate` carry a `classes`
  string that is `""` rather than absent when an element declares no style
  tags, and a `removedDataKeys` list. Without it, deleting the last `#tag` from
  a call left the node wearing the class while the tag's declaration — and so
  its stylesheet rule — was still there, and the node kept its styling until
  something else changed the topology.

- **`shims-cytoscape-ext.d.ts`** is an ambient `declare module "cytoscape-elk"`
  for a package that ships no typings. It is build-time only: nothing in the
  emitted `.d.ts` files references `cytoscape-elk`, so a consumer does not need
  the shim. If that changes, the emitted types would start demanding a module
  the consumer cannot resolve — check with
  `grep -r cytoscape-elk dist/*.d.ts` after a build.

## Package boundary

- `vue`, `@formulavize/renderer-api-formulavize` and
  `@formulavize/compiler-frontend-fiz` are **peerDependencies** so the host
  supplies one copy of each. Two copies of the compiler frontend would make
  `Dag` two unrelated types.
- `vue` is an **optional** peer, which is not the same claim
  `renderer-api-formulavize` makes with the same word. There, `vue` is reached
  only by an `import type`, so it is never needed at runtime. Here the `.`
  entry genuinely needs it: `CytoscapeRenderer.vue` imports it to run. It is
  optional because `./meta` and `./headless` do not, and those are the whole
  surface a node-side consumer such as `cli-formulavize` touches — it would
  otherwise have to install Vue to render a PNG in a terminal. The trade is
  deliberate: an app that imports `.` without Vue installed now fails when it
  loads the component rather than warning at install time.
- `jsdom` and `@napi-rs/canvas` are **optional** peers for the same reason in
  the other direction. They are reached only by `headless.ts`, so a
  browser-only consumer never installs a DOM implementation it will not load.
  The headless caller — the CLI — supplies them.
- Everything Cytoscape (`cytoscape`, the four extensions, `@floating-ui/dom`),
  plus `file-saver`, `ts-pattern` and `zod`, are real dependencies: they are
  this renderer's own business.
- Nothing here imports from the editor. A renderer that needs something from its
  host has found a gap in the contract — add it to `renderer-api-formulavize`.

## Build details

`vite.config.ts` builds in lib mode with **every `src/**/*.ts` as its own
entry**, so `dist/` mirrors `src/` 1:1 and the `"./*"` wildcard subpath export
resolves without per-module bookkeeping. `external` rejects anything that is not
a relative or absolute path, so no dependency or peer is bundled in.

Types come from `vue-tsc`, not `tsc` — plain `tsc` cannot read a `.vue` file.

`src` modules import each other relatively **with `.js` extensions**, and the
one directory import names its index explicitly (`./layouts/index.js`), which is
what makes the emitted ESM resolvable under Node.

### Inlining the SFC styles

A lib-mode build extracts the SFC's `<style>` block into a `.css` asset nothing
imports, which would leave the renderer **silently unstyled** in a consumer.
`vite-plugin-css-injected-by-js` in `vite.config.ts` folds that CSS into the
chunk carrying the component and drops the asset. This replaced a hand-rolled
`inlineSfcStyles` plugin; the output is byte-identical apart from a stray
`/*$vite$:1*/` marker the plugin strips.

`relativeCSSInjection: true` is what makes it inject per chunk, into only the
chunks that imported CSS, which keeps `dist/meta.js` free of any reference to
`document`. It also makes the injection self-limiting, so no de-duplication
marker is needed — `attributes` only labels the `<style>` tag for
debuggability. The plugin logs that it overrides `build.cssCodeSplit` to
`true`; that is required by relative injection and is expected. After a build,
confirm the boundary held:

```sh
grep -l data-formulavize-renderer-styles dist/*.js   # expect only dist/index.js
grep -c 'document\.' dist/meta.js                    # expect 0
```

(`dist/headless.js` legitimately touches `document` — that is its own jsdom
setup, not injected styles.)

## Testing instructions

`tests/unit/*.test.ts`, run by vitest, 237 tests. Tests import this package's
source through the `src/*` alias and compile `tests/samples/*.fiz` with the real
`Compiler` rather than hand-building a `Dag`. Several drive a real cytoscape
core instance (`cyDifferIntegration`, `manualLayoutIntegration`,
`stableIdsCyIntegration`) and `headless.test.ts` exercises the full jsdom +
canvas path, asserting PNG/JPG signatures and SVG well-formedness.

## Commit and PR guidelines

Conventional commits; they feed release-please, which opens the version-bump PR.

## Publishing

Manual:

```sh
pnpm install && pnpm build && pnpm test
pnpm publish --access public
```

`@formulavize/renderer-api-formulavize` must be published **before** this
package. Consumers resolve from the registry, not a workspace link, so local
edits are invisible to the editor until a publish.
