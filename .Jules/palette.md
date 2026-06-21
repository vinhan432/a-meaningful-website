## 2025-05-14 - [Accessibility: Selection States and Text Contrast]
**Learning:** Standardizing interactive selection states with `aria-pressed` and a consistent CSS class (e.g., `.selected`) significantly improves clarity for both visual users and screen reader users. Additionally, using higher opacity for small helper text (e.g., `text-ink/70` instead of `text-ink/40`) is crucial for WCAG AA compliance in dark/themed backgrounds.
**Action:** Always pair visual selection classes with `aria-pressed` and prefer higher-contrast utility classes for secondary text elements.
