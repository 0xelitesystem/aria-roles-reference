# What ARIA is

ARIA stands for Accessible Rich Internet Applications. It is a set of attributes you add to HTML that tell assistive technology, such as screen readers, what an element is (its role), what condition it is in (its state), and extra facts about it (its properties). ARIA exists so that custom widgets and dynamic content, which plain HTML cannot always describe, can still be announced and operated by people who rely on assistive tools.

## What ARIA changes

ARIA affects the accessibility tree, the parallel model of the page that assistive technology reads. When you set `role="dialog"` or `aria-expanded="true"`, you are changing what a screen reader announces, not what the page looks like or how it behaves for a mouse user. A sighted user sees no difference. A screen reader user hears "dialog" or "expanded." ARIA is a communication layer aimed at assistive technology.

## What ARIA does not do

This is the part people miss: ARIA adds no behavior. Writing `role="button"` on a `<div>` makes a screen reader call it a button, but it does not make the div focusable, does not make Enter or Space activate it, and does not give it a click handler. You must add all of that yourself with JavaScript, `tabindex`, and event handlers. ARIA only relabels; it never wires anything up. This is exactly why native HTML is preferred, because a real `<button>` gives you the role, focus, and keyboard activation together with no extra code.

## When you actually need it

You need ARIA when you are building something HTML has no element for, or when you must convey a state that has no native representation. Examples include announcing that a region updated dynamically (`aria-live`), marking which tab in a tab set is selected, describing a custom slider, or labeling an icon-only control. In each case native HTML falls short and ARIA fills the specific gap. If a native element already covers the case, you do not need ARIA at all, which is the subject of the next file.
