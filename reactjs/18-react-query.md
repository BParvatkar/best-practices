# 18. React Query

**In short:** every API call is a query or a mutation. Server data lives in one cache, and
writes refresh it.

## 18.1 Everything goes through it

```ts
// ❌ no cache: every component fetches again and misses the others' updates
const [invoices, setInvoices] = useState<InvoicesResponse>()
useEffect(() => {
  fetchInvoices().then(setInvoices)
}, [])

// ✅
const { data } = useQuery({ queryKey: ['invoices'], queryFn: fetchInvoices, select: toInvoices })
```

- **Reads use `useQuery`, writes use `useMutation`.** Both only call a service function.
- **A button that fetches is a mutation**, even for a `GET`, e.g. opening a billing portal.
- **No manual `cancelled` flags or `AbortController`s** for reads.

## 18.2 One query client

- **Build it with `createQueryClient()`** in `infrastructure/query/query-client.ts`, at
  module level. Tests use the same factory.
- **Explain non-default settings** in one line, e.g. why `retry: 1`.
- **Cache the raw response, map with `select`.**

## 18.3 Query keys

- **The key holds everything that changes the response.** `GET /users/{id}` →
  `['users', userId]`.
- **Leave out what doesn't.** An endpoint scoped by the auth token is just `['invoices']`.
- **`enabled` is for inputs that aren't ready**, not for re-checking auth.
- **Does the app or cache survive logout?** Call `queryClient.clear()`, or key per user.
- **Write keys inline**, with one spelling each. Use a key factory once you have many.
- **Check spelling in review.** `['profile']` vs `['profiles']` fails silently.

## 18.4 Mutations

```ts
export function useUpdateName() {
  const queryClient = useQueryClient()
  return useMutation({
    mutationFn: (fullName: string) => updateProfile({ full_name: fullName }),
    onSuccess: () => queryClient.invalidateQueries({ queryKey: ['profile'] }),
  })
}
```

```ts
// ❌ not returned: the dialog closes while the page still shows old data
onSuccess: () => { queryClient.invalidateQueries({ queryKey: ['profile'] }) }

// ✅ returned: the mutation stays pending until fresh data arrives
onSuccess: () => queryClient.invalidateQueries({ queryKey: ['profile'] })
```

- **Return the mutation result as is.** Don't wrap or rename it.
- **One hook per write**, called by the dialog or card that triggers it, not the page.
- **Call it with `mutate`** (§5.4), not `await mutateAsync`.
- **Add loading state only for steps before the request**, such as resizing an image.
- **Clear old errors when a dialog opens**, with `reset()` (§5.5).
- **Must refetch on failure too?** Use `onSettled`.
- **Mutations don't retry** and don't reach `QueryCache.onError`.

## 18.5 Errors

- **Background failures don't break the page.** Hide or degrade that part.
- **But never fail silently.**
  - Queries: log once, centrally, in `QueryCache.onError`.
  - Mutations: log in `onError` only if the user sees no error.
