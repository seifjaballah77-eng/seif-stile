# SEIF SHOWCASE

A responsive Arabic RTL interactive showroom for presenting app and website concepts to clients.

## Current features
- Floating glass sidebar, layered glass panels, soft reflections and responsive layouts.
- Warm light and matte dark themes.
- Six interactive demo categories: restaurant, fashion, company, delivery, technology, and school supplies.
- Live product selection, add-to-cart interactions, cart totals, demo checkout and order/contact feedback.
- Cinematic step timeline with manual navigation, autoplay, pause/resume, reset and speed selection.
- Magnetic spotlight and subtle 3D tilt on gallery cards.
- CSS ripple feedback, staggered content reveal, floating glass notifications and ghost cursor during autoplay.
- Built-in Web Audio API sound cues; no external sound files required.
- Floating draggable customization panel with accent color, font size, glass opacity, blur, button radius and theme controls.
- Live customization bridge: accent/background/text colors, font family/size, theme and button radius update the full-screen app demo immediately, including during the cinematic walkthrough.
- Client design profiles: save named client specifications locally, apply them again, copy/share the JSON specification, export one profile or the complete collection.
- Expanded full-screen domain demos for restaurants, fashion, delivery, company services, phones/cameras/audio gear, and school bags/notebooks/stationery.
- Save multiple visual presets in local browser storage.
- X-Ray layout inspection mode and reduced-motion support.

## Run
Open `index.html` in a modern browser. No build step or package installation is required.

## Notes
- Checkout, contact forms and orders are demonstration-only; no payment, shipping or server submission occurs.
- Client profiles and customization presets are stored locally in the browser using localStorage; they remain on the same browser/device unless exported or shared.
- Exported client specifications are JSON handoff documents for implementation planning; they do not create a production app or backend.
- Google Fonts are imported for typography; the system font fallback remains available offline.
- Audio playback begins after a user interaction, as required by modern browser autoplay policies.

## Next milestones
1. Expand each demo into deeper domain-specific screens and richer product data.
2. Add saved preset selection, rename, delete and export/import.
3. Add more client industries and reusable demo templates.
4. Add a polished device-frame preview and configurable cinematic scripts.
