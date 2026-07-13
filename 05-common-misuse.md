# Common misuse

The most common ARIA misuse is adding roles and attributes that are wrong, redundant, or unbacked by behavior, which makes the experience worse than no ARIA at all. Bad ARIA actively lies to assistive technology, and a lie is more harmful than silence. Here are the mistakes to avoid.

## Roles without behavior

Putting `role="button"` on a `<div>` and stopping there is the classic error. The screen reader now promises a button, but the element cannot be focused with the keyboard and does not respond to Enter or Space, so a keyboard user hears "button" and cannot use it. If you must use a non-native element as a control, you have to add `tabindex`, keyboard handlers, and the state management yourself, or, far better, just use a real `<button>`.

## Redundant roles on native elements

Adding a role that an element already has is clutter at best and a bug at worst:

```html
<!-- pointless: a button is already a button -->
<button role="button">Save</button>

<!-- harmful: this can suppress the native list semantics -->
<ul role="presentation"> ... </ul>
```

Native elements carry their roles already. Restating them adds nothing, and overriding them (like `role="presentation"` on a list) can strip semantics screen reader users rely on.

## Hiding the wrong things

`aria-hidden="true"` removes an element from the accessibility tree. Put it on a decorative icon and it is perfect; put it on a focusable control or a region with real content and you make that content invisible to screen readers while still visible on screen, an inconsistency that traps users. Never place `aria-hidden="true"` on anything focusable or meaningful.

## Stale states

Setting `aria-expanded`, `aria-checked`, or `aria-selected` once and never updating them tells users the wrong thing the moment the UI changes. If a menu opens, script must flip `aria-expanded` to `true`. A state that does not track the interface is worse than no state, because the user is confidently misinformed.

## The guiding principle

No ARIA is better than bad ARIA. Add an attribute only when you know exactly what it announces, you keep it accurate as things change, and no native element would have done the job. Accuracy over quantity, always.
