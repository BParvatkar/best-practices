# 13. Lint rules & dead code

**In short:** ESLint checks each file, Knip checks the whole project, Prettier formats.

## Rules we set

On top of the recommended configs for JS, TypeScript, React Hooks, React Refresh, Testing
Library and jest-dom:

| Rule                                     | Level                | Why                                               |
| ---------------------------------------- | -------------------- | ------------------------------------------------- |
| `no-console`                             | error                | No debug logs. `console.error` is allowed.        |
| `no-nested-ternary`                      | error                | Return early instead (§19.1).                     |
| `import/order`                           | error                | No import noise in diffs.                         |
| `unused-imports/no-unused-imports`       | error                | Auto-removes dead imports.                        |
| `unused-imports/no-unused-vars`          | error                | `_` prefix is exempt.                             |
| `@typescript-eslint/no-unused-vars`      | off                  | Replaced by the two above.                        |
| `react-hooks/rules-of-hooks`             | error                | A conditional hook is a bug.                      |
| `react-hooks/exhaustive-deps`            | warn                 | Exceptions exist; argue them in review.           |
| `@typescript-eslint/no-explicit-any`     | error                | `any` turns type checking off.                    |
| `no-restricted-syntax` (`unknown`)       | warn, off in tests   | Use the real type first.                          |
| `react-refresh/only-export-components`   | on, off in tests     | Test files export helpers.                        |

- **Keep the React Compiler rules on.** They catch §5 mistakes.
- **Suppressions need a reason** (§9).
- **Warnings don't fail the build.** They are review prompts.

## When `unknown` is fine

Keep a list of allowed uses, for example:

- the JSON body in `base-api.ts`,
- a third-party SDK's own signature, wrapped once,
- `globalThis as unknown as { … }`,
- values compared only by identity,
- a backend field the app never reads.

## ESLint and Prettier must agree

- **Leave formatting to Prettier.** That is the simple default.
- **Set quote rules in ESLint?** Match `singleQuote` and `jsxSingleQuote` in `.prettierrc`,
  or CI fails on files that passed pre-commit.

## Dead code: Knip

[Knip](https://knip.dev) finds unused files, exports, types and packages.

```json
{
  "$schema": "https://unpkg.com/knip@6/schema.json",
  "project": ["src/**/*.{ts,tsx}!", "!src/test/**!"],
  "ignoreExportsUsedInFile": { "interface": true, "type": true }
}
```

- **Run both modes.** `knip` checks everything. `knip --production` also finds code only
  tests use.
- **Delete what it finds.** Git keeps the history.
- **Wrong report? Add an `entry`**, not a broad `ignore` or `--no-exit-code`.
- **Never run `knip --fix` in a hook or CI.** Run it by hand and read the diff.
- **Config needs an env var?** Give it a placeholder in the `knip` script.
- **Existing project?** Clear the backlog in its own PR, then turn the gate on.

## Where it runs

Both run on pre-commit and in CI (§12).

- **`lint-staged`** runs `eslint --fix`, then `prettier --write`, on staged files.
- **Knip** runs as its own command, because it needs the whole project.

## Config sketch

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
      'no-nested-ternary': 'error',
      'import/order': 'error',
      '@typescript-eslint/no-unused-vars': 'off',
      'unused-imports/no-unused-imports': 'error',
      'unused-imports/no-unused-vars': ['error', { argsIgnorePattern: '^_', varsIgnorePattern: '^_' }],
      'react-hooks/exhaustive-deps': 'warn',
      '@typescript-eslint/no-explicit-any': 'error',
      'no-restricted-syntax': ['warn', { selector: 'TSUnknownKeyword', message: 'Model the real type.' }],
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

Export names vary by plugin version, so check their docs.

## ❌ Avoid

- **Rules no gate runs.** They are only documentation.
- **Turning a rule down because the code breaks it.**
