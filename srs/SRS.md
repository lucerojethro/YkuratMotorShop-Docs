# Software Requirements Specification (SRS)

**Project:** YkuratMotorShop – Point of Sale and Inventory System
**Version:** 1.0
**Date:** December 9, 2026
**Track:** A (Real-World Client)
**Source repo:** YkuratMotorShop-App
**Docs repo:** YkuratMotorShop-Docs

| Role | Name |
|---|---|
| Project Lead | Jomar Steve Rendon |
| Frontend / UI Developer | Josh Bowenn Tugahan |
| QA / Documentation Specialist | James Jethro Lucero |
| Client | Jerz Layson, Ykurat Motorparts, S.B. Cabahug, Mandaue, Cebu |

---

## 1. Introduction

### 1.1 Purpose
This document describes the requirements of YkuratMotorShop, a Windows desktop application that digitizes the daily sales and inventory work of Ykurat Motorparts, a motorcycle parts and accessories shop.

### 1.2 Scope
The system replaces the shop's manual workflow, in which sales are written by hand and stock is counted and tracked on paper. It lets staff log in, sell products at a point of sale, print receipts, and maintain the product and customer records. Stock levels update automatically after each sale.

### 1.3 Definitions
| Term | Meaning |
|---|---|
| POS | Point of Sale, the screen used to ring up a sale |
| SKU | Stock keeping unit, the unique code of a product |
| CRUD | Create, read, update, delete |
| SQLite | The embedded database engine used by the system |

### 1.4 References
- Final Project Guidelines & Requirements: Windows Forms Application (.NET C#)
- Client interview notes and sign-off (see `/client-agreements`)

---

## 2. Overall Description

### 2.1 Problem statement
The shop records sales and stock by hand. This causes slow checkouts, arithmetic mistakes, unknown stock levels, and no easy way to review daily sales or find customer history.

### 2.2 Product perspective
A standalone, offline Windows Forms application. It stores its data in a local SQLite database file and needs no server, internet connection or separate database installation.

### 2.3 User classes
| User | Description | Permissions |
|---|---|---|
| Admin | Shop owner or manager | All features, including product and customer maintenance |
| Cashier | Counter staff | Login, Point of Sale and customer records; no administrative functions |

### 2.4 Operating environment
- Windows 10 or Windows 11, 64-bit
- No other software required (the installer includes the .NET runtime and the database engine)
- About 130 MB of free disk space

### 2.5 Constraints
- Built with C# on .NET, Windows Forms
- Single-click installer (Inno Setup) that also sets up the database automatically
- Source code and installer published on GitHub (the installer under Releases)

### 2.6 Assumptions
- One shop PC is used at a time (single-user database file)
- Prices are in Philippine pesos (PHP)

---

## 3. Functional Requirements

### 3.1 Installation and database setup
| ID | Requirement |
|---|---|
| FR-01 | The installer shall install the application and create the database automatically, with no manual database setup. |
| FR-02 | On first start, if the database is missing, the system shall create all tables and the default data. |
| FR-03 | The database file shall be stored in the user's local application data folder. |

### 3.2 Authentication
| ID | Requirement |
|---|---|
| FR-04 | The system shall show a landing page, then a login page. |
| FR-05 | A user shall log in with a username and password. Passwords are stored as SHA-256 hashes, never in plain text. |
| FR-06 | Inactive accounts shall not be able to log in. |
| FR-07 | The system shall show a generic error ("Invalid username or password.") for a failed login. |
| FR-08 | The system shall remember the logged-in user's name and role for the session (receipts, sales records). |

### 3.3 Dashboard
| ID | Requirement |
|---|---|
| FR-09 | After login, the system shall show a main dashboard with navigation to POS, Products and Customers. |
| FR-10 | The dashboard shall show the name and role of the logged-in user. |

### 3.4 Point of Sale
| ID | Requirement |
|---|---|
| FR-11 | The user shall search products by SKU, name or brand and filter them by category. |
| FR-12 | The user shall add a product to the cart by double-click or the "Add to Cart" button, with a quantity. |
| FR-13 | The system shall refuse to add more quantity than the stock on hand and shall warn when an item is out of stock. |
| FR-14 | The user shall remove one item from the cart or clear the whole cart. |
| FR-15 | The user shall select a customer or "Walk-In Customer". |
| FR-16 | The system shall calculate the subtotal, apply a peso discount, and show the total due. |
| FR-17 | The user shall choose a payment method: Cash, GCash or Card. |
| FR-18 | The system shall require an amount paid that covers the total and shall compute the change. |
| FR-19 | On "Complete Sale", the system shall save the sale and its items and reduce each product's stock in **one transaction**. If any step fails, nothing shall be saved. |
| FR-20 | The system shall show a receipt with receipt number, date, cashier, customer, items, totals, payment and change, and allow printing it. |

### 3.5 Product management
| ID | Requirement |
|---|---|
| FR-21 | The user shall add, view, edit and search products (SKU, name, category, brand, cost price, selling price, stock quantity, reorder level). |
| FR-22 | SKUs shall be unique; a duplicate SKU shall show a clear message. |
| FR-23 | Deleting a product shall be a soft delete, so past sales keep their product information. |
| FR-24 | Prices and quantities shall be validated (numbers, zero or more). |

### 3.6 Customer management
| ID | Requirement |
|---|---|
| FR-25 | The user shall add, view, edit, search and delete customers (name, contact number, address, motorcycle model, plate number). |
| FR-26 | A customer that already has sales shall not be deletable, and a clear message shall explain why. |

### 3.7 Inventory and reports (planned for a later version)
The database already contains the tables and views for these features. Their screens are not part of version 1.0.

| ID | Requirement |
|---|---|
| FR-27 | The system shall record stock received from suppliers (Stock-In) and increase product stock. |
| FR-28 | The system shall maintain a supplier list. |
| FR-29 | The system shall provide a low-stock report (stock at or below reorder level). |
| FR-30 | The system shall provide a daily sales report (number of transactions and total sales per day). |

---

## 4. Non-Functional Requirements

| ID | Category | Requirement |
|---|---|---|
| NFR-01 | Usability | A new cashier shall be able to complete a sale after a short orientation (about 10 minutes). |
| NFR-02 | Performance | Searching products and completing a sale shall respond in under 2 seconds on a typical office PC. |
| NFR-03 | Reliability | Sales shall be saved atomically (all or nothing); no negative stock shall be possible. |
| NFR-04 | Data integrity | The database shall enforce foreign keys and value checks (for example, non-negative prices and positive quantities). |
| NFR-05 | Security | Passwords shall be hashed; the default passwords shall be changed before real use. |
| NFR-06 | Portability | The installer shall work on a clean Windows 10/11 PC with no preinstalled software. |
| NFR-07 | Offline | The system shall work with no internet connection. |
| NFR-08 | Maintainability | All database access shall go through one helper class. |

---

## 5. Data Requirements

The SQLite database contains these tables:

| Table | Purpose |
|---|---|
| Users | Staff accounts, password hash, role (Admin or Cashier), active flag |
| Categories | Product categories |
| Suppliers | Suppliers of parts |
| Products | Product catalog, prices, stock quantity, reorder level, active flag |
| Customers | Customer and motorcycle details |
| Sales | One row per sale (date, customer, cashier, discount, total, paid, change, payment method) |
| SaleItems | The items of each sale (product, quantity, unit price at the time of sale, line total) |
| StockIn | Stock received from suppliers |

Views: `vw_LowStock` and `vw_DailySales`.

The entity relationship diagram is in `erd/YkuratMotorShop-ERD.png`.

---

## 6. Use Cases (summary)

| ID | Use case | Actor | Main flow |
|---|---|---|---|
| UC-01 | Log in | Admin, Cashier | Enter username and password → system checks the hash → dashboard opens |
| UC-02 | Make a sale | Cashier, Admin | Search product → add to cart → choose customer → enter discount and payment → complete sale → print receipt |
| UC-03 | Manage products | Admin | Open Products → add, edit or remove a product |
| UC-04 | Manage customers | Admin, Cashier | Open Customers → add, edit or delete a customer |
| UC-05 | Install the system | Shop staff | Run the setup file → follow the wizard → database is created → open the app |

---

## 7. Acceptance Criteria

1. Running the installer on a clean Windows PC installs the app and creates `YkuratMotorShop.db` before the app is first opened.
2. `admin` / `admin123` logs in; a wrong password is rejected.
3. A sale with two products reduces both stock quantities by the sold amounts and shows a receipt.
4. A sale that exceeds the stock on hand is refused.
5. A customer with sales cannot be deleted.
6. A duplicate SKU cannot be added.

---

## 8. Client Sign-Off (Track A)

| Item | Detail |
|---|---|
| Client / business | Ykurat Motorparts |
| Contact person | Jerz Layson, Owner |
| Address | S.B. Cabahug, Mandaue, Cebu |
| Date of requirements interview | ____________________ |
| Client approval of this SRS (signature and date) | ____________________ |

Attach scans or photos of the client's notes and sign-off in `/client-agreements`.
