## 2025-02-20 - Accessible Badges on Buttons
**Learning:** When adding unread badges or counters inside icon buttons (like a Notification bell), screen readers may announce the numbers redundantly or out of context if the badge element isn't hidden.
**Action:** Always provide a single, descriptive `aria-label` on the parent `<button>` summarizing the full state (e.g., "Notifications (3 unread)") and apply `aria-hidden="true"` to the inner badge element to ensure a clear and concise experience for assistive technologies.
