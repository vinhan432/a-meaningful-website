## 2024-06-24 - [Micro-UX Accessibility & Feedback]
**Learning:** Generic placeholder and helper text contrast (often /30 or /45 in this design system) falls below WCAG AA standards. Using /50 for placeholders and /70 for helper/counter text provides much better readability without breaking the "soft" aesthetic. Real-time character counters should always be paired with `aria-live="polite"` and `aria-describedby`.
**Action:** Always check form elements for explicit label association and ensure character counters are accessible to screen readers.
