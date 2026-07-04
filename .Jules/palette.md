## 2026-07-04 - Notification Bell Accessibility Improvements
**Learning:** The application uses `focus-visible:outline-none focus-visible:ring-1 focus-visible:ring-ring` for keyboard focus styles. Complex button structures (e.g. badge inside button) require aria-hidden on internal elements and a single comprehensive aria-label on the parent.
**Action:** Apply this pattern consistently across all complex interactive components.
