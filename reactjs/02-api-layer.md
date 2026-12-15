# 2. API layer: clients → services → types

Three strictly separated tiers. Nothing outside `src/api/` performs network I/O.
Whether the transport is `fetch` or axios is an implementation detail; the invariants
are **one client factory, one client instance per backend, one service file per
backend, no casing conversion, and types that mirror the contract**.

Because this layer is pure and every request goes through it, it is the
highest-priority target for tests (§11.3). Tests mock the _wire_ beneath it with MSW,
never the clients or services themselves (§11.2).

## 2.1 Clients (`src/api/clients/`): _how_ to talk to a backend

- `base-api.ts` exports a single factory, `createApiClient(baseUrl)`,
  that owns everything transport-generic:
  - URL resolution against the base URL,
  - default headers and auth (for example a Bearer token from the auth SDK's
    `getIdToken()`),
  - JSON-encoding the body,
  - turning a non-2xx response into a thrown `Error` of the form
    `` `${method} ${path} failed with ${status}` ``,
  - parsing the response (`undefined` for empty bodies, since some mutations return
    none). Keys are left exactly as the backend sends them (see 2.4).
- `clients/index.ts` instantiates exactly **one client per backend** and is the only
  file that calls the factory:

  ```ts
  export const coreApiFetch = createApiClient(env.coreApiUrl)
  export const accountsApiFetch = createApiClient(env.accountsApiUrl)
  ```

  Adding a backend means one line here and no new transport code.

- Auth mode and credentials are **per-client choices, not conventions**. Configure them
  at this call site, and give any client-specific quirk a one-line comment on the client
  instance (for example "this backend reads `organization_id` from a header").
- Shared request-shape types (`HttpMethod`, `ApiRequestInit`, `ApiFetch`) are declared
  in `base-api.ts`, next to the factory.

## 2.2 Services (`src/api/<backend>.service.ts`): _what_ endpoints exist

- **One service file per backend**, named after the backend, not the feature:
  `core.service.ts`, `accounts.service.ts`. Not `avatar-api.ts`, `billing-api.ts`,
  `profile-api.ts`, …
- **Service functions are thin 1:1 wrappers over the wire contract.** They return the
  raw payload exactly as the backend sent it, for example
  `fetchInvoices(): Promise<InvoicesResponse>`, and they do NOT reshape, derive, format
  or default. Mapping belongs to the hook tier (§3).
- **The service is a pass-through**: it gets the response and returns it to the caller,
  nothing more. No unwrapping (`return data.items`), no picking fields, no `??`
  fallbacks. Handling optional fields is the hook's job (§3).
- Services are **stateless**: no caching and no module-level state. Caching is the
  query layer's job (§18).
- Endpoint knowledge a caller cannot see from the signature (a path quirk, a rule the
  backend enforces) gets a short comment **on the service function**, for example
  "the backend requires a recent login". An endpoint whose name and types say it all
  gets none (§9).
- **One service function per backend endpoint, no more.** If the backend has a single
  `PATCH /profile` that also clears the avatar, the service has a single
  `updateProfile()`. Don't add a wrapper that makes it look like there's another
  endpoint:

  ```ts
  // ❌ Avoid: there is no "remove avatar" endpoint, but this reads like there is one
  export const removeAvatar = () => updateProfile({ avatar_url: null })
  ```

  The caller calls `updateProfile({ avatar_url: null })` itself, so the call site shows
  that no separate API exists and that this one endpoint handles the job. The field
  note on `avatar_url` (`/** null clears the avatar */`, see 2.3) says how.

## 2.3 Service types (`<backend>.service.types.ts`)

- A service with **named request/response shapes** has a sibling types file with the
  same basename plus `.types`: `core.service.ts` ↔ `core.service.types.ts`. The file
  holds shapes worth naming; it is not a ritual. A service whose only endpoint returns
  `{ url: string }` doesn't need one.
- A **trivial anonymous shape used by exactly one endpoint may stay inline** on the
  service function's signature. The moment a shape earns a name, a second field's worth
  of structure, or a second consumer, it moves to the types file.
- Types use the backend's own field names and casing (see 2.4).
- Response types **mirror the backend contract exactly**; they are not a defensive
  guess at it. A field is `?` only where the backend may really omit the key.
  Everything the serializer always emits is required, and "no value" is spelled
  `| null` where the backend sends an explicit null (`avatar_url: string | null`,
  `subscription: Subscription | null`, `invoices: Invoice[]`).
  - "Optional by default" inverts the cost: every consumer pays for a `?` the API never
    exercises, in `??` fallbacks and branches no response can reach. Where the contract
    really is loose, say so on that field; don't blanket the whole shape.
  - Requests are the exception: a PATCH body like `ProfilePatch` is optional
    throughout by design, because only the changed fields are sent.
  - Consequence for tests: fixtures must be **complete** payloads, built by typed
    builders (§11.4), so a test overrides one field without hand-writing a response the
    API could not send.
- A field gets a note only where its type cannot say it: a unit or format
  (`/** ISO 8601. */`, `/** Minor units (cents). */`) or what `null` means
  (`/** null clears the avatar */`).
- Closed vocabularies belong to the layer that closes them. Wire types stay as loose as
  the API is (`plan.name: string`); the narrowing to a `PlanTier` union happens in the
  hook, against a constant in `shared/types.ts`, so an unrecognised value degrades to a
  safe default instead of lying about the type.

## 2.4 Wire casing: no conversion

- **The client does not convert casing in either direction.** Request bodies go out
  and responses come back exactly as the backend writes them. There is no recursive
  camel↔snake converter in `base-api.ts`: it is extra code to write, type and test, and
  the app doesn't need it.
- **Automatic conversion is unpredictable.** You can't tell from the backend's field
  name what the converted key will be, because every converter splits words, digits and
  acronyms its own way. The types then end up describing the converter's output instead
  of the contract, and you write extra types or casts to cover the keys it mangled:

  | Backend sends                    | After snake → camel                                                     | What breaks                                                                                                                              |
  | -------------------------------- | ----------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
  | `user_2fa_enabled`               | `user2faEnabled` or `user2FaEnabled`, depending on the library          | The type has to match one converter's guess. Change or upgrade the library and the field is silently `undefined`.                         |
  | `address_line_1`                 | `addressLine1`                                                          | Converting back, a simple converter sends `address_line1`. The backend doesn't know that key and ignores it, so the PATCH does nothing. |
  | `{ "en_US": "Hi", "pt_BR": "Olá" }` | `{ enUs: …, ptBr: … }` (or `enUS`, `ptBR`)                            | These keys are data, not field names. `translations[locale]` with `'en_US'` now finds nothing. IDs used as keys (`price_1Nabc`) break the same way. |

  With no conversion, the key in the code is the key in the API docs and the network
  tab, and the type is just the contract.
- **Types use the backend's casing.** If the backend sends `avatar_url`, the response
  type says `avatar_url`, and a PATCH body is written `{ avatar_url: null }`. Searching
  for a backend field name finds every place that uses it.
- **App names appear in the hook's mapping, not before.** The hook already maps the
  wire to a view-model (§3), so naming a view-model field `avatarUrl:
  profile.avatar_url` is part of that one mapping, not a second pass. Components never
  see wire field names.
- Query strings follow the same rule: the caller writes
  `new URLSearchParams({ redirect_url: … })`, and the service takes `URLSearchParams`
  directly.
- Data that never passes through the client (decoded JWT claims, `postMessage`
  payloads, third-party SDK objects) is mapped the same way, in the hook or at its own
  boundary, before it reaches a component.

## ❌ Anti-patterns

- **No service tier.** Hooks, pages and components call the transport (`apiGet`,
  `axios.post`) directly, and endpoint paths live in enums. With no 1:1 wrapper layer
  there is nowhere to hang a contract test, and every caller repeats the path, method
  and payload shape.
- **Hand-rolled client instances instead of one factory.** Several files each repeat
  `axios.create` plus interceptors, one copy lacks the auth or error interceptor, and
  their 401-refresh handlers drift apart. A factory makes a new backend one line; a
  copied instance is a fork to keep in sync.
- **Auth headers assembled in several places**: in an interceptor, again per request,
  and again in a hook whose client lacks the interceptor. Transport concerns have leaked
  into domain code.
- **Raw `fetch`/`axios` outside the API layer**, for example a dialog component
  concatenating an env var into a URL:

  ```ts
  const response = await axios.post(
    (import.meta.env.VITE_ACCOUNTS_API_URL || '') + '/api/user/update-avatar',
    { avatar },
    { withCredentials: true }
  )
  ```

  Every such call skips the auth, the 401 handling and the error mapping.
  The client's guarantees hold only for traffic that goes through it.

- **Renaming fields in the API layer**: a casing converter in the client, `Wire*`
  interfaces, or a field-by-field `full_name → fullName` in a service. It is code that
  only renames, and the hook's view-model mapping is already where names change.
- **Request bodies that mix casings**: `{ planId, priceId, marketing_metadata }`. With
  no converter, the camelCase keys reach the backend as written, and it ignores them.
- **Types that guess at the contract instead of mirroring it**: every field optional,
  `?` stacked on `| null`, a transport-level `error?: string` baked into a domain type,
  client-derived fields declared as if the backend sent them. Where the type gives up,
  casts take over (`return data as UserProfile`, `as unknown as`).
- **Stateful "services"**: a module-level cache singleton, or a sticky module-scope flag
  only a test helper can reset. Server state cached outside the query cache is invisible
  to invalidation.
- **Service functions with no endpoint of their own**: `removeAvatar()`,
  `markOnboardingDone()` and the like, each one just calling another service function
  with a preset payload. The service file stops matching the backend, and callers can't
  tell which calls are real endpoints.
- **Query strings hand-built into endpoint templates**, especially with unencoded
  values: `` `/users/exists?email=${email}` ``.
