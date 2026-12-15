# 3. Data-flow layering (wire → view-model → UI)

```
client (transport)  →  service (raw endpoint shapes)  →  hook (view-model mapping, fetch lifecycle)  →  component (renders view-model only)
```

This pipeline is the core of the guide. Whatever the folder names or the HTTP library,
data crosses exactly one mapping boundary, in the hook tier, and components never see
wire shapes.

- **Mapping lives in the hook layer, not in services and not in components.**
  `use-profile.ts` owns deriving the plan tier, formatting dates and prices, and mapping
  statuses, and produces an `AccountData` view-model. Components import `AccountData`
  from `shared/types.ts`, never `ProfileResponse` from the service types.
  - Where that mapping is complex enough to need its own table-driven tests, it moves
    to a `profile-mapping.ts` sibling (§4, §8). The _layer_ is unchanged: it stays
    hook-side, not in the service. Simple mapping stays in the hook.
- **Display types live with whoever needs them; wire types live with the service.** A
  view-model type with a single consumer stays next to it (`SettingsUser` in
  `settings.types.ts`, `*Props` on the component). One with a **second** consumer moves
  to `shared/types.ts`. For example, `PlanTier`, `AccountPlan` and `AccountData` move
  there once both the navbar and the settings page render the signed-in user's plan.
  This is the type-level form of the §1 rule, with the same trigger: a real second
  consumer, not a hunch.
  - Names travel with the type. `SettingsPlan` becomes `AccountPlan` on its way out of
    the container, because a `Settings`-prefixed name in `shared/` claims an ownership
    that no longer exists.
- **View-model fields are pre-decided booleans and labels**, so components stay dumb:
  `hasFailedPayment`, `canManageSubscription`, `isBusinessUser`. The hook decides; the
  component only branches.
- A business-rule derivation whose naive read is wrong gets a short comment saying why
  (`deriveTier`: "`plan.name` alone is NOT the display tier; a paid plan without an
  active subscription is shown as Free"). This is one of the few places a comment is
  expected (§9).

## ❌ Anti-patterns

The rule fails in two directions: wire shapes flow _up_ into JSX, and mapping logic
sinks _down_ into components.

- **Components typed by the wire.** A component uses the wire type as its props type,
  so no view-model boundary exists at all:

  ```ts
  import type { ApiProjectWithProgress } from '@/api/core.service.types'
  export const ProjectDetails: FC<ApiProjectWithProgress> = ({ title, thumbnailUrl, slug }) => {
  ```

  or renames it in the import (`import type { ApiAuthor as AuthorCardProps }`). A
  backend field rename now breaks JSX directly, and components start _fabricating_ wire
  objects to satisfy the type: `{ ...project, active: false } as ApiProject`.

- **Mapping written inside component files**: a wire-enum → label `switch` and a
  transform applied in `useMemo` at render time. That is exactly the logic that deserves
  table-driven tests, and it is out of reach beside JSX. A component that also fetches
  its own data and defaults fields inline (`data?.enrolled ?? false`) is doing all four
  tiers' jobs.
- **Wire field names reaching JSX.** Data that is never mapped to a view-model (a
  service response, decoded JWT claims, analytics payloads) renders raw wire fields:
  `<img src={config.partner_logo_url} />`. The hook's mapping is where wire names stop.
- **Hooks that return the wire instead of a view-model**: `useQuery<ApiProject>` with
  the wire type as the hook's public API, or slices of the raw payload. Worse still: a
  hook that returns **getter functions** (`getModuleProgress()`, `getTotalCount()`)
  instead of pre-decided fields, so derivation runs per call inside JSX. Then the
  component decides, which is exactly what pre-decided fields forbid.
- **One hook doing everything**: it maps, defaults through nested ternaries, guesses
  names by string-splitting, fires cookie and analytics side effects, spreads the raw
  payload into its return (so callers can't tell wire fields from derived ones), and
  **mutates the cached query data in place during render** (`data.plan = { … }`). That
  last one breaks the query cache's referential-equality contract: the cache now
  disagrees with what other observers already rendered, with no re-render to reconcile
  them.

**The target shape:** the hook maps the wire to a view-model (trim, format, narrow an
enum to a union, pre-decide labels) in the query's `select` option, inline. Only when
that logic is complex enough to need its own table-driven tests does it move to a
`*-mapping.ts` module of pure functions (§4).
