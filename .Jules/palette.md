## 2025-05-14 - Accessible Ink Contrast Pattern
**Learning:** In this design system, using low-opacity ink classes (e.g., `text-ink/40` or `text-ink/45`) for small text like character counters and helper labels fails WCAG contrast requirements. `text-ink/70` provides a balance that maintains the "ink" aesthetic while ensuring accessibility.
**Action:** Use `text-ink/70` as the standard for small/secondary text elements to ensure legibility and accessibility without resorting to pure black.

## 2025-05-14 - Accessible Character Counters
**Learning:** Character counters should be explicitly linked to their inputs using `aria-describedby` and should use `aria-live="polite"` on the container to announce updates to screen reader users.
**Action:** Always include `<span id="..." aria-live="polite">` wrappers for counter spans and link them via `aria-describedby` on the associated input/textarea.
