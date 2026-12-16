# 8. File naming

**In short:** kebab-case everywhere, and the suffix says what the file is for.

| Kind                      | Pattern                          | Example                                |
| ------------------------- | -------------------------------- | -------------------------------------- |
| Any source file           | `kebab-case`                     | `app-navbar.tsx`                       |
| Service                   | `<backend>.service.ts`           | `core.service.ts`                      |
| Service types             | `<backend>.service.types.ts`     | `core.service.types.ts`                |
| Container types           | `types.ts`                       | `containers/settings/types.ts`         |
| Hook                      | `use-<thing>.ts`                 | `use-profile.ts`                       |
| Complex mapping           | `<thing>-mapping.ts`             | `profile-mapping.ts`                   |
| Request query builder     | `<thing>-get-query.ts`           | `projects-get-query.ts`                |
| Container layout          | `index.tsx`                      | `containers/settings/index.tsx`        |
| Routed view               | `<view>.tsx`                     | `containers/settings/billing.tsx`      |
| Component                 | named for its role               | `change-email-dialog.tsx`              |
| Test                      | `<source>.test.ts(x)`            | `base-api.test.ts`                     |
| MSW handlers              | `<backend>.handlers.ts`          | `core.handlers.ts`                     |
| Fixtures                  | `src/test/fixtures/<domain>.ts`  | `profile.ts`                           |

## Rules

- **Don't repeat the container's name.** The folder already says it:
  `containers/settings/billing.tsx`, not `settings-billing.tsx`.
- **`use-` is for hooks only.** The mapping beside `use-projects` is `projects-mapping.ts`.
- **Component name = file name.** `mobile-filter-sheet-body.tsx` → `MobileFilterSheetBody`.
- **Parts of a component keep its name.** `mobile-filter-sheet-body.tsx`, not `body.tsx`,
  because `<Body />` says nothing where it is used.
- **One import path per type.** Export it where it is defined; don't re-export.

## When a hook or component gets a folder

- **At 3+ non-test files**, e.g. a hook plus two siblings. Below that, keep files flat.
- **`index.ts(x)` is the one real export**, tested by `index.test.tsx`. It is never a list
  of re-exports.
- **A component's `index.tsx` is named after the folder.**
- **Drop below three? Flatten it** in the same change.

## ❌ Avoid

- **Vague names:** `profile-data.ts`, `project.utils.ts`.
- **`.tsx` without JSX**, and typos in file names.
