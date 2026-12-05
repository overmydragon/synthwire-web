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

- Palette: black `#000` with acid `#C0FE04` in dark, and warm paper `#F3F1EC` with ink `#111` in light. Acid is reserved for primary actions, active states, focus and small data marks; everything else is white/ink, `#8A8A8A` muted (dark) or `#5A5A5A` (light), and `#222`/`#CFCBC0` hairlines.
- Type: Archivo 900 for display and body, JetBrains Mono for labels and micro text. Display runs `clamp(3rem, 8vw, 7rem)` (112px cap) at 0.85 line-height and -0.05em tracking; body 18px; micro 12px.
- Spacing: layout spacing runs on a 4/8 scale (4, 8, 12, 16, 24, 32, 48, 64, 96, 128, 160). Hairlines are 1px exceptions.
- Surfaces: flat black with 1px `#222` hairlines and 0px corners. No glass, blur, shadows or rounded cards. The site header is a 60px sticky bar with an acid wordmark block, a status marquee below it and fixed scanlines over the page. The app mirrors it with square cards and a 52px black dock.
- Themes: Light/Dark toggle in the header, System preference on first load, saved in `synthwire.site-theme`.
- Motion: the marquee runs 34s linear, hero copy rises in 0.6s, cells stagger in 0.5s, hover colour runs 0.15–0.22s and press feedback is 150ms on Material's `cubic-bezier(0.2, 0, 0, 1)`. Theme switching is instant. The reading shelf is a snap-scrolling carousel below 900px that can be dragged with a mouse or swiped on touch. Reduced-motion stops the marquee and entrance motion.
- Interaction: every control is at least 44px tall on touch, and one acid action leads the page.
- Layout: 60px header, hairline card grids in three columns at 900, fixed side rails at 1440 and wider (section index left, catalog stats and links right), a 2+1 tablet grid, and a four-column footer.
- Micro text: every primary action, shelf entry, feature, stat, edition and footer group carries a short supporting line.
- Art: no imagery. The HUD texture is the design: scanlines, the status marquee and 1px grids. Archivo 900 and JetBrains Mono are the only typefaces.
- Icons: 2px strokes, square caps and joins, 0px outer radii, one tone and a 3x3 signal square. See `ICONS.md`.
