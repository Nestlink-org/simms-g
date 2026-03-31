# Requirements Document

## Introduction

A fully functional, single-file HTML frontend prototype for a Supermarket Inventory Management System
targeting Kenyan supermarkets (e.g., Naivas, Quickmart, Cleanshelf). The system runs entirely in the
browser with no backend or database — all data lives in JavaScript arrays/objects in memory. It must
look professional enough to impress a university lecturer, with role-based access control, real-time
stock alerts, expiry tracking, and Chart.js visualizations.

## Glossary

- **System**: The supermarket_inventory.html single-page application
- **User**: A person who logs into the System with a username and password
- **Manager**: A User role with full product and supplier management access
- **Staff**: A User role with read-only product access and stock transaction recording
- **Admin**: A User role with all Manager permissions plus user management
- **Product**: An inventory item with SKU, name, category, price, stock quantity, reorder level, and optional expiry date
- **SKU**: Stock Keeping Unit — a unique alphanumeric identifier for a Product
- **Category**: A grouping label for Products (Beverages, Food Staples, Dairy, Snacks, Household, Personal Care)
- **Low_Stock_Alert**: A condition where a Product's current stock is less than or equal to its reorder level
- **Expiry_Alert**: A condition where a Product's expiry date is within 7 days of the current date
- **Stock_Transaction**: A record of a stock change event (sale or restock) with timestamp, product, quantity, and type
- **Purchase_Order**: A simulated order document generated for low-stock Products
- **Supplier**: An entity that supplies Products, stored with name, contact, and category
- **Toast**: A temporary on-screen notification that disappears after 3 seconds
- **Dashboard**: The main landing view after login showing summary statistics and alerts
- **SPA**: Single Page Application — all views rendered via JavaScript show/hide, no page reloads

## Requirements

### Requirement 1: Authentication

**User Story:** As a User, I want to log in with a username and password, so that I can access the System with my assigned role.

#### Acceptance Criteria

1. THE System SHALL display a centered login card with username and password fields before granting access to any other view.
2. WHEN a User submits valid credentials, THE System SHALL store the authenticated User's role in a JavaScript variable and navigate to the Dashboard.
3. IF a User submits an invalid username or password, THEN THE System SHALL display an inline error message without reloading the page.
4. WHEN a User clicks Logout, THE System SHALL clear the session variable and return to the login view.
5. THE System SHALL support exactly three hardcoded credential pairs: manager/123 (Manager), staff/123 (Staff), admin/123 (Admin).

---

### Requirement 2: Role-Based Access Control

**User Story:** As an Admin, I want role-based menu visibility, so that Staff cannot access management functions they are not authorized to use.

#### Acceptance Criteria

1. WHILE a Staff User is authenticated, THE System SHALL hide the Add, Edit, and Delete controls on the Products page.
2. WHILE a Staff User is authenticated, THE System SHALL hide the Suppliers menu item from the sidebar.
3. WHILE a Staff User is authenticated, THE System SHALL hide the Users menu item from the sidebar.
4. WHILE a Manager User is authenticated, THE System SHALL hide the Users menu item from the sidebar.
5. WHEN an unauthenticated request is made to any protected view, THE System SHALL redirect the User to the login view.

---

### Requirement 3: Dashboard

**User Story:** As a Manager, I want a dashboard with key metrics, so that I can quickly assess the state of inventory.

#### Acceptance Criteria

1. THE Dashboard SHALL display four stat cards: Total Products count, Low Stock count, Expiring Soon count, and Total Stock Value in KES.
2. WHEN any Product's stock or price changes, THE Dashboard SHALL recalculate and re-render all four stat card values immediately.
3. THE Dashboard SHALL display a list of all Products currently in Low_Stock_Alert state.
4. THE Dashboard SHALL display a list of all Products currently in Expiry_Alert state.
5. THE Dashboard SHALL display a Chart.js bar chart showing the top 5 Products by stock value (price × quantity).
6. THE Dashboard SHALL display a recent activity feed showing the last 10 Stock_Transactions.

---

### Requirement 4: Product Management

**User Story:** As a Manager, I want to add, edit, and delete products, so that the product catalogue stays accurate.

#### Acceptance Criteria

1. THE Products page SHALL display all Products in a searchable table with columns: SKU, Name, Category, Price (KES), Stock, Reorder Level, Status.
2. WHEN a User types in the search field, THE System SHALL filter the Products table in real time to show only rows where the name or SKU contains the search string.
3. WHEN a Manager or Admin clicks Add Product, THE System SHALL display a modal form with fields: SKU, Name, Category, Price, Stock Quantity, Reorder Level, Has Expiry (checkbox), Expiry Date.
4. WHEN a Manager or Admin submits a valid Add Product form, THE System SHALL append the new Product to the products array and re-render the table.
5. WHEN a Manager or Admin clicks Edit on a Product row, THE System SHALL populate the modal form with that Product's current values for editing.
6. WHEN a Manager or Admin submits a valid Edit Product form, THE System SHALL update the Product in the products array and re-render the table.
7. WHEN a Manager or Admin clicks Delete on a Product row, THE System SHALL display a confirmation dialog before removing the Product from the products array.
8. IF a submitted Product form contains an empty SKU or Name field, THEN THE System SHALL display a validation error and prevent submission.

---

### Requirement 5: Stock Management

**User Story:** As a Staff member, I want to record sales and stock receipts, so that inventory levels stay current.

#### Acceptance Criteria

1. THE Stock Management page SHALL provide a Record Sale section with a Product selector, quantity input, and Submit button.
2. WHEN a User submits a valid sale, THE System SHALL decrease the selected Product's stock by the entered quantity and append a Stock_Transaction of type "sale".
3. THE Stock Management page SHALL provide a Receive Stock section with a Product selector, quantity input, and Submit button.
4. WHEN a User submits a valid restock, THE System SHALL increase the selected Product's stock by the entered quantity and append a Stock_Transaction of type "restock".
5. IF a sale quantity exceeds the current stock of the selected Product, THEN THE System SHALL display a Toast error and prevent the transaction.
6. IF a quantity input is zero or negative, THEN THE System SHALL display a Toast error and prevent the transaction.
7. WHEN a Stock_Transaction is successfully recorded, THE System SHALL display a success Toast notification.

---

### Requirement 6: Low Stock Alerts

**User Story:** As a Manager, I want a dedicated low stock alerts page, so that I can take action before items run out.

#### Acceptance Criteria

1. THE Low Stock Alerts page SHALL list all Products where current stock is less than or equal to the reorder level.
2. THE Low Stock Alerts page SHALL display each alert with the Product name, SKU, current stock, and reorder level.
3. WHEN a Manager or Admin clicks "Create Purchase Order" for a Product, THE System SHALL display a Toast confirming the simulated order was created.

---

### Requirement 7: Reports

**User Story:** As a Manager, I want tabbed reports, so that I can review stock status, expiry dates, and transaction history.

#### Acceptance Criteria

1. THE Reports page SHALL contain three tabs: Stock Report, Expiry Report, and Transaction History.
2. WHEN the Stock Report tab is active, THE System SHALL display all Products with their current stock levels and stock values.
3. WHEN the Expiry Report tab is active, THE System SHALL display only Products that have an expiry date, sorted by expiry date ascending.
4. WHEN the Transaction History tab is active, THE System SHALL display all Stock_Transactions in reverse chronological order.
5. WHEN a User clicks an Export button on any report tab, THE System SHALL display a Toast indicating the export was simulated successfully.

---

### Requirement 8: Supplier Management

**User Story:** As a Manager, I want to manage suppliers, so that I can track which suppliers provide which products.

#### Acceptance Criteria

1. THE Suppliers page SHALL display all Suppliers in a table with columns: Name, Contact, Category, Actions.
2. WHEN a Manager or Admin clicks Add Supplier, THE System SHALL display a modal form with fields: Name, Contact, Category.
3. WHEN a Manager or Admin submits a valid Add Supplier form, THE System SHALL append the new Supplier to the suppliers array and re-render the table.
4. WHEN a Manager or Admin clicks Delete on a Supplier row, THE System SHALL display a confirmation dialog before removing the Supplier.

---

### Requirement 9: User Management

**User Story:** As an Admin, I want to manage system users, so that I can control who has access to the System.

#### Acceptance Criteria

1. THE Users page SHALL display all Users in a list with their username and role.
2. WHEN an Admin clicks Add User, THE System SHALL display a modal form with fields: Username, Password, Role.
3. WHEN an Admin submits a valid Add User form, THE System SHALL append the new User to the users array and re-render the list.
4. WHEN an Admin clicks Delete on a User, THE System SHALL display a confirmation dialog before removing the User.
5. IF an Admin attempts to delete the last Admin User, THEN THE System SHALL display a Toast error and prevent the deletion.

---

### Requirement 10: Notifications and UI Polish

**User Story:** As a User, I want clear feedback on my actions, so that I know whether operations succeeded or failed.

#### Acceptance Criteria

1. WHEN any create, update, or delete operation succeeds, THE System SHALL display a green success Toast for 3 seconds.
2. WHEN any operation fails validation, THE System SHALL display a red error Toast for 3 seconds.
3. THE System SHALL apply hover effects to all interactive buttons and table rows.
4. THE System SHALL display a footer with the text "© 2026 SuperMarket Inventory System - St. Paul's University" on all authenticated views.
5. THE System SHALL use Tailwind CSS (CDN), Font Awesome (CDN), Chart.js (CDN), and Google Fonts (Inter or Poppins) loaded from CDN links.
6. THE System SHALL use a white background with green accent buttons and subtle card shadows consistent with a Kenyan supermarket brand aesthetic.
7. THE System SHALL be fully responsive with a sidebar navigation on the left and main content area on the right for desktop viewports.
