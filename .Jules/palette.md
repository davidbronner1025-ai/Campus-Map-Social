## 2024-05-15 - [ARIA labels for notification bells]
**Learning:** Visual badge components inside standard buttons (such as unread counts in notification bells) must have `aria-hidden="true"` set on the badge element to prevent screen readers from announcing numbers redundantly or out of context. Instead, provide a single, descriptive `aria-label` on the parent button summarizing the full state (e.g., "Notifications (3 unread)").
**Action:** Always check nested notification badges for aria-hidden and apply descriptive aria-labels to the parent button.
