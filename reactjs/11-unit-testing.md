# 11. Unit testing

**In short:** test our decisions, not the framework's. Mock only the network. Every file
meets its own coverage bar.

Examples use Jest; with Vitest, read `vi` for `jest`.

## 11.1 When tests are required

| Change                                    | Test                                                     |
| ----------------------------------------- | -------------------------------------------------------- |
| New or changed logic                      | **Yes**                                                  |
| New endpoint                              | **Yes**: method, path, body                              |
| Hook that fetches                         | **Yes**: loading, error, switching user or resource      |
| Component visibility or validation rules  | **Yes**                                                  |
| Bug fix                                   | **Yes**: must fail without the fix                       |
| Analytics event                           | **Yes**: exact payload, and when it must not fire        |
| Layout, styling, copy                     | No, but the file still meets coverage                    |

- **Test the hook, not its helpers.** Complex `-mapping.ts` files (§4) are the exception.
- **Impossible branch?** Prove it can happen, or delete it.
- **Watch for files no test imports.** Coverage doesn't report them.

## 11.2 What you may mock

- ✅ **The network**, with MSW. Services and clients run for real.
- ✅ **The auth SDK.** Its `subscribe` must really register the callback.
- ✅ **What jsdom can't run**, such as canvas or an image cropper.
- ❌ **Never our own code:** clients, services, env, mapping, child components.
- **Navigation:** use a real `MemoryRouter` and read the location, not a mocked
  `useNavigate`.

```ts
// ❌ our service never runs, so the test proves nothing about it
jest.mock('@/api/core.service')
fetchProfile.mockResolvedValue({ full_name: 'Ada' })

// ✅ only the network is faked (`buildProfile()` is the fixture builder in §11.4)
server.use(
  http.get(`${CORE_API}/profile`, () => HttpResponse.json(buildProfile({ full_name: 'Ada' })))
)
```

## 11.3 What to check per layer

- **`base-api.ts`** (most important): errors, empty body, headers, missing token.
- **Services:** method, path, body, untouched response, rejection on 4xx/5xx.
- **Mapping files:** a table covering every branch and invalid input.
- **Hooks:** returned values, loading, errors. User A's slow response never shows for
  user B.
- **Components:** what shows when, validation, when a button enables, empty and error
  states.

## 11.4 Send back

| ❌ Problem                  | ✅ Instead                                                        |
| --------------------------- | ----------------------------------------------------------------- |
| A test that matches a bug   | Assert the intended behaviour                                     |
| Markup snapshots            | Assert visible text                                               |
| Class names, test ids first | Query by role, then label, then text                              |
| Asserting internal state    | Assert what the user sees                                         |
| Loops or `if` in a test     | `it.each`                                                         |
| `it('works')`               | `it('demotes a paid plan with no subscription to Free')`          |
| Skipped test, no reason     | Fix it or say why                                                 |

**Fixtures are typed, complete builders:**

```ts
const buildProfile = (overrides: Partial<ProfileResponse> = {}): ProfileResponse => ({
  full_name: 'Ada Lovelace',
  email: 'ada@example.com',
  avatar_url: null,
  // …every other field
  ...overrides,
})
```

### Flaky tests

- **Scope your queries.** Use `within(nav)`; the same text may load elsewhere later.
- **State the count and order:** `expect(getNavRoutes()).toEqual([…])`.
- **Wait before asserting absence**, or it passes only because nothing has loaded:

  ```ts
  await screen.findByText('Ada Lovelace')
  expect(queryUpgradeCta()).toBeNull()
  ```

- **Await the right thing.** `await findBy…`, never `await getBy…`. Always await
  `waitFor` and user actions.
- **Re-query before clicking** if the element may have re-rendered.

## 11.5 Don't ask for tests of

- design-system internals,
- real layout, scrolling or dragging,
- the route tree,
- bundler config, `clients/index.ts`, `main.tsx`, `App.tsx`,
- micro-frontend entry files and wiring (§17).

Keep this list in the project. Everything else should appear in coverage.

## 11.6 Coverage

- **90% per file**, not per project. An average hides untested files.

  ```js
  // jest.config.js (Vitest: coverage.thresholds.perFile: true)
  coverageThreshold: {
    './src/**/*.{ts,tsx}': { statements: 90, branches: 90, functions: 90, lines: 90 },
  },
  coveragePathIgnorePatterns: ['/node_modules/', '<rootDir>/src/test/'],
  ```

- **Never lower the threshold** or swap the glob for a plain path.
- **Coverage is a minimum, not proof.** Read the assertions.
- **No `--bail`, no `--passWithNoTests`.** They hide failures and empty suites.

## 11.7 Test setup

- **Env:** `src/test/env.ts` has a value for every required variable (§7).
- **Timezone:** set `TZ=UTC`, or dates pass locally and fail in CI.
- **MSW:** one factory per endpoint (`mockProfile()`), with `onUnhandledRequest: 'error'`.
- **Query client:** a fresh one per test from the app's `createQueryClient()`, changing
  only `retry: false`.
- **Writes that refetch:** use an in-memory fake, so the next read sees the change.
- **After a mutation:** assert inside `waitFor`. Fresh cache isn't a re-render yet.
- **ESM-only packages (Jest):** transform `.mjs`, add `mjs` to `moduleFileExtensions`, and
  allow-list the package: `node_modules/(?!.*(pkg-a|pkg-b)/)`.
- **Type-check and lint the tests** too.

## ❌ Avoid

- **Replacing the design system with `<div>`s.** Its real components work in jsdom once
  transformed.
- **Test-only parameters in production code**, such as a `queryFn` prop.
- **`data-testid` added only for tests.**
- **`fireEvent`** where `user-event` works.
