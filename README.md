# Brand standard

A [throughline](https://github.com/rhodium-org/throughline) graph that states the
model a brand is written in: one `brand`, its `colour`s by role and theme, its
`typeface`s and its `asset`s (logos and a cover), and where each value came from.

It is a standard, not a brand. It holds no colours of its own. It is the complement
of [throughline-presentation-standard](https://github.com/rhodium-org/throughline-presentation-standard),
which keeps a deck's content and leaves its look to whoever renders it. With this
standard, the look can live in its owner's own repository, be changed through the
same review and signature as any requirement, and be worn by every renderer that
reads it.

## Writing a brand

A brand graph names this repository as its schema source:

```toml
[[sources]]
namespace = "brand"
url = "https://github.com/rhodium-org/throughline-brand-standard"
ref = "v1.0.0"
schema = true
```

It then holds one `brand` item, and `colour`, `typeface` and `asset` items that
derive from it. Each colour gives one hex value for one role in one theme. Each
asset is a PNG or JPEG in the brand's own repository, with the permission it is
used under. Values taken from someone's published identity derive from a `source`.

## What a renderer relies on

- Only signed items count (RULE-0020).
- Text, muted text and accent measure at least 4.5:1 on their background in each
  theme (RULE-0012). A brand that does not is refused, with the pair named.
- A typeface is used only where the renderer holds it (RULE-0003).
- Assets are PNG or JPEG only, never SVG, at most 2 MB, inside the repository
  (RULE-0017).
- A renderer makes its own styles from the values. A brand graph carries no
  stylesheet, script or markup (NG-0001).

The first renderer is presentation-manager. Its Tenant settings point at a tenant's
brand graph, and its pages and decks wear it.
