# 9. Documentation-in-code conventions

**Comments are the exception, not the default.** Code explains itself through names,
types and small functions; a comment is added only where those can't carry the
meaning. Every comment is one more thing that can drift from the code, and readers trust
a comment over the code beneath it, so each one has to earn its place.

**Comment only when one of these holds:**

- **The code is hacky**: a workaround for a platform, library or design-system quirk (a
  `key=` remount, native events in a portal, a CSS override of a component's host
  styles). Say what breaks without it, in one line, at the use site.
- **The code is hard to follow and can't be made simpler**: a non-obvious algorithm, an
  ordering that matters for a reason the code can't show, a business rule whose naive
  read is wrong. Try a better name or a smaller function first; comment only what's
  left.
- **A suppression**: every `eslint-disable` and `@ts-expect-error` names the rule and
  the reason (§13).

**Don't write:**

- **File-header JSDoc by default.** A file named `core.service.ts` beside
  `core.service.types.ts` doesn't need a header saying where its types live.
- **Comments that restate the code**: what a function does when its name already says
  it, `/** The user's email. */` on `email: string`, per-field JSDoc on a return
  interface with clear field names, a comment on every config default.
- **Section banners** (`// ---- helpers ----`). A file long enough to need a map is a
  file to split.
- **Pointers to this guide** (`// render-adjust, not an effect`, `// §4`). The pattern
  is the standard; the code doesn't need to cite it.
- **Commented-out code.** Delete it. Git history keeps it losslessly, and the commented
  copy only rots.
- **TODOs without an owner or a ticket.**

**Keep existing comments true.** A comment that no longer matches the code is worse than
none, because it is trusted. Fix or delete it in the same change. Test files follow the
same rule: their `it(…)` names, written as behaviour sentences, are the documentation
(§11.4).

**Delete docs that no longer describe reality** rather than letting them drift: stale
`docs/*.md` architecture notes, an `AGENTS.md` / `CLAUDE.md` that no longer matches the
code, personal editor workspace files (those are per developer, not repo artifacts).

## ❌ Anti-patterns

- **Commented-out code shipped instead of deleted**: a redirect stub wrapped in its own
  remains (commented imports, two commented components, a `TODO: temporarily disabled`);
  `return null` above a 25-line commented JSX tree. Its imports won't compile by the
  time anyone un-comments it, and it turns every grep into an archaeology dig.
- **Doc comments that lie**: JSDoc that says "wrapper for the Next.js link" on a
  component that wraps React Router's `Link`; a header that advertises SSR behaviour in
  a client-only SPA, or names an env var the code doesn't read; two duplicate modules
  with _contradictory_ headers.
- **Suppressions and TODOs with no why**: a dozen `@ts-expect-error` lines sharing the
  same non-reason (`-- legacy migration`); `// TODO: remove after testing` (which
  testing? when?); `{/* TODO: replace with API data */}` around user-visible numbers.
- **The opposite failure: hard code with no word on it.** A 200-line hook running three
  optimistic-update blocks without a line on what invariant they preserve. That is
  exactly the case a comment is for: a few lines there, not headers on every file.
