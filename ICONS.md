# Synthwire page icons

## Origin

The Soft-future Cobalt page uses clean line icons paired with the white
signal-orbit diamond mark. These icons use a 24px grid, rounded 1.7px strokes
and a small solid diamond signal in the top-right corner.

## Rules

- Canvas: `viewBox="0 0 24 24"`, shown at 26px in the feature-card top row.
- Live area: 2px to 22px. Keep 2px clear of the canvas edge.
- Construction: stroked paths, `fill="none"`, `stroke="currentColor"`,
  `stroke-width="1.7"`, round caps and joins.
- Tones: one tone, `currentColor`, colored `var(--accent-2)` (sky on dark,
  cobalt on light). The only fills are the small top-right diamond signal and
  the sparkle.
- Signal diamond: `M19.6 2.4 21.6 4.4 19.6 6.4 17.6 4.4Z`, `fill="currentColor"`,
  `stroke="none"`. It is part of every icon and never moves.
- Negative space: at least 2px between strokes and details.
- No masks, clips, filters, gradients or IDs. Icons are inline so they inherit
  the page theme.

## Sizes

The icons sit in the feature-card top row at 26px on a glass card.

## Icons

- **Editions** — `01 / Editions`: rounded page with a cover block and two text
  lines, plus the corner diamond.
- **Library** — `02 / Library`: bookmark keyshape with a V notch, plus the
  corner diamond.
- **Access** — `03 / Access`: key head, shaft and two teeth, plus the corner
  diamond.
