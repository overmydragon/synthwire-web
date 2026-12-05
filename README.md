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

- Palette: deep navy `#0B1119`, ink `#E6EDF5`, muted 64%, one lime `#B6FF4A` signal; light theme warm paper `#F3F1EC` with ink `#1F1E1C` and olive `#4E6A00`. Lime is for primary actions, active states and small data marks.
- Type: Archivo only, 400/500/600/700; display 72px max, title 38, body 18, micro 12. No mono or serif cuts.
- Spacing: layout spacing runs on a 4/8 scale (4, 8, 12, 16, 24, 32, 48, 64, 96, 128, 160). The 1px hairlines and the 2px icon nudge are deliberate exceptions.
- Surfaces: a fixed library photograph under a navy scrim, with glass panels at 75% page colour, 24px blur and 24px radius; cards use a 4% ink fill with 8px blur and 1px lime-tinted hairlines. The app dock is a floating 28px glass pill.
- Themes: Light/Dark toggle in the header, System preference on first load, saved in `synthwire.site-theme`.
- Motion: the status marquee runs 42s linear, hero copy rises in 0.6s, cells stagger in 0.5s, hover colour runs 0.22s and press feedback is 150ms. The reading shelf is a snap-scrolling carousel below 900px that can be dragged with a mouse or swiped on touch. Theme switching is instant. Reduced-motion stops the marquee and entrance motion.
- Interaction: every control is at least 44px tall on touch, and one lime action leads the page.
- Layout: 1152px frame, fixed side rails at 1440 and wider (section index left, catalog stats and links right), card bands in three columns at 900, a 2+1 tablet grid, and a four-column footer.
- Micro text: every primary action, shelf entry, feature, stat, edition and footer group carries a short supporting line.
- Art: one library photograph, self-hosted and scrimmed; no generated contour scene. The wordmark, the marquee and the 24px icons are the only other marks.
- Icons: 2px strokes, square caps and joins, 2px outer radii, one tone and a 3x3 signal square. See `ICONS.md`.
