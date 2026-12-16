# 9. Comments

**In short:** names and types explain the code. Comment only what they can't.

```tsx
// ❌ repeats the code
/** The user's email. */
email: string

// ✅ explains a workaround
// The design system moves this label in the DOM. Without a remount, its text gets corrupted.
<Button key={label}>{label}</Button>
```

## ✅ Comment when

- **It's a workaround.** Say what breaks without it.
- **It's hard to follow and can't be simpler**: an algorithm, an ordering, a surprising
  business rule.
- **It's a suppression.** `eslint-disable` and `@ts-expect-error` name the rule and the
  reason.

## ❌ Don't write

- **File headers and section banners.** Split the file instead.
- **Commented-out code.** Git has it.
- **TODOs with no owner or ticket.**
- **References to this guide.**

## Keep it true

- **Fix or delete a wrong comment** in the same change. People trust comments over code.
- **Delete stale docs** too: old architecture notes, an outdated `CLAUDE.md`.
- **Test names are documentation.** Write them as sentences (§11.4).
