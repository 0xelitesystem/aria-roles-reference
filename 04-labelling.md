# Labelling

Labelling gives an element an accessible name, the text a screen reader announces so the user knows what a control is. Prefer a real visible label associated with the control; when that is not possible, use `aria-labelledby` to point at existing visible text, or `aria-label` to supply a name directly. Every interactive control needs an accessible name.

## Prefer a native label

For form fields, a native `<label>` is best because it is visible, clickable, and accessible with no ARIA:

```html
<label for="email">Email address</label>
<input id="email" type="email">
```

Clicking the label focuses the field, and screen readers announce "Email address, edit text." Reach for ARIA labelling only when a native label will not fit the situation.

## aria-labelledby: point at visible text

When the name already exists as visible text elsewhere, reference it by id. This keeps the visible text and the accessible name in sync:

```html
<h2 id="dialog-title">Delete account</h2>
<div role="dialog" aria-labelledby="dialog-title">
  ...
</div>
```

The dialog's accessible name becomes "Delete account." You can list multiple ids to concatenate several pieces of text into one name.

## aria-label: supply a name directly

When there is no visible text to point to, most often an icon-only button, supply the name with `aria-label`:

```html
<button aria-label="Close" onclick="closeDialog()">
  <svg aria-hidden="true"><!-- an X icon --></svg>
</button>
```

The button announces as "Close, button." Note `aria-hidden="true"` on the decorative icon so the screen reader does not try to describe the SVG. Without the label, this control would announce as just "button," which tells the user nothing.

## Rules of thumb

Give every icon-only control an accessible name. When visible text exists, prefer `aria-labelledby` over `aria-label` so the two never drift apart. Do not double-label (setting both a `<label>` and an `aria-label` usually means the visible label is ignored). And make the accessible name match the visible text where both exist, so voice-control users can activate a control by saying what they see.
