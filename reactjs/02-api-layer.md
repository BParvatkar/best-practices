# 2. API layer: clients → services → types

**In short:** only `src/api/` touches the network, so every call gets auth and error
handling. Clients know _how_ to call a backend, services know _what_ endpoints exist, types
mirror the contract.

## 2.1 Clients: how to call

- **One factory.** `createApiClient(baseUrl)` in `base-api.ts` handles URLs, auth headers,
  JSON encoding, errors and empty responses (`undefined`).
- **One client per backend**, created only in `clients/index.ts`:

  ```ts
  export const coreApiFetch = createApiClient(env.coreApiUrl)
  export const accountsApiFetch = createApiClient(env.accountsApiUrl)
  ```

- **Non-2xx throws** `` `${method} ${path} failed with ${status}` ``.
- **Auth mode is set per client.** Give any backend quirk a one-line comment there.

## 2.2 Services: what exists

- **One file per backend**, not per feature: `core.service.ts`, not `billing-api.ts`.
- **One function per endpoint**, returning the response untouched. Mapping happens in the
  hook (§3).

  ```ts
  // ✅
  export const fetchInvoices = () => coreApiFetch<InvoicesResponse>('/invoices')

  // ❌ unwraps and defaults the response
  export const fetchInvoices = async () => (await coreApiFetch('/invoices')).items ?? []

  // ❌ no such endpoint: the caller should use updateProfile() directly
  export const removeAvatar = () => updateProfile({ avatar_url: null })
  ```

- **No state and no caching.** React Query does that (§18).

## 2.3 Types: the contract

- **Mirror the backend exactly.**
  - `?` only if the key can be missing.
  - `| null` if the backend sends null.
  - PATCH bodies are the exception: every field is optional.
- **Named shapes go in `<backend>.service.types.ts`.** A trivial one-off can stay inline.
- **Don't cast** (`as UserProfile`). Fix the type.
- **Keep types as loose as the API.** Narrow `string` to a union in the hook, with a safe
  default.
- **Comment only what the type can't say**: a unit, a format, what `null` means.

## 2.4 No casing conversion

- **Use the backend's field names as they are**, in requests and responses.
- **Rename once, in the hook** (§3).
- **Build query strings with `URLSearchParams`**, never by hand.

**Why not convert automatically?** It is unpredictable:

| Backend sends       | Problem                                                              |
| ------------------- | -------------------------------------------------------------------- |
| `user_2fa_enabled`  | Becomes `user2faEnabled` or `user2FaEnabled`, depending on the library |
| `address_line_1`    | Can go back as `address_line1`, which the backend ignores             |
| `{ "en_US": "Hi" }` | The key is data, so `translations['en_US']` finds nothing             |
