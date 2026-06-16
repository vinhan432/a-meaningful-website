## 2024-05-23 - [Character Counter Accessibility & Contrast]
**Learning:** Character counters are more accessible when paired with `aria-describedby` on the input, `aria-live="polite"` on the counter, and have sufficient color contrast (e.g., `text-ink/70` instead of `text-ink/40`). Labels should always be explicitly linked with `for` attributes.
**Action:** Always include these ARIA attributes and check for contrast compliance when adding or updating form inputs.
