
## 2024-07-06 - Accessible Visual Badges
**Learning:** Visual notification badges with dynamic numbers (like an unread count) create repetitive and out-of-context screen reader announcements when nested inside an interactive element.
**Action:** Always add `aria-hidden="true"` to visual badge elements and provide a comprehensive, dynamically updated `aria-label` (e.g., `Notifications (${unreadCount} unread)`) on the parent interactive button to ensure a clear, single announcement for screen reader users.
