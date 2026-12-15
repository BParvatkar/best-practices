# 1. Folder structure

**The rule set in one line: every concern has exactly one home.** One folder owns
network code, one owns cross-container UI, one owns config, one owns shared test
infrastructure, and everything specific to one screen lives inside that screen's
folder. The tree below is the reference layout. The folder _names_ matter less than the
invariant that no concern has two homes. Routed screens live under
`containers/<container>/`. If your project already calls that tier `pages/`, keep it,
but don't let both names exist side by side.

```
src/
├── api/                          # ALL network code lives here: nothing else fetches
│   ├── clients/                  # transport layer (how to talk to a backend)
│   │   ├── base-api.ts           # createApiClient() factory, the only fetch() call site
│   │   ├── base-api.test.ts      # tests sit BESIDE their source, always
│   │   └── index.ts              # one exported client instance per backend
│   ├── core.service.ts           # endpoint layer: every main-API call
│   ├── core.service.test.ts
│   ├── core.service.types.ts     # sibling types file for that service
│   └── accounts.service.ts       # every auth-service call
├── components/                   # ONLY components shared across 2+ containers (navbar, loader)
│   └── navbar/
├── config/
│   ├── env.ts                    # the single place the raw environment is read (§7)
│   └── external-urls.ts          # constants for URLs outside the SPA
├── containers/
│   └── settings/                 # a routed container is a self-contained folder
│       ├── index.tsx             # the container's layout/entry, default export
│       ├── settings-home.tsx     # one file per routed view, default export
│       ├── settings-billing.tsx
│       ├── settings.types.ts     # types THIS container alone owns: <scope>.types.ts
│       ├── components/           # components used ONLY by this container
│       │   ├── settings-nav.tsx
│       │   ├── personal-info-card.tsx
│       │   ├── personal-info-card.test.tsx
│       │   └── ... (dialogs, cards, banners, pure helpers like avatar-crop.ts)
│       └── hooks/                # hooks used ONLY by this container
│           ├── use-invoices.ts          # useQuery with its mapping inline: the usual shape (§4)
│           ├── use-invoices.test.ts     # covers the inline mapping too
│           ├── use-update-name.ts       # one hook per write, owned by its dialog (§18)
│           └── ... (use-update-email, use-update-avatar, use-delete-account)
├── infrastructure/               # cross-cutting concerns: library setup + stateful singletons
│   ├── auth/                     # auth SDK wiring, AuthProvider, use-session.ts
│   ├── query/
│   │   └── query-client.ts       # the one createQueryClient() factory + its defaults
│   ├── analytics/                # the event catalog and trackEvent (§14)
│   ├── monitoring/               # error-reporting init (e.g. Sentry)
│   └── theme/
├── routes/
│   └── app-routes.tsx            # the ONE place the route tree is declared (§6)
├── shared/
│   ├── types.ts                  # types with more than one consumer (view-models, DialogProps)
│   └── hooks/                    # hooks shared across containers
│       ├── use-profile.ts        # useQuery + select (§18)
│       ├── use-profile.test.ts
│       ├── profile-mapping.ts    # the exception: plan-tier rules need table-driven tests (§4)
│       └── profile-mapping.test.ts
├── test/                         # shared TEST infra, never imported by production code
│   ├── env.ts                    # stub values for required env vars (§7, §11.7)
│   ├── mocks/                    # MSW server and per-backend handlers
│   │   ├── server.ts
│   │   ├── core.handlers.ts      # one factory per endpoint: mockProfile(), …
│   │   ├── accounts.handlers.ts
│   │   └── profile-server.ts     # stateful fake: a write is visible to the next read
│   ├── fixtures/                 # wire-shaped builders
│   └── helpers/                  # render / renderHook wrappers
│       ├── query.tsx             # QueryClientProvider wrapper (§11.7)
│       └── router.tsx            # MemoryRouter + location probe
└── env.d.ts                      # ambient types for env vars and build-time defines
```

Create folders as their first file needs them (`fixtures/` usually appears with the
first test that needs a builder), not ahead of time.

## Rules

- **Co-locate by container, promote only when shared.** Everything that serves exactly
  one routed container lives inside that container's folder
  (`containers/settings/components/`, `containers/settings/hooks/`).
  `src/components/` is reserved for UI that really is used across containers (navbar,
  loader).
- **Promote to `src/shared/` the moment a second consumer appears, and not before.**
  If the navbar fetches and maps the profile, and the settings page then needs the same
  data, that logic becomes `src/shared/hooks/use-profile.ts` and both consume the hook.
  Never copy the logic into a second component, and never promote on a hunch that a
  second consumer is coming.
- **Pure, non-React helpers co-locate with their consumer**, not in a global `utils/`.
  A canvas-cropping helper used by one dialog sits beside that dialog.
- **Tests co-locate too**: `<source>.test.ts(x)` next to the file it tests, no
  `__tests__/` folders and no mirrored `tests/` tree, so moving a component moves its
  test with it. The one exception is **shared test infrastructure** (MSW server and
  handlers, fixtures, render helpers, env stubs). It lives in `src/test/` and production
  code never imports it. Naming is in §8; the testing standard in §11.
- **One folder spelling per repo.** Either `components/`, `hooks/`, `utils/` or
  `_components/`, `_hooks/`, `_utils/`, never both. The prefix itself is not the point;
  two spellings for the same idea is.

## ❌ Anti-patterns

- **Several homes per concern.** Feature UI spread across `src/domain/`, `src/pages/`,
  `src/screens/` _and_ `src/components/`; generic helpers in `src/utils/`,
  `src/shared/utils/` and per-feature `_utils/` folders all at once. A reviewer cannot
  answer "where does this file go?" from the tree, and that is the question the tree
  exists to answer.
- **The same feature built in parallel homes.** Three filter implementations, two error
  boundaries. This is the end state of "two homes": the second implementation gets
  written because nobody found the first.
- **`shared/` reaching _down_ into features**, the promotion rule inverted. When a
  second consumer appears, the module is imported across the boundary instead of being
  promoted:

  ```ts
  // src/shared/components/user-dropdown/user-dropdown.tsx
  import { useDashboard } from '@/src/features/dashboard/_hooks/use-dashboard'
  ```

  A private folder that other features import is not private. It is `shared/` without
  the honesty of the name.

- **A `shared/utils/` dumping ground** where most files have zero or one consumer.
  Single-consumer helpers belong beside that consumer. The end state is the same
  validator existing twice, byte-identical, in two utils roots.
- **Network code everywhere except `api/`**: transport helpers under
  `infrastructure/services/`, query hooks under `api/`, and a route file declaring a
  `useQuery` with an inline `queryFn`. See §2 for the target shape.
- **Test infrastructure scattered across several homes, some of them production
  paths**: `src/test-utils/`, `src/__mocks__/`, `src/infrastructure/mocks/`. Worse, a
  production module that imports `@testing-library/react` or branches on the test
  runner:

  ```ts
  const I18nWrapper = process.env.JEST_WORKER_ID ? TestI18nProvider : I18nProvider
  ```

  Harness code in a production path forces the bundler to tree-shake a test library out
  of the app, and the test-runner branch is untestable by construction.
