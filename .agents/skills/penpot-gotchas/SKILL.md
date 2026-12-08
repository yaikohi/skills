---
name: penpot-gotchas
description: "Penpot plugin-API behaviours that fail silently or contradict the docs — token binding, font tokens, set moves, component instances, z-order, cross-page edits. Read before debugging a Penpot call that reported success but changed nothing. Triggers: 'token applied but nothing changed', 'Penpot API not working', 'binding disappeared', 'value not valid'."
metadata:
  topic: design-systems
  verified-against: Penpot 2.17.0
---

# Penpot plugin-API traps

Each entry below cost a failed call or a wrong conclusion to find. Verified on **Penpot 2.17.0**;
re-check after an upgrade.

The unifying pattern: **a write that changes nothing is a no-op, and a no-op reports success.**
Most entries here are a variant of that.

## Tokens

**Re-applying an already-bound token does nothing.** The obvious retry after a failed binding is
itself a no-op. Write the property numerically first so the next write is a real change, then apply
the token.

**Assigning an identical value does not clear a binding.** `shape.fills = shape.fills` leaves the
token attached. To freeze a value, write a sentinel (`#010203`), then write the real value.

**Multi-property application drops gap properties.** `applyToken(tok, ['paddingLeft','paddingRight',
'columnGap'])` binds all three and leaves the gap resolving to 0. Apply `columnGap` and `rowGap` in
their own call.

**Editing a token's value inside an active set does not repaint bound shapes.** Toggle the set, or
switch themes and back, to force propagation. The value is already correct; the canvas is stale.

**Applying a colour token resets `strokeOpacity` to 1.** Alpha-modified borders cannot hold a
binding. Choose the binding or the alpha.

**An inactive set reports `resolvedValue` from whichever set is active.** Read `value`, not
`resolvedValue`, for a palette that is not live.

**Moving a token between sets strands every shape bound to it.** The shape keeps the name, freezes at
the last value, and stops tracking — and re-applying that same name clears the binding outright.
Rename the set instead (`TokenSet.name` is writable), or add to the new set and leave the old one.

**`fontFamilies` tokens cannot be applied at all** — every value shape is rejected with
`Field 1 is invalid: should be a set of strings`. Set fonts directly with `font.applyToText()`; font
is the one property that carries no binding.

**A font family containing a space must be quoted inside the token value** — `'"Departure Mono"'`.
Unquoted, the resolver splits it on whitespace into `["Departure","Mono"]`.

**`size-adjust` in a CSS `@font-face` has no Penpot equivalent.** A font declared with
`size-adjust: 115%` renders 15% larger in the browser than in the design file, at every size.

## Shapes and structure

**Writes inside a component instance are silently ignored** until `detach()`.

**But text content is the exception, and it diverges silently.** Setting `characters` on a text node
inside an instance succeeds and creates a per-instance **override**: the instance shows the new
string while the main component still holds the old one. Nothing warns you. A later edit to the main
will not reach the overridden instances.

That makes **blanket find-and-replace across a design file dangerous.** Matching on string content
alone hits component instances and brand wordmarks that merely happen to share a word with the thing
you meant to rename. Match on the node's *role* — its name, or its position in the tree — not on what
it says. Verify by listing every node in that role afterwards and reading the values back.

**`setParentIndex(n)` indexes inverse to the `children` array.** For visual order, call
`appendChild` in sequence — each call moves the child to the end.

**Creation methods live on `penpot`, not on `Page`** (`penpot.createRectangle()`), and act on the
active page. Call `penpot.openPage(page)` first; editing a shape on a non-active page throws
`Cannot modify a page that is not currently active`.

**`alignItems` accepts `start | end | center | stretch`.** There is no `baseline`; `end` is the
closest substitute for a large heading beside small text.

**`isContainedIn` is strict**, so a child exactly filling its parent reports as NOT contained. Compare
edge deltas before believing an overflow report, and let the layout settle first — readings taken
immediately after a structural change are stale.

**`/` in a board or component name is a path separator.** Penpot stores `Panel · /` as `Panel ·` and
nests component names into folders. Use `—` in board names.

**`resize()` sets a text's `growType` to fixed.** Set it back to `auto-width` or `auto-height`
afterwards, and allow ~100ms before reading the new bounds.

## Server-side

**`export_shape` depends on a working exporter container.** When it returns
`ERR_CONNECTION_REFUSED at http://penpot-frontend/render.html`, the exporter cannot reach the
frontend — an infrastructure fault, not an API one, and no amount of retrying helps.

Without it there is no visual verification. Numeric checks catch wrong sizes, off-grid values,
missing bindings and containment failures. They do **not** catch overlap, clipping, bad optical
rhythm, or a font silently falling back to a substitute. Say so when reporting.
