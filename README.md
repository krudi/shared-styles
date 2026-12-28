# shared-styles

Shared CSS foundations, tokens, components and icons, with React and Vue wrappers, for reuse across personal projects.

## Quick start

> [!NOTE]
>
> **Before you start**, install [Node.js](https://nodejs.org), version from `.nvmrc`.

1. `npm ci`
2. `npm run install:lefthook`
3. `npm run dev`: Storybook on <http://localhost:44877>
4. `npm run build`

## Commands for linting/fixing files

- `npm run lint`: runs the shared Oxlint and Oxfmt checks
- `npm run lint:ox`: lints JavaScript and TypeScript
    - `npm run lint:ox:fix`: fixes supported Oxlint findings
- `npm run format:ox`: formats supported repository files
    - `npm run format:ox:check`: checks formatting without writing files
- `npm run typecheck`: type-checks every workspace
- `npm run knip`: reports unused files, exports and dependencies
- `npm run verify:static`: runs typecheck, lint and Knip in one command
- `npm run test:storybook`: runs the Storybook-based tests
