## 2025-05-15 - [Form Accessibility and Interactive States]
**Learning:** Inconsistent interactive states (like selection without ARIA attributes) and unassociated labels hinder accessibility for screen reader users. Simply using a `.active` class is insufficient; `aria-pressed` must be synchronized to reflect the visual state.
**Action:** Always link form labels using the `for` attribute and ensure toggleable or selectable buttons utilize `aria-pressed` to provide semantic state feedback.
