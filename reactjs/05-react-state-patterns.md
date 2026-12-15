# 5. React state patterns

## 5.1 Render-adjust, not an effect

**Reset prop-driven state during render, not in an effect.** This is React's
"store information from previous renders" pattern. Use it everywhere a dialog resets on
open:

```ts
const [prevOpen, setPrevOpen] = useState(open)
if (open !== prevOpen) {
  setPrevOpen(open)
  if (open) {
    /* reset fields */
  }
}
```

It needs no lint suppression and costs no extra paint, unlike an effect that sets state
after the first render. Values that are pure derivations of props or state are not
state at all: compute them during render (and memoise only when measurement says so).

## 5.2 No local copies of server state

A hook that seeds an optimistic local copy of the profile and patches it in place
creates a private truth that other consumers (the navbar's user menu) never see. The
fix is not a better copy but **no copy**: derive straight from the shared query, and
let each write invalidate it (§18.4).

## 5.3 Snapshot-at-open for validation baselines

A change-name dialog validates against `nameAtOpen`, not the live `currentName` prop.
Because the post-save refetch lands while the dialog is still up (§18.4), validating
against the live prop would flash "this is already your name" as it closes. The
snapshot is load-bearing, not merely defensive.

## 5.4 Async handlers guard, then hand off to the mutation

```ts
function save() {
  if (error || isPending) return
  mutate(value, { onSuccess: onClose })
}
```

No `try/catch/finally` and no `submitting` flag. The dialog owns the write (§18.4), so
closing on success and staying open with a message on failure are its own decisions.

## 5.5 The `DialogProps` contract

**Every dialog extends one shared `DialogProps`** (in `shared/types.ts`: `open`,
`onClose`, and an optional `onSubmit`) and adds only what it alone needs.

```ts
export interface DialogProps {
  open: boolean
  onClose: () => void
  onSubmit?: () => void
}
```

- **Dialogs are controlled, so a dialog never closes itself.** It asks, and the parent
  responds with a named handler (`const closeDialog = () => setOpen(false)` …
  `onClose={closeDialog}`, with no inline handlers, §10).
- **`onClose()` takes no argument, on purpose.** Many design systems speak
  `onOpenChange(open)`, but a dialog only ever reports "close". A boolean the caller has
  to branch on invites a `setOpen`-shaped handler that could reopen the dialog from
  inside. Adapt at the boundary, in a named handler:
  `function handleOpenChange(open: boolean) { if (!open) onClose() }`. Consuming the
  design system's `onOpenChange` there is fine; what gets flagged is a dialog that
  _exposes_ `onOpenChange` (or `onPopupClose`, …) as its own close prop.
- **The completed-action callback is `onSubmit`**, and it sits on the base interface so
  the type fixes its name: no `onDeleted`, `onChanged` or `onSaved` for what is the same
  cue to a parent. It is optional for **every** dialog, including one whose parent is
  expected to respond (default it to a no-op rather than re-declaring it as required).
- **`onSubmit` means the action succeeded, not that the dialog closed.** A dialog that
  does both fires `onClose` first. Collapsing the two into `onSuccess: onSubmit` skips
  the dismissal and leaves the dialog open beneath whatever the parent opens next.
- Consequence to watch: `onClose` is usually a fresh closure on every parent render. An
  effect that depends on it re-runs on every parent render, so keep setup that must
  happen once per _open_ (a body scroll lock, a mutation `reset()`) in its own effect
  keyed on `open` alone.

## 5.6 Design systems built on web components

If the design system ships custom elements (Stencil, Lit, …), two workarounds come up
again and again. Each is a workaround, so each carries a one-line comment saying what
breaks without it (§9):

- **Remount when slotted text changes.** When the slotted label of a custom element
  will change ("Upload photo" ↔ "Change photo"), set `key={label}` so React remounts the
  element instead of mutating slotted text in place, which can corrupt the light DOM
  when the component relocates its slots.
- **Native events inside portals.** React's synthetic handlers may not fire inside a
  dialog the design system portals to `document.body`. Attach native listeners through
  one shared `useNativeEvent(ref, type, handler)` hook that keeps the handler in a ref.

## ❌ Anti-patterns

- **Prop-driven resets in `useEffect`**, often with an
  `eslint-disable react-hooks/exhaustive-deps` to survive:

  ```tsx
  useEffect(() => {
    if (!isOpen) return
    setShowFeedbackForm(!hasGivenFeedback(itemId))
    setHasSubmitted(false)
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, [isOpen, itemId])
  ```

  A filtered list kept as _state_ and resynced from props by an effect is a derivation
  dressed up as state; compute it during render.

- **Local copies of server state**: a server boolean mirrored into local state by an
  effect, then patched in `onMutate`/`onError` _in addition to_ `setQueryData`, so two
  sources of truth are reconciled by hand. Several local booleans synced from one query.
  A module-scope `let` flag only a test reset can clear. Mutating the cached object in
  place during render, which is the copy problem inverted.
- **Validation baselines read live**: a form whose `defaultValues` and validation
  schema are built from the live server value on every render, so the baseline moves
  when the post-save refetch lands.
- **No async-handler discipline**: every write is
  `toast.loading → try { await … } catch { toast.dismiss }` with hand-rolled loading
  flags. The dialog owns neither the pending state nor the error UI; the toast does.
- **No shared dialog contract**: several bespoke prop interfaces with three close-prop
  spellings (`onOpenChange`, `onClose`, `onPopupClose`) and no `onSubmit`. Dialogs that
  close _themselves_ from effects when a prop or feature flag doesn't suit them, which
  is the parent's decision made by the child. A modal reaching into its child form
  through a `resetFormRef` filled by an effect, a control channel outside props.
