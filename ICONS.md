# Synthwire page icons

## Origin

The page is flat navy or paper, Archivo, one lime signal, 2px corners and square
markers. These icons use the same construction: a 24px grid, 2px square strokes,
2px outer radii and a small solid signal square in the top-right corner. The
square is the same signal used by the reading-shelf markers, scaled down.

## Rules

- Canvas: `viewBox="0 0 24 24"`, shown at 24px.
- Live area: 2px to 22px. Keep 2px clear of the canvas edge.
- Construction: stroked paths, `fill="none"`, `stroke="currentColor"`.
- Weight: 2px at 24px. Do not override `stroke-width` in CSS.
- Ends and corners: square caps, square joins. Outer keyshapes use 2px radii;
  small inner details may use 1px.
- Tones: one tone, `currentColor`. The only fill is the 3x3 signal square.
- Signal square: `x="19" y="2" width="3" height="3" fill="currentColor" stroke="none"`.
  It is part of every icon and never moves.
- Negative space: at least 2px between strokes and details.
- No masks, clips, filters, gradients or IDs. Icons are inline so they are safe
  to repeat and inherit the page theme.
- Accessibility: decorative icons use `aria-hidden="true" focusable="false"`;
  the adjacent feature text names the action.

## Sizes

The icons sit in the feature-card top row at 24px, on a `--surface` card. They
are colored `var(--accent-text)`: lime on the dark page, dark olive on paper.

## Shared parts

- Signal square: `19,2` to `22,5`.
- Outer page keyshape: 13x18, 2px radius.
- Bookmark keyshape: 10x18, 2px top corners, sharp V notch.
- Key head: circle at `8,12`, radius 4; shaft to `20,12`; teeth at `16` and `19`.

## Icons

| File | Object | Used in |
|---|---|---|
| `icons/issue.svg` | complete issue with an image and text | 01 / Editions |
| `icons/bookmark.svg` | saved page marker | 02 / Library |
| `icons/key.svg` | passkey / access | 03 / Access |

## Decisions

- Outline over solid: the page is flat, and 2px outlines stay legible at 24px
  without needing cut-out geometry or a second tone.
- The signal square is the one ornament. It ties the set to the page's existing
  square markers and makes the icons feel drawn for this product.
- The issue uses an image block plus text lines, not a newspaper or logo, so it
  reads as a complete edition rather than a generic document.
- The key represents access and passkey sync; the copy around it explains the
  free, no-ads promise.
- No fill state is needed because the icons are decorative and not interactive.
  If a selected state is added later, draw the body as a closed path without a
  fill so CSS can fill it.

## Neighbors

Render new page icons beside `issue.svg`, `bookmark.svg` and `key.svg` at 24px on
both the navy and paper surfaces.
