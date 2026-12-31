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
It pins `typescript` to 6; see "Pending: replace vue-tsc with
`@vue/content-mapper`" below.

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

## Pending: replace vue-tsc with `@vue/content-mapper`

`typescript` is held at `^6`, and **ncu proposes `^7` on every run: reject it**
until the steps below are taken. `vue-tsc` 3 loads `typescript/lib/tsc`, which
TypeScript 7 no longer ships, so `build:types` fails with
`ERR_PACKAGE_PATH_NOT_EXPORTED` (its `typescript: >=5.0.0` peer range does not
say so). Its replacement is `@vue/content-mapper`, Vue language tools v4: a
TypeScript 7.1 content mapper that `tsc` itself loads, so there is no wrapper
binary any more.

### When to do it

ncu does not report `@vue/content-mapper`, since it is not a dependency yet.
When ncu offers `typescript` 7, check it by hand:

```sh
npm view @vue/content-mapper dist-tags
```

Act once `latest` is a 4.x **without** a prerelease suffix — at the time of
writing, `latest` points at `4.0.0-alpha.0`, so the tag alone is not proof —
and vuejs/language-tools#6170, the v4 PR, has merged. Re-read the package
README's "Configuration" section first: it states the TypeScript and Node
versions it needs (7.1 or later, and Node 20.19 or 22.12 or later, as of
alpha.21).

### Steps

1. `pnpm remove vue-tsc`, then
   `pnpm add -D typescript@^7 @vue/content-mapper@^4`.
2. In `tsconfig.json`, beside `compilerOptions` (not inside it), add:

   ```jsonc
   "contentMappers": [
     { "package": "@vue/content-mapper", "extensions": [".vue"], "include": ["src/**/*"] }
   ]
   ```

   `tsconfig.build.json` inherits it through `extends`. `include` keeps a
   dependency's compiled `.vue` files out of the mapper, which the README warns
   would otherwise hide types that only their declarations export.

3. Change `build:types` to `tsc --runExternalCode -p tsconfig.build.json`. The
   flag is what lets `tsc` run the mapper, which is code from `node_modules`
   executing inside the type checker.
4. Update the docs that name `vue-tsc`: the `build:types` line under "Build and
   test commands", the "Types come from `vue-tsc`" paragraph in "Build
   details", and the build line in `README.md`. Then delete this section.

### What changes in `dist/`

The component's declaration is emitted as `CytoscapeRenderer.d.vue.ts` rather
than `CytoscapeRenderer.vue.d.ts`. Nothing else should notice: no other `.d.ts`
in `dist/` references it (the component is compiled into `index.js` and typed
through the public API), and no `CytoscapeRenderer.vue.js` exists, so the
`"./*"` subpath never made `.vue` importable at runtime. A TypeScript consumer
importing the `.vue` file directly would need `allowArbitraryExtensions`
(TS6263), and none does. The component's type gains a `__VLS_helpers`
intersection for fallthrough attributes; the other declaration files are
unchanged.

### Verifying

```sh
pnpm build && pnpm test && pnpm test:format
pnpm exec tsc --runExternalCode -p tsconfig.json --noEmit   # tests included
```

Diff `dist/*.d.ts` against a build from before the change: only the component's
file should differ. v4's template checks are always strict, so new errors are
possible.

Then re-run the two boundary checks under "Inlining the SFC styles". The build
change does not touch `vite build`, but `dist/meta.js` and `dist/headless.js`
are what the CLI loads under Node's ESM loader, so confirm they still import:
`node -e 'import("./dist/headless.js").then(m => console.log(Object.keys(m)))'`.

A trial on a scratch copy on 2026-12-31 (TypeScript 7.1.2, `@vue/content-mapper`
4.0.0-alpha.21) emitted all declarations, with both renderers' `build:types`
passing and renderer-cytoscape type-checking with 0 errors.

### Outside this repo

`editor-formulavize` builds with `vue-tsc --noEmit` and is blocked separately:
`typescript-eslint` peers `typescript <6.1.0`. The mapper's README covers that
case by installing TypeScript 7.1 under the alias `@typescript/native`
(`@typescript/native@npm:typescript@^7.1`) while `typescript` stays on 6.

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

Automated, the same way as the other formulavize packages. release-please
reads the conventional commits on `main` and keeps a release PR open that bumps
`package.json`, writes `CHANGELOG.md` and, once merged, tags `vX.Y.Z` and cuts
a GitHub release. The `publish` job in the same workflow
(`.github/workflows/release-please.yml`) then checks out that tag and runs
`npm stage publish --access public --provenance`.

That **stages** the version rather than publishing it: it sits in the registry
unavailable to installs until a maintainer approves it, with 2FA, so every
release has a human in the loop:

```sh
npm stage list @formulavize/renderer-cytoscape-formulavize
npm stage download <stage-id>   # optional: inspect the tarball
npm stage approve <stage-id>    # or: npm stage reject <stage-id>
```

A staged version holds its version number, so a bad stage must be rejected
before the same version can be staged again.

It is a job in that workflow, not a separate `on: release` workflow, on
purpose: a release created with `GITHUB_TOKEN` does not trigger other
workflows, so a `release: published` trigger would never fire for
release-please's releases.

It authenticates with npm **trusted publishing** (OIDC, `id-token: write`), so
there is no `NPM_TOKEN` secret. `--provenance` is passed explicitly because
`npm stage publish` defaults it to false. That needs a trusted publisher on
npmjs.com for `@formulavize/renderer-cytoscape-formulavize`: repository
`formulavize/renderer-cytoscape-formulavize`, workflow `release-please.yml`, no
environment, and **"Allow npm publish" left unticked** — the workflow only ever
runs `npm stage publish`, which is always allowed, and leaving direct publish
off is what npm recommends. Renaming the workflow file breaks publishing until
that setting is updated. `npm stage` is recent: it was verified against npm
11.19 (Node 26.7), and the job relies on the npm bundled with the Node 26 that
`setup-node` resolves. Provenance also requires `repository.url` in
`package.json` to keep matching the repository.

A manual fallback, from the tagged commit:

```sh
pnpm publish --access public
```

release-please runs from a manifest config: `release-please-config.json` holds
the settings and `.release-please-manifest.json` the current version, which each
release PR bumps along with `package.json`. Do not edit either version by hand.
`include-component-in-tag` is `false` so tags stay plain `vX.Y.Z`, like
`v1.0.2`; manifest mode otherwise defaults to
`renderer-cytoscape-formulavize-vX.Y.Z`, which would not match the existing
tags. No `bootstrap-sha` is needed: `v1.0.2` was itself cut by release-please,
so the first release PR starts from that tag.

`prepack` is `run-s build test`, so packing or publishing rebuilds and retests
first — a stale `dist/` cannot be published by accident.

`@formulavize/renderer-api-formulavize` must be published **before** this
package. Consumers resolve from the registry, not a workspace link, so local
edits are invisible to the editor until a publish.
