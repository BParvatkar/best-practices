# 6. Routing conventions

- **One central route tree** in `src/routes/app-routes.tsx`, including nested routes.
  A container doesn't declare a private `<Routes>` block; its nested routes
  (`home`, `billing`, the index redirect, the wildcard) are inlined into the central
  tree, so the whole URL space is readable in a single file.
- **Route paths are inline string literals; there is no path-constants module.**
  Navigation and matching use `'/settings/home'` and `pathname.startsWith('/projects')`
  directly. The trade: paths are stable, and reading a literal beats resolving a level
  of indirection. Whichever convention a project picks, the reviewable property is
  **one spelling per path**. (A typed router such as TanStack Router gives you checked
  paths without a constants module.)
- **Every routed view is lazy-loaded on its own**, with one `<Suspense>` at the section
  boundary:

  ```tsx
  const SettingsHome = lazy(() => import('../containers/settings/settings-home'))
  const SettingsBilling = lazy(() => import('../containers/settings/settings-billing'))
  …
  <Route path='settings' element={<Suspense fallback={<Loader />}><SettingsLayout /></Suspense>}>
  ```

  A visit to settings shouldn't download the code for every other screen.

- **Routed views use `export default`**, which `lazy()` requires. Non-routed components
  keep named exports.
- `containers/<container>/index.tsx` is the container's **layout component** (header,
  chrome, `<Outlet />`), not a router.
- **Unknown paths redirect** with `<Navigate replace>`: an index redirect inside each
  section, and a global wildcard to the default landing page.
- **The route tree itself is not unit-tested** (§11.5). Asserting that the router
  matches a path tests the library, not a decision of ours. Route-adjacent behaviour is
  covered where the decision lives: lazy loading through the views' default exports, and
  navigation through assertions in component tests.

## ❌ Anti-patterns

- **A path-constants module that pays both costs**: several enums (`AppPath`,
  `PublicPath`, `UrlSegment`, …) referenced across dozens of files, while one helper
  re-declares `const PROJECTS = '/projects'` beside the enum, another rebuilds the same
  paths as regexes, and a screen navigates with a raw literal anyway. The indirection
  hides the URL space and still fails to deduplicate it: three spellings per path.
- **No routed view lazy-loaded**: `lazy()` used for modals but not for a single page, so
  every route is in the main bundle.
- **Orphaned route surface**: page components wired to no route, a dead
  `ProtectedRoute`, an unused layout, helpers left over from a previous framework. Route
  surface nothing reaches is dead code that misleads everyone who greps it. Delete it;
  git history keeps it recoverable (§9). Knip finds it for you (§13).
