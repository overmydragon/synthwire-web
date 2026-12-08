# Vibe-coding vocabulary

Reference for naming UI/design effects precisely. Source: Ethan (@ethan11o1), "85 Vibe Coding terms worth knowing", Dec 7 2026.
Use the exact term when describing or choosing an effect; do not stack effects from the same family on one element.

## 1. Visual styles
Bento Grid (Apple-style cards) · Glassmorphism (frosted glass) · Neumorphism (soft embossed UI) · Claymorphism (clay-like 3D) · Neobrutalism (bold borders, hard shadows) · Mesh Gradient (blended colors) · Aurora Gradient (northern lights) · Film Grain (cinematic texture) · Halftone (retro dots) · Duotone (two-tone images)

## 2. Lighting and texture
Glow Effect (glowing edges) · Inner Shadow (recessed depth) · Layered Shadows (stacked shadows) · Ambient Shadow (soft shadows) · Backdrop Blur (blurred background) · Spotlight Effect (cursor lighting) · Gradient Border (gradient edges) · Specular Highlight (surface reflections) · Chromatic Aberration (color separation) · Liquid Glass (refractive glass)

## 3. Animation
Staggered Animation (sequential motion) · Spring Animation (elastic motion) · Easing (natural acceleration) · Fade In (gradual appearance) · Slide In (sliding entrance) · Scale Animation (size changes) · Morphing (shape transformation) · Shared Element Transition (connected views) · FLIP Animation (smooth layout changes) · Overshoot (motion beyond target) · Hitstop (impact pause) · Impact Frame (visual impact)

## 4. Mouse interactions
Magnetic Button (cursor attraction) · 3D Tilt (interactive perspective) · Hover Reveal (hidden content) · Hover Lift (raised elements) · Cursor Trail (pointer trail) · Custom Cursor (unique pointer) · Image Magnifier (local zoom) · Ripple Effect (click ripples) · Particle Trail (moving particles) · Cursor-following Gradient (dynamic lighting)

## 5. Scrolling
Parallax Scrolling (layered movement) · Scroll Reveal (scroll-triggered entrance) · Scroll Snap (automatic alignment) · Scroll-driven Animation (scroll-linked motion) · Sticky Scroll (pinned elements) · Horizontal Scroll (sideways scrolling) · Scroll Progress (progress indicator) · Scroll Scrubbing (scroll-controlled playback) · Scrollytelling (interactive storytelling) · Infinite Scroll (continuous loading)

## 6. Typography
Kinetic Typography (moving text) · Typewriter Effect (character-by-character text) · Text Scramble (randomized letters) · Gradient Text (colored gradients) · Text Reveal (masked appearance) · Text Marquee (looping text) · Count-up Animation (animated numbers) · Variable Font Animation (changing font properties) · Text Stroke (outlined text) · Glitch Effect (digital distortion)

## 7. Layout
Masonry Layout (Pinterest-style grid) · Split Screen (divided views) · Asymmetric Layout (intentional imbalance) · Hero Section (main visual) · Sticky Navigation (fixed navigation) · Responsive Grid (adaptive columns) · Floating Action Button (floating primary action) · Bottom Sheet (bottom panel) · Drawer (side panel) · Lightbox (enlarged media)

## 8. UX patterns
Command Palette (global commands) · Drag and Drop (direct manipulation) · Autocomplete (input suggestions) · Debounce (delayed execution) · Inline Editing (in-place editing) · Progressive Disclosure (gradual complexity) · Undo Pattern (reverse actions) · Long Press (hold interaction) · Swipe Actions (gesture shortcuts) · Rubber Banding (elastic scrolling) · Coyote Time (forgiving jump timing) · Optimistic UI (instant UI updates) · Perceived Latency (making things feel faster)

## How Synthwire uses this

- **In the brand:** Glassmorphism + Backdrop Blur + Specular Highlight + Liquid Glass; hairline structure; one accent.
- **Motion:** Easing, Spring Animation, Staggered Animation, Shared Element Transition, FLIP Animation. Durations 150-400ms, transform/opacity only.
- **Interaction:** Hover Lift, Spotlight Effect (specular only), Magnetic Button (sparingly), Command Palette (a real future feature), Progressive Disclosure, Optimistic UI, Debounce.
- **Layout:** Asymmetric Layout, Responsive Grid, Masonry Layout only for the catalog, Sticky Navigation, Bottom Sheet, Drawer, Lightbox.
- **Typography:** Text Marquee only for a real status bar, Count-up Animation only for real numbers.
- **Avoid by default:** Neumorphism, Claymorphism, Glitch Effect, Text Scramble, Particle Trail, Cursor Trail, Custom Cursor, Chromatic Aberration, Infinite Scroll on reading, Aurora/Mesh Gradient as the main surface.
- **Rule:** name the effect, use one per component, and prefer the quietest version that still reads.
