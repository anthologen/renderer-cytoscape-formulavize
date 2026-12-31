# @formulavize/renderer-cytoscape-formulavize

[![npm version](https://img.shields.io/npm/v/@formulavize/renderer-cytoscape-formulavize)](https://www.npmjs.com/package/@formulavize/renderer-cytoscape-formulavize)

The [Cytoscape.js](https://js.cytoscape.org/) renderer for
[formulavize](https://github.com/formulavize/editor-formulavize).
It draws a compiled fiz `Dag` as an interactive graph, and is the default
renderer the app ships with.

It implements
[`@formulavize/renderer-api-formulavize`](https://github.com/formulavize/renderer-api-formulavize),
so it plugs into the editor without the editor knowing anything about
Cytoscape.

A recipe selects and configures it with a renderer directive:

```
^cytoscape{
  layout: "elk"
  background-color: #1e1e1e
}

t = fetch()
c = chop(t)
p = purée(c)
```

## Install

```sh
pnpm add @formulavize/renderer-cytoscape-formulavize
```

`vue`, `@formulavize/renderer-api-formulavize`, and
`@formulavize/compiler-frontend-fiz` are peer dependencies. This ensures the
host and renderer share the same Vue runtime, `Dag` implementation, and
renderer contract types.

`vue` is an **optional** peer: the drawing component needs it, but `./meta` and
`./headless` do not, so a command line consumer can render without installing
Vue. An app that imports the plugin from `.` still has to supply it.

`jsdom` and `@napi-rs/canvas` are **optional** peers, needed only for headless
rendering. A browser-only consumer can leave them out.

## Register it

```ts
import { cytoscapePlugin } from "@formulavize/renderer-cytoscape-formulavize";

export const defaultRendererPlugins = [cytoscapePlugin /*, … */];
```

## Three entry points

| Subpath      | Gives you                                                      | Pulls in                                    |
| ------------ | -------------------------------------------------------------- | ------------------------------------------- |
| `.`          | `cytoscapePlugin` — the full plugin                            | The Vue component, `cytoscape-svg`, the DOM |
| `./meta`     | `cytoscapeRendererMeta` — the descriptor, plus the completions | Nothing browser-only                        |
| `./headless` | `cytoscapeHeadlessPlugin`, `renderDagToBytes`                  | `jsdom` + a canvas backend                  |

The split is intentional and essential. `./index` pulls in a component that
reaches for `window` the moment it loads, so anything running outside a browser
must import `./meta` or `./headless` instead — which is exactly what the CLI
does.

Every other module is also reachable on its own subpath
(`…/constants`, `…/layouts/elk`, `…/completions`, …), but the three above are
the supported surface.

## Rendering outside a browser

```ts
import { renderDagToBytes } from "@formulavize/renderer-cytoscape-formulavize/headless";

const bytes = await renderDagToBytes(dag, {
  fileType: "svg",
  scalingFactor: 1,
  isDark: false,
  includeDescriptions: true,
});
```

This installs jsdom globals and a canvas backend, then loads Cytoscape, so it
lives behind its own entry point rather than in `./index`. `jsdom` and
`@napi-rs/canvas` are optional peers you supply only if you need this path.

## Layouts

`layout` in the directive block selects node placement. Each layout takes its
own options, specified as that layout's own documentation names them.

| Layout         | Behaviour                                                          |
| -------------- | ------------------------------------------------------------------ |
| `dagre`        | Automatic (default); hierarchical; loosely follows statement order |
| `breadthfirst` | Automatic; Cytoscape built-in; **ignores namespaces**              |
| `elk`          | Automatic; Eclipse Layout Kernel; best model-order preservation    |
| `manual`       | Layout manager off; manually position nodes by dragging            |

`cytoscape-dagre` and `cytoscape-elk` are loaded with a dynamic `import()` on
first use, so a recipe that never asks for ELK never pays for elkjs — the
published build keeps those as separate chunks.

ELK option ids are dotted, but a fiz property names cannot contain `.`, so they
are written with dashes and rewritten on the way out:

```
^cytoscape{
  layout: "elk"
  elk-algorithm: "layered"
  elk-spacing-nodeNode: 40
}
```

Any `elk-*` key not in the documented list is passed straight through with the
same rewriting, which keeps the whole ELK option namespace reachable.

## Directives are never validated

Directive keys and values are read by the renderer, not by the compiler. A key
it does not know is ignored, a value that fails to parse is dropped so the
default applies, and an unrecognized `layout` name falls back to `dagre`. A typo
changes nothing rather than breaking the recipe.

## Editor completions

This renderer states its own vocabulary — the Cytoscape style property names and
the directive keys each layout accepts — through the contract's `completions`
field, in `src/completions.ts`. The editor offers whatever this returns without
holding any Cytoscape vocabulary of its own.

## Development

```sh
pnpm install
pnpm build         # vite (lib mode) -> dist/, then vue-tsc for .d.ts
pnpm test          # vitest
pnpm test:format   # prettier --check
pnpm all           # build then test
```

Requires Node >= 26 and pnpm >= 12.
