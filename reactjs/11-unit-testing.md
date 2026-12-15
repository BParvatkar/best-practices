# 11. Unit testing: reviewer's guide

This section is a standard to enforce. Read it as review criteria: what a change must
bring, what may be mocked, what to send back, and what not to ask for.

**The principle behind every judgement below: require tests for our decisions, not for
the framework's or the design system's.** The client's error mapping, the plan-tier rules,
the per-user cache guard and the delete-account gates are ours. That the design system
renders a button, or that the router matches a path, is not.

The examples use Jest. Under Vitest the same rules apply, with `vi` in place of `jest`
and the config differences noted inline.

## 11.1 When a change needs tests

| Change                                           | Expectation                                                                                     |
| ------------------------------------------------ | ----------------------------------------------------------------------------------------------- |
| New or changed logic in any `src/` file          | **Required**: every file carries its own coverage gate (§11.6)                                  |
| New service endpoint                             | **Required**: one contract test (method, path, wire body)                                       |
| Hook that fetches or keys by identity            | **Required**: lifecycle + the identity guard                                                    |
| Component visibility, validation or arming rules | **Required**                                                                                    |
| Bug fix                                          | **Required**, and failing on the parent commit                                                  |
| Analytics event (§14)                            | **Required**: asserted on the `track` spy with its exact payload, plus a does-not-fire case where the event is conditional |
| A branch for a state the architecture forbids    | **Decide first**: prove it is reachable, or delete the branch                                   |
| Layout, styling, copy, design-system plumbing    | No behavioural test, but the file still has to clear its gate                                   |

- **Test the unit that is used, not its internals.** A component uses the hook, not the
  helpers inside it, so the hook is what gets tested: render it against the mocked wire
  and assert what it returns. Simple mapping inside the hook is covered by those tests
  on the way through. Don't extract it, export it, or write separate tests for it just
  to reach a coverage number. Extract and test separately only when the logic is complex
  enough to deserve its own table-driven cases (§4).

  For example, a hook that renames three fields and formats a date is tested through
  `renderHook`: one case asserts the returned view-model, and the mapping is covered. A
  hook that derives a plan tier from four interacting fields with a precedence rule gets
  a `<thing>-mapping.ts` with a table of cases, and the hook test then only checks the
  lifecycle.
- **Mapping logic in a component is still sent back**; it belongs in the hook tier (§3).
- **A bug fix without a regression test is incomplete**, and the test must fail on the
  parent commit. If it passes there, it isn't testing the fix.
- **The gate is per file, so averages can't negotiate the floor.** "The project is at
  99%" is not an argument for an untested file. Equally, don't pad a layout-only file
  with assertion-free renders to reach the number. If a file has nothing worth
  asserting, one honest render is enough; if it needs a page of scaffolding to reach the
  gate, the file is doing too much.
- **The gate can't see a file no test imports.** Coverage is measured over what the suite
  loads, so a new module with neither a test nor a consumer is reported as 0 files, not
  0%, and slips through silently. Knip catches a file nothing uses (§13), but not one the
  app uses and no test loads. For those, the reviewer is the only check (or set
  `collectCoverageFrom` / `coverage.include` and accept a longer exemption list, §11.5).
- **A branch for an impossible state is a design question, not a coverage one.** If the
  state can really happen, it is a real case and needs a test that says so. If it can't,
  the branch is dead and should go, because a test for it would enshrine a state the
  product doesn't support. Example: if every route sits behind an auth gate, ask whether
  the gate guarantees a _user_ or only a _resolved_ session. If a bootstrap failure can
  still render the navbar signed out, the signed-out branch is real and belongs under
  test. If the gate ever closes that hole, the branch and its tests go together.

## 11.2 Where tests live, and what may be mocked

- Co-located `<source>.test.ts(x)`, never `.spec.`, no `__tests__/` folders (§8).
- Shared infrastructure lives only in `src/test/`, and **production code never imports
  from it**. MSW handler files mirror services 1:1 (`core.service.ts` ↔
  `core.handlers.ts`).
- ✅ **Mock the wire** with MSW, so the real service, client and error mapping all run on
  the way through.
- ✅ **Mock the auth SDK**, the one sanctioned _application_ mock: it is a third-party
  boundary with no test double of its own. Its `subscribe` must really register the
  callback, or `useSyncExternalStore` never re-renders and the identity test proves
  nothing.
- ✅ **Stub what jsdom can't run**: code that needs a layout engine or a canvas (an
  image cropper, a canvas-encoding helper, §11.5). The stub replaces the physics, never
  the decision logic around it. Nothing else qualifies:
  - navigation is asserted through a real `MemoryRouter`: render a location probe beside
    the component (`src/test/helpers/router.tsx`) and read the location back, never a
    mocked `useNavigate`;
  - our own modules run for real, and their observable effects are asserted (a
    `localStorage` write, a redirect, a call into the mocked SDK).
- ❌ **Send back any `jest.mock` of the client factory, a service, the env module, the
  mapping functions, or a component's own children.** This is the most common defect to
  catch: the test asserts its own mock, and the layer it claims to cover never runs.

## 11.3 What to check, by layer

- **`base-api.ts`** is the highest-value file in the repo, since every request passes
  through it. Expect the non-2xx error message, empty body → `undefined`, header
  precedence, the missing-token throw, and any per-client options the factory accepts.
- **Services**: method, path, body sent as given, payload returned unreshaped,
  rejection on 4xx/5xx. One test per endpoint.
- **Mapping modules** (where extracted, §4) hold the densest business logic, so expect
  table-driven breadth: every branch of a tier derivation (especially the surprising
  ones, like a paid plan with no subscription demoting to Free), precedence rules (a
  `canceledAt` date beats `status`), formatting with invalid input → `undefined`.
- **Hooks**: what they return (including inline mapping), plus lifecycle and identity:
  loading and error states, non-fatal failure, and the **identity guard** (user A's slow
  response must never surface after a switch to user B).
- **Components**: rules only. Row visibility from view-model booleans, a status-label
  matrix, destructive-action arming (a lowercase `delete` must not arm a case-sensitive
  `DELETE` gate), validation and dirty-state errors, list / empty / error states.

## 11.4 Red flags to send back

Each rule is paired with how it looks in a diff: ❌ is what gets sent back, ✅ is the
fix.

- **A test that mocks the thing it claims to test** (§11.2). Look for this first.

  ```ts
  // ❌ asserts its own mock: the client and the error mapping never run, and the
  //    fixture is a hand-picked partial the backend never sends
  jest.mock('@/api/core.service')
  fetchProfile.mockResolvedValue({ full_name: 'Ada' })

  // ✅ intercept the wire; everything below the service still runs
  server.use(
    http.get(`${CORE_API}/api/users/profile`, () =>
      HttpResponse.json(wireProfile({ full_name: 'Ada' }))
    )
  )
  ```

- **A test written to match known-broken behaviour.** It must assert the intended
  behaviour and fail until the bug is fixed.

  ```ts
  // ❌ freezes the bug in place: today the client passes no argument at all
  expect(mockGetIdToken).toHaveBeenCalledWith()

  // ✅ states the intent; red until the client forwards the flag
  expect(mockGetIdToken).toHaveBeenCalledWith({ forceRefresh: true })
  ```

- **Markup snapshots.** They encode design-system internals and rot on every library
  bump.
  ❌ `expect(container).toMatchSnapshot()`
  ✅ `expect(screen.getByText('Renews on 1 March')).toBeInTheDocument()`

- **Queries by class name, or reaching for a test id first.** CSS is usually stubbed in
  tests, so class assertions are meaningless. Query by role, then label, then text.
  ❌ `container.querySelector('.rotate-180')`
  ✅ `await screen.findByRole('button', { name: 'Save photo' })` (`findBy` when the
  control renders asynchronously, as web-component buttons do).

- **Assertions on internal state** instead of user-visible output or callback payloads.
  ❌ `expect(result.current.failedUid).toBe('user-a')`
  ✅ `expect(result.current.error).toBe(true)`

- **Shared mutable fixture literals, or partial ones.** A fixture is a builder typed
  with the real wire type, and it returns a **complete** payload the API could actually
  send: every field the contract has, never a hand-picked subset.

  ```ts
  // ❌ one test's mutation leaks into the next, and the shape is a guess
  const profile = { full_name: 'Ada Lovelace' }

  // ✅ typed with the real wire type, so a contract change breaks it at compile time,
  //    and complete, so the code under test sees a real payload
  const profile = (overrides: Partial<ProfileResponse> = {}): ProfileResponse => ({
    full_name: 'Ada Lovelace',
    email: 'ada@example.com',
    avatar_url: null,
    // …every other field ProfileResponse declares
    ...overrides,
  })
  ```

- **A conditional or loop inside a test.** A branch means it is really two tests.

  ```ts
  // ❌ one failure hides the rest, and the name can't say which case broke
  for (const tier of ['Pro', 'Business']) { /* … */ }

  // ✅ one case per row, named in the output
  it.each(['Pro', 'Business'])('never offers the upgrade to a %s customer', …)
  ```

  Type the rows explicitly (`it.each<[PlanStatus, string]>([…])`) rather than using
  `as const`, which produces a readonly tuple the signature rejects.

- **A missing `await`** on interactions or async assertions.
  ❌ `waitFor(() => expect(screen.getByText('Ada')).toBeInTheDocument())`
  ✅ `await screen.findByText('Ada')`

- **`describe`/`it` names that don't state the rule** (§9), leftover `console.log`, and
  skipped tests with no recorded reason.
  ❌ `it('works')` ✅ `it('demotes a paid plan with no subscription to Free')`

### Flakiness: shapes that pass today and fail later

A test that renders a component which fetches has a lifecycle, and most flakes are an
assertion made at the wrong point in it, or against a wider scope than intended. Send
these back even when the suite is green:

- **An unscoped query where nearby regions render server data.** `getByText` throws on
  two or more matches, so uniqueness is _incidental_, never asserted. The default scope
  is the whole document, including regions that are still empty when the assertion
  runs, so a duplicate that arrives with a later fetch turns a passing test into a
  timing-dependent one.

  ```ts
  // ❌ searches the whole navbar, including the account menu the profile fills in later
  expect(screen.getByText('Projects')).toBeInTheDocument()

  // ✅ scoped to the region under test, with the count stated
  const nav = () => within(screen.getByRole('navigation', { name: 'Main' }))
  expect(nav().getAllByText('Projects')).toHaveLength(1)
  ```

- **A count or a structure left implicit.** Three `getByText` calls for three tabs pin
  neither how many tabs exist nor where they lead.

  ```ts
  // ❌ passes with two tabs, four tabs, or every tab pointing at /dashboard
  expect(screen.getByText('Dashboard')).toBeInTheDocument()

  // ✅ the nav's actual contract: how many, in what order, where each leads
  expect(navRoutes()).toEqual(['/dashboard', '/projects', '/settings'])
  ```

- **Absence asserted before anything was awaited.** A `queryBy*` returning null can't
  tell "never appeared" from "hasn't appeared yet", so the test passes for the wrong
  reason.

  ```ts
  // ❌ green because the CTA hasn't arrived yet, not because it never will
  renderNavbar()
  expect(upgradeCta()).toBeNull()

  // ✅ await a positive signal, then assert the absence
  renderNavbar()
  await screen.findByText('Ada Lovelace')
  expect(upgradeCta()).toBeNull()
  ```

  If asserting the pre-settled state _is_ the point ("withholds the CTA while the tier
  is still unknown"), say so in a comment, or the next reader will add the await and
  silently delete the test's purpose.

- **`await` on a synchronous query.** It waits for nothing; the query already ran and
  already threw.
  ❌ `await screen.getByText('Dashboard')` ✅ `await screen.findByText('Dashboard')`
  Lint catches this (`testing-library/no-await-sync-queries`) and its inverse
  (`testing-library/await-async-queries`).

- **An `async` test that awaits nothing**: either an intended wait is missing or the
  keyword is a leftover. Both mislead the next reader.

- **An element captured before the state it depends on changes.**

  ```ts
  // ❌ the component re-renders its button when `disabled` flips, so this node is
  //    detached by the time it is clicked, and the click lands nowhere
  const save = await screen.findByRole('button', { name: 'Save photo' })
  await user.click(screen.getByText('stub-cropper'))
  await user.click(save)

  // ✅ re-query right before interacting
  await user.click(screen.getByText('stub-cropper'))
  await waitFor(() =>
    expect(screen.getByRole('button', { name: 'Save photo' })).toBeEnabled()
  )
  await user.click(screen.getByRole('button', { name: 'Save photo' }))
  ```

## 11.5 What not to ask for

Over-asking costs as much as under-asking. Do **not** require tests for:

- design-system internals;
- anything that depends on real layout or pointer physics (measurement, scroll
  position, drag), since jsdom has no layout engine;
- the route tree (§6);
- micro-frontend plumbing (remote entry and expose shims, §17);
- the bundler config, `clients/index.ts`, and boot wiring (`main.tsx`, `App.tsx`).

Keep that list as **the complete set of deliberately unmeasured runtime code**, written
down in the project. Any new `src/` file outside it is expected to show up in the
coverage report, which closes the "file nothing imports" blind spot for everything but
the exempt set. E2E and visual regression tests are outside this section's scope.

Custom elements from a web-component design system **do** upgrade under jsdom if the
package is transformed for the test runner (§11.7): their constructors run and they
render their internals, so `findByRole('button', { name })` reaches a real `<button>`.
Mocking the whole design system with `<div>`s is not needed, and it is an anti-pattern
(see below).

## 11.6 Coverage

Every production file under `src/` is gated at a per-file threshold. The reference is
**90%** on statements, branches, functions and lines.

- **Per file, not per project.** In Jest, the `coverageThreshold` key is a glob
  (`'./src/**/*.{ts,tsx}'`), which Jest applies to each matching file **individually**.
  An aggregate key such as `global` or `'./src'` lets one untested file hide behind a
  healthy average. In Vitest, set `coverage.thresholds.perFile: true`.

  ```js
  // jest.config.js
  coverageThreshold: {
    './src/**/*.{ts,tsx}': { statements: 90, branches: 90, functions: 90, lines: 90 },
  },
  coveragePathIgnorePatterns: ['/node_modules/', '<rootDir>/src/test/'],
  ```

- **Exclude the shared test infrastructure** (`src/test/`) from coverage. It is harness
  code, not production logic; gating it only measures how much of the harness a given
  run touches. Its correctness is proven by the suites that use it (plus one small
  harness test for the wiring itself).
- **Reject a change that lowers a threshold, or swaps the per-file glob for a plain
  path.** Both quietly turn a per-file gate back into an average.
- **Coverage is a floor, not evidence.** A 90%-covered mapper with no test for its one
  surprising rule still fails review. Read the assertions, not the percentage.
- **Coverage is earned through the code that is actually used.** Lines count because a
  test exercised them the way the app does: through the hook, the component, the
  service. Don't chase 100% by exporting internals or splitting files so each piece can
  be tested in isolation.
- **The test script is plain `jest` (or `vitest run`)**: no `--bail`, so the whole set
  of failures is reported (the same reason CI's verify jobs run in parallel, §12), and no
  `--passWithNoTests`, so an empty suite fails instead of greening the pipeline. Flag
  either flag.

## 11.7 The harness

Every app needs an equivalent of each piece below, adapted to its bundler and test
runner. What must not vary is the _contract_ each piece enforces.

- **Dependencies:** `@testing-library/react`, `@testing-library/dom`,
  `@testing-library/user-event`, `@testing-library/jest-dom`, `msw`, a jsdom environment
  that exposes `fetch` and friends to MSW (for Jest, `jest-fixed-jsdom`), and the lint
  plugins `eslint-plugin-testing-library` and `eslint-plugin-jest-dom`.
- **Env stub:** `src/test/env.ts` holds a value for every required env var and is
  loaded into the environment in the setup file. Without it the env schema throws during
  module evaluation, and every test touching a service, client or fetching hook dies on
  import (§7). MSW handlers use the same origins, so the two can't drift.
- **Timezone:** pin `TZ=UTC` before jsdom reads it (for example at the top of
  `jest.config.js`: `process.env.TZ = 'UTC'`). Date formatting otherwise passes locally
  and fails in CI.
- **MSW:** a `server` plus per-backend handler files in `src/test/mocks/`, each endpoint
  exposed as a factory (`mockProfile()`) so a test overrides one endpoint rather than
  restating the baseline list. Start the server in the setup file with
  `onUnhandledRequest: 'error'`, so an unmocked request fails the test instead of
  silently hitting the network. Don't call RTL's `cleanup()` manually; it registers
  itself when the runner exposes globals (and `testing-library/no-manual-cleanup` flags
  the manual call).
- **ESM interop (Jest only, and the fiddly part).** Some packages resolve to ESM-only
  `.mjs` entries that Jest's CommonJS runtime can't parse. Three settings work together,
  and changing one alone won't fix a "Cannot use import statement outside a module"
  error: the transform regex matches `.mjs`, `moduleFileExtensions` includes `mjs`, and
  `transformIgnorePatterns` allow-lists the ESM packages. Write that pattern as
  `node_modules/(?!.*(pkg-a|pkg-b)/)`. The common `/node_modules/(?!(pkg)/)` form only
  inspects the first path segment and silently misses nested copies. **Adding an
  ESM-only dependency means adding it to that list.** (Vitest handles ESM natively and
  avoids most of this.)
- **The query cache:** anything that mounts a query consumer needs a provider, from
  `src/test/helpers/query.tsx`: `render(<X />, { wrapper: withQueryClient() })`.
  - **A fresh client per test.** A shared client carries the previous test's data, and
    the next test asserts against data it never served.
  - **Build the test client from the app's own `createQueryClient()`** (§18.2), with
    `retry: false` as the single override (production retries, which would make every
    failure-path test wait for a second attempt). A hand-rolled client in the harness
    lets the tested defaults drift from the shipped ones.
  - Pass one explicit client to two consumers when a test needs them to share a cache.
    That sharing is the reason the query cache is there, so proving it ("serves both
    consumers from one fetch") needs both hooks on the same instance.
- **Stateful endpoint fakes where a mutation refetches.** Back the profile GET/PATCH
  with one in-memory wire record (`src/test/mocks/profile-server.ts`), so a write is
  visible to the next read. This isn't polish: the mutators invalidate rather than
  patching a local copy, so the value the UI settles on comes from the refetch, and
  against a static handler a correct implementation looks like it reverted the change.
  Have the fake count `gets()`, which is how a test proves a refetch happened at all.
- **Post-mutation assertions need `waitFor`.** Awaiting an invalidation guarantees the
  fresh data is in the _cache_, not that React has re-rendered; the observer notifies on
  the next tick.
- **Type-check and lint the tests.** Test files, `src/test/**` and the setup file are in
  `tsconfig.json` (so the type check catches a fixture that drifts from its wire type)
  and linted by a test-file block in the ESLint config (§13). Note
  `testing-library/render-result-naming-convention`: a `renderHook` result must be
  destructured or named `view`/`utils`, so two consumers in one test become
  `const { result: navbar } = …`.
- **Enforcement:** a `test` job in CI's verify stage runs the suite with coverage (§12).
  Pre-commit runs lint-staged, the type check and Knip (§13); the tests run on pre-push.

## ❌ Anti-patterns

- **No coverage gate at all**, or only an aggregate one, so files sit at 0% behind a
  healthy average. Shared harness code measured as product code, inflating the number.
- **A test command built to pass**: `jest --bail --passWithNoTests`. An empty suite
  passes, and the first failure hides all the others.
- **The wire never exercised.** MSW isn't installed, and the one API-adjacent test
  injects `jest.fn()` as the `queryFn`. To make that possible, the _production_ hook
  takes `queryFn` as a parameter: a test-only seam in shipped code. No HTTP, no
  serialisation, no status mapping ever runs under test. Or MSW is set up with
  `onUnhandledRequest: 'bypass'`, so unmocked requests silently hit the network.
- **The design system mocked wholesale**: the whole component library replaced with
  `<div>`s carrying injected `data-testid`s. Those tests assert against markup no user
  ever sees, and the real buttons, events and async rendering never run.
- **A test query client that drifts**: tests hand-roll
  `new QueryClient({ defaultOptions: { queries: { retry: false } } })` because
  production builds its client inline with no factory, so the tests silently lose the
  production defaults. The fix starts in production: extract `createQueryClient()`.
- **Test infrastructure in the production namespace**: several homes (`__mocks__/`,
  `test-utils/`, `infrastructure/mocks/`), a production-path file that calls
  `jest.mock` or registers global `beforeEach` hooks at module scope, a module that
  redefines `window.localStorage` as an import side effect.
- **Small config gaps with outsized flake potential**: no `TZ` pin; test-file globs that
  bless both `.test.` and `.spec.`; no `user-event`, so interactions are `fireEvent`
  calls; tests driving hook internals directly
  (`act(() => result.current.toggleOption('topics', 'docker'))`); `data-testid`
  attributes in components that exist only for tests.
