## 2024-07-01 - Notification Badge Accessibility
**Learning:** Visual badges (like unread counts) inside buttons can cause screen readers to announce numbers redundantly or out of context.
**Action:** Always use `aria-hidden="true"` on the visual badge element and provide a single, comprehensive `aria-label` on the parent button that summarizes the full state (e.g., "Notifications (3 unread)").
