## 2026-06-30 - Visual Badges Inside Standard Buttons
**Learning:** Visual badge components inside standard buttons (such as unread counts in notification bells) can be redundantly announced by screen readers if not hidden.
**Action:** Always set `aria-hidden="true"` on the badge element and provide a single, descriptive `aria-label` on the parent button summarizing the full state (e.g., "Notifications (3 unread)").
