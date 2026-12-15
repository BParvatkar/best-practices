# 18. React Query (server state)

Every API call in the app goes through React Query (TanStack Query). Services (§2) say
_what_ endpoints exist; React Query owns _when_ they run, what is cached, and how a
write refreshes what other screens show.

## 18.1 Every API call goes through React Query

- **Reads are `useQuery`, writes are `useMutation`.** Nothing calls a service directly
  from `useEffect` + `useState`, from an event handler, or from a component. The
  `queryFn` / `mutationFn` calls the service function and nothing else.
- **One cache for every read**, so all consumers see the same data. The profile is
  read by both the navbar's user menu and the settings page. While each owned a private
  fetch, a name change in settings never reached the menu. With both on one query entry,
  the write's invalidation refreshes both.
- **A user-initiated action is a mutation even when the request is a `GET`.**
  Fetching a billing-portal URL and navigating to it is a `useMutation`, because a
  button that needs a pending state fires it, not because it writes. It caches nothing.
- Cancellation, deduplication and stale responses are React Query's job. Hooks don't
  carry their own `cancelled` flags or `AbortController`s for a read.

## 18.2 The query client

- **One module-scope `QueryClient`**, built by a `createQueryClient()` factory in
  `infrastructure/query/query-client.ts` (tests call the same factory for a fresh
  client per test, §11.7) and mounted at the app root, above anything that reads it.
- **A default that departs from the library's gets a one-line why**, because the reason
  isn't visible from the value. For example: `staleTime: 5 min` (two components observe
  the profile on one page, so a short staleTime double-fetches), `retry: 1` (the default
  of 3 leaves skeletons spinning for seconds), `refetchOnWindowFocus: false` (embedded
  iframes fire focus events unpredictably). A setting left at the library default needs
  no comment.
- **Cache the wire shape, map with `select`.** The cache entry holds the raw
  `ProfileResponse` and `select: mapAccount` produces the view-model, so mutations
  invalidate what the endpoints actually return and the entry can't drift from the API.

## 18.3 Query keys

- **A key must be unique to the data it identifies, not cleared by events.** It encodes
  everything that changes the response, so two different responses can never collide on
  one entry and no clear-on-event effect is needed. In practice: **if the request path
  carries a resource id, that id belongs in the key.** `GET /users/{id}` →
  `['users', userId]`; `GET /projects/{id}/progress` → `['project-progress', projectId]`.
  Switching user or resource then lands on a _different_ entry, so an earlier id's
  response can never surface.
  - **Include an id only when it actually varies the response.** If an auth gate above
    the route tree guarantees a signed-in user, and the endpoint scopes to the current
    user from the auth token, a bare `['invoices']` is correct. Adding `uid` there is
    noise.
  - **`enabled` follows the same logic.** Use it only when the request really cannot
    fire yet: a key input is still resolving, or a dependent query hasn't returned.
    Don't add `enabled: !!uid` just to re-check authentication that a gate above
    already guarantees.
  - **Cross-user staleness depends on cache lifetime.** If the cache is in-memory only
    and logout tears down the app (a full redirect or reload), a second user can never
    inherit the first user's entries, and keying on `uid` to _isolate_ users is
    unnecessary. If the app survives logout, or the cache is persisted, call
    `queryClient.clear()` on logout or key per user.
- **Query keys are inline literals at the call site**: `['profile']` in the hook and in
  the mutators' invalidations. No `query-keys.ts` constants module and no key-builder
  functions while there is a single namespace; at that scale the indirection hides the
  array shape and duplicates the literal it exists to deduplicate. Revisit when a second
  namespace or a second parameterisation appears. (Teams with many namespaces may prefer
  a key factory from the start. Either way, there is one spelling per key.)
  - The trade to watch in review: a namespace typo fails _silently_.
    `useQuery({ queryKey: ['profile'] })` against
    `invalidateQueries({ queryKey: ['profiles'] })` throws nothing, logs nothing, and
    refreshes nothing. With literals, review is the only check: when a change touches an
    invalidation, grep the namespace and confirm the read and the write spell it the
    same way.
  - A key is a _cache_ identity, not part of the wire contract, so it does **not**
    belong in `api/`. That tier stays cache-agnostic.

## 18.4 Mutations

- **Mutation hooks return the library's `UseMutationResult` unwrapped**, because the
  caller drives its button from `isPending`/`isError`, and a wrapper would only rename a
  vocabulary the library already fixed.
- **Mutations invalidate the shared entry and await it**, by namespace prefix
  (`['profile']`) so the mutator doesn't need to know the uid. Awaiting means the
  mutation resolves only once the refreshed data is **in the cache**, so a dialog keeps
  its spinner for the round trip instead of closing onto a value one request behind.
  (The observer still re-renders on the next tick, which is why post-mutation test
  assertions need `waitFor`, §11.7.) Never keep a local copy of server state beside the
  cache (§5).
- **The invalidation is the callback's _return value_**:

  ```ts
  export function useUpdateName() {
    const queryClient = useQueryClient()
    return useMutation({
      mutationFn: (fullName: string) => updateProfile({ full_name: fullName }),
      onSuccess: () => queryClient.invalidateQueries({ queryKey: ['profile'] }),
    })
  }
  ```

  The library awaits whatever a callback returns before settling, so the "stays pending
  until fresh data is cached" contract lives in the hook instead of being restated at
  every call site. Drop the `return` (or write `void invalidateQueries(…)`) and the
  dialog closes onto stale data.
- **One hook per write, owned by the component that starts it.** A write belongs to the
  dialog that collected the input, or to the card whose button fires it, never to the
  screen above them. That component calls the hook, drives its button from `isPending`
  and its error message from `isError`, and closes itself on success. The parent is told
  only what it alone can act on (an ended session, the next step of a flow). A page that
  only forwards an `onSave` into an API call is the smell this rule replaces: a
  page-level `useSettings` monolith that owns the read, an optimistic local copy, and
  every write. Consequences:
  - **`mutate(value, { onSuccess })`, not `await mutateAsync`.** The per-call
    `onSuccess` runs after the hook's own `onSuccess`, so after the refreshed data is
    cached. A rejected write needs no `catch` at the call site, because `isError` is
    already the failure UI.
  - **No flag that mirrors `isPending`.** Local state is for a step the mutation can't
    see (for example encoding an image on a canvas _before_ the upload starts); OR it
    with `isPending` into one `busy` value.
  - **`reset()` on open is an effect keyed on `open` alone.** The mutation's state lives
    outside the component, so last attempt's error is cleared through the hook. This is
    the per-open _setup_ that §5 allows in an effect, not a reset of the component's own
    state, which stays render-adjust.
  - **`onSettled`, not `onSuccess`, when a failed write must still refetch**, so a
    failure lands the user on the server's truth. The returned promise is awaited on the
    error path too.
  - **Mutations don't inherit query defaults**: no retry (the default is 0) and no
    `QueryCache.onError`.

## 18.5 Errors

**Errors from background queries are non-fatal by design.** Let the UI degrade (the
user menu falls back to the auth identity, the plan badge is hidden, the CTA stays
hidden) and never crash the page over auxiliary data. Non-fatal must not mean
_silent_:

- **Queries are logged centrally** by a `QueryCache` `onError` in `query-client.ts`,
  once per failure after retries run out, tagged with the key
  (`[query] ["profile"] failed:`). A per-query log is easy to forget on the next query;
  a central one can't be forgotten.
- **Mutations log at the call site only when their failure reaches no UI.** A write
  whose dialog renders `isError` already surfaces the failure. A write whose failure
  leaves the user silently on the page (a redirect that didn't happen) logs in its own
  `onError`, because nothing else witnesses it.

## ❌ Anti-patterns

- **Fetching outside React Query**: a hook that calls a service in `useEffect` and
  stores the result in `useState`, with its own `loading`/`error` flags and a
  `cancelled` guard. It has no cache, so a second consumer fetches again and never sees
  the other's writes.
- **The `QueryClient` created inside a component** (`useState(() => new QueryClient())`)
  with unexplained defaults, and no `QueryCache`/`MutationCache` `onError`, so failed
  queries log nothing.
- **Query-key discipline broken**: a key factory that exists but is bypassed with inline
  spellings; a _read_ keyed by the _write_ endpoint's name; page keys with a suffix
  (`[..., 'index-redirect']`) that the mutation's invalidation never matches, so those
  entries are never refreshed.
- **Dropped invalidation promises**: `onSuccess: () => { queryClient.invalidateQueries(…) }`
  with no `return`, or `void queryClient.invalidateQueries(…)`. Every consumer renders
  one request behind.
- **`await mutateAsync` everywhere**, and with it the whole forbidden bundle:
  `try/catch/finally` around every write, hand-rolled lock flags that mirror
  `isPending`, and dialogs posting with raw axios and their own `loading` state.
- **Swallowed errors**: `catch {}`, `.catch(() => {})`, a catch that only dismisses a
  toast. Non-fatal is fine; _unwitnessed_ is what this section forbids.
- **Monolith mutation hooks**: one `useMutation` serving four different writes for four
  unrelated call sites, or a 200-line hook packing enrol, unenrol and restart with
  navigation, analytics, toasts and UI locking. Dialogs then don't own their writes, and
  an `onSuccess` is forwarded through three layers.
- **Mutation results re-wrapped** into hand-rolled handler objects with renamed flags
  (`isCompletePending: complete.isPending`).
