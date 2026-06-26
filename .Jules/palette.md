## 2026-06-26 - Notification Bell ARIA labels
**Learning:** Screen readers announce numeric badges redundantly if the parent button isn't explicitly labeled with its total state.
**Action:** Always add `aria-hidden="true"` to visual badge components inside standard buttons and provide a single, descriptive `aria-label` on the parent button summarizing the full state (e.g., "Notifications (3 unread)").
