## 2023-10-27 - [Notification Bell Accessibility]
**Learning:** When using notification badges (e.g. unread counts) inside buttons, screen readers can read them out of context (e.g. "Notifications, button, 3"). It is better to provide a single combined `aria-label` on the parent button (e.g. "Notifications (3 unread)") and use `aria-hidden="true"` on the actual numeric badge.
**Action:** Apply this pattern whenever adding visual state badges or numerical indicators inside interactive elements to prevent duplicate or confusing announcements.
