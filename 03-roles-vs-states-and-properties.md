# Roles versus states and properties

ARIA attributes come in three kinds: a role says what an element is, a state says what condition it is currently in, and a property says a fixed fact about it. Roles are usually set once, states change as the user interacts, and properties describe relationships or characteristics. Knowing which is which keeps you from setting the wrong kind of attribute.

## Roles

A role classifies an element so assistive technology knows what it is. You set it with the `role` attribute:

```html
<div role="dialog">...</div>
<ul role="tablist">...</ul>
<div role="alert">Your session is about to expire.</div>
```

Common roles include `button`, `dialog`, `alert`, `navigation`, `tablist`, `tab`, `tabpanel`, `menu`, `search`, and landmark roles like `banner` and `main`. Many of these have native HTML equivalents (`<nav>` gives you `navigation`), so prefer the element when one exists. A role is generally static: a dialog stays a dialog.

## States

A state describes the current, changeable condition of an element and updates as the user interacts. States are boolean or enumerated and you must keep them in sync with reality via JavaScript:

```html
<button aria-expanded="false" aria-controls="menu1">Menu</button>
<!-- when opened, script sets aria-expanded="true" -->

<div role="checkbox" aria-checked="true" tabindex="0">Subscribe</div>
```

Examples: `aria-expanded`, `aria-checked`, `aria-selected`, `aria-disabled`, `aria-hidden`, `aria-pressed`. If a menu opens but `aria-expanded` still says `false`, a screen reader user is told the wrong thing, so states must track the UI exactly.

## Properties

A property describes a characteristic or relationship that is generally stable, not a moment-to-moment condition:

```html
<input aria-required="true" aria-labelledby="pwd-label">
<div role="slider" aria-valuemin="0" aria-valuemax="100" aria-valuenow="40">
```

Examples: `aria-label`, `aria-labelledby`, `aria-describedby`, `aria-required`, `aria-controls`, `aria-valuemin`/`aria-valuemax`. The line between states and properties is not always sharp (some, like `aria-valuenow`, clearly change), but the useful mental model is: role = what it is, state = how it is right now, property = a fact about it.
