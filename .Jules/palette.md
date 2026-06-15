
## 2025-05-14 - Standardizing Accessible Contrast & Feedback
**Learning:** Low-opacity text utility classes (e.g., 'text-ink/40') often fail WCAG contrast guidelines on non-white backgrounds. Upgrading to 'text-ink/70' provides a safer baseline for secondary text. Additionally, character counters require 'aria-live="polite"' to be meaningful for screen reader users.
**Action:** Audit for opacity-based text styles and replace with higher-contrast alternatives. Always wrap dynamic UI feedback (like counters) in live regions.
