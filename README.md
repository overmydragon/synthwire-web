# Synthwire web assets (GitHub Pages)

Public, permanent hosting for the Synthwire catalogue data endpoint used by the
Android app and the web client, plus the single-file marketing site.

| File | Purpose |
|---|---|
| `synthwire.json` | Catalog data: newsletters, categories, and recent issue text (main content, capped). Read by the app with cache-busting. |
| `index.html` | Single-file landing page in the Soft-future Cobalt design: portal-sky hero, reading shelf, stats, feature cards, edition preview, Windows desktop installer + Android APK downloads and links to the live web app. No paid tiers, no ads. Includes canonical, Open Graph and Twitter card metadata. |
| `privacy.html`, `terms.html` | Self-contained Cobalt-styled legal pages generated from `C:\dev\synthwire-platform\legal\*.md`, hosted here so legal links stay available independently of the app host. |
| `404.html` | Branded GitHub Pages custom 404 page (relative-asset base `/synthwire-web/`). |
| `og-image.jpg` | 1200×630 social share card (78 KB JPEG). |
| `robots.txt`, `sitemap.xml` | Crawler policy and sitemap for the homepage, Privacy Policy and Terms of Service. |
| `fonts/` | Self-hosted variable fonts (SIL OFL 1.1): Archivo, Inter, JetBrains Mono, Playfair Display. No third-party font services. |
| `icons/` + `ICONS.md` | Custom 24px feature icons and their construction rules. |
| `brand/` + favicons | White signal-orbit diamond glyph on a cobalt gradient tile. |

Live site: <https://overmydragon.github.io/synthwire-web/>

## Related

- Android app: <https://github.com/overmydragon/synthwire-android/releases>
- Windows desktop app (Tauri 2 + Rust): `/releases/latest/download/Synthwire-Windows-x64-setup.exe` from the public release repo
- Web app / platform: <https://synthwire.opzay.com/>
- Platform repository: <https://github.com/overmydragon/synthwire-web>

The JSON is generated from the Synthwire site database; newsletter HTML is sanitized and
capped before publication. No account data, emails, passwords or recovery codes are ever
included.

## Design notes — Soft-future Cobalt

- Palette: Cobalt Night `#050B3F` page, `#0A1670`/`#12229A` surfaces, ink `#F2F6FF`, muted
  `rgba(226,236,255,.76)`, sky accent `#5CC8FF`; Daylight Sky light theme `#EDF4FF` page,
  `#F8FBFF`/`#D9E7FF` surfaces, ink `#07124D`, cobalt accent `#1648E8` with `#0F37C4` for
  accent text over the fluid field. Primary buttons use the ice gradient on dark and cobalt
  gradient on light.
- Type: Archivo display/UI (600–700, −0.03 to −0.04em), Inter body, JetBrains Mono
  micro/eyebrows/metadata, Playfair Display for the edition quote. All fonts map to local
  `/fonts/*.woff2`; no external requests.
- Material: chrome-rimmed glass panels with a 1px specular top edge, cool inner edge and
  20px blur at 150% saturation. Panels 24–28px radius, cards 20–24px, controls 14px, chips
  capsule. The elliptical portal, lens bloom and flares appear only in the hero.
- Motion: the fixed cobalt-fluid canvas drifts cobalt → ice → silver bands slowly at a clearly
  visible opacity in both themes; the portal clouds and bloom breathe on long alternating
  cycles with wider drift. The header Motion toggle (`synthwire.site-motion`) and
  `prefers-reduced-motion` pause canvas and CSS motion; the document visibility API pauses the
  canvas off-tab, DPR is capped by an 8MP budget, and the marquee has its own Pause control.
- Themes: Dark/Light toggle in the header, System preference on first load, saved in
  `synthwire.site-theme`; `theme-color` follows the page colour.
- Layout: 1140px frame at desktop, fixed section-index and at-a-glance rails at 1560px and
  wider, a 3-column shelf/feature grid that collapses to a single column on phones, a 2×2
  stats grid at tablet and stacked stats on phones, and a 4-column footer. No horizontal
  overflow at 390/768/1440.
- Accessibility: skip link, semantic sections, visible `:focus-visible` rings, 44–48px touch
  targets, AA-checked text pairs in both themes, reduced-motion overrides, and no
  scroll-jacking.
- Art: hero portal built from CSS/SVG only (no raster hero image); brand tile PNG/SVG is
  self-hosted. The closing panel uses the orbit-diamond mark as its only ornament.
