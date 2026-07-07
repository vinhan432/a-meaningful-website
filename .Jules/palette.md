# Palette's Journal - Critical UX Learnings

This journal tracks critical UX and accessibility learnings discovered during the Palette mission.

## 2025-05-14 - Character counter accessibility
**Learning:** When using `aria-describedby` for character counters, point the attribute to the wrapper element (e.g., `#mood-count-wrap`) rather than just the numeric span to provide the full context (e.g., '0/140') to screen readers. Using `aria-live="polite"` on the counter container ensures updates are announced without being disruptive.
**Action:** Always wrap character counts in a container with a descriptive ID and `aria-live="polite"`.
