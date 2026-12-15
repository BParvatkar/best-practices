# 8. File naming conventions

One dialect per repo: kebab-case filenames, a file's role expressed by a dot-suffix
(`.types.`, `.test.`), hooks named `use-<thing>.ts`, and the `use-` prefix reserved for
files whose export is a hook.

| Kind                                     | Convention                                                                                       | Examples                                                                          |
| ---------------------------------------- | ------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------- |
| All source files                         | `kebab-case`                                                                                     | `app-navbar.tsx`, `use-profile.ts`, `base-api.ts`                                 |
| Backend service                          | `<backend>.service.ts`                                                                           | `core.service.ts`, `accounts.service.ts`                                          |
| Service types                            | `<backend>.service.types.ts` (only where the service has named shapes, §2.3)                     | `core.service.types.ts`                                                           |
| Container/domain types                   | `<scope>.types.ts`                                                                               | `settings.types.ts`                                                               |
| Hooks                                    | `use-<thing>.ts`                                                                                 | `use-update-name.ts`, `use-profile.ts`                                            |
| Routed container entry/layout            | `index.tsx` (default export)                                                                     | `containers/settings/index.tsx`                                                   |
| Routed views                             | `<container>-<view>.tsx` (default export)                                                        | `settings-home.tsx`, `settings-billing.tsx`                                       |
| Container components                     | inside `components/`, named for their role                                                       | `personal-info-card.tsx`, `failed-payment-banner.tsx`, `change-email-dialog.tsx`  |
| Component feature folder                 | `<feature>/index.tsx` (the folder's one public component) + `index.test.tsx`, only at 3+ non-test files | `mobile-filter-sheet/index.tsx` (+ body, tabs, options)                    |
| Component name (named file)              | PascalCase of its own filename, standalone; the folder is not part of it                         | `mobile-filter-sheet/mobile-filter-sheet-body.tsx` → `MobileFilterSheetBody`      |
| Component name (folder `index.tsx`)      | PascalCase of the **folder**; `index` is never a component name                                  | `mobile-filter-sheet/index.tsx` → `MobileFilterSheet`                             |
| Client instances (folder entry)          | `clients/index.ts` instantiates the clients; it is never a re-export barrel                      |                                                                                   |
| Tests                                    | `<source>.test.ts(x)`, co-located, never `.spec.`                                                | `base-api.test.ts`, `personal-info-card.test.tsx`                                 |
| Complex mapping split out of a hook (§4) | `<thing>-mapping.ts`: no `use-` prefix (not a hook), never direction-qualified                   | `profile-mapping.ts`, `projects-mapping.ts`                                       |
| Request query built for a request        | `<thing>-get-query.ts`: a request is built, not mapped                                           | `projects-get-query.ts`                                                           |
| Hook grouped into its own folder         | `use-<thing>/index.ts` (the hook) + its siblings, tested by `index.test.tsx`                     | `use-projects/` (mapping + query builder)                                         |
| MSW handlers                             | `<backend>.handlers.ts`, mirroring the service 1:1                                               | `core.handlers.ts`, `accounts.handlers.ts`                                        |
| Test fixtures                            | `src/test/fixtures/<domain>.ts`, builder functions                                               | `profile.ts` → `profileResponse({ … })`                                           |

## Rules

- **A dot-suffix says what role a file plays for its sibling.** `.types.ts` marks
  "types for the sibling file or folder scope"; `.test.ts` "tests for the sibling". An
  ambiguous name like `settings-data.ts` (fixtures? types?) is renamed to make the role
  explicit.
- **Types are exported from where they're defined, and each has exactly one import
  path.** No re-export chains. Wire types come from the service types file;
  single-consumer view-model types from the container types file or the component
  itself; cross-feature view-model types from `shared/types.ts`.
  - `shared/types.ts` is **not** a global `types/` dumping ground. The difference is the
    admission rule: a type gets in by having a second consumer today (§3). It holds the
    shared view-model vocabulary and the UI contracts components implement in common
    (`DialogProps`, §5).
  - A hook re-exporting a type "for convenience" creates a second import path, which
    only invites the two to drift.
- **A hook may own a folder** once it has **three or more non-test files** (the hook
  plus at least two siblings) that form one cohesive module. Then
  `use-<thing>/index.ts` is the hook entry, the siblings sit beside it as
  `<thing>-<role>.ts`, and the hook's test is `index.test.tsx`. `index` is allowed for a
  non-page file only because both of these hold:
  - the source↔test pairing survives (`index.ts` ↔ `index.test.tsx`, same basename);
  - `index` is the folder's single real export, never a real module _plus_ a barrel of
    re-exports.

  Name each sibling for its role, never for a direction. Wire → view-model is always an
  unqualified `<thing>-mapping.ts` exporting `map<Things>`. The other direction builds a
  request rather than mapping a payload, so it is named for what it returns:
  `projects-get-query.ts` exporting `getProjectsQuery`.

  **`use-` is reserved for files whose export is a React hook.** A mapping or
  query-builder sibling is plain TypeScript; a `use-` prefix tells every reader it is a
  hook when it isn't. The sibling of `use-projects` is `projects-mapping.ts`, never
  `use-projects-mapping.ts`.

  Below the threshold, the hook stays flat as `use-<thing>.ts` with its one sibling next
  to it. A folder wrapping two files buys a path segment and costs the
  `<source>.test.tsx` pairing. **The count rule is symmetric**: a hook that crosses the
  threshold moves into a folder, and one that drops back below it collapses to flat
  files **in the same change**. The folder belongs to the module, not to the hook.

- **A component may own a folder** on the same two invariants, and only once the feature
  has **three or more non-test files**: one public component plus at least two private
  parts only it renders. The folder is named for the feature, `index.tsx` exports it,
  `index.test.tsx` tests it, and the private parts are ordinary named files. Below that
  count the component stays flat. The rule is symmetric here too.
- **A component's name must stand on its own**, because call sites and stack traces
  don't show the folder: `mobile-filter-sheet/mobile-filter-sheet-body.tsx` exports
  `MobileFilterSheetBody`, not `SheetBody`. Path stutter is cheaper than a name that only
  parses in one directory. For a named component file, the filename is the kebab-case of
  the component name. A feature folder's `index.tsx` is the one exception: it exports
  the PascalCase of the folder name.

## ❌ Anti-patterns

Each of these is a _second dialect_ that new code then has to choose between.

- **PascalCase files mixed into a kebab-case tree**, sometimes imported side by side:

  ```ts
  import { ProjectFeedback } from './ProjectFeedback'
  import { SimilarProjectCards } from '../similar-project-cards'
  ```

  `SimilarProjects.tsx` (Pascal) and `similar-project-cards.tsx` (kebab), one directory
  apart: dialect drift ends in duplicate files.

- **camelCase hook files** (`useTrackingData.ts`) beside `use-kebab` ones, sometimes in
  the same folder.
- **A `.hooks.ts` / `.hook.ts` suffix** where the standard says `use-<thing>.ts`
  (`carousel.hooks.ts` exporting `useCarousel`, or `use-thing.hook.ts` using both
  conventions at once), and `.tsx` on files with no JSX. "Hooks" is what a file
  _contains_; the `use-` prefix already says that.
- **The mapping role named `.utils.ts`**: the right split with an unnamed role, so
  reviewers can't tell mapping siblings from grab-bag helpers.
- **An `index.tsx` that breaks a folder-entry invariant**: its test can't be named
  `index.test.tsx` and ends up as `filter-popover.test.tsx`, or the file mixes a real
  component with re-exports.
- **Dot-separated multi-word names**: `user.avatar.hooks.ts`, `card.hooks.types.ts`
  (two suffixes deep), `filters.context.tsx` beside `project-data-context.tsx`. Every new
  separator is a new dialect.
- **Names that lie or rot**: a `switch/` folder containing only `toggle.tsx`, one
  concept split across two spellings, a typo in a filename (`project-contants.ts`).
  Filenames are the API of the tree, and a typo in one is repeated by every import.
