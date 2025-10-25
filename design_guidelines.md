# Design Guidelines: Trade Representative PWA

## Design Approach
**Selected System: Material Design 3** - Chosen for its robust mobile-first patterns, excellent data-dense interface components, and strong offline state indicators essential for field sales applications.

**Key Design Principles:**
- Mobile-first productivity: Optimize for one-handed operation and quick data entry
- Information clarity: Dense data displays with clear visual hierarchy
- Status transparency: Always visible sync/offline indicators
- Speed-focused interactions: Minimize taps to complete common tasks

---

## Core Design Elements

### A. Typography

**Font Family:** Roboto (via Google Fonts CDN)
- Primary: Roboto Regular (400), Medium (500), Bold (700)
- Fallback: system-ui, -apple-system, sans-serif

**Type Scale:**
- **H1 (Page Titles):** 28px/32px, Bold, letter-spacing -0.5px
- **H2 (Section Headers):** 22px/28px, Medium
- **H3 (Card Titles):** 18px/24px, Medium
- **Body Large (Primary Content):** 16px/24px, Regular
- **Body (Secondary Content):** 14px/20px, Regular
- **Caption (Metadata):** 12px/16px, Regular
- **Button Text:** 14px/20px, Medium, uppercase letter-spacing 1.25px

### B. Layout System

**Tailwind Spacing Units:** 2, 4, 6, 8, 12, 16, 20, 24
- Compact spacing (mobile cards, list items): p-4, gap-2
- Standard spacing (sections, containers): p-6, gap-4
- Generous spacing (page padding): p-8, gap-6
- Large spacing (section breaks): py-12, py-16

**Grid System:**
- Mobile: Single column, full-width minus safe padding (px-4)
- Tablet (md:): 2-column grids for stats/cards
- Desktop (lg:): Max-width container (max-w-7xl) with 3-4 column grids where appropriate

**Container Strategy:**
- App shell: Fixed header (h-16), bottom navigation (h-16), scrollable content between
- Content max-width: max-w-4xl for forms, max-w-7xl for dashboards
- Safe areas: Respect mobile notches/rounded corners with safe-area-inset

### C. Component Library

**Navigation:**
- **Bottom Navigation Bar** (Mobile): 4-5 primary actions with icons + labels, fixed position, h-16, elevation shadow
- **Top App Bar**: Sticky header with page title, back button (when applicable), action icons (search, filter, sync status), h-16
- **Drawer Menu** (Desktop): Collapsible sidebar for navigation, user profile, and settings

**Cards & Lists:**
- **Order Cards**: Elevated cards (shadow-md) with p-4, rounded-lg, displaying order number, client, date, amount, status badge
- **Product List Items**: Dense list with thumbnail (48x48px), name, SKU, price, stock indicator, tap-to-select with checkbox
- **Client Cards**: Compact info display with client name, debt amount (highlighted if overdue), last order date, quick action button

**Data Entry:**
- **Form Inputs**: Outlined style with floating labels, h-12, rounded-md, focus states with ring-2
- **Quantity Controls**: Segmented control for units (pieces/packages), stepper buttons (+/-) with large touch targets (44x44px)
- **Search Bar**: Prominent fixed search at top of catalog, rounded-full, with icon and clear button

**Status & Feedback:**
- **Status Badges**: Pill-shaped (rounded-full), px-3, py-1, with distinct states (Draft, Ready, Sent, Confirmed)
- **Sync Indicator**: Fixed top-right corner icon with spinner animation during sync, success checkmark, or offline indicator
- **Progress Indicators**: Linear progress bars for upload/sync operations, determinate when possible
- **Toasts/Snackbars**: Bottom-fixed notifications (above nav bar), auto-dismiss after 4s, with action button option

**Actions:**
- **FAB (Floating Action Button)**: Primary action (e.g., "New Order"), fixed bottom-right, size 56x56px, elevated shadow
- **Primary Buttons**: Filled, rounded-lg, h-12, full-width on mobile, min-w-32 on desktop
- **Secondary Buttons**: Outlined, same dimensions as primary
- **Icon Buttons**: 40x40px touch target, 24x24px icon size

**Data Display:**
- **Summary Cards**: Grid layout showing key metrics (today's orders, total amount, pending visits), with large numbers and labels
- **Tables** (Desktop): Striped rows, sticky header, row hover states, action column on right
- **Empty States**: Centered icon (96x96px) + message + CTA button

**Modals & Overlays:**
- **Bottom Sheets** (Mobile): Slide-up panels for actions/filters, rounded-t-2xl, with drag handle
- **Dialogs** (Desktop): Centered modal with max-w-lg, rounded-xl, p-6
- **Promotion Selector**: Full-screen overlay with gift selection grid, confirm/cancel actions at bottom

**Special Components:**
- **Geolocation Badge**: Small pill showing GPS status (active/inactive) with timestamp
- **Photo Upload**: Grid of thumbnail previews with add/remove controls, 4-column grid on mobile
- **Price Modifier**: Inline editor showing base price with up-arrow-only adjustment, validation feedback
- **Average Fill Button**: Prominent secondary action showing "Fill from last 3 orders" with icon

### D. Animations

**Minimal Animation Strategy:**
- **List item selections**: Quick scale (0.98) on tap with 150ms ease-out
- **Card appearance**: Subtle fade-in (opacity 0→1) with 200ms delay between items in lists
- **Bottom sheet**: Slide-up transition with spring easing (300ms)
- **Sync indicator**: Rotating spinner during active sync only
- **Status changes**: Color fade transition (200ms) when badges update
- **No page transitions**: Instant navigation for perceived performance

---

## Images

**Product Images:**
- Catalog thumbnails: 80x80px in list view, 160x160px in detail view
- Display on white or light backgrounds with subtle border (border-gray-200)
- Lazy load with skeleton placeholders

**Visit Photos:**
- Store display photos: Full-width captures in visit records
- Upload preview grid: 4-column on mobile, 6-column on desktop, square aspect ratio

**Empty States:**
- Illustrative icons (not photos): Simple line-art style illustrations for empty cart, no orders, no internet states
- Size: 120x120px, centered vertically in empty content areas

**No Hero Images:** This is a productivity tool, not a marketing site. Launch directly into functional dashboard.

---

## Responsive Behavior

**Mobile (default):**
- Bottom navigation for primary tabs
- Full-width cards and forms
- Stacked layouts
- FAB for primary action

**Tablet (md: 768px+):**
- Consider side navigation drawer option
- 2-column grids for product catalog
- Wider modals (max-w-2xl)

**Desktop (lg: 1024px+):**
- Persistent sidebar navigation
- 3-4 column product grids
- Table views for order lists
- Multi-column forms where logical

---

## Key Screens Structure

**Dashboard:**
- Sync status banner (if offline/syncing) at top
- Summary metrics (4 cards in 2x2 grid)
- Quick actions (New Order, View Clients buttons)
- Today's visit plan (list of clients with checkboxes)
- Recent orders list (5 items with "View All" link)

**Order Creation:**
- Fixed header: Client selector + delivery date
- Search bar for products (sticky below header)
- Product list with quick add controls
- Fixed bottom summary bar: Total amount + "Review Order" button
- Cart badge on navigation showing item count

**Product Catalog:**
- Fixed search + filter bar
- Category chips (horizontal scroll)
- Grid view: 2 columns on mobile with image, name, price, stock badge, add button
- Quick view modal on product tap

**Client List:**
- Search bar at top
- Filter chips ("My Clients", "With Debt", "Active")
- List with client cards showing name, debt (highlighted), last order date
- Tap to open client detail with tabs (Info, Orders, Statistics)

**Order Review (Before Submit):**
- Order summary at top
- Editable line items list
- Promotion selector (if applicable) - opens bottom sheet
- Payment method selector
- Geolocation indicator
- Submit button (validates before submission)

---

## Accessibility

- Minimum touch target: 44x44px for all interactive elements
- Form labels always visible (floating or above)
- Error messages inline below fields with icon
- Sufficient color contrast for all text (WCAG AA minimum)
- Focus indicators on all interactive elements (ring-2 ring-blue-500)
- Aria labels for icon-only buttons