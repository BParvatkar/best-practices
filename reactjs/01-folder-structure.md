# 1. Folder structure

**In short:** every concern has exactly one home. Code lives in its container until a
second one needs it.

## What is a container?

**A container is one area of the app with its own URL**, such as `/settings`. Its folder
holds everything only that area uses: pages, components, hooks and types.

- **Example:** `containers/settings/` has the pages `/settings/home` and
  `/settings/billing`.
- **The name is our choice, not a React term.** Many projects call this folder `pages/` or
  `features/`.
- **Not the same as** a Docker container, or the older React "container component" that
  fetches data for another component.

## Layout

```
src/
├── api/                        # ALL network code (§2)
│   ├── clients/
│   │   ├── base-api.ts         # createApiClient(), the only fetch() call
│   │   └── index.ts            # one client per backend
│   ├── core.service.ts
│   └── core.service.types.ts
├── components/                 # UI shared by 2+ containers (navbar, loader)
├── config/
│   ├── env.ts                  # only reader of the raw environment (§7)
│   └── external-urls.ts
├── containers/
│   └── settings/               # one container = one area of the app
│       ├── index.tsx           # layout
│       ├── home.tsx            # one file per routed view
│       ├── types.ts
│       ├── components/         # used only here
│       └── hooks/              # used only here
├── infrastructure/             # library setup: auth, query, analytics, monitoring, theme
├── routes/
│   └── app-routes.tsx          # the one route tree (§6)
├── shared/
│   ├── types.ts                # types with 2+ consumers
│   └── hooks/                  # hooks used by 2+ containers
├── test/                       # shared test setup, never imported by the app
│   ├── env.ts
│   ├── mocks/                  # MSW server and handlers
│   ├── fixtures/
│   └── helpers/
└── env.d.ts
```

## Rules

- **Co-locate by container.** Used by one container? It lives in that container.
- **Promote on the second consumer.** Move it to `shared/` then. Never copy it, never
  promote on a hunch.
- **Helpers sit beside their consumer**, not in a global `utils/`.
- **Tests sit beside their source.** Only shared test setup goes in `src/test/`.
- **One spelling per folder name.** `hooks/` or `_hooks/`, `containers/` or `pages/`,
  never both.
- **Create folders when the first file needs them**, not before.

## ❌ Avoid

- **`shared/` importing from a feature.** Promote the module instead.
- **Test code in production files**, e.g. a check for `process.env.JEST_WORKER_ID`.
