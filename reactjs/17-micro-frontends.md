# 17. Micro-frontends (optional)

**In short:** the host owns the session, the URL and shared setup. Remotes only read.

- **Host:** the shell that owns the page.
- **Remote:** an app it loads at runtime, e.g. with Module Federation.

Everything else in this guide still applies inside each app.

## 17.1 Shared concerns

Auth, analytics, feature flags and monitoring:

- **Live in one platform package**, with one subpath each (`/auth`, `/flags`) and a README.
- **Are initialised once, by the host**, which publishes a small facade on `window`.
- **Are read through that facade.** A remote that calls `init*` creates a second user identity
  or a racing fetch.
- **Aren't shared over federation.** Each remote bundles its own small copy.
- **Never throw before init.** Flags read `undefined`, events are dropped with a warning,
  auth says "not ready".
- **Keep flag and event lists out of the package**, so adding one needs no release.

## 17.2 Auth in a remote

- **Read it through one `useSession()` hook** over the facade, never the SDK or
  `host/Auth`.
- **The host guarantees a signed-in user**, so skip `enabled: !!uid` (§18.3).
- **The host owns logout.**

## 17.3 Libraries

- **Share only true singletons:** `react`, `react-dom`, maybe the router.
- **Don't share TanStack Query.** Each app keeps its own version and client.

## 17.4 URLs

- **Each remote has its own route tree** under its base path (§6).
- **The host owns the URL and title.** Remotes never touch `window.history` or
  `document.title`; a small bridge syncs navigation.
- **The host sends pageviews.** Remotes track interactions only (§14).

## 17.5 Environment

A runtime source such as `globalThis.__APP_ENV__` is fine, read only in `env.ts` (§7).

## 17.6 Testing and dead code

- **List exposed modules under `entry`** in `knip.json` (§13).
- **Mock the facade** like the auth SDK (§11.2).
