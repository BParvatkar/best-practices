# 10. Component conventions

- **Components are typed with `FC<Props>` and an exported `<Name>Props` interface.**
  Prop names and types carry the contract; a callback prop gets a comment only when
  something about it isn't visible from its type. The exported interface isn't
  ceremony: it lets a test, a story or a second call site build valid props without
  copying the shape. (If your team prefers plain function declarations,
  `function Name(props: NameProps)`, that works equally well. The rule that matters is
  the exported, named props interface.)
- **No inline handlers.** An event or callback prop (`onClick`, `onRetry`,
  `onItemSelect`, `onOpenChange`, …) gets a **named** function declared in the component
  body: `onClick={retry}`, never `onClick={() => …}`. The same goes for callbacks
  passed to a mutation (`mutate(v, { onSuccess: trackCreated })`). The name says what
  the control does, the body has one place to add a `trackEvent` (§14), and a diff that
  moves the control doesn't have to move its logic.
  - A handler that needs a value from a list row belongs to the row: extract a row
    component that owns it rather than closing over the loop variable inline.
  - Render callbacks that _return_ markup (`items.map((item) => …)`, render props) are
    not handlers and are exempt.
  - Reviewers flag every new inline handler, and any existing one on a line the change
    touches.
- **Name derived values before the `return`; keep JSX for markup.** Any expression
  beyond a plain prop or variable (a fallback, a ternary, a join, a format call, a
  condition that combines two flags) is computed as a named `const` in the component
  body, and the JSX uses the name. The JSX then reads as layout, and the name says what
  the value is.

  ```tsx
  // ❌ the reader has to decode it inside the markup
  <Text>{title || subtitle}</Text>
  {isOwner && !isArchived && <EditButton />}

  // ✅ decided once, named, then rendered
  const heading = title || subtitle
  const canEdit = isOwner && !isArchived
  …
  <Text>{heading}</Text>
  {canEdit && <EditButton />}
  ```

  A value the hook can decide belongs in the view-model instead (§3). A value only this
  component needs is named here.
- **Presentational components receive view-model + callbacks only**: no fetching, no
  service imports, no query or mutation hooks. A fetching leaf is worst in a shared
  layer, because every consumer of a shared card inherits a hidden network dependency
  and can no longer render it from plain props in a test. Access rules arrive
  pre-computed (`isBusinessUser`, `hasPasswordLogin`), and the component only shows or
  hides things. That is also what makes it testable from plain props with no network or
  auth setup: assert the visibility and display rules, not the design system's rendering
  (§11.3). (Components that own a write, such as a dialog with its mutation hook, are
  containers in this sense, per §18.4.)
- **Small layout primitives are extracted locally.** A `SettingsCard` frame shared by
  the container's cards lives in the container; an `InfoRow` used by one file stays
  private inside that file.
- **Destructive flows use the three-gate pattern** (for example a delete-account
  dialog): pick a reason (whose wire values mirror the backend's codes), acknowledge
  that the action is permanent, and type a case-sensitive confirm word with paste
  blocked. The button stays disabled until all three gates pass.
- **Security-sensitive UX is deliberate**: paste blocked on confirm fields (a typo
  guard), passwords never managed in-app when a dedicated accounts service exists (full
  redirect there), re-authentication forced before an email change. Blocking paste
  looks like a bug, so that one line says why.

## ❌ Anti-patterns

- **Several props-typing dialects**: exported `<Name>Props`, non-exported ones (the
  same shape, but tests and consumers can't import it), inline anonymous types
  (`FC<{ title: string; slug: string }>`), and intersection variants
  (`FC<WithClassName & { … }>`).
- **"Presentational" components that fetch.** The telling shape is one file with both
  halves: a clean `SimilarProjectCards` (view-model + callbacks) beside a
  `SimilarProjectsSection` that fetches, checks a feature flag and triple-falls-back on
  the payload (`data?.similar ?? data?.recommendations ?? data?.items ?? []`). Worse
  when the fetching leaf is the most reused card in the app.
- **Access rules computed in leaves, again and again.** A progress hook called from a
  dozen leaves, each re-deriving its own gate (`isEnrolled && !!isAuthorized`,
  `isLocked || !isEnrolled`, `isCompleted && !!certificate`). The same business rule
  spelled five ways in five leaves means five places for one bug fix. The end state: one
  component calling eleven hooks and deciding plan, partner and enrolment gates inline.
  The hook layer should hand leaves `canEnroll`, `canRestart`, `isCertificateVisible` as
  pre-decided booleans (§3).
