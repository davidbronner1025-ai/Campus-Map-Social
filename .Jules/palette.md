## 2024-11-20 - [Notification Bell Accessibility]
**Learning:** Visual badges inside buttons (like unread counts) are often read redundantly or out-of-context by screen readers if the parent button already has a descriptive aria-label.
**Action:** Always add `aria-hidden="true"` to visual badges within standard buttons, and handle the full state description via a single, comprehensive `aria-label` on the parent `<button>` element.
