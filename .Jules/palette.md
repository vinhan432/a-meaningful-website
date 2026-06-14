# Palette's UX Journal

## 2025-05-14 - Contrast and Character Counter Patterns
**Learning:** The 'text-ink/40' and 'text-ink/45' Tailwind classes provide insufficient color contrast on the 'wheat' background for small helper text and counters. Additionally, character counters lack visibility for screen readers unless explicitly linked with 'aria-describedby' and marked with 'aria-live="polite"'.
**Action:** Always use at least 'text-ink/70' for secondary text to ensure WCAG compliance. Implement character counters using a pattern like `<span id="desc-id" aria-live="polite"><span id="count-id">0</span>/140</span>` and link them to textareas.

## 2025-05-14 - Component State and Label Syncing
**Learning:** UI labels (like '#breath-preset-label') that reflect internal component state (like breathing presets) can easily fall out of sync if updated in multiple places. Centralizing these updates within the component's 'refresh' or 'init' logic ensures consistency.
**Action:** Ensure all UI elements that represent a state are updated within the primary state-management function (e.g., 'refresh()') of the module.
