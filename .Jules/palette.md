## 2025-02-21 - Accessible Badges Inside Buttons
**Learning:** Visual badge components inside standard buttons (such as unread counts in notification bells) cause screen readers to announce numbers redundantly or out of context if not hidden.
**Action:** Always set `aria-hidden="true"` on the visual badge element and provide a single, descriptive `aria-label` on the parent button summarizing the full state (e.g., "Notifications (3 unread)").
