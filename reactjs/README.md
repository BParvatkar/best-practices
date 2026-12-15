# React Best Practices & Conventions

An opinionated, reviewable standard for building React + TypeScript single-page apps,
written for both human reviewers and agents running code reviews. Every rule is
something a reviewer can point at: when a change departs from a section here, it is
either a mistake to send back or a convention the team should revisit on purpose, not
let drift.

**How to use this guide:** work out which layers a diff touches (API, hooks,
components, tests, CI, …), open the matching section files from the table below, and
check the change against their rules. Cross-references like `§N` or `§N.M` point to
numbered sections, and the leading number is the file: §11.2 is in
[11-unit-testing.md](11-unit-testing.md), §2.3 in [02-api-layer.md](02-api-layer.md).
Each section ends with a **❌ Anti-patterns** list: the shapes to recognise and send
back when they turn up in a diff.

## Reference stack

The rules are written against this stack. Tool names are examples; the _invariants_
are the point, and nearly all of them hold if you swap a tool for its equivalent.

| Concern            | Reference choice                                   | Common equivalents                       |
| ------------------ | -------------------------------------------------- | ---------------------------------------- |
| UI                 | React 18+ with TypeScript (`strict`)               |                                          |
| Server state       | TanStack Query (react-query) v5                    | SWR, RTK Query                           |
| Routing            | React Router                                       | TanStack Router                          |
| Transport          | `fetch` behind one client factory                  | axios                                    |
| Env validation     | Zod                                                | Valibot                                  |
| Bundler            | Vite                                               | rsbuild, webpack, Next.js (client parts) |
| Unit tests         | Jest + React Testing Library + user-event + MSW    | Vitest instead of Jest                   |
| Lint / format      | ESLint (flat config) + typescript-eslint + Prettier | Biome                                   |
| Dead code          | Knip                                               |                                          |
| Local gates        | husky + lint-staged                                | lefthook                                 |
| Styling            | Tailwind + a design-system component library      | CSS variables, CSS-in-JS with tokens     |
| CI                 | Any: GitLab CI, GitHub Actions, …                  |                                          |

## Summary

Code is organised by container (routed screen) and promoted to shared locations only
when a second consumer actually appears (§1). All network traffic goes through a
three-tier API layer of clients, services and types, with no casing conversion, and
service functions stay thin 1:1 wrappers over the wire contract (§2).
Mapping from the wire to a view-model happens in the hook layer, never in services or
components, and components render pre-decided view-model fields only (§3, §10). Hooks
follow one naming, placement and return-shape pattern (§4). Every API call goes through
React Query: server state lives in its cache with no local copies, and each write is
one hook, owned by the component that fires it (§5, §18). Routing, environment access
and file naming each have one sanctioned pattern (§6–§8), and comments are kept to the hacky and the
genuinely hard (§9). Unit testing is a reviewer-enforced standard: test our decisions,
not the framework's, with a per-file coverage gate, strict rules on what may be mocked
(the wire, via MSW, and almost nothing else) and a catalogue of red flags (§11). CI and
ESLint enforce the mechanical parts, Knip keeps dead code out, and production deploys
are started by a person (§12, §13). Every user interaction ships with a typed analytics event (§14). Styling
uses only the design system's tokens and components (§15). Every screen works with a keyboard, a screen reader and a browser
translator (§16). Apps split into a host and remotes follow a few extra rules (§17).

## Sections

| #   | Section                                     | What it covers                                                                                                                        | File                                                                       |
| --- | ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| 1   | Folder structure                            | One home per concern; co-location by container, promotion to `shared/` only on a second consumer, tests beside their source.          | [01-folder-structure.md](01-folder-structure.md)                           |
| 2   | API layer: clients → services → types       | One client factory, one client per backend, thin 1:1 service wrappers, contract-mirroring types, no casing conversion.                | [02-api-layer.md](02-api-layer.md)                                         |
| 3   | Data-flow layering (wire → view-model → UI) | Mapping lives in hooks; where display and wire types live; view-model fields are pre-decided booleans and labels.                     | [03-data-flow-layering.md](03-data-flow-layering.md)                       |
| 4   | Hooks conventions                           | File naming, placement, inline vs extracted mapping, a named return interface.                                                        | [04-hooks-conventions.md](04-hooks-conventions.md)                         |
| 5   | React state patterns                        | Render-adjust instead of effects for prop-driven resets, no local copies of server state, snapshot-at-open, the `DialogProps` contract. | [05-react-state-patterns.md](05-react-state-patterns.md)                 |
| 6   | Routing conventions                         | One central route tree, one spelling per path, per-view lazy loading, default exports for routed views, no orphaned routes.           | [06-routing-conventions.md](06-routing-conventions.md)                     |
| 7   | Environment & config                        | One env module validated by a schema at boot, no fallbacks, optional vars `null`, all type conversion in `env.ts`.                    | [07-environment-and-config.md](07-environment-and-config.md)               |
| 8   | File naming conventions                     | One dialect: kebab-case, dot-suffix roles (`.types.`, `.test.`), `use-<thing>` hooks, one import home per type.                        | [08-file-naming-conventions.md](08-file-naming-conventions.md)             |
| 9   | Documentation in code                       | Comments only for hacky or genuinely hard code and for suppressions; no headers, banners or restating comments.                        | [09-documentation-in-code.md](09-documentation-in-code.md)                 |
| 10  | Component conventions                       | `FC<Props>` with exported props, no inline handlers, derived values named before JSX, presentational purity, destructive-flow gates.  | [10-component-conventions.md](10-component-conventions.md)                 |
| 11  | Unit testing: reviewer's guide              | When tests are required, what may be mocked, red flags and flaky shapes, the per-file coverage gate, the harness.                     | [11-unit-testing.md](11-unit-testing.md)                                   |
| 12  | CI/CD pipeline                              | install → parallel verify jobs → secret detection → deploy (automatic to staging, manual to production), frozen lockfile, local gates. | [12-ci-pipeline.md](12-ci-pipeline.md)                                     |
| 13  | Lint rules, types & dead code               | The explicit rule set and why each rule sits at its level, `any` banned and `unknown` discouraged, Knip for unused files and exports. | [13-lint-rules.md](13-lint-rules.md)                                       |
| 14  | Analytics events                            | Every interaction ships with its event; one typed event catalog behind one `trackEvent`; naming and payload rules.                    | [14-analytics-events.md](14-analytics-events.md)                           |
| 15  | Styling: design tokens, not literals        | Semantic colour tokens, the design system's text component instead of typography classes, the spacing scale instead of literal sizes. | [15-styling.md](15-styling.md)                                             |
| 16  | Accessibility and browser translation       | Real controls over styled divs, accessible names, keyboard and focus, non-visual feedback, sentences a translator can read whole.     | [16-accessibility-and-translation.md](16-accessibility-and-translation.md) |
| 17  | Micro-frontends (optional)                  | Host and remote responsibilities: init once in the host, a `window` facade for cross-cutting concerns, app-local libraries, URL ownership. | [17-micro-frontends.md](17-micro-frontends.md)                         |
| 18  | React Query (server state)                  | Every API call through `useQuery`/`useMutation`, one query client, query keys, invalidation contracts, one hook per write, error logging. | [18-react-query.md](18-react-query.md)                               |

## Adapting this guide to a project

The guide uses a single running example: an app with an account **settings** container
(profile, avatar, plan, billing, delete account) that talks to two backends, a main
API (`core`) and an auth service (`accounts`). Swap in your own names. Before adopting
it, decide and write down these project-specific values:

- **Folder name for routed screens:** `containers/` or `pages/`. Pick one (§1).
- **Env var prefix and read mechanism:** `import.meta.env.VITE_*`, `PUBLIC_*`,
  `process.env.REACT_APP_*`, or a runtime shim (§7).
- **Auth SDK** and its store API (`subscribe` / `getSnapshot`), plus whether an auth
  gate above the route tree guarantees a signed-in user (§11, §18).
- **Design system** package, its Tailwind preset or token source, and its text
  component (§15, §16).
- **Analytics provider** and where pageviews are tracked (§14).
- **Deploy target**, which branch deploys to which environment, and who may start a
  production deploy (§12).
- **Coverage threshold.** The reference is 90% per file (§11.6).
- **Quote and semicolon style.** Any choice works, as long as ESLint and Prettier
  agree (§13).
