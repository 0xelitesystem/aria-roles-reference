# First rule: use native HTML

The first rule of ARIA is: if a native HTML element or attribute gives you the semantics and behavior you need, use it instead of ARIA. Native elements come with the correct role, keyboard support, and focus handling already built in, so choosing them means less code and fewer ways to get accessibility wrong.

## Native beats ARIA

Compare two ways to make a button. The native element:

```html
<button type="button" onclick="save()">Save</button>
```

This is focusable by keyboard, activates on both Enter and Space, announces itself as a button, and shows a focus ring, all for free. Now the ARIA imitation:

```html
<div role="button" tabindex="0"
     onclick="save()"
     onkeydown="if (event.key === 'Enter' || event.key === ' ') save()">
  Save
</div>
```

This is more code, and every piece of the built-in behavior (focus with `tabindex`, keyboard activation in `onkeydown`, the role) is something you have to add and can forget. The native button is better in every way. The same holds for links, checkboxes, form fields, and headings.

## Why the rule exists

ARIA only describes; it never supplies behavior. So an ARIA-built control is always at least as much work as the native one and usually more, with more chances for a missing keyboard handler or focus bug to slip through. Native elements were built and tested to be accessible, and browsers and assistive technology already know them. Every time you reimplement a native control with ARIA, you take on the job of matching decades of built-in behavior by hand.

## The practical habit

Before adding any ARIA, ask: is there an HTML element for this? A button, a link, a `<select>`, a `<details>`/`<summary>` disclosure, a proper heading, a `<nav>` or `<main>` landmark. Reach for ARIA only after the answer is genuinely no. This single habit prevents most accessibility problems, because the most common ARIA mistake is using it where a plain element would have worked better with less effort.
