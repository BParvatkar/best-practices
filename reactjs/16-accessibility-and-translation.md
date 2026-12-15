# 16. Accessibility and browser translation

**Every screen works with a keyboard, a screen reader and a browser translator.** None
of the three needs extra infrastructure: a good design system's components already
handle focus, roles and labelling, and browser translation only needs text the
translator can read as whole sentences. Most failures come from bypassing the components
or splitting text up for layout.

## 16.1 Semantics and the design system

- **Use the design system's component for the control**, not a styled `div`. Its button,
  link, dialog, menu and form controls carry the roles, keyboard handling and focus
  management; rebuilding one loses them.
- **An action is a button; a navigation is a link.** Never `onClick` on a `div` or
  `span`, and never a button that only navigates.
- **Headings follow the page outline**, one level at a time, chosen for structure and not
  for size. Size comes from the text variant (§15.2).
- **Lists, tables and landmarks use their real elements**, so a screen reader can
  announce "list, 5 items" or jump between regions.

## 16.2 Names, labels and images

- **Every control has an accessible name.** An icon-only button gets an `aria-label`
  that says what it does ("Remove filter"), not what it looks like ("X").
- **Every form field has a visible label** tied to it. A placeholder is not a label.
- **Images:** meaningful images have `alt` text that says what they show. Decorative
  images, and icons next to text, have `alt=''` or `aria-hidden`, so they aren't read
  twice.
- **Repeated controls are told apart.** Five "View" buttons in a list each name their row
  ("View March invoice").

## 16.3 Keyboard and focus

- **Everything clickable can be reached and used with the keyboard**, in visual order. No
  positive `tabIndex`.
- **Never remove the focus outline** without replacing it with a visible one.
- **Dialogs and menus come from the design system**, which traps focus while open and
  returns it to the trigger on close. Don't hand-roll either.

## 16.4 Feedback that isn't only visual

- **Colour is never the only signal.** A status, error or selected state also has text
  or an icon with a label.
- **Async results are announced.** A loading state, an error or a "saved" message that
  appears without a page change sits in a live region (or uses the design system's toast
  or alert, which already does).
- **Respect reduced motion.** Animations that move content have a reduced-motion variant
  (for example Tailwind's `motion-reduce:`).

## 16.5 Browser translation

Many users read the app through their browser's translator. The translator works on
each text node on its own, so text it receives in pieces is translated in pieces.

- **Keep a sentence in one text node.** Don't split it across elements for layout ("#13"
  in one `<span>`, "of 1,204" in another, laid out with flex). The translator gets "of
  1,204" with no context and can't reorder it around the rank for languages that phrase
  it differently. Render the sentence inline in one element, and style parts of it only
  if the parts still read as one sentence.
- **Don't build sentences from string fragments** in code (`'You have ' + n + ' new'`)
  when the pieces end up in separate nodes. Pass one complete string. (If the app uses
  an i18n library, use its interpolation and plural rules instead.)
- **Format numbers and dates with `Intl`** (`Intl.NumberFormat`, `Intl.DateTimeFormat`)
  rather than by hand, so separators and order follow the reader's locale.
- **Mark what must not be translated** with `translate='no'`: product and brand names,
  code, commands, IDs. A translated command is a broken command.
- **Never put readable text in CSS** (`::before { content: 'New' }`) or in images.
  Neither is translated or read aloud.
- **Leave room for longer text.** Translated strings are often 30–50% longer, so a fixed
  width that fits the English label truncates the translation. Let text wrap (§15.3).

## 16.6 Testing

Tests already query by role and accessible name (§11.4). That is also the cheapest
accessibility check: if `getByRole('button', { name: 'Remove filter' })` can't find the
control, a screen reader can't either. A control a test can only reach by test id or
class name is a control without an accessible name. For broader automated checks, add
`jest-axe` / `vitest-axe` to component tests or an axe pass to E2E tests.
