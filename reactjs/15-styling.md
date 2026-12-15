# 15. Styling: design tokens, not literals

**Style only with what the design system already provides.** The design system
publishes its token values (as CSS variables, typically loaded once at app boot), and
every app maps them to utilities through the design system's shared Tailwind preset. A
literal colour, size or font setting bypasses that: it doesn't follow the theme
(including dark mode), it drifts from the next design-system release, and it is the
most common review comment on UI changes.

**The preset is the source of truth, not this guide.** Token names change as the design
system evolves, so this section states the rules and uses a few tokens only as examples.
Before writing a class, look up the token in the preset, or in a sibling component that
already styles the same kind of element, and reuse it.

The rules are written for Tailwind. With CSS modules or CSS-in-JS the same rules apply
to `var(--token)` references and theme objects: semantic tokens only, no literals.

## 15.1 Colour

- **Semantic colour tokens only**: utilities named for a role (foreground, muted,
  surface, border, status, …), never for a hue. For example `text-foreground`, not
  `text-white`.
- **Opacity from the token's scale, not an arbitrary value**: `text-foreground/64`, not
  `text-foreground/[0.64]`. If a token already exists for the colour-and-opacity you need
  (a translucent surface or border), use it instead of rebuilding it with a modifier.
- **Never a raw colour**: no `white`/`black` utilities, hex (`text-[#efefef]`), or
  `rgb()`/`rgba()` values, in a class or a `style` prop.
- **No token fits?** Ask the designer, or add the token to the design system. Don't add
  a literal in the app.

## 15.2 Typography

- **Text goes through the design system's text component and its props** (for example
  `<Text variant='body-2' weight='semibold'>`). A raw `<span>` or `<p>` styled with text
  classes is sent back.
- **No typography overrides**: no font-size, font-weight, `leading-*` or `tracking-*`
  classes on top of, or instead of, the component's props.
- **If the design doesn't match a text variant**, raise it with the designer instead of
  overriding it in the app. Either the design moves to the system, or the system gains
  the variant. One app's override is the next app's inconsistency.

## 15.3 Spacing and sizing

- **The spacing scale and layout utilities first** (`flex-1 basis-0`, `min-w-32`). A
  scale step a few pixels off the mockup beats a literal.
- **Literal sizes (`w-[184px]`) are sent back** unless the size is a fixed asset
  dimension the scale can't express. Even then, check the scale first.
- **Let text wrap.** Fixed widths that fit the English label truncate translations
  (§16.5).

## 15.4 Design-system components

- **Use variant and size props, and don't re-set what the variant already sets.** A hover
  colour, text colour or size that the variant defines is a second source of truth that
  drifts.
- **Don't style a component's internals from outside.** If a component can't do what
  the design needs, that is a design-system change.

## 15.5 What is not a literal

Arbitrary-value syntax is fine where it doesn't stand in for a token:

- variant selectors (`data-[state=active]:…`, `aria-[expanded=true]:…`);
- values built from a token's CSS variable where the preset has no utility for the
  shape, such as a gradient or pattern;
- values tied to a variable the app shell publishes (a navbar height in a `calc()`).

**Reviewers flag** any `[…]` arbitrary value, raw colour, hex or `rgb()` outside these
cases, typography classes on text, and raw text elements where the text component fits.
Each one gets the token or prop that replaces it.
