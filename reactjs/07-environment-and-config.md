# 7. Environment & config

**In short:** one file reads the environment, checks it at startup, and exports typed
values. Examples use Vite; swap in your own prefix.

## Rules

- **Only `src/config/env.ts` reads the raw environment.**
- **Validate at boot** with Zod (or Valibot). List every bad variable in one error.
- **Required: no fallback** like `|| 'local'`. Missing means the app doesn't start.
- **Optional: `null` when unset.** Never `''`. To unset one, delete its line.
- **Convert types here only:** numbers, booleans (`z.stringbool()`), enums, URLs, derived
  flags.
- **`isProduction` means the deployment**, not the bundler's build mode.

```ts
// src/config/env.ts
import { z } from 'zod'

const schema = z.object({
  VITE_APP_ENV: z.enum(['local', 'staging', 'production']),
  VITE_CORE_API_URL: z.url(),
  VITE_REQUEST_TIMEOUT_MS: z.coerce.number().int().positive(),
  VITE_SENTRY_DSN: z.url().optional(),
})

const raw = schema.parse(import.meta.env)

export const env = {
  appEnv: raw.VITE_APP_ENV,
  isProduction: raw.VITE_APP_ENV === 'production',
  coreApiUrl: raw.VITE_CORE_API_URL,
  requestTimeoutMs: raw.VITE_REQUEST_TIMEOUT_MS,
  sentryDsn: raw.VITE_SENTRY_DSN ?? null,
} as const
```

```ts
// src/env.d.ts: new variables need no edit here
interface ImportMetaEnv {
  readonly [key: `VITE_${string}`]: string | undefined
}
```

## Adding a variable

1. Set it in `.env`.
2. Add it to the schema and the `env` object.
3. If required, add a value to `src/test/env.ts`, or every test that imports `env` breaks.

## Bundler notes

- **Don't reload `.env` by hand** if the bundler already does it.
- **Use `define` only for values outside `.env`**, such as a release SHA.
- **Never read `import.meta.env[key]` with a variable key.** It returns `undefined`.
- **On webpack**, pass the schema an object that names each key literally.
