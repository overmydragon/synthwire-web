# Synthwire web assets (GitHub Pages)

Public, permanent hosting for the Synthwire catalogue data endpoint used by the
Android app and the web client.

| File | Purpose |
|---|---|
| `synthwire.json` | Catalog data: newsletters, categories, and recent issue text (main content, capped). Read by the app with cache-busting. |
| `index.html` | Editorial navy and lime landing page: Archivo display type, a 1px drafting grid, ruled shelf and feature bands, a real edition preview, a signal-line field, Android APK download and links to the live web app. No paid tiers, no ads. |
| `fonts/` | Self-hosted Archivo variable font (OFL 1.1), so typography does not depend on third-party font services. |
| `icons/` + `ICONS.md` | Custom 24px feature icons and their construction rules. |

Live site: <https://overmydragon.github.io/synthwire-web/>

## Related

- Android app: <https://github.com/overmydragon/synthwire-android/releases>
- Web app / platform: <https://app.opzay.com>
- Legacy reader: <https://synthwire.opzay.com>

The JSON is generated from the Synthwire site database; newsletter HTML is sanitized and
capped before publication. No account data, emails, passwords or recovery codes are ever
included.


## Design notes

- Palette: deep navy dark theme and warm paper light theme, each with one lime signal. Two colours and three shades per theme, no cyan, violet, coral, amber or red. Lime is reserved for actions (primary buttons, focus, selection, the active theme), the brand dot and the signal field; section labels and feature icons stay neutral so the primary action is the only thing that leads.
- Type: Archivo only, Regular and Bold only, four sizes: 72px display max, 38px title max, 18px body and 12px micro. No Inter, mono or serif cuts.
- Spacing: layout spacing runs on a 4/8 scale (4, 8, 12, 16, 24, 32, 48, 64, 96, 128, 160). The 1px hairlines and the 2px icon nudge are deliberate exceptions.
- Surfaces: a fixed 18px frosted pane (42% page tint, 1px hairline) over a hand-built topographic scene, with 24px glass cards, 18px buttons and 12px pills. The sharp scene shows in the margins at 1440 and wider; below that the pane fills the viewport. The app mirrors the material: 28px pane, 24px cards and a 22px dock blur.
- Glass budget: two blurred layers maximum (pane and header), no nested glass, no animated blur. `@supports` falls back to a 92% solid surface and reduced-transparency is respected.
- Themes: Light/Dark toggle in the header, System preference on first load, saved in `synthwire.site-theme`.
- Motion: hero copy rises in 0.6s, ruled cells stagger in 0.5s, the signal field drifts over 46s, a specular highlight follows the pointer across the glass cards (max 0.16 alpha), cards lift 2px over 220ms, hover colour runs 0.22s and press feedback is 150ms on Material's `cubic-bezier(0.2, 0, 0, 1)` decelerate curve. Theme switching is instant so text never passes through a low-contrast midpoint. The reading shelf is a snap-scrolling carousel below 900px that can be dragged with a mouse or swiped on touch. Reduced-motion disables all of it.
- Interaction: every control is at least 44px tall on touch, and the header CTA is neutral so only one lime action leads the page. This follows the 12-principle anti-slop audit (hierarchy, whitespace, 4/8 grid, type scale, one accent, contrast, optical alignment, empty state, skeleton, micro-interaction, affordance, restraint); empty state and skeleton are not applicable because the page has no async data.
- Layout: 1152px frosted pane, fixed side rails at 1440 and wider (section index on the left, catalog stats and links on the right), card bands in three columns at 900, a 2+1 tablet grid, and a four-column footer.
- Micro text: every primary action, shelf entry, feature, stat, edition and footer group carries a short supporting line.
- Art: one hand-authored topographic contour scene, rasterised to WebP for dark and light (40–70KB each), with one quieter signal-line field in the hero. No stock imagery and no AI-generated gradients.
- Icons: 2px strokes, square caps and joins, 2px outer radii, one tone and a 3x3 signal square. See `ICONS.md`.
