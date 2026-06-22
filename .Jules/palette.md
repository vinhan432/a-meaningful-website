## 2026-06-22 - [Accessibility & Feedback Consistency]
**Learning:** In static, stateful applications (like this vanilla JS project), consistency in input feedback (e.g., character counters) and selection state (ARIA) is critical for a "polished" feel. Even small contrast improvements (moving from 40% to 70% opacity for secondary text) significantly improve legibility without breaking the aesthetic.
**Action:** Always check for existing patterns (like the Word Garden counter) and replicate them for similar inputs (like Mood Notes). Systematically replace Tailwind opacity classes below /70 for text elements to ensure WCAG compliance.

## 2026-06-22 - [State Key Compatibility]
**Learning:** Refactoring internal state keys (e.g., changing '446' to '4-4-6') can break functionality if those keys are stored in `localStorage` or used as `data-*` attributes for DOM lookups.
**Action:** Prefer descriptive but stable keys. If a refactor is necessary, ensure all DOM attributes and potential persistence migrations are handled, otherwise stick to original stable identifiers to avoid regressions.
