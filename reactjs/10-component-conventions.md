# 10. Components

**In short:** components take ready data and callbacks, and JSX stays pure markup.

## Rules

- **Export the props type:** `FC<Props>` with an exported `<Name>Props` interface, so
  tests can reuse it. Plain functions are fine too.
- **Name every handler.** `onClick={retry}`, never `onClick={() => …}`. This includes
  mutation callbacks.
  - Needs a value from a list row? Extract a row component.
  - Render callbacks like `items.map(…)` are fine.
- **Name values before the `return`:**

  ```tsx
  // ❌
  {isOwner && !isArchived && <EditButton />}

  // ✅
  const canEdit = isOwner && !isArchived
  …
  {canEdit && <EditButton />}
  ```

- **Return early for loading and error states** (§19.1), after every hook has been called:

  ```tsx
  // ❌
  return isPending ? <Loader /> : isError ? <ErrorMessage /> : <InvoiceList invoices={invoices} />

  // ✅
  if (isPending) return <Loader />
  if (isError) return <ErrorMessage />

  return <InvoiceList invoices={invoices} />
  ```

- **Presentational components don't fetch**, or every screen using them inherits a hidden
  request. Components that own a write, such as dialogs, may use its mutation hook (§18.4).
- **Keep small layout pieces local** to the container or file.

## Destructive actions: three gates

The button stays disabled until the user:

1. picks a reason,
2. accepts that it is permanent,
3. types a case-sensitive confirm word, with paste blocked.

## Security-sensitive screens

- **Passwords** go to the accounts service, never in-app, when you have one.
- **Email changes** require signing in again.
- **Blocked paste** gets a comment, since it looks like a bug.
