## 2026-07-03 - Visual Badges in Action Buttons
**Learning:** Visual badge components (like unread counts) inside standard buttons require `aria-hidden="true"` on the badge itself to prevent screen readers from announcing numbers redundantly or out of context. The parent button must instead use a single, descriptive `aria-label` summarizing the full state (e.g., "Notifications (3 unread)").
**Action:** Always apply `aria-hidden="true"` to child visual indicators that convey state, and lift the state description into a dynamic `aria-label` on the parent interactive element.
