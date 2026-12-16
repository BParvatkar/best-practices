# 6. Routing

**In short:** one file shows every URL, and each page loads on its own.

## Rules

- **One route tree** in `src/routes/app-routes.tsx`, nested routes included.
- **Paths are plain strings**, with one spelling per path. No constants module.
- **Lazy-load every routed view**, with one `<Suspense>` per section:

  ```tsx
  const SettingsHome = lazy(() => import('../containers/settings/home'))

  <Route path='settings' element={<Suspense fallback={<Loader />}><SettingsLayout /></Suspense>}>
  ```

- **Add the container's name here only**, as in `SettingsHome`, so two `home` views don't
  clash in this file.
- **Routed views use `export default`** (`lazy` needs it). Everything else uses named
  exports.
- **`containers/<container>/index.tsx` is the layout**, not a router.
- **Redirect unknown paths** with `<Navigate replace>`.
