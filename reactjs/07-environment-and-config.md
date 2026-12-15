# 7. Environment & config conventions

The bundler differs between projects (Vite exposes `VITE_*` on `import.meta.env`,
rsbuild `PUBLIC_*`, Create React App `REACT_APP_*` on `process.env`, a micro-frontend
remote may read a runtime shim on `globalThis`), but the invariants don't: **one module
reads the raw environment and validates it against a schema at boot, required vars
have no fallback, optional vars are `null` when unset, and every value is converted
to its real type in that module.** Substitute your own prefix and read mechanism in the
examples below.

- **`src/config/env.ts` is the ONLY file that reads the raw environment.** Everything
  else imports the typed `env` object.
- **Validate with a schema library, at boot.** The reference choice is
  [Zod](https://zod.dev); [Valibot](https://valibot.dev) is the equivalent when bundle
  size matters. Not Joi: it is built for Node, adds well over 100 KB to a browser
  bundle, and doesn't infer TypeScript types from the schema. The schema is parsed once,
  when `env.ts` is first imported, and throws one error listing **every** missing or
  invalid var by name, so a misconfigured deploy fails at boot, not when a user reaches
  the feature.
- **Required vars have no fallback.** Their value comes from the environment or the app
  doesn't start. No `|| 'local'`, no `?? 'http://localhost:3000'`, no default in the
  schema. A default hides a missing var in exactly the deploy where it matters.
- **Optional vars are `null` when unset**: never `''`, never a made-up default. A
  consumer checks `env.sentryDsn === null` (or `if (env.sentryDsn)`) and the type says
  the value may be missing. A var that is present must be valid: an empty `VITE_X=`
  line fails validation, so delete the line to leave an optional var unset.
- **Every conversion happens in `env.ts`.** The environment only holds strings, so the
  schema turns them into what the app uses: a number (`z.coerce.number()`), a boolean
  (`z.stringbool()` for `true`/`false`), a closed set (`z.enum([…])`), a URL
  (`z.url()`). Derived flags such as `isProduction` are computed there too. Nothing
  outside `env.ts` calls `Number(env.x)` or compares `env.flag === 'true'`.
- `isProduction` is about the _deployment_ environment (`appEnv`), not the bundler's
  build mode, which is a different question.
- The `env` object is exported **`as const`**.

```ts
// src/config/env.ts
import { z } from 'zod'

const schema = z.object({
  VITE_APP_ENV: z.enum(['local', 'staging', 'production']),
  VITE_CORE_API_URL: z.url(),
  VITE_ACCOUNTS_API_URL: z.url(),
  VITE_REQUEST_TIMEOUT_MS: z.coerce.number().int().positive(),
  VITE_SENTRY_DSN: z.url().optional(),
})

const raw = schema.parse(import.meta.env)

export const env = {
  appEnv: raw.VITE_APP_ENV,
  isProduction: raw.VITE_APP_ENV === 'production',
  coreApiUrl: raw.VITE_CORE_API_URL,
  accountsApiUrl: raw.VITE_ACCOUNTS_API_URL,
  requestTimeoutMs: raw.VITE_REQUEST_TIMEOUT_MS,
  // Optional: monitoring stays disabled when this is null.
  sentryDsn: raw.VITE_SENTRY_DSN ?? null,
} as const
```

The `?? null` on an optional var is the one `??` in this file. It turns "unset" into
the app's spelling of it, not into a default value.

- **Lean on the bundler instead of re-implementing it.** If the bundler already exposes
  every prefixed `.env` var, don't add a manual `loadEnv` plus spread in the bundler
  config. Reserve `define` for values that do NOT come from `.env` (a release SHA from
  the CI environment, build flags).
- **Type env vars generically** in `env.d.ts` with a template-literal index signature,
  so adding a var needs no type edit there; the schema is what types the `env` object:

  ```ts
  interface ImportMetaEnv {
    readonly [key: `VITE_${string}`]: string | undefined
  }
  ```

- **The recipe for adding a variable** belongs in the project's contributor docs (or
  `CLAUDE.md` / `AGENTS.md`), not in a file header: set it in `.env`, add it to the
  schema and to the `env` object. Nothing else, **except when the var is required,
  which also needs a value in the test env stub** (`src/test/env.ts`, §11.7). Because
  the schema throws during module evaluation, a new required var with no stub value
  breaks every test that imports anything network-related. The stub is part of adding a
  required variable, not test housekeeping.
- **Mind the bundler's static replacement.** Bundlers substitute env access by static
  string replacement, so bracket access with a variable key (`import.meta.env[key]`)
  silently returns `undefined`. Vite replaces `import.meta.env` as a whole object, so
  `schema.parse(import.meta.env)` works. On a bundler that only replaces each literal
  key (webpack's `DefinePlugin`, for example), pass the schema an object that reads
  every key by its literal path instead.

## ❌ Anti-patterns

- **No central env module**: dozens of files read the environment directly, including
  domain utilities, `queryFn`s and JSX (`<Form id={import.meta.env.VITE_FORM_ID} />`).
  Each one is a config dependency invisible to anyone reading the module list.
- **Guards that run per call instead of failing at boot**: a `queryFn` that throws
  `Missing VITE_… ` on every invocation, URL helpers that re-validate the base URL on
  every call. A misconfigured deploy is then discovered when a user reaches the feature,
  as a query error, not at boot as a named missing variable.
- **Fallbacks for required vars**, in `env.ts` or anywhere else:
  `import.meta.env.VITE_APP_ENV || 'local'`, `?? 'http://localhost:3000'`. The worst
  ones degrade to a _relative_ URL on a service endpoint
  (`(import.meta.env.VITE_API_URL || '') + '/api/…'`) or hard-code production
  hostnames. A cast followed by a fallback, `(env.X as string) ?? DEFAULT`, can never
  fire, so the fallback is decoration.
- **`''` standing in for "not set"**: `VITE_SENTRY_DSN?.trim() ?? ''`. Every consumer
  then has to know that an empty string means missing, and the type can't tell them.
- **Converting env values at the use site**: `Number(env.timeout)`,
  `env.featureFlag === 'true'`, `env.allowedOrigins.split(',')` in a component or hook.
  Each call site parses the same string its own way, and none of them validates it.
- **Env-derived flags re-derived instead of imported**:
  `const isProd = import.meta.env.VITE_APP_ENV === 'production'` written again in a
  second module, two spellings of one decision that are free to disagree.
