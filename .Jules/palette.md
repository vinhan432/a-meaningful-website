# 🎨 Palette's Journal - Being Enough

## 2025-05-14 - Accessibility and Input Polish
**Learning:** Placeholders and character counters often fall below accessibility contrast standards (using `/30` or `/40` ink opacity). Standardizing on `text-ink/70` for counters and `placeholder:text-ink/50` for inputs ensures readability for all users.
**Action:** Apply higher contrast classes to all input placeholders and character counters.

**Learning:** Interactive selection elements (mood chips, presets) need `aria-pressed` to communicate their state to assistive technology, as the `.selected` or `.active` class is purely visual.
**Action:** Synchronize `aria-pressed="true/false"` with the selection state in JavaScript.
