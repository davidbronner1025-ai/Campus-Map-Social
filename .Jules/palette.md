## 2024-06-13 - Notification Bell Accessibility Pattern
**Learning:** When displaying unread counts in badges visually, screen readers can redundantly announce the numbers without context.
**Action:** Always provide a single dynamic `aria-label` on the parent interactive element summarizing the state (e.g., "Notifications (3 unread)"), and strictly use `aria-hidden="true"` on the child visual badge element itself.
