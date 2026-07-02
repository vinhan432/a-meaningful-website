# Palette's Journal - Being Enough

This journal tracks critical UX and accessibility learnings discovered during the Palette mission.

## 2025-05-14 - Mission Start
**Learning:** Accessibility in small, quiet spaces is as important as the tranquility they provide. Standard patterns like proper label associations, real-time feedback (counters), and clear state communication (ARIA pressed) ensure the "soft" experience is available to everyone.
**Action:** Always verify form fields for labels and interactive toggles for ARIA state in every module.

## 2025-07-02 - Accessible Character Counters
**Learning:** For character counters to be truly accessible, they need to be wrapped in an `aria-live="polite"` container and linked to the input via `aria-describedby`. Pointing to a wrapper that contains both the label/context and the number (e.g., "0/140") provides much better context than pointing only to the number.
**Action:** Use `#id-count-wrap` with `aria-live` and link inputs using `aria-describedby` in all future character counter implementations.
