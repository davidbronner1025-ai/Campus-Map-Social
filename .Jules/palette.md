## 2024-10-24 - Notification Bell Accessibility
**Learning:** Visual badges inside buttons are announced redundantly by screen readers if not hidden.
**Action:** Always set `aria-hidden="true"` on unread count badges and provide a comprehensive `aria-label` on the parent button reflecting the total state.
