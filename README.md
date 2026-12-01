# Synthwire web assets (GitHub Pages)

Public, permanent hosting for the Synthwire catalogue data endpoint used by the
Android app and the web client.

| File | Purpose |
|---|---|
| `synthwire.json` | Catalog data: newsletters, categories, and recent issue text (main content, capped). Read by the app with cache-busting. |
| `index.html` | Flat navy and lime landing page: Archivo display type, real catalog titles, Android APK download and links to the live web app. No paid tiers, no ads. |
| `fonts/` | Self-hosted Archivo variable font (OFL 1.1), so typography does not depend on third-party font services. |

Live site: <https://overmydragon.github.io/synthwire-web/>

## Related

- Android app: <https://github.com/overmydragon/synthwire-android/releases>
- Web app / platform: <https://app.opzay.com>
- Legacy reader: <https://synthwire.opzay.com>

The JSON is generated from the Synthwire site database; newsletter HTML is sanitized and
capped before publication. No account data, emails, passwords or recovery codes are ever
included.


## Design notes

- Palette: deep navy page, two navy surfaces, off-white text and one lime signal. Two colours and three shades, no cyan, violet, coral, amber or red.
- Type: Archivo only, Regular and Bold only, four sizes (display, title, body, micro). No Inter, mono or serif cuts.
- Surfaces: flat navy panels with 2px corners. No pills, borders, dividers, shadows, glass or blur.
- Motion: none. Hover and active states change instantly, and scroll behaviour is instant.
- Micro text: every primary action, feature card, stat and about link carries a short supporting line.
- Art: no code texture, grid, noise or decorative line art. The wordmark and simple functional icons are the only marks.
