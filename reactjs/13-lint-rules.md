# 13. Lint rules, types & dead code (ESLint, Knip)

Use a flat config (`eslint.config.mjs`) with two blocks: one for all `**/*.{ts,tsx}`,
and one that adds test-only rules on top for `**/*.test.{ts,tsx}`, `src/test/**` and the
test setup file. Ignore `dist` and `coverage` globally. ESLint lints only `.ts`/`.tsx`;
formatting of `.mjs`, `.json`, `.md` and `.css` is Prettier's job.

**Shared configs extended:** `@eslint/js` recommended, `typescript-eslint` recommended,
`eslint-plugin-react-hooks` recommended (latest), `eslint-plugin-react-refresh`
recommended, plus `eslint-plugin-testing-library` (`flat/react`) and
`eslint-plugin-jest-dom` (`flat/recommended`) in the test block.

**Rules set explicitly on top of those:**

| Rule                                        | Level                          | Scope | Why                                                                                                                      |
| ------------------------------------------- | ------------------------------ | ----- | ------------------------------------------------------------------------------------------------------------------------ |
| `no-console`                                | error, `allow: ['error']`      | all   | Debug logs must not ship. `console.error` stays: it is the failure-path log (§18.5) that monitoring breadcrumbs pick up.  |
| `import/order` (or `simple-import-sort`)    | error                          | all   | One import order across the repo, so a moved import never shows up as diff noise.                                        |
| `@typescript-eslint/no-unused-vars`         | **off**                        | all   | Superseded by the two `unused-imports` rules below; leaving both on double-reports.                                      |
| `unused-imports/no-unused-imports`          | error                          | all   | The same check, but `--fix` deletes the dead import instead of only flagging it.                                         |
| `unused-imports/no-unused-vars`             | error                          | all   | Unused locals and args. Configure `_`-prefixed names as exempt.                                                          |
| `react-hooks/rules-of-hooks`                | error                          | all   | A conditional hook is a runtime bug, not a style issue.                                                                  |
| `react-hooks/exhaustive-deps`               | **warn**                       | all   | Warn, not error: a deliberate partial dependency list exists (§5, §18.4) and should be argued in review, not auto-blocked. |
| `@typescript-eslint/no-explicit-any`        | error                          | all   | `any` turns type-checking off silently.                                                                                  |
| `no-restricted-syntax` (`TSUnknownKeyword`) | **warn**                       | prod  | Avoid `unknown`: model the real type. Warn, not error, and off in tests; see below.                                      |
| `quotes` / `jsx-quotes`                     | error                          | all   | Whatever style you choose, it must match Prettier (see "ESLint and Prettier must not disagree").                         |
| `react-refresh/only-export-components`      | **off**                        | tests | Test files export fixture builders and helpers beside components; Fast Refresh doesn't apply to them.                    |
| `no-restricted-syntax`                      | **off**                        | tests | A test double (a fake `Image`, a canvas stub) often needs `as unknown as T`; banning it there pushes people to `any`.     |

The React Compiler rules in recent `eslint-plugin-react-hooks` versions
(`set-state-in-effect`, `purity`, `immutability`, `refs`, …) catch exactly the §5
violations. Keep them at the plugin's level; downgrading a rule the code violates is
deciding not to see it.

## `any` is banned; `unknown` is discouraged

The two are different problems. `any` disables checking and is a hard error. `unknown`
is the _safe_ escape hatch, so its rule is a **warning**: it makes you reach for the real
type first without blocking places where `unknown` is right. Those places exist and are
expected to stay. Keep an explicit list of them in the project, for example:

- the JSON request `body` in `clients/base-api.ts` (§2.1), which the client encodes
  without knowing its shape;
- `Record<string, unknown>` at a boundary whose shape isn't yours, such as a third-party
  analytics SDK's `track` signature, called in exactly one wrapper (§14.2). **Not** at
  an analytics call site, where payloads are typed by the event catalog;
- `globalThis as unknown as { … }`: TypeScript **requires** the `unknown` hop for a
  double assertion between incompatible types (`declare global` avoids it, at the cost
  of a global name);
- `ReadonlyArray<unknown>` for values compared only by identity (an error boundary's
  `resetKeys` compared with `Object.is`);
- a reserved wire field whose shape is the backend's to define and that the app never
  reads.

**A reviewer's job is to check that each _new_ `unknown` warning belongs to a category on
the list.** If it does, keep it; if not, declare the type instead. The warning count
going down is good; it going up without a reason in the diff is what to push back on.

## ESLint and Prettier must not disagree

`quotes` and `jsx-quotes` are formatting rules, and formatting is otherwise Prettier's
job, so each has a matching key in `.prettierrc` (`singleQuote`, `jsxSingleQuote`).
Without the pair, `lint-staged` runs `eslint --fix` and then `prettier --write`, Prettier
rewrites every JSX attribute back, and CI's `lint` job fails on files that just passed
pre-commit. **Adding a formatting rule to ESLint means adding its Prettier counterpart in
the same change**, or leaving that concern to Prettier alone (the simpler default).
Semicolons and quote style are cross-repo decisions: make them once, deliberately.

## Dead code: Knip

**ESLint sees one file at a time; [Knip](https://knip.dev) sees the whole project.**
`unused-imports` removes a dead import inside a file, but only Knip can tell that an
export has no importer, a file is reached by nothing, or a package in `package.json` is
never used. It follows imports from the app's entry points and reports whatever it never
reaches: unused files, exports, types and dependencies. It also reports packages that
are imported but not declared.

```json
{
  "$schema": "https://unpkg.com/knip@6/schema.json",
  "project": ["src/**/*.{ts,tsx}!", "!src/test/**!"],
  "ignoreExportsUsedInFile": { "interface": true, "type": true }
}
```

- **Run it in both modes; each finds what the other misses.**
  - `knip` covers everything, tests and `devDependencies` included.
  - `knip --production` leaves tests out, so it also finds code that **only a test still
    uses**. The default run calls that code used, because the test imports it. The
    trailing `!` in the config marks the patterns that apply in this mode, and
    `!src/test/**!` keeps the shared test infrastructure out of it.
- **`ignoreExportsUsedInFile` covers types only.** Props and hook-return interfaces are
  exported on purpose even when only their own file uses them (§4, §10). A _value_
  exported but used only in its own file is still reported: drop the `export`.
- **Add entry points only for what Knip can't find.** It picks up `index.html` and the
  Vite, Jest and ESLint configs by itself. Files that something outside the repo loads
  need an `entry` line, such as the modules a micro-frontend remote exposes (§17).
- **Fix the config before you ignore.** A wrong report usually means a missing `entry`.
  Use `ignoreDependencies` for a package that is used in a way Knip can't see, and never
  a broad `ignore` pattern: it hides real dead code along with the false report.
- **Delete what it finds.** Don't keep code "for later"; git history has it (§9).
  `knip --fix` removes unused exports and dependencies, and adding
  `--allow-remove-files` deletes unused files too. Run it by hand on a clean working
  tree and read the diff. Never put `knip --fix` in a hook or in CI.
- **Knip loads config files such as `vite.config.ts`.** If one throws on a missing env
  var (a release SHA, for example), Knip reports an error loading it. Give the var a
  placeholder in the `knip` script.

When you add Knip to an existing project, clear the backlog first in a PR of its own, and
then turn the gate on.

## Enforcement

Enforcement happens in two places, and both fail closed:

- **Pre-commit**: the hook runs `lint-staged`, the type check and `knip`. Knip always
  checks the whole project, so it runs as its own command and not through `lint-staged`:
  deleting the last import of a file makes a _different_, unstaged file dead.
  `lint-staged` pipes staged `*.{ts,tsx}` through `eslint --fix` then
  `prettier --write`. `--fix` is not a bypass: anything it can't fix still exits non-zero
  and aborts the commit.
- **CI**: the `lint` job runs ESLint over the whole repo (§12), catching what pre-commit
  missed because it only lints staged files. A separate `knip` job runs both Knip modes.

Neither gate fails on ESLint warnings, so `exhaustive-deps` and the `unknown` rule are
advisory by design: they are review prompts, not build breakers. Promoting either to
`error`, or adding `--max-warnings=0`, is a policy change to make deliberately, not a
cleanup.

An `eslint-disable` comment is reviewable: it names the rule (never a bare
`eslint-disable`) and gives a reason (§9). The same goes for `@ts-expect-error`.

## Config sketch

Check each plugin's docs for its current export names; the shape is what matters.

```js
// eslint.config.mjs
import js from '@eslint/js'
import tseslint from 'typescript-eslint'
import reactHooks from 'eslint-plugin-react-hooks'
import reactRefresh from 'eslint-plugin-react-refresh'
import importPlugin from 'eslint-plugin-import'
import unusedImports from 'eslint-plugin-unused-imports'
import testingLibrary from 'eslint-plugin-testing-library'
import jestDom from 'eslint-plugin-jest-dom'

export default tseslint.config(
  { ignores: ['dist', 'coverage'] },
  {
    files: ['**/*.{ts,tsx}'],
    extends: [
      js.configs.recommended,
      ...tseslint.configs.recommended,
      reactHooks.configs['recommended-latest'],
      reactRefresh.configs.recommended,
    ],
    plugins: { import: importPlugin, 'unused-imports': unusedImports },
    rules: {
      'no-console': ['error', { allow: ['error'] }],
      'import/order': 'error',
      '@typescript-eslint/no-unused-vars': 'off',
      'unused-imports/no-unused-imports': 'error',
      'unused-imports/no-unused-vars': ['error', { argsIgnorePattern: '^_', varsIgnorePattern: '^_' }],
      'react-hooks/exhaustive-deps': 'warn',
      '@typescript-eslint/no-explicit-any': 'error',
      'no-restricted-syntax': ['warn', { selector: 'TSUnknownKeyword', message: 'Model the real type; see the allowed-unknown list.' }],
    },
  },
  {
    files: ['**/*.test.{ts,tsx}', 'src/test/**', 'jest.setup.ts'],
    extends: [testingLibrary.configs['flat/react'], jestDom.configs['flat/recommended']],
    rules: {
      'react-refresh/only-export-components': 'off',
      'no-restricted-syntax': 'off',
    },
  }
)
```

## ❌ Anti-patterns

- **A legacy `.eslintrc` with mismatched plugin and parser majors**, so the config
  silently doesn't do what it says.
- **`no-console` at `warn`, allowing `console.warn`**: debug logs ship, and a warning is
  invisible by policy because no gate fails on warnings. Worse: a utility that
  monkey-patches `console.warn` at runtime to silence React warnings.
- **The unused-code rules inverted**: `@typescript-eslint/no-unused-vars` on and
  `unused-imports` absent, so dead imports are flagged but never auto-deleted.
- **Dead code nobody looks for**: no Knip, or Knip installed but run by no gate, so unused
  files, exports and packages pile up until someone does a yearly clean-up.
- **Knip silenced instead of configured**: a long `ignore` list, or `--no-exit-code` in
  CI, so it can never fail.
- **Import order delegated to a formatter plugin that no gate runs.** A rule nothing
  runs is documentation, not enforcement.
- **React Compiler rules downgraded from `error` to `warn`**, exactly the rules that
  would have flagged state resets in effects and in-place cache mutation (§5).
- **`unknown` unrestricted**, with no rule and no allowed-uses list.
- **Suppressions that name the rule but never the reason**, and a dozen
  `@ts-expect-error` lines sharing a copy-pasted non-reason, with `ban-ts-comment`
  weakened globally.
- **An armed Prettier trap**: adopting `jsx-quotes: prefer-single` while `.prettierrc`
  lacks `jsxSingleQuote: true`. The two then fight on every JSX attribute, between
  pre-commit and CI.
