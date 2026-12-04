# Technical Design
- **Single-File App (`index.html`):** Embedded `<style>` using CSS custom properties for eerie dark blue/black/brown gradients and CSS 3D transforms for card flips.
- **State Management:** Save tarot history (max 3 entries) and daily tasks (keyed by current `America/Los_Angeles` date string `YYYY-MM-DD`) in `localStorage`. When the Pacific Time date changes, the clock automatically resets.
- **24-Hour Clock Rendering:** SVG circular 24-hour dial (00 to 23) with a live hand driven by `Intl.DateTimeFormat('en-US', { timeZone: 'America/Los_Angeles' })`. Tasks render as interactive nodes around the ring.
