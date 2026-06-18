## 2025-02-14 - Visual Badges in Buttons
**Learning:** Visual badge components inside standard buttons require aria-hidden="true" on the badge element to prevent screen readers from redundantly announcing numbers out of context.
**Action:** Always provide a single, descriptive aria-label on the parent button summarizing the full state (e.g., "Notifications (3 unread)").