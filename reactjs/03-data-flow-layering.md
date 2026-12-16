# 3. Data flow: wire → view-model → UI

**In short:** data is mapped once, in the hook. Components never see the backend's shape.

```
client  →  service (raw data)  →  hook (maps to view-model)  →  component (renders)
```

## Example

```tsx
// ❌ the component reads backend data and decides for itself
export const PlanCard: FC<ProfileResponse> = ({ plan, subscription }) => (
  <Text>{subscription?.status === 'active' ? plan.name : 'Free'}</Text>
)
```

```tsx
// ✅ the hook maps and decides…
export interface UseProfile {
  account: AccountData | undefined
  isPending: boolean
  isError: boolean
}

const toAccount = (profile: ProfileResponse): AccountData => ({
  avatarUrl: profile.avatar_url,
  planLabel: profile.subscription?.status === 'active' ? profile.plan.name : 'Free',
})

export function useProfile(): UseProfile {
  const { data, isPending, isError } = useQuery({
    queryKey: ['profile'],
    queryFn: fetchProfile,
    select: toAccount,
  })
  return { account: data, isPending, isError }
}

// …and the component only renders
export const PlanCard: FC<PlanCardProps> = ({ planLabel }) => <Text>{planLabel}</Text>
```

**Why:** when the backend renames a field, only the hook changes.

## Rules

- **Give components decisions, not data:** `canManageSubscription`, `hasFailedPayment`.
- **Types live with their owner.**
  - Wire types: beside the service.
  - View-model types: beside their one consumer, then `shared/types.ts` once there are two.
- **Rename a type when it moves.** `SettingsPlan` becomes `AccountPlan` in `shared/`.
- **Comment surprising business rules**, e.g. "a paid plan with no active subscription
  shows as Free".

## ❌ Avoid

- **Hooks that return getter functions**, such as `getTotalCount()`. Return the value.
- **Changing cached data during render.** Other components won't know it changed.
