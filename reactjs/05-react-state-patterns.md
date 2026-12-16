# 5. React state patterns

**In short:** derive what you can, never copy server state, and don't use effects to reset
state.

## 5.1 Reset during render, not in an effect

```ts
// ❌ shows the old name first, and breaks the exhaustive-deps lint rule
useEffect(() => {
  if (open) setName(currentName)
}, [open])

// ✅
const [prevOpen, setPrevOpen] = useState(open)
if (open !== prevOpen) {
  setPrevOpen(open)
  if (open) setName(currentName)
}
```

**Derived values aren't state.** Compute them during render.

## 5.2 No local copies of server state

Read from the shared query and let each write invalidate it (§18.4). A copy leaves other
screens out of date.

## 5.3 Validate against a snapshot

Compare with the value **when the dialog opened** (`nameAtOpen`), not the live prop. The
refetch lands before the dialog closes, and would flash "this is already your name".

## 5.4 Async handlers: guard, then mutate

```ts
function save() {
  if (error || isPending) return
  mutate(value, { onSuccess: onClose })
}
```

`isPending` replaces a `submitting` flag, and `isError` replaces `try/catch`.

## 5.5 One `DialogProps` for every dialog

```ts
export interface DialogProps {
  open: boolean
  onClose: () => void
  onSubmit?: () => void
}
```

- **A dialog never closes itself.** It calls `onClose`; the parent decides.
- **`onClose` takes no argument.** Adapt the design system's `onOpenChange(open)` in a
  named handler inside the dialog.
- **`onSubmit` means "it succeeded"**, not "it closed". If both apply, call `onClose`
  first.
- **One name only.** Not `onSaved`, `onDeleted` or `onChanged`.
- **Once-per-open setup** goes in an effect that depends on `open` alone.

## 5.6 Web-component design systems

Two known workarounds, each with a one-line comment:

- **Slotted text changes?** Set `key={label}` to remount the element.
- **Events don't fire inside a portal?** Use one shared `useNativeEvent` hook.
