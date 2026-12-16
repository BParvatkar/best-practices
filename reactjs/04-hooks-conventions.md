# 4. Hooks

**In short:** predictable names, one place to live, a declared return type. Data fetching
is in §18.

## 4.1 Rules

- **Name:** file `use-profile.ts`, export `useProfile`.
- **Place:** one container (§1) → `containers/<container>/hooks/`. Several → `shared/hooks/`.
- **Map inline** by default. Move it to `<thing>-mapping.ts` only when it has real branches
  or precedence rules that need their own test table.
- **Return a named interface**, like `UseProfile` in §3, so a refactor can't silently change
  what callers get. Mutation hooks are the exception (§18.4).
