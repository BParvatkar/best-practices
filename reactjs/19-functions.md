# 19. Functions

**In short:** a function does one job, says it in its name, and is easy to read from top to
bottom.

Applies to every function: helpers, hooks, services and components. Where to put a helper is
in §1.

## 19.1 Return early, no nested ternaries

Handle special cases first and leave the main case for last.

```ts
// ❌
function getPlanLabel(plan: Plan | null) {
  if (plan) {
    if (plan.isTrial) {
      return 'Trial'
    } else {
      return plan.name
    }
  } else {
    return 'Free'
  }
}

// ❌
const label = plan ? (plan.isTrial ? 'Trial' : plan.name) : 'Free'

// ✅
function getPlanLabel(plan: Plan | null) {
  if (!plan) return 'Free'
  if (plan.isTrial) return 'Trial'

  return plan.name
}
```

A single ternary is fine.

## 19.2 One job

```ts
// ❌ "get" also saves
function getTotal(items: Item[]) {
  const total = items.reduce((sum, item) => sum + item.price, 0)
  localStorage.setItem('total', String(total))
  return total
}

// ✅ only calculates; the caller decides whether to save
function getTotal(items: Item[]) {
  return items.reduce((sum, item) => sum + item.price, 0)
}
```

If you need "and" to describe it, split it.

## 19.3 No empty wrappers

```ts
// ❌ only calls another function
function getCartTotal(items: Item[]) {
  return getTotal(items)
}

// ✅ call it directly
const cartTotal = getTotal(items)
```

A wrapper must add something, such as the path and response type in a service function
(§2.2).

## 19.4 Names

- **Start with a verb:** `getPlanLabel`, `formatPrice`, `closeDialog`.
- **Yes/no answers** start with `is`, `has` or `can`: `isExpired`.
- **Conversions** can start with `to`: `toAccount`.
- **React sets its own:** hooks start with `use`, components are nouns.

## 19.5 Parameters

**More than three? First check if the function does too much** (§19.2). An object with ten
fields only hides the problem.

**If it needs them all, pass an object:**

```ts
// ❌ which number is which?
createInvoice('acme', 'pro', 4900, 30)

// ✅
createInvoice({ customerId: 'acme', planId: 'pro', amount: 4900, dueInDays: 30 })
```

**Write two functions instead of a true/false switch:**

```ts
// ❌ what does true mean?
formatDate(date, true)

// ✅
formatDateTime(date)
```

## 19.6 Don't change the inputs

```ts
// ❌ also reorders the caller's list
const sortByDate = (invoices: Invoice[]) => invoices.sort(compareDates)

// ✅
const sortByDate = (invoices: Invoice[]) => [...invoices].sort(compareDates)
```
