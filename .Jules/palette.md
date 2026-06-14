## 2026-06-14 - Visual Badge Screen Reader Accessibility
**Learning:** Visual badges inside buttons (like unread counts in notification bells) are often announced out-of-context or redundantly by screen readers if not properly hidden. Setting `aria-label` on the parent button and `aria-hidden="true"` on the badge provides a single, cohesive announcement.
**Action:** Always add `aria-hidden="true"` to visual badge components inside standard buttons and ensure the parent button's `aria-label` dynamically includes the badge's semantic meaning (e.g., "Notifications (3 unread)").
