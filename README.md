# Synthwire web assets (GitHub Pages)

Public, permanent hosting for the Synthwire catalogue data endpoint used by the
Android app and the web client.

| File | Purpose |
|---|---|
| `synthwire.json` | Catalog data: newsletters, categories, and recent issue text (main content, capped). Read by the app with cache-busting. |
| `index.html` | Flat navy and lime landing page: Archivo display type, real catalog titles, Android APK download and links to the live web app. No paid tiers, no ads. |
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

- Palette: deep navy dark theme and warm paper light theme, each with one lime signal. Two colours and three shades per theme, no cyan, violet, coral, amber or red.
- Type: Archivo only, Regular and Bold only, four sizes (display, title, body, micro). No Inter, mono or serif cuts.
- Surfaces: flat panels with 2px corners. No pills, borders, dividers, shadows, glass or blur.
- Themes: Light/Dark toggle in the header, System preference on first load, saved in `synthwire.site-theme`.
- Motion: hero, signal and feature blocks rise in over 0.55–0.7s; hover and theme transitions run 0.24–0.35s; the glow drifts over 48s; anchors scroll smoothly. Reduced-motion disables it.
- Micro text: every primary action, feature card, stat and about link carries a short supporting line.
- Art: no code texture, grid, noise or decorative line art. The wordmark and the custom 24px feature icons are the only marks.
- Icons: 2px strokes, square caps and joins, 2px outer radii, one tone and a 3x3 signal square. See `ICONS.md`.
