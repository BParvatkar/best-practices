# 15. Styling

**In short:** use the design system's tokens and components. A literal value breaks theming
and drifts.

Look up the token in the preset, or in a similar component, before writing a class. The
same rules apply to CSS modules and CSS-in-JS.

## 15.1 Colour

- **Name the role, not the hue:** `text-foreground`, not `text-white`.
- **Opacity from the scale:** `text-foreground/64`, not `/[0.64]`.
- **No hex, `rgb()`, `white` or `black`.**
- **No token fits?** Ask the designer or add one to the design system.

## 15.2 Typography

- **Use the text component:** `<Text variant='body-2' weight='semibold'>`.
- **No font-size, weight, `leading-*` or `tracking-*` classes.**
- **No variant fits?** Raise it with the designer. Don't override.

## 15.3 Spacing and size

- **Use the spacing scale.** A few pixels off the mockup beats a literal.
- **No `w-[184px]`**, unless it is a fixed asset size.
- **Let text wrap** (§16.5).

## 15.4 Design-system components

- **Use variant and size props**, and don't re-set what they already set.
- **Don't style a component's internals.** Change the design system instead.

## 15.5 When `[…]` is fine

- State selectors: `data-[state=active]:…`
- Values built from a token's CSS variable, such as a gradient.
- Values from the app shell, such as a navbar height in `calc()`.
