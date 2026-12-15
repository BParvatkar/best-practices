# 4. Hooks conventions

How hooks are named, where they live and what they return. How data hooks fetch,
cache and write through React Query is in §18.

## 4.1 Naming, placement and shape

- **Naming:** a kebab-case `use-<thing>.ts` file with a camelCase `useThing` export.
- **Placement:** scoped to one container → `containers/<container>/hooks/`; used across
  containers → `shared/hooks/`.
- **Mapping stays inline in the hook unless it is complex.** Short, simple wire→view
  mapping (a few renames, a format call, one derived boolean) lives in the hook or its
  `select`, and the hook's tests cover it. Extract it to a `<thing>-mapping.ts` sibling
  (no `use-` prefix, because it is not a hook, §8) only when it holds real logic:
  several branches, precedence rules, a business rule whose naive read is wrong. That
  is logic that needs table-driven tests the hook test can't express cleanly. Don't
  extract just to make a function "directly testable" (§11.1).
- **The return shape is a named interface** (`UseProfile`) whose field names say what
  they hold, with no per-field JSDoc restating them (§9). Mutation hooks are the
  exception (§18.4).

## ❌ Anti-patterns

- **No declared return contract**: a hook whose return type is whatever its body
  happens to produce, so a refactor inside it silently changes what every caller gets.
