<div align="center">

<img src="https://raw.githubusercontent.com/vimeejs/vimee/main/.github/vimee.svg" width="120" alt="vimee" />

# vimee

**A headless Vim engine for the web**

[![CI](https://github.com/vimeejs/vimee/workflows/CI/badge.svg)](https://github.com/vimeejs/vimee/actions/workflows/ci.yaml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

</div>

---

vimee is a **framework-agnostic, pure-function Vim engine** with zero runtime dependencies. It takes a keystroke and returns state transitions — no DOM, no side effects. Framework bindings turn those transitions into reactive state.

## Packages

| Package | Description | npm |
|---------|-------------|-----|
| [`@vimee/core`](https://github.com/vimeejs/vimee/tree/main/packages/core) | Headless Vim engine with pure function API | [![npm](https://img.shields.io/npm/v/@vimee/core)](https://www.npmjs.com/package/@vimee/core) |
| [`@vimee/react`](https://github.com/vimeejs/vimee/tree/main/packages/react) | React `useVim` hook | [![npm](https://img.shields.io/npm/v/@vimee/react)](https://www.npmjs.com/package/@vimee/react) |
| [`@vimee/shiki-editor`](https://github.com/vimeejs/vimee/tree/main/packages/shiki-editor) | Vim editor with Shiki syntax highlighting | [![npm](https://img.shields.io/npm/v/@vimee/shiki-editor)](https://www.npmjs.com/package/@vimee/shiki-editor) |
| [`@vimee/plugin-textarea`](https://github.com/vimeejs/vimee/tree/main/packages/plugin-textarea) | Attach Vim to any textarea | [![npm](https://img.shields.io/npm/v/@vimee/plugin-textarea)](https://www.npmjs.com/package/@vimee/plugin-textarea) |
| [`@vimee/plugin-monaco`](https://github.com/vimeejs/vimee/tree/main/packages/plugin-monaco) | Attach Vim to Monaco Editor | [![npm](https://img.shields.io/npm/v/@vimee/plugin-monaco)](https://www.npmjs.com/package/@vimee/plugin-monaco) |
| [`@vimee/plugin-codemirror`](https://github.com/vimeejs/vimee/tree/main/packages/plugin-codemirror) | Attach Vim to CodeMirror 6 | [![npm](https://img.shields.io/npm/v/@vimee/plugin-codemirror)](https://www.npmjs.com/package/@vimee/plugin-codemirror) |
| [`@vimee/testkit`](https://github.com/vimeejs/vimee/tree/main/packages/testkit) | Test utilities for Vim operations | [![npm](https://img.shields.io/npm/v/@vimee/testkit)](https://www.npmjs.com/package/@vimee/testkit) |

## Repositories

| Repository | Description |
|------------|-------------|
| [**vimee**](https://github.com/vimeejs/vimee) | Core monorepo — engine, bindings, editor, testkit |
| [**playground**](https://github.com/vimeejs/playground) | Live demo app for trying vimee in the browser |
| [**website**](https://github.com/vimeejs/website) | Project website at [vimee.dev](https://vimee.dev) |
| [**opengraph**](https://github.com/vimeejs/opengraph) | Procedural OGP image generator |

## Quick Start

```bash
npm install @vimee/core @vimee/react @vimee/shiki-editor shiki
```

```tsx
import { Vim } from "@vimee/shiki-editor";
import "@vimee/shiki-editor/styles.css";

<Vim
  content={`const greeting = "Hello, vim!";`}
  highlighter={highlighter}
  lang="typescript"
  theme="vitesse-dark"
/>
```

## Contributing

We welcome contributions! See the [Contributing Guide](https://github.com/vimeejs/vimee/blob/main/CONTRIBUTING.md) and [Code of Conduct](https://github.com/vimeejs/vimee/blob/main/.github/CODE_OF_CONDUCT.md).

## License

MIT
