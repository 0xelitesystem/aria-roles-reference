# ARIA Roles

A plain-language reference on ARIA, the set of roles, states, and properties that make web interfaces understandable to assistive technology like screen readers. It covers what ARIA is, the first rule of ARIA (use native HTML first), the difference between roles and states/properties, common roles, how to label elements, and the misuse that makes accessibility worse instead of better.

## The core idea

ARIA (Accessible Rich Internet Applications) is a set of HTML attributes that tell assistive technology what an element is, what state it is in, and how it is labeled, so that custom or dynamic interfaces are usable by people who cannot see or click them normally. The single most important rule is to use native HTML elements first and reach for ARIA only when no native element does the job, because native elements come with accessibility built in and ARIA only describes, it never adds behavior. Used correctly ARIA fills the gaps native HTML cannot; used carelessly it lies to assistive technology and breaks the experience.

## What is inside

- [01-what-aria-is.md](01-what-aria-is.md) what ARIA does and what it does not do.
- [02-first-rule-use-native-html.md](02-first-rule-use-native-html.md) why native elements come first.
- [03-roles-vs-states-and-properties.md](03-roles-vs-states-and-properties.md) the three kinds of ARIA attribute.
- [04-labelling.md](04-labelling.md) aria-label and aria-labelledby with examples.
- [05-common-misuse.md](05-common-misuse.md) the mistakes that make things worse.

## The stance

This reference treats ARIA as a last resort that describes, not a first tool that builds. The best ARIA is often no ARIA, because a correct native element already carries the role, state, and keyboard behavior for free. When ARIA is needed, accuracy matters more than quantity.

## More

Part of a catalog of single-file browser tools and plain-language references, all MIT licensed and dependency-free: [0xelitesystem.github.io](https://0xelitesystem.github.io/). Built by [elitesystem.ai](https://elitesystem.ai).

## License

MIT. Copyright RBL Industries LLC 2026.
