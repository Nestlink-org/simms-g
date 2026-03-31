# Implementation Plan: Supermarket Inventory Management System

## Overview

Build `supermarket_inventory.html` — a single-file SPA with CDN dependencies (Tailwind CSS, Font Awesome, Chart.js, Google Fonts). All state lives in JS arrays/objects in memory. Views are toggled via JS show/hide. Pure logic functions are written to be extractable for testing.

## Tasks

- [x] 1. Scaffold HTML shell and CDN dependencies
  - Create `supermarket_inventory.html` with `<head>` CDN links for Tailwind CSS, Font Awesome, Chart.js, and Google Fonts (Inter/Poppins)
  - Add `#login-view`, `#app-shell` (with `#sidebar` and all `#view-*` divs), `#modal-overlay`, and `#toast-container` to `<body>`
  - Add `<script>` block with empty state variables: `currentUser`, `users`, `products`, `suppliers`, `transactions`
  - _Requirements: 10.5, 10.7_

- [x] 2. Implement seed data and core state
  - [x] 2.1 Populate seed data arrays
    - Define `users` array with 3 hardcoded credential pairs (manager/123, staff/123, admin/123)
    - Define `products` array with all 12 Kenyan sample products from the design (correct SKUs, prices, stock, reorder levels, expiry dates)
    - Define `suppliers` array with 3–4 sample suppliers
    - Define `transactions` array with a few seed transactions for the activity feed
    - _Requirements: 1.5_

- [x] 3. Implement Auth component
  - [x] 3.1 Implement `login(username, password)` and `logout()`
    - `login`: look up `users` array, set `currentUser`, call `showAppShell()` on success or `showLoginError(msg)` on failure
    - `logout`: set `currentUser = null`, hide app shell, show login view
    - Wire login form submit button and logout button to these functions
    - _Requirements: 1.1, 1.2, 1.3, 1.4_

  - [ ]* 3.2 Write property test for valid login sets correct role (Property 1)
    - **Property 1: Valid login sets correct role**
    - **Validates: Requirements 1.2**

  - [ ]* 3.3 Write property test for login/logout round trip (Property 2)
    - **Property 2: Login/logout round trip**
    - **Validates: Requirements 1.4**

  - [ ]* 3.4 Write property test for invalid credentials rejected (Property 3)
    - **Property 3: Invalid credentials are rejected**
    - **Validates: Requirements 1.3**

- [x] 4. Implement Navigation and RBAC
  - [x] 4.1 Implement `showView(viewId)`, `hideAllViews()`, and `applyRBAC()`
    - `showView`: hide all `#view-*` divs, show the target, call the matching `render*()` function
    - `applyRBAC`: after login, hide/show sidebar items and action buttons based on `currentUser.role`
    - Guard `showView` to redirect to login if `currentUser` is null
    - Wire all sidebar nav links to `showView`
    - _Requirements: 2.1, 2.2, 2.3, 2.4, 2.5_

  - [ ]* 4.2 Write property test for role-based UI visibility (Property 4)
    - **Property 4: Role-based UI visibility**
    - **Validates: Requirements 2.1, 2.2, 2.3, 2.4**

  - [ ]* 4.3 Write property test for unauthenticated navigation redirects (Property 5)
    - **Property 5: Unauthenticated navigation redirects to login**
    - **Validates: Requirements 2.5**

- [x] 5. Checkpoint — Ensure auth and navigation work end-to-end
  - Ensure all tests pass, ask the user if questions arise.

- [x] 6. Implement Dashboard
  - [x] 6.1 Implement pure logic functions: `computeStats()`, `getLowStockProducts()`, `getExpiringProducts()`, `getTop5ByValue()`, `getRecentActivity()`
    - `computeStats`: returns `{ totalProducts, lowStockCount, expiringSoonCount, totalValue }`; expiring = hasExpiry=true and expiryDate within 7 days
    - `getLowStockProducts`: returns products where `currentStock <= reorderLevel`
    - `getExpiringProducts`: returns products where `hasExpiry=true` and `expiryDate` within 7 days
    - `getTop5ByValue`: returns top 5 products sorted descending by `price * currentStock`
    - `getRecentActivity`: returns last `min(10, length)` transactions in reverse chronological order
    - _Requirements: 3.1, 3.2, 3.3, 3.4, 3.5, 3.6_

  - [ ]* 6.2 Write property test for stats computation correctness (Property 6)
    - **Property 6: Stats computation correctness**
    - **Validates: Requirements 3.1, 3.2**

  - [ ]* 6.3 Write property test for low stock filter correctness (Property 7)
    - **Property 7: Low stock filter correctness**
    - **Validates: Requirements 3.3, 6.1**

  - [ ]* 6.4 Write property test for expiry alert filter correctness (Property 8)
    - **Property 8: Expiry alert filter correctness**
    - **Validates: Requirements 3.4**

  - [ ]* 6.5 Write property test for top 5 chart data selection (Property 9)
    - **Property 9: Top 5 chart data selection**
    - **Validates: Requirements 3.5**

  - [ ]* 6.6 Write property test for activity feed last 10 transactions (Property 10)
    - **Property 10: Activity feed shows last 10 transactions**
    - **Validates: Requirements 3.6**

  - [x] 6.7 Implement `renderDashboard()`
    - Render 4 stat cards using `computeStats()`
    - Render low stock list and expiry alert list
    - Render Chart.js bar chart using `getTop5ByValue()` (destroy previous instance before re-creating)
    - Render activity feed using `getRecentActivity()`
    - _Requirements: 3.1, 3.2, 3.3, 3.4, 3.5, 3.6_

- [x] 7. Implement Products CRUD
  - [x] 7.1 Implement `filterProducts(products, q)` and `renderProducts(filter)`
    - `filterProducts`: case-insensitive substring match on `name` or `sku`; returns all products when `q` is empty
    - `renderProducts`: renders table with columns SKU, Name, Category, Price, Stock, Reorder Level, Status; hides Add/Edit/Delete for Staff
    - Wire search input to call `renderProducts` on every `input` event
    - _Requirements: 4.1, 4.2_

  - [ ]* 7.2 Write property test for product search filter (Property 11)
    - **Property 11: Product search filter**
    - **Validates: Requirements 4.2**

  - [x] 7.3 Implement `validateProductForm(data)`, `openAddProductModal()`, `openEditProductModal(productId)`, `submitProductForm()`
    - `validateProductForm`: returns false if `sku` or `name` is empty/whitespace
    - `submitProductForm`: appends or updates `products` array, re-renders products table and dashboard, shows success toast
    - _Requirements: 4.3, 4.4, 4.5, 4.6, 4.8_

  - [ ]* 7.4 Write property test for add entity round trip — product (Property 12)
    - **Property 12: Add entity round trip**
    - **Validates: Requirements 4.4**

  - [ ]* 7.5 Write property test for edit product updates array in place (Property 13)
    - **Property 13: Edit product updates array in place**
    - **Validates: Requirements 4.6**

  - [ ]* 7.6 Write property test for product form validation rejects empty fields (Property 15)
    - **Property 15: Product form validation rejects empty SKU or Name**
    - **Validates: Requirements 4.8**

  - [x] 7.7 Implement `deleteProduct(productId)`
    - Show `confirm()` dialog, splice from `products` array, re-render table and dashboard, show success toast
    - _Requirements: 4.7_

  - [ ]* 7.8 Write property test for delete entity removes from array — product (Property 14)
    - **Property 14: Delete entity removes from array**
    - **Validates: Requirements 4.7**

- [x] 8. Implement Stock Management
  - [x] 8.1 Implement `recordSale(productId, quantity)` and `receiveStock(productId, quantity)`
    - `recordSale`: validate `quantity > 0` and `quantity <= currentStock`; decrement stock; append `{ type: 'sale' }` transaction; show toast
    - `receiveStock`: validate `quantity > 0`; increment stock; append `{ type: 'restock' }` transaction; show toast
    - Show error toast and abort on any validation failure
    - _Requirements: 5.2, 5.4, 5.5, 5.6_

  - [ ]* 8.2 Write property test for stock transaction invariant (Property 16)
    - **Property 16: Stock transaction invariant**
    - **Validates: Requirements 5.2, 5.4, 5.5, 5.6**

  - [x] 8.3 Implement `renderStock()`
    - Render Record Sale section (product selector, quantity input, submit button)
    - Render Receive Stock section (product selector, quantity input, submit button)
    - Wire submit buttons to `recordSale` and `receiveStock`
    - Show success toast on successful transaction (Requirement 5.7)
    - _Requirements: 5.1, 5.3, 5.7_

- [x] 9. Checkpoint — Ensure dashboard, products, and stock management work correctly
  - Ensure all tests pass, ask the user if questions arise.

- [x] 10. Implement Low Stock Alerts
  - [x] 10.1 Implement `renderAlerts()`
    - Use `getLowStockProducts()` to get the list
    - Render each alert with product name, SKU, current stock, and reorder level
    - Add "Create Purchase Order" button per row that shows a success toast
    - _Requirements: 6.1, 6.2, 6.3_

  - [ ]* 10.2 Write property test for low stock alert display contains required fields (Property 20)
    - **Property 20: Low stock alert display contains required fields**
    - **Validates: Requirements 6.2**

- [x] 11. Implement Reports
  - [x] 11.1 Implement `getStockReport()`, `getExpiryReport()`, `getTransactionHistory()`
    - `getStockReport`: returns all products each augmented with `stockValue = price * currentStock`
    - `getExpiryReport`: returns only products where `hasExpiry=true`, sorted by `expiryDate` ascending
    - `getTransactionHistory`: returns all transactions sorted by `timestamp` descending
    - _Requirements: 7.2, 7.3, 7.4_

  - [ ]* 11.2 Write property test for stock report contains all products with computed values (Property 19)
    - **Property 19: Stock report contains all products with computed values**
    - **Validates: Requirements 7.2**

  - [ ]* 11.3 Write property test for expiry report sorted ascending (Property 17)
    - **Property 17: Expiry report sorted ascending**
    - **Validates: Requirements 7.3**

  - [ ]* 11.4 Write property test for transaction history sorted descending (Property 18)
    - **Property 18: Transaction history sorted descending**
    - **Validates: Requirements 7.4**

  - [x] 11.5 Implement `renderReports(activeTab)`
    - Render three tabs: Stock Report, Expiry Report, Transaction History
    - Render correct table for active tab using the three report functions
    - Add Export button per tab that shows a simulated export toast
    - _Requirements: 7.1, 7.2, 7.3, 7.4, 7.5_

- [x] 12. Implement Suppliers and Users management
  - [x] 12.1 Implement `renderSuppliers()`, `addSupplier(name, contact, category)`, `deleteSupplier(supplierId)`
    - Render suppliers table with Name, Contact, Category, Actions columns
    - Add Supplier modal with Name, Contact, Category fields
    - Delete with `confirm()` dialog
    - _Requirements: 8.1, 8.2, 8.3, 8.4_

  - [ ]* 12.2 Write property test for add entity round trip — supplier (Property 12)
    - **Property 12: Add entity round trip (supplier)**
    - **Validates: Requirements 8.3**

  - [ ]* 12.3 Write property test for delete entity removes from array — supplier (Property 14)
    - **Property 14: Delete entity removes from array (supplier)**
    - **Validates: Requirements 8.4**

  - [x] 12.4 Implement `renderUsers()`, `addUser(username, password, role)`, `deleteUser(username)`
    - Render users list with username and role
    - Add User modal with Username, Password, Role fields
    - `deleteUser`: guard against deleting last Admin; show error toast if attempted
    - _Requirements: 9.1, 9.2, 9.3, 9.4, 9.5_

  - [ ]* 12.5 Write property test for add entity round trip — user (Property 12)
    - **Property 12: Add entity round trip (user)**
    - **Validates: Requirements 9.3**

  - [ ]* 12.6 Write property test for delete entity removes from array — user including last-admin guard (Property 14)
    - **Property 14: Delete entity removes from array (user) + last-admin guard**
    - **Validates: Requirements 9.4, 9.5**

- [x] 13. Implement Modal and Toast helpers
  - [x] 13.1 Implement `openModal(title, bodyHTML, onSubmit)` and `closeModal()`
    - Show `#modal-overlay`, inject title and body HTML, wire submit to `onSubmit` callback, wire cancel/close to `closeModal`
    - _Requirements: 4.3, 8.2, 9.2_

  - [x] 13.2 Implement `showToast(message, type)`
    - Create toast div with green (success) or red (error) styling, append to `#toast-container`, auto-remove after 3000ms
    - _Requirements: 10.1, 10.2_

- [x] 14. UI Polish and layout
  - Apply Tailwind CSS classes for sidebar layout (left sidebar + main content), card shadows, hover effects on buttons and table rows
  - Add footer with "© 2026 SuperMarket Inventory System - St. Paul's University" inside `#app-shell`
  - Ensure green accent buttons and white background consistent with Kenyan supermarket brand aesthetic
  - Verify sidebar nav items are role-filtered correctly after `applyRBAC()` runs
  - _Requirements: 10.3, 10.4, 10.6, 10.7_

- [x] 15. Final checkpoint — Ensure all tests pass
  - Ensure all tests pass, ask the user if questions arise.

## Notes

- Tasks marked with `*` are optional and can be skipped for a faster MVP
- Property tests use **fast-check** with `fc.assert(fc.property(...), { numRuns: 100 })`
- Each property test must include a comment: `// Feature: supermarket-inventory, Property {N}: {property_text}`
- Pure logic functions (computeStats, filterProducts, recordSale, etc.) must be defined as standalone JS functions so they can be imported into `__tests__/` test files
- Test files live in `__tests__/unit/` and `__tests__/property/` alongside the HTML deliverable
