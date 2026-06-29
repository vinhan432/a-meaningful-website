## 2026-06-29 - Character counter for mood notes
**Learning:** Adding a real-time character counter to textareas provides immediate feedback on input constraints and prevents frustration when hitting hard limits (140 chars).
**Action:** Always include a character counter for limited textareas like mood notes or worries, and ensure it's linked via `aria-describedby` for screen reader accessibility.

## 2026-06-29 - Label associations and contrast
**Learning:** Explicit `for`/`id` associations on labels are crucial for accessibility, and using `text-ink/70` instead of lighter variants (like `ink/45`) ensures WCAG compliant contrast for small helper text.
**Action:** Use `text-ink/70` for all helper text and character counters. Ensure every input has a linked label, using `sr-only` if the label shouldn't be visible.
