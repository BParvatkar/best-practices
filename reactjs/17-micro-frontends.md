# 17. Micro-frontends (optional)

This section applies only when the product is split into a **host** (the shell that
owns the page, the URL and the session) and **remotes** (apps the host loads at runtime,
for example through Module Federation). Everything in §1–§16 still applies inside each
app; these rules cover the seams between them.

## 17.1 Cross-cutting concerns: init once, read through a facade

Auth, analytics, feature flags and monitoring are concerns every app needs and no
single remote should own.

- **Put them in one shared platform package** (for example `@your-org/platform`) with
  one export subpath per concern (`/auth`, `/analytics`, `/flags`), each with its own
  README answering "how do I use this, and what will surprise me".
- **The host initialises each concern exactly once at boot and publishes a small facade
  on `window`.** Every app, host and remotes alike, reads through that facade.
  - **A remote calling an `init*` function is a bug.** A second analytics instance
    means a divergent user identity; a second flags fetch races the first.
- **Don't share the package itself over Module Federation.** Each remote bundles its own
  copy of the small facade modules, and the `window` handoff is the entire cross-app
  contract. A remote can then use auth or flags without importing the auth SDK, the
  flags SDK or the analytics client, and without a hand-maintained
  `declare module 'host/…'` block.
- **Reads before init degrade; they don't throw.** Missing flags read `undefined`,
  events are dropped with a warning, auth reports "not ready". A broken dependency should
  cost telemetry or a feature gate, never a working page.
- **Package shape, per concern:** a folder under `src/`; an `index.ts` that _is_ the
  public API (anything not re-exported is internal and free to move); an `init.ts` only
  the host calls; a single file that owns the `window` handoff; tests beside the source;
  a README; and an `exports` entry in `package.json` for each subpath consumers may
  import. A flag list or event list doesn't live in the package, so adding one never
  requires republishing it.

## 17.2 Auth in a remote

- **A remote reads auth only through the platform facade**, never by importing the auth
  SDK directly (that is host wiring). It centralises the read in one `useSession()` hook
  that wraps `useSyncExternalStore` over the facade's `subscribe`/`getSnapshot`.
  Data hooks consume `useSession()` and never subscribe again themselves.
- **The host guarantees a signed-in user before any remote mounts**, so remote hooks
  don't add `enabled: !!uid` or key on `uid` just to prove authentication (§18.3). They
  key on `uid` only when the response actually varies by it.
- **The host owns logout.** If logout navigates to a separate sign-in page and tears down
  the app, remotes need no cross-user cache handling (§18.3).

## 17.3 Libraries stay app-local

- **Don't declare data libraries such as TanStack Query in the federation `shared`
  config.** Each app keeps its own instance and its own `QueryClient`. Sharing them as
  singletons forces every app onto one version for no benefit.
- Share only what must be a singleton for correctness (typically `react` and
  `react-dom`, and possibly the router), and pin those deliberately.

## 17.4 URLs and the document

- **Each remote has its own central route tree** under its basename (§6).
- **The host owns the browser URL and the document.** A remote **never writes to
  `window.history` or `document.title` directly**. It navigates through its own router,
  and a small host↔remote bridge (for example `router-sync.ts`) propagates the change.
  The bridge is navigation _infrastructure_, not a second route tree: it declares no
  paths.
- **Pageviews belong to the host.** Remotes track interactions only (§14), and event
  names the host also sends keep the same name and payload keys everywhere.

## 17.5 Environment

- A remote may need a runtime env shim (for example `globalThis.__APP_ENV__`, injected by
  the host or a bootstrap script) instead of build-time `import.meta.env`. The §7 rules
  don't change: the shim is read in `src/config/env.ts` and nowhere else.

## 17.6 Testing and dead code

- Remote entry files, federation expose shims and bootstrap wiring are on the
  deliberately unmeasured list (§11.5).
- List every module the remote exposes under `entry` in `knip.json` (§13). Only the host
  imports them, so Knip would otherwise report them as unused.
- Mock the platform facade at its import boundary the same way §11.2 mocks the auth SDK,
  with a `subscribe` that really registers its callback.

## ❌ Anti-patterns

- **A remote importing the host's modules over federation** (`import { auth } from
  'host/Auth'`) with a hand-written `declare module` kept in sync by hand.
- **A remote initialising analytics or flags itself**, so there are two identities or two
  racing fetches.
- **Facade reads that throw before init**, so an analytics outage breaks a page.
- **TanStack Query or another data library in the federation `shared` config**, forcing a
  fleet-wide version lockstep.
- **A remote calling `history.pushState` or setting `document.title`**, so it fights the
  host for the URL.
