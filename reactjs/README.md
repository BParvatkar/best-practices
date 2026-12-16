# React Best Practices

Short, reviewable rules for React + TypeScript single-page apps.

**How to use it**

- Find the sections your change touches and check it against them.
- `§11.2` means section 2 of file `11-…`.
- Every section opens with the idea **in short**. ✅ marks what to do, ❌ what to avoid.

## Sections

| #   | Section                                                    | In short                                                        |
| --- | ---------------------------------------------------------- | --------------------------------------------------------------- |
| 1   | [Folder structure](01-folder-structure.md)                 | One home per concern. Share only on a second consumer.          |
| 2   | [API layer](02-api-layer.md)                               | Clients → services → types. No reshaping, no casing conversion. |
| 3   | [Data flow](03-data-flow-layering.md)                      | Hooks map wire data; components only render it.                 |
| 4   | [Hooks](04-hooks-conventions.md)                           | `use-thing.ts`, simple mapping inline, named return type.       |
| 5   | [React state](05-react-state-patterns.md)                  | No effects for resets, no copies of server state.               |
| 6   | [Routing](06-routing-conventions.md)                       | One route tree, every view lazy-loaded.                         |
| 7   | [Environment & config](07-environment-and-config.md)       | One validated `env.ts`, no fallbacks.                           |
| 8   | [File naming](08-file-naming-conventions.md)               | kebab-case, with the role as a suffix.                          |
| 9   | [Comments](09-documentation-in-code.md)                    | Only for hacky or hard code.                                    |
| 10  | [Components](10-component-conventions.md)                  | Exported props, named handlers, no logic in JSX.                |
| 11  | [Unit testing](11-unit-testing.md)                         | Test our decisions, mock only the wire, 90% per file.           |
| 12  | [CI/CD](12-ci-pipeline.md)                                 | Parallel checks; staging automatic, production manual.          |
| 13  | [Lint & dead code](13-lint-rules.md)                       | ESLint per file, Knip for the whole project.                    |
| 14  | [Analytics](14-analytics-events.md)                        | Every interaction ships with a typed event.                     |
| 15  | [Styling](15-styling.md)                                   | Design tokens, never literals.                                  |
| 16  | [Accessibility](16-accessibility-and-translation.md)       | Works with keyboard, screen reader and translator.              |
| 17  | [Micro-frontends](17-micro-frontends.md) (optional)        | The host owns session, URL and setup; remotes read.             |
| 18  | [React Query](18-react-query.md)                           | Every API call is a query or a mutation.                        |
| 19  | [Functions](19-functions.md)                               | One job, a clear name, early returns.                           |

## Reference stack

Tools are examples; the rules hold if you swap one for its equivalent.

| Concern        | Reference                                       | Alternatives                 |
| -------------- | ----------------------------------------------- | ---------------------------- |
| UI             | React 18+, TypeScript `strict`                  |                              |
| Server state   | TanStack Query v5                               | SWR, RTK Query               |
| Routing        | React Router                                    | TanStack Router              |
| Transport      | `fetch` behind one factory                      | axios                        |
| Env validation | Zod                                             | Valibot                      |
| Bundler        | Vite                                            | rsbuild, webpack, Next.js    |
| Tests          | Jest, React Testing Library, user-event, MSW    | Vitest                       |
| Lint / format  | ESLint flat config, typescript-eslint, Prettier | Biome                        |
| Dead code      | Knip                                            |                              |
| Local gates    | husky, lint-staged                              | lefthook                     |
| Styling        | Tailwind, a design system                       | CSS variables, CSS-in-JS     |
| CI             | GitHub Actions, GitLab CI                       | any                          |

## Decide before adopting

Examples use a **settings** screen and two backends, `core` and `accounts`. Use your own
names, and write down:

- **Container folder name:** `containers/` or `pages/`. A container is one area of the app
  with its own URL, such as settings (§1)
- **Env prefix:** `VITE_*`, `PUBLIC_*`, … (§7)
- **Auth SDK**, and whether a gate guarantees a signed-in user (§11, §18)
- **Design system:** package, tokens, text component (§15)
- **Analytics provider**, and where pageviews are sent (§14)
- **Deploys:** which branch goes where, and who releases production (§12)
- **Coverage threshold:** 90% per file by default (§11.6)
- **Quotes and semicolons:** any style ESLint and Prettier agree on (§13)
