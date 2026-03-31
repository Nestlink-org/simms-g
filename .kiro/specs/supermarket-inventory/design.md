# Design Document

## Overview

The Supermarket Inventory Management System is a single-file HTML5 SPA (`supermarket_inventory.html`) targeting Kenyan supermarkets. It runs entirely in the browser — no server, no database. All state lives in JavaScript arrays/objects in memory and is reset on page reload.

The application follows a classic SPA pattern: one HTML file, multiple "views" (div sections) toggled visible/hidden via JavaScript. CDN-loaded libraries (Tailwind CSS, Font Awesome, Chart.js, Google Fonts) provide styling, icons, and charting without any build step.

Design goals:
- Professional enough to impress a university lecturer
- Kenyan supermarket aesthetic (green/white, clean cards)
- Role-based UI that hides controls the current user cannot use
- Immediate feedback via toast notifications

---

## Architecture

The application is structured as a single HTML file with three logical layers:

```
supermarket_inventory.html
├── <head>          CDN links (Tailwind, Font Awesome, Chart.js, Google Fonts)
├── <body>
│   ├── #login-view         Login card (always visible until authenticated)
│   ├── #app-shell          Sidebar + main content (hidden until authenticated)
│   │   ├── #sidebar        Navigation links (role-filtered)
│   │   ├── #view-dashboard
│   │   ├── #view-products
│   │   ├── #view-stock
│   │   ├── #view-alerts
│   │   ├── #view-reports
│   │   ├── #view-suppliers
│   │   └── #view-users
│   ├── #modal-overlay      Shared modal backdrop
│   └── #toast-container    Fixed-position toast stack
└── <script>
    ├── State (data arrays + currentUser)
    ├── Auth functions
    ├── Navigation / RBAC
    ├── Dashboard renderer
    ├── Products CRUD
    ├── Stock management
    ├── Alerts page
    ├── Reports (3 tabs)
    ├── Suppliers CRUD
    ├── Users CRUD
    ├── Modal helpers
    └── Toast helpers
```

### Navigation Flow

```mermaid
flowchart TD
    A[Page Load] --> B[Login View]
    B -->|valid credentials| C[Store currentUser]
    C --> D[Show App Shell + Dashboard]
    D --> E{Sidebar click}
    E --> F[hideAllViews]
    F --> G[showView + renderView]
    D -->|Logout| H[Clear currentUser]
    H --> B
```

### RBAC Matrix

| Feature | Staff | Manager | Admin |
|---|---|---|---|
| Dashboard | ✓ | ✓ | ✓ |
| Products (read) | ✓ | ✓ | ✓ |
| Products (add/edit/delete) | ✗ | ✓ | ✓ |
| Stock Management | ✓ | ✓ | ✓ |
| Low Stock Alerts | ✓ | ✓ | ✓ |
| Reports | ✓ | ✓ | ✓ |
| Suppliers | ✗ | ✓ | ✓ |
| Users | ✗ | ✗ | ✓ |

---

## Components and Interfaces

### Auth Component

```
login(username, password) → boolean
  - Looks up users array
  - Sets currentUser = { username, role }
  - Calls showAppShell() on success
  - Calls showLoginError(msg) on failure

logout()
  - Sets currentUser = null
  - Hides app shell, shows login view
```

### Navigation / RBAC Component

```
showView(viewId)
  - Hides all #view-* divs
  - Shows #view-{viewId}
  - Calls render{ViewId}()

applyRBAC()
  - Runs after login
  - Hides/shows sidebar items based on currentUser.role
  - Hides/shows action buttons inside views
```

### Dashboard Component

```
renderDashboard()
  - computeStats() → { totalProducts, lowStockCount, expiringSoonCount, totalValue }
  - renderStatCards(stats)
  - renderLowStockList()
  - renderExpiryAlertList()
  - renderStockChart()   ← Chart.js bar chart, top 5 by value
  - renderActivityFeed() ← last 10 transactions
```

### Products Component

```
renderProducts(filter = '')
  - Filters products array by name/SKU containing filter string
  - Renders table rows; hides Add/Edit/Delete buttons for Staff

openAddProductModal()
openEditProductModal(productId)
  - Populates shared modal form

submitProductForm()
  - Validates SKU and Name non-empty
  - Appends or updates products array
  - Calls renderProducts() + renderDashboard()
  - Shows success toast

deleteProduct(productId)
  - confirm() dialog
  - Splices from products array
  - Re-renders
```

### Stock Management Component

```
recordSale(productId, quantity)
  - Validates quantity > 0
  - Validates quantity <= product.currentStock
  - Decrements stock
  - Appends transaction { type: 'sale' }
  - Shows toast

receiveStock(productId, quantity)
  - Validates quantity > 0
  - Increments stock
  - Appends transaction { type: 'restock' }
  - Shows toast
```

### Alerts Component

```
renderAlerts()
  - Filters products where currentStock <= reorderLevel
  - Renders list with name, SKU, currentStock, reorderLevel
  - "Create Purchase Order" button → success toast
```

### Reports Component

```
renderReports(activeTab = 'stock')
  - 'stock'   → table of all products with stock + value columns
  - 'expiry'  → products with hasExpiry=true, sorted by expiryDate ASC
  - 'history' → transactions sorted by timestamp DESC
  - Export button → toast "Export simulated"
```

### Suppliers Component

```
renderSuppliers()
addSupplier(name, contact, category)
deleteSupplier(supplierId)
```

### Users Component

```
renderUsers()
addUser(username, password, role)
deleteUser(username)
  - Guards: cannot delete last admin
```

### Modal Helper

```
openModal(title, bodyHTML, onSubmit)
closeModal()
```

### Toast Helper

```
showToast(message, type)   type: 'success' | 'error'
  - Creates div, appends to #toast-container
  - Auto-removes after 3000ms
```

---

## Data Models

### `currentUser`
```js
// null when logged out
currentUser = { username: 'manager', role: 'Manager' }
```

### `users` array
```js
[
  { username: 'manager', password: '123', role: 'Manager' },
  { username: 'staff',   password: '123', role: 'Staff'   },
  { username: 'admin',   password: '123', role: 'Admin'   }
]
```

### `products` array
```js
{
  id:           Number,   // auto-increment
  name:         String,   // e.g. "Unga Pembe Maize Flour 2kg"
  sku:          String,   // e.g. "UPM-001"
  category:     String,   // 'Beverages'|'Food Staples'|'Dairy'|'Snacks'|'Household'|'Personal Care'
  price:        Number,   // KES
  currentStock: Number,
  reorderLevel: Number,
  hasExpiry:    Boolean,
  expiryDate:   String    // ISO date string or '' if hasExpiry=false
}
```

Sample seed data (12 products, Kenyan context, some pre-set low/expiring):

| SKU | Name | Category | Price | Stock | Reorder | Expiry |
|---|---|---|---|---|---|---|
| UPM-001 | Unga Pembe Maize Flour 2kg | Food Staples | 180 | 5 | 10 | — |
| TUS-002 | Tusker Lager 500ml | Beverages | 220 | 3 | 15 | — |
| KCC-003 | KCC Fresh Milk 500ml | Dairy | 65 | 8 | 20 | +5 days |
| BRO-004 | Brookside Yoghurt 400g | Dairy | 120 | 2 | 10 | +3 days |
| INK-005 | Indomie Noodles Chicken | Snacks | 35 | 50 | 30 | +180 days |
| ARI-006 | Ariel Washing Powder 1kg | Household | 350 | 12 | 8 | — |
| COL-007 | Colgate Toothpaste 100ml | Personal Care | 145 | 7 | 10 | +365 days |
| DAZ-008 | Daz Detergent 500g | Household | 180 | 4 | 5 | — |
| KAP-009 | Kapa Oil 2L | Food Staples | 420 | 1 | 5 | — |
| MAZ-010 | Mazoe Orange Crush 2L | Beverages | 380 | 25 | 10 | +90 days |
| SAF-011 | Safaricom Airtime 100 | Personal Care | 100 | 0 | 5 | — |
| NAS-012 | Naivas Bread 400g | Food Staples | 55 | 6 | 15 | +2 days |

### `suppliers` array
```js
{
  id:       Number,
  name:     String,   // e.g. "Unga Group Ltd"
  contact:  String,   // phone or email
  category: String    // matches product category
}
```

### `transactions` array
```js
{
  id:          Number,
  productId:   Number,
  productName: String,
  type:        'sale' | 'restock',
  quantity:    Number,
  timestamp:   String,  // ISO datetime string
  user:        String   // currentUser.username at time of transaction
}
```

---

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system — essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Valid login sets correct role

*For any* (username, password) pair that exists in the users array, calling `login(username, password)` should set `currentUser.role` to exactly the role stored for that user in the array.

**Validates: Requirements 1.2**

---

### Property 2: Login/logout round trip

*For any* valid user, logging in and then logging out should result in `currentUser` being null and the login view being visible — identical to the initial unauthenticated state.

**Validates: Requirements 1.4**

---

### Property 3: Invalid credentials are rejected

*For any* (username, password) pair that does NOT exist in the users array, calling `login(username, password)` should return false, leave `currentUser` as null, and not navigate away from the login view.

**Validates: Requirements 1.3**

---

### Property 4: Role-based UI visibility

*For any* authenticated user, the set of visible sidebar items and action controls should be exactly the set permitted by their role — Staff sees no Suppliers/Users menu items and no product Add/Edit/Delete buttons; Manager sees no Users menu item; Admin sees everything.

**Validates: Requirements 2.1, 2.2, 2.3, 2.4**

---

### Property 5: Unauthenticated navigation redirects to login

*For any* view ID in the application, attempting to navigate to that view when `currentUser` is null should redirect to the login view rather than rendering the protected view.

**Validates: Requirements 2.5**

---

### Property 6: Stats computation correctness

*For any* products array, `computeStats()` should return:
- `totalProducts` equal to the length of the array
- `lowStockCount` equal to the count of products where `currentStock <= reorderLevel`
- `expiringSoonCount` equal to the count of products where `hasExpiry=true` and `expiryDate` is within 7 days of today
- `totalValue` equal to the sum of `price * currentStock` for all products

After any mutation to a product's stock or price, re-calling `computeStats()` should reflect the updated values.

**Validates: Requirements 3.1, 3.2**

---

### Property 7: Low stock filter correctness

*For any* products array, `getLowStockProducts()` should return exactly the subset of products where `currentStock <= reorderLevel` — no more, no fewer.

**Validates: Requirements 3.3, 6.1**

---

### Property 8: Expiry alert filter correctness

*For any* products array, `getExpiringProducts()` should return exactly the subset of products where `hasExpiry=true` and the `expiryDate` falls within 7 days from the current date.

**Validates: Requirements 3.4**

---

### Property 9: Top 5 chart data selection

*For any* products array, `getTop5ByValue()` should return at most 5 products, sorted in descending order by `price * currentStock`, and every returned product should have a higher or equal stock value than any product not in the result.

**Validates: Requirements 3.5**

---

### Property 10: Activity feed shows last 10 transactions

*For any* transactions array, `getRecentActivity()` should return the last min(10, length) transactions in reverse chronological order (most recent first).

**Validates: Requirements 3.6**

---

### Property 11: Product search filter

*For any* products array and any search string `q`, `filterProducts(products, q)` should return exactly the products where `name` or `sku` contains `q` as a case-insensitive substring. When `q` is empty, all products should be returned.

**Validates: Requirements 4.2**

---

### Property 12: Add entity round trip

*For any* valid product/supplier/user object, after calling the corresponding add function, the entity should be findable in its array by its unique identifier, and the array length should have increased by exactly 1.

**Validates: Requirements 4.4, 8.3, 9.3**

---

### Property 13: Edit product updates array in place

*For any* existing product and any valid set of updated field values, after calling `updateProduct(id, updates)`, the product at that id in the array should reflect all updated values, and the array length should remain unchanged.

**Validates: Requirements 4.6**

---

### Property 14: Delete entity removes from array

*For any* entity (product, supplier, or non-last-admin user), after calling the corresponding delete function, the entity should no longer be findable in its array, and the array length should have decreased by exactly 1.

Edge case — last admin guard: *For any* users array where exactly one Admin exists, attempting to delete that Admin should leave the array unchanged and signal an error.

**Validates: Requirements 4.7, 8.4, 9.4, 9.5**

---

### Property 15: Product form validation rejects empty SKU or Name

*For any* product form submission where `sku` is empty/whitespace or `name` is empty/whitespace, `validateProductForm(data)` should return false and the products array should remain unchanged.

**Validates: Requirements 4.8**

---

### Property 16: Stock transaction invariant

*For any* product and any valid sale quantity `q` (where `0 < q <= currentStock`), after `recordSale(productId, q)`, the product's `currentStock` should equal its previous value minus `q`, and a transaction `{ type: 'sale', quantity: q }` should be appended to the transactions array.

*For any* product and any valid restock quantity `q` (where `q > 0`), after `receiveStock(productId, q)`, the product's `currentStock` should equal its previous value plus `q`, and a transaction `{ type: 'restock', quantity: q }` should be appended.

Edge cases:
- Sale quantity > currentStock: stock unchanged, no transaction appended, error signalled
- Quantity <= 0: stock unchanged, no transaction appended, error signalled

**Validates: Requirements 5.2, 5.4, 5.5, 5.6**

---

### Property 17: Expiry report sorted ascending

*For any* products array, `getExpiryReport()` should return only products where `hasExpiry=true`, and the result should be sorted by `expiryDate` in ascending order (earliest expiry first).

**Validates: Requirements 7.3**

---

### Property 18: Transaction history sorted descending

*For any* transactions array, `getTransactionHistory()` should return all transactions sorted by `timestamp` in descending order (most recent first).

**Validates: Requirements 7.4**

---

### Property 19: Stock report contains all products with computed values

*For any* products array, `getStockReport()` should return all products, each augmented with a `stockValue` field equal to `price * currentStock`. No products should be omitted.

**Validates: Requirements 7.2**

---

### Property 20: Low stock alert display contains required fields

*For any* product in the low stock list, the rendered alert entry should contain the product's `name`, `sku`, `currentStock`, and `reorderLevel` values.

**Validates: Requirements 6.2**

---

## Error Handling

Since this is a browser-only SPA with no network calls, errors fall into two categories:

### Validation Errors (user input)
All validation errors are surfaced via red Toast notifications. The system never throws uncaught exceptions for user input errors.

| Scenario | Handling |
|---|---|
| Invalid login credentials | Inline error message below the login form |
| Empty SKU or Name on product form | Toast error, form stays open |
| Sale quantity > current stock | Toast error, transaction not recorded |
| Quantity <= 0 on any stock operation | Toast error, transaction not recorded |
| Deleting last Admin user | Toast error, deletion prevented |

### Runtime Errors (defensive coding)
- All array lookups by ID use `.find()` and guard against `undefined` before proceeding
- All DOM queries use null checks before calling methods
- Chart.js instance is destroyed before re-creating to prevent canvas reuse errors
- Date parsing for expiry comparisons uses `new Date()` with fallback to avoid `NaN` comparisons

### No Persistence Errors
Because all data is in-memory, there are no storage I/O errors to handle. Data is intentionally ephemeral — a page reload resets to seed data.

---

## Testing Strategy

### Dual Testing Approach

Both unit tests and property-based tests are required. They are complementary:
- Unit tests catch concrete bugs with specific known inputs
- Property tests verify general correctness across the full input space

### Unit Tests

Focus on:
- Specific examples demonstrating correct behavior (e.g., login with each of the 3 hardcoded users)
- Integration between components (e.g., recording a sale updates both the product stock and the transactions array)
- Edge cases and error conditions (e.g., sale quantity exactly equal to stock, sale quantity one over stock)

Avoid writing unit tests for every possible input — that's what property tests are for.

Suggested framework: **Jest** (or Vitest) with jsdom for DOM testing.

### Property-Based Tests

Framework: **fast-check** (JavaScript/TypeScript property-based testing library).

Each property test must:
- Run a minimum of **100 iterations**
- Be tagged with a comment referencing the design property
- Tag format: `// Feature: supermarket-inventory, Property {N}: {property_text}`

Property test mapping:

| Property | Test Description | fast-check Arbitraries |
|---|---|---|
| P1 | Valid login sets correct role | `fc.constantFrom(...users)` |
| P2 | Login/logout round trip | `fc.constantFrom(...users)` |
| P3 | Invalid credentials rejected | `fc.tuple(fc.string(), fc.string())` filtered to exclude valid pairs |
| P4 | Role-based UI visibility | `fc.constantFrom('Staff','Manager','Admin')` |
| P5 | Unauthenticated navigation redirects | `fc.constantFrom(...viewIds)` |
| P6 | Stats computation correctness | `fc.array(fc.record({...productShape}))` |
| P7 | Low stock filter correctness | `fc.array(fc.record({...productShape}))` |
| P8 | Expiry alert filter correctness | `fc.array(fc.record({...productShape}))` |
| P9 | Top 5 chart data selection | `fc.array(fc.record({...productShape}), {minLength: 0, maxLength: 20})` |
| P10 | Activity feed last 10 | `fc.array(fc.record({...txShape}))` |
| P11 | Product search filter | `fc.tuple(fc.array(...), fc.string())` |
| P12 | Add entity round trip | `fc.record({...productShape})` (and supplier/user variants) |
| P13 | Edit product updates in place | `fc.tuple(fc.record({...}), fc.record({...updates}))` |
| P14 | Delete entity removes from array | `fc.array(fc.record({...}), {minLength: 1})` |
| P15 | Form validation rejects empty fields | `fc.tuple(fc.constantFrom('','  ','\t'), fc.string())` |
| P16 | Stock transaction invariant | `fc.record({...productShape})` + `fc.nat()` for quantity |
| P17 | Expiry report sorted ascending | `fc.array(fc.record({...productShape}))` |
| P18 | Transaction history sorted descending | `fc.array(fc.record({...txShape}))` |
| P19 | Stock report contains all products | `fc.array(fc.record({...productShape}))` |
| P20 | Low stock alert display fields | `fc.record({...productShape})` filtered to low stock |

### Test File Structure

Since the deliverable is a single HTML file, the pure logic functions (computeStats, filterProducts, recordSale, etc.) should be extractable as plain JS functions that can be imported into a test file:

```
supermarket_inventory.html   ← deliverable
__tests__/
  unit/
    auth.test.js
    products.test.js
    stock.test.js
    reports.test.js
  property/
    auth.property.test.js
    products.property.test.js
    stock.property.test.js
    reports.property.test.js
```

Each property test file imports the pure logic functions and runs fast-check properties with `fc.assert(fc.property(...), { numRuns: 100 })`.
