# Agent instructions

npm workspaces + Turbo monorepo providing shared CSS foundations, design tokens, utilities and early components for
`@krudi/*` projects, with React/Vue wrappers, SVG icons and a Storybook for visual development and review.

## Where knowledge lives

| Question                                          | Source                                                 |
| ------------------------------------------------- | ------------------------------------------------------ |
| Quick start and repository commands               | `README.md`                                            |
| A package's usage, entrypoints, API and overrides | `packages/<name>/README.md`                            |
| Storybook scripts and story coverage              | `apps/storybook/README.md`                             |
| Design-token docs addon                           | `addons/storybook-design-tokens/README.md`             |
| Conventions, verification, release                | This file                                              |
| Repeatable workflows (commit, PR)                 | `.ai/skills/<name>/SKILL.md` — pick by its description |
| Third-party skills                                | `skills-lock.json` (`npx skills`)                      |

## Non-negotiables

- CSS custom properties (`var(--krd-*)`) are the source of truth for color, typography, spacing and animation values —
  never introduce hardcoded values where a token exists.
- Renaming or removing a CSS custom property, class or entrypoint is a breaking change: audit usages in consumers
  (projects whose `package.json` depends on `@krudi/*`: `grep -rl '"@krudi/' --include=package.json` across the owner's
  projects) and coordinate before publishing.

## Conventions

### Workspaces

- Every workspace is scoped `@krudi/<name>`; `@krudi/storybook` is private. A new package gets its own `package.json`,
  `tsconfig.json` (TypeScript config is local per package, not shared) and, if it builds, a `build` script that Turbo
  picks up.
- New public components or utilities in `@krudi/styles` ship with a Storybook story in the same change; React/Vue
  wrappers stay in step with the CSS class surface.
- Turbo caches on task inputs; never put generated files in inputs.

### Release

Each publishable package (`styles`, `icons`, `react`, `vue`) is released independently by its `Release (@krudi/<name>)`
GitHub workflow (`.github/workflows/release-<name>.yaml`, manual dispatch on `main`); Storybook is deployed by
`deploy-storybook.yaml`. Never bump versions or publish locally. Before triggering a release, review the change in
Storybook and confirm existing stories still render correctly.

## Working rules

- Use the root npm scripts (Turbo) or `--workspace @krudi/<name>`, not package-local tools.
- Git hooks come from `lefthook.yml` (`npm run install:lefthook` once per clone).
- Dev servers: `npm run dev` (Turbo watch + Storybook on port 44877), addon Storybook (port 44878); reuse running ones.

## Verification

Verification is proportional to the change. While iterating, run the row(s) that match the files you touched; before
declaring a change complete, widen to every area it crosses. CI runs `lint:ox`, `format:ox:check`, `build`, `typecheck`,
`knip` and `test:storybook`.

| Changed area                     | While iterating                                                                          | Before completion, when applicable                                        |
| -------------------------------- | ---------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| `packages/styles`                | `npm run typecheck --workspace @krudi/styles && npm run build --workspace @krudi/styles` | `npm run test:storybook`; visual review in Storybook                      |
| `packages/icons`                 | `npm run build --workspace @krudi/icons`                                                 | —                                                                         |
| `packages/react`                 | `npm run typecheck --workspace @krudi/react`                                             | `npm run build --workspace @krudi/react`                                  |
| `packages/vue`                   | `npm run typecheck --workspace @krudi/vue`                                               | `npm run build --workspace @krudi/vue`                                    |
| `apps/storybook`, `addons/*`     | `npm run typecheck --workspace <name>`                                                   | `npm run build -- --filter=@krudi/storybook...`; `npm run test:storybook` |
| cross-cutting, tooling, markdown | `npm run verify:static` (typecheck, lint, knip)                                          | `npm run verify:static && npm run build && npm run test:storybook`        |

`npm run test:storybook` needs Playwright Chromium (`npm exec -- playwright install chromium`); if it is missing, report
that rather than skipping the check. `@krudi/react` and `@krudi/vue` have no unit tests and no test runner; Storybook
covers only the HTML/CSS surface, so typecheck and build are what verify them.
