![solid-trees](https://assets.solidjs.com/banner?project=solid-trees&type=Ecosystem&version=2.0)

<p align="left">
	<a href="https://oxc.rs"><img alt="Linted with oxlint" src="https://img.shields.io/badge/linted_with-oxlint-32f3e9?style=flat"></a>
	<a href="https://github.com/zeon256/solid-trees/actions/workflows/build-release.yml"><img alt="CI/CD" src="https://github.com/zeon256/solid-trees/actions/workflows/build-release.yml/badge.svg"></a>
	<a href="./LICENSE"><img alt="License: Apache-2.0" src="https://img.shields.io/badge/license-Apache--2.0-blue?style=flat"></a>
	<img alt="NPM Version" src="https://img.shields.io/npm/v/solid-trees">
	<img alt="GitHub Actions SHA Pinned" src="https://img.shields.io/badge/SHA_Pinned-Actions-blue?style=flat&logo=githubactions">
	<img alt="NPM Provenance" src="https://img.shields.io/badge/NPM-Provenance-blue?style=flat&logo=npm">
</p>

# solid-trees

> Virtualized, path-first file tree for SolidJS 2

A SolidJS 2 port of [`@pierre/trees`](https://trees.software). The model layer
comes from upstream. The view is a native Solid 2 rewrite that renders in the
light DOM. Upstream visual styles ship as an optional stylesheet.

## Features

- Virtualized rendering for large trees
- Path-first model: pass a list of paths to build a tree
- Focus, multi-selection, and keyboard navigation
- Built-in search, inline rename, and drag and drop
- Git status decorations
- Sticky folders and flattened empty directories
- Custom icons, labels, header, and context menu with Solid JSX
- Shiki and VS Code theme support
- Light DOM rendering: style the tree with plain CSS

## Users

- [live-preview.inve.rs](https://live-preview.inve.rs 'live-preview')
  ([solid-markdown-wasm](https://github.com/zeon256/solid-markdown-wasm 'solid-markdown-wasm'))
- Using `solid-trees` in your project? Open a PR to add it here.

## Examples

- **Playground (`apps/playground`)**: Live Astro demo at
  [trees.inve.rs](https://trees.inve.rs 'playground').
- **Docs (`apps/docs`)**: Guides and API reference at
  [trees.inve.rs/docs](https://trees.inve.rs/docs 'docs').

Run them locally from the repository root:

```bash
pnpm dev        # playground
pnpm dev:docs   # docs
```

## Installation

```bash
pnpm add solid-trees solid-js @solidjs/web
```

Requires Solid 2 (`solid-js` and `@solidjs/web` `^2.0.3`).

## Usage

```tsx
import { createFileTree, createFileTreeSelection, FileTree } from 'solid-trees';

function Explorer() {
  const tree = createFileTree({
    paths: ['README.md', 'src/index.ts', 'src/components/Button.tsx'],
    initialExpansion: 'open',
    flattenEmptyDirectories: true,
    stickyFolders: true,
    search: true,
    renaming: true,
    dragAndDrop: true,
  });
  const selected = createFileTreeSelection(tree);

  return (
    <FileTree
      model={tree}
      style={{ height: '320px' }}
      header={<strong>Files ({selected().length} selected)</strong>}
      renderContextMenu={(item, menu) => (
        <div role="menu">
          <button
            onClick={() => {
              menu.close({ restoreFocus: false });
              tree.startRenaming(item.path);
            }}
          >
            Rename
          </button>
        </div>
      )}
    />
  );
}
```

Key behavior:

- **Set a bounded height.** `<FileTree>` needs a fixed or bounded height to
  virtualize rows.
- **Update state through the model.** `createFileTree(options)` reads options
  once and cleans up on dispose. Call model methods (such as `add`, `remove`,
  `resetPaths`, or `startRenaming`) to change the tree.
- **Read state reactively.** Model getters track inside Solid reactive scopes.
  Use `createFileTreeSelection`, `createFileTreeSearch`, or
  `createFileTreeSelector` for derived memos.
- **Replacing the model remounts the view.** Passing a different `model` prop to
  `<FileTree>` creates a new tree view.

See [trees.inve.rs/docs](https://trees.inve.rs/docs 'docs') for the full API
reference.

## Styling

Import the default stylesheet to get upstream icons, colors, indent guides, and
interaction states:

```ts
import 'solid-trees/styles.css';
```

This import is optional. `<FileTree>` injects the structural CSS needed for
virtualization and text truncation automatically.

### CSS Layers and Scoping

All rules are scoped to `[data-file-tree-virtualized-root]`. Header and
context-menu slots stay outside that scope, though they still inherit color and
font.

The stylesheet uses three CSS layers, in order:

| Layer                   | Source                   | Purpose                                  |
| ----------------------- | ------------------------ | ---------------------------------------- |
| `solid-trees.structure` | Injected by `<FileTree>` | Virtualized layout and text truncation.  |
| `solid-trees.base`      | `solid-trees/styles.css` | Default theme, icons, states, and reset. |
| `solid-trees.theme`     | Your CSS                 | Custom theme overrides.                  |

Unlayered page CSS overrides every layer.

If you use a CSS reset (such as Tailwind Preflight), import
`solid-trees/styles.css` after the reset, or declare your layer order first:

```css
@layer theme, base, components, utilities, solid-trees;
```

### Customization and Themes

- **Color scheme**: The root sets `color-scheme: light dark` to follow the OS.
  Pin a scheme with `style={{ 'color-scheme': 'dark' }}` or CSS.
- **Tokens**: Set any `--trees-*-override` variable on `<FileTree>` or an
  ancestor. The fallback order is `--trees-*-override` → `--trees-theme-*` →
  default.
- **Density**: Pass `density` or `itemHeight` to `createFileTree`. These options
  set `--trees-density-override` and `--trees-item-height` inline.
- **Shiki / VS Code themes**: Convert any Shiki or VS Code theme into a Solid
  `style` object with `themeToTreeStyles`:

```tsx
import dracula from '@shikijs/themes/dracula';
import { themeToTreeStyles } from 'solid-trees';

<FileTree
  model={tree}
  style={{ height: '320px', ...themeToTreeStyles(dracula) }}
/>;
```

## Differences from `@pierre/trees`

| Area                | `@pierre/trees`                                        | `solid-trees`                                                                                                 |
| ------------------- | ------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------- |
| DOM and styling     | Shadow DOM, custom element, `unsafeCSS`, SSR/hydration | Light DOM only; style with plain page CSS; no SSR/hydration                                                   |
| Slots               | Upstream slot API                                      | Solid JSX via `header` and `renderContextMenu` (`composition.contextMenu` keeps flags and `onOpen`/`onClose`) |
| Markup              | Upstream `data-*` attributes and truncation markup     | Kept identical so upstream CSS ports over                                                                     |
| SVG sprite IDs      | Unprefixed inside each shadow root                     | Prefixed per tree to avoid collisions in the light DOM; missing names resolve document-wide                   |
| Scrollbar gutter    | Measured per tree                                      | Measured once per document (`--trees-scrollbar-gutter-measured`)                                              |
| `themeToTreeStyles` | React camelCase (`backgroundColor`)                    | Standard CSS property names (`background-color`)                                                              |

## Security

Do not open a public GitHub issue for security vulnerabilities. Email
<me+security@inve.rs> instead. See [SECURITY.md](./SECURITY.md) for supported
versions, scope, and supply-chain details.

## Compiling From Source

Install [Node.js](https://nodejs.org/ 'nodejs') and
[pnpm](https://pnpm.io/ 'pnpm').

| Path                   | Contents                                         |
| ---------------------- | ------------------------------------------------ |
| `packages/path-store`  | Vendored `@pierre/path-store` (private package). |
| `packages/solid-trees` | Core library: model, Solid view, and primitives. |
| `apps/playground`      | Astro demo app (`pnpm dev`).                     |
| `apps/docs`            | Fumadocs and Astro docs site (`pnpm dev:docs`).  |

```bash
pnpm install
pnpm dev        # playground at http://localhost:4321
pnpm dev:docs   # docs at http://localhost:4322/docs
pnpm test       # vitest + jsdom
pnpm typecheck
pnpm build      # builds library and apps to dist/
```

## Contributing

Issues and pull requests are welcome. Before you open a PR:

1. Run `pnpm lint`, `pnpm format:check`, `pnpm typecheck`, and `pnpm test`.
2. Use
   [Conventional Commits](https://www.conventionalcommits.org/ 'conventional commits')
   for commit messages.

## Support This Project

If `solid-trees` helps your work, you can support maintenance with a donation on
Wise.

<img src="./@budisyahiddinb-wisetag.png" width="150">

[Donate on Wise](https://wise.com/pay/me/budisyahiddinb)

Thank you for your support!

## License

`solid-trees` is released under the [Apache License 2.0](./LICENSE). Derived
from `@pierre/trees` and `@pierre/path-store` by The Pierre Computer Company;
see [NOTICE.md](./NOTICE.md) and `packages/*/LICENSE.md`.

### Contribution

Unless you explicitly state otherwise, any contribution intentionally submitted
for inclusion in `solid-trees` by you, shall be licensed as Apache-2.0, without
any additional terms or conditions.
