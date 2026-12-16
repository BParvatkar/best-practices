# 16. Accessibility and translation

**In short:** every screen works with a keyboard, a screen reader and a browser translator.
Using the design system properly gets you most of the way.

## 16.1 Use real elements

```tsx
// ❌ no keyboard access, no role, no name
<div onClick={removeFilter}><CloseIcon /></div>

// ✅
<Button aria-label='Remove filter' onClick={removeFilter}><CloseIcon /></Button>
```

- **Action = button. Navigation = link.** Take both from the design system.
- **Headings follow the outline**, one level at a time. Size comes from the text variant.
- **Use real lists, tables and landmarks.**

## 16.2 Name everything

- **Icon buttons get an `aria-label`** that says what they do, not what they look like.
- **Form fields get a visible label.** A placeholder isn't one.
- **Images:** describe meaningful ones; `alt=''` for decorative ones.
- **Repeated buttons name their row:** "View March invoice".

## 16.3 Keyboard and focus

- **Everything clickable works by keyboard**, in visual order. No positive `tabIndex`.
- **Keep a visible focus outline.**
- **Use the design system's dialogs and menus.** They handle focus for you.

## 16.4 Not only visual

- **Colour is never the only signal.** Add text or a labelled icon.
- **Announce async results** in a live region, toast or alert.
- **Respect reduced motion:** `motion-reduce:`.

## 16.5 Browser translation

```tsx
// ❌ translated as three unrelated pieces
<span>#{rank}</span> <span>of</span> <span>{total}</span>

// ✅ one complete string
const rankLabel = `#${rank} of ${total}`
…
<Text>{rankLabel}</Text>
```

- **Using an i18n library?** Build sentences with its interpolation and plurals.
- **Format numbers and dates with `Intl`.**
- **Add `translate='no'`** to brand names, code, commands and IDs.
- **No readable text in CSS or images.**
- **Leave room.** Translations can be 30–50% longer.

## 16.6 Testing

- **Query by role and name** (§11.4). If the test can't find it, a screen reader can't
  either.
- **For more, add** `jest-axe`, `vitest-axe` or axe in E2E tests.
