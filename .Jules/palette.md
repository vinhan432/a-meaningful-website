## 2026-07-03 - [Accessibility: ARIA Labels and Text Contrast]
**Learning:** In a multi-lingual application using a custom i18n system, interactive elements like toggles and search inputs often miss localized ARIA labels. Additionally, maintaining accessibility contrast (WCAG AA) requires intentional replacement of low-contrast utility classes (e.g., changing 'text-ink/45' to 'text-ink/70').
**Action:** Always extend the `applyLocale` function to support `data-i18n-aria` for dynamic ARIA label updates, and proactively audit the project for low-contrast Tailwind opacity classes.
