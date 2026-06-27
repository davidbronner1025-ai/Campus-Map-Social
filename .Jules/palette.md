## 2024-05-24 - Notification Badge Screen Reader Issue
**Learning:** Visual badge components (like unread counts) inside standard buttons are read out of context by screen readers if not properly hidden, while the parent button often lacks a descriptive summary of its state.
**Action:** Always add `aria-hidden="true"` to badge elements inside buttons, and add a dynamic `aria-label` to the parent button that summarizes the full state (e.g., "Notifications (3 unread)").
