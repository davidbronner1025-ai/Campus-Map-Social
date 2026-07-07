## 2024-07-07 - Accessibility of Visual Badges in Buttons
**Learning:** When adding visual notification badges (like an unread count circle) inside an existing button, the inner badge element text will often be read out sequentially or confusingly by screen readers (e.g., reading 'Notifications 3').
**Action:** Add `aria-hidden="true"` to the inner visual badge element itself, and update the parent `<button>` to have a dynamic, descriptive `aria-label` (like 'Notifications (3 unread)') so it describes the complete state in a single, clear announcement.
