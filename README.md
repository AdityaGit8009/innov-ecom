<div align="center">

# 🛍️ Innov Ecom
### PHP & MySQL E-Commerce Web Application

**An e-commerce and business website with a product catalog, shopping workflows, account management, order processing, and administration modules.**

[![PHP](https://img.shields.io/badge/PHP-Core%20PHP-777BB4?logo=php&logoColor=white)](https://www.php.net/)
[![MySQL](https://img.shields.io/badge/Database-MySQL-4479A1?logo=mysql&logoColor=white)](https://www.mysql.com/)
[![JavaScript](https://img.shields.io/badge/JavaScript-Frontend-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![GitHub](https://img.shields.io/badge/Source-GitHub-181717?logo=github)](https://github.com/AdityaGit8009/innov-ecom)

[**Explore Source Code**](https://github.com/AdityaGit8009/innov-ecom) · [**Report an Issue**](https://github.com/AdityaGit8009/innov-ecom/issues) · [**Developer**](https://github.com/AdityaGit8009)

</div>

---

## 📖 Overview

**Innov Ecom** is a PHP-based e-commerce web project that combines customer-facing shopping pages with administrative and business-oriented sections. The repository contains dedicated pages and handlers for product discovery, carts, wishlists, user accounts, order placement, payment initiation, shipping estimates, invoices, and order history.

The site also contains company, service, training, and project-related pages, making it more than a standalone product storefront.

> **Project status:** This README documents modules and entry points observed in the source repository. The presence of a file or integration does not guarantee that the full flow has been tested end-to-end or is production-ready.

## ✨ Key Modules

| Area | Repository entry points / capabilities |
| --- | --- |
| 🛒 Shopping | Product listing (`products.php`), product details (`product.php`), cart (`cart.php`), cart updates and removal |
| ❤️ Discovery | Wishlist, product comparison, recently viewed products, stock checks |
| 👤 Accounts | Registration, login, logout, user profile, address management |
| 📦 Orders | Checkout, order placement, order history, order details, cancellation, and tracking |
| 💳 Payments | Razorpay order-creation integration entry point (`razorpay_create_order.php`) |
| 🏷️ Discounts | Coupon application and coupon removal handlers |
| 🚚 Delivery | Delivery quote API endpoint (`api_delivery_quote.php`) |
| 🧾 Documents | Invoice page (`invoice.php`) |
| ⭐ Reviews | Review submission and review reaction handlers |
| 🧑‍💼 Administration | Dedicated `admin/` directory |
| 🏢 Business content | About, services, technology, training, projects, and contact pages |

### Follow an order through the source

| Step | What happens | Source |
| --- | --- | --- |
| Cart | A customer can add both products and projects. Each cart row's `item_type` determines where its price and title come from. | [Cart](cart.php) |
| Checkout | The signed-in customer selects an address and a payment method. Checkout saves both selections in the session and opens the order review page. | [Checkout](checkout.php) |
| Order review | Cash on delivery submits directly to the order handler. Online payment first requests a Razorpay order and opens Razorpay Checkout. | [Order review](place_order.php) · [Razorpay order creation](razorpay_create_order.php) |
| Confirmation and history | Both paths submit to the same handler. Customers can open order details and invoices from their order history. | [Order handler](place_order_action.php) · [Order history](orders.php) |

## 🧰 Technology Stack

| Layer | Technology |
| --- | --- |
| Server-side | Core PHP |
| Database access | PHP MySQLi |
| Database | MySQL via MySQLi. The bundled export uses `utf8mb4_0900_ai_ci` and `utf8mb4_unicode_ci`. |
| Frontend | HTML, CSS, JavaScript |
| Dynamic requests | PHP AJAX endpoints |
| Payment integration | Razorpay-related server endpoint |
| Web server | Apache with PHP (recommended for local setup) |

> Versions and any external JavaScript/CSS dependencies should be checked against your local/server environment. This repository is not a Laravel project.

## 📁 Project Structure

```text
innov-ecom/
├── AJAX/                     # AJAX request handlers
├── admin/                    # Administrative pages and workflows
├── assets/                   # Frontend assets: styles, scripts, images
├── config/                   # Database/application configuration
│   └── db.php                # MySQLi connection bootstrap
├── database/                 # Database-related resources
├── includes/                 # Reusable PHP components/helpers
├── uploads/                  # Uploaded files
├── index.php                 # Home page
├── header.php                # Shared header
├── footer.php                # Shared footer
├── products.php              # Product listing
├── product.php               # Product detail
├── cart.php                  # Shopping cart
├── wishlist.php              # Wishlist
├── compare.php               # Product comparison
├── checkout.php              # Checkout page
├── place_order.php           # Order placement entry point
├── orders.php                # Order listing
├── track_order.php           # Order tracking
├── invoice.php               # Invoice page
├── login.php                 # Login page
├── register.php              # Registration page
├── user_profile.php          # Customer profile
├── manage-addresses.php     # Address management
├── apply_coupon.php         # Apply discounts
├── api_delivery_quote.php   # Delivery quote endpoint
├── razorpay_create_order.php # Razorpay order endpoint
└── ...                       # Additional business and support pages
```

The tree is selective, highlighting principal modules rather than every file.

## 🚀 Getting Started

### Prerequisites

- PHP with MySQLi and Apache (for example, through **XAMPP** on Windows)
- A local MySQL-compatible server that supports the export's collations
- A web browser
- Git (optional, for cloning)

### 1. Clone the repository

```bash
git clone https://github.com/AdityaGit8009/innov-ecom.git
```

### 2. Move it into your web server document root

**Windows / XAMPP example:**

```text
C:\xampp\htdocs\innov-ecom\
```

**Linux / Apache example:**

```text
/var/www/html/innov-ecom/
```

Copy or clone the project there and configure appropriate file ownership/permissions. Never grant the entire project world-writable permissions.

### 3. Create a local database

Use phpMyAdmin or the MySQL CLI to create a disposable development database.

```sql
CREATE DATABASE spiinnovation_dev
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;
```

The base export is `database/spiinnovation (3).sql`. It includes `DROP TABLE` statements and stored rows. For a clean development setup, load the table definitions into the new database and use synthetic customer and order data.

The export predates the shared cart for products and projects. Checkout reads `cart.item_type` and `projects.price`. Apply the missing column definitions from the project/cart update to your local schema before testing checkout. A separate update defines refund and SEO fields. [Project and cart schema changes](z_update_db.php) · [Refund and SEO schema changes](z_update_db_advanced.php)

### 4. Set up the database connection

Copy `config/config.local.example.php` to `config/config.local.php` and fill in the credentials for your local database account. Set `db_name` to `spiinnovation_dev` if you used the name above. Keep the copy out of Git. [Local configuration example](config/config.local.example.php)

When the local file is absent, the connection reads `DB_HOST`, `DB_USER`, `DB_PASS`, and `DB_NAME` from the PHP process environment. The default database name is `spiinnovation`. [Connection bootstrap](config/db.php)

### 5. Start the local server

Start **Apache** and **MySQL** from the XAMPP Control Panel. Open:

```text
http://localhost/innov-ecom/
```

If the application reports a database connection error, recheck the database service, credentials, and imported schema. Additional payment, email, and integration settings may be required for their respective features.

To check the three checkout scripts offline, run these commands from the repository root. PHP parses each file without opening a database connection or submitting an order.

```sh
php -l checkout.php
php -l place_order.php
php -l place_order_action.php
```

## 💳 Payment Integration

The online path uses PHP's cURL extension to create a Razorpay order and saves its ID in the session. When Razorpay Checkout returns, the order handler checks the order ID against the session and verifies the payment signature. Use Razorpay test-mode credentials when exercising this flow locally. [Create a Razorpay order](razorpay_create_order.php) · [Verify the payment response](place_order_action.php)

## 🔐 Security & Deployment Checklist

Before deploying publicly, review and address the following:

- [ ] Keep database credentials, payment keys, mail credentials, and application secrets out of the public repository.
- [ ] Review authentication, authorization, and administrator access for every sensitive route.
- [ ] Use prepared statements for all database queries and escape output appropriately.
- [ ] Apply CSRF protection to state-changing requests and validate all server inputs.
- [ ] Validate uploaded file types, sizes, storage location, and execution permissions.
- [ ] Verify payment signatures/server-side settlement before recording completed payments.
- [ ] Review coupon, price, stock, order, and shipping calculations on the server.
- [ ] Remove or restrict test, debug, database-update, and maintenance scripts before publishing.
- [ ] Enforce HTTPS and secure session cookie settings.
- [ ] Prevent directory listings and protect configuration and database backup files.
- [ ] Check the privacy implications of any committed content in `uploads/` or database exports.
- [ ] Conduct end-to-end testing of registration, checkout, cancellation, returns, and refunds.

### Deployment notes

For Apache deployment, point the site document root at the intended PHP application directory, enable PHP and the required PHP extensions, and configure your database environment securely. Review the public accessibility of paths including `config/`, `database/`, and `uploads/`.

Before publishing `sitemap.xml`, replace the example domain with the public HTTPS origin of the storefront. Then add that public sitemap URL to `robots.txt`.

## 🧪 Suggested Test Scenarios

| Test area | Scenarios |
| --- | --- |
| Accounts | Valid/invalid login, registration validation, session expiry |
| Catalog | Product listings, details, out-of-stock behavior |
| Cart | Add, update quantity, remove, pricing consistency |
| Checkout | Address selection, invalid/empty cart, delivery charges |
| Promotions | Invalid/expired coupons, usage restrictions |
| Payment | Failed, cancelled, duplicate and successful test payments |
| Orders | Order creation, history, cancellation, invoice and tracking |
| Administration | Permission boundaries and protected management actions |

## 🛣️ Improvement Roadmap

These are **suggestions**, not statements that the features are already implemented:

- [ ] Add automated PHP tests and CI checks.
- [ ] Add a schema-only development export and synthetic example records.
- [ ] Add screenshots of the storefront, cart, checkout, and admin dashboard.
- [ ] Formalize API endpoint documentation and response formats.
- [ ] Audit and strengthen security before public production use.
- [ ] Add reproducible Docker-based local development.

## 👨‍💻 Developer

**Aditya Pratap Vishwakarma**

- **GitHub:** [@AdityaGit8009](https://github.com/AdityaGit8009)
- **LinkedIn:** [linkedin.com/in/vish-aditya](https://www.linkedin.com/in/vish-aditya/)
- **Email:** [adityapratap7391@gmail.com](mailto:adityapratap7391@gmail.com)

## 🤝 Contributions

Issues and improvement suggestions are welcome. For substantial changes, please open an issue to discuss the proposed work first.

## 📄 License

No license is assumed by this README. Check the repository for an explicit `LICENSE` file before reusing or redistributing the code.

---

<div align="center">

**Built with PHP, MySQL, and a focus on practical e-commerce workflows.**

⭐ If you find the repository useful, consider starring it.

</div>

## Cart pricing browser demo

[Open the live demo](https://adityagit-innov-ecom-cart-pricing.vercel.app)

Run `php tools/build-pricing-demo.php > pricing-demo.html` from the repository root in a UTF-8 shell, then open the generated HTML. The build calls the existing `ecom_cart_totals` helper for the sample cart. The preview shows fictional item totals and sample delivery charges.

The complete storefront requires PHP configuration, MySQL, and the application’s private runtime configuration. Configure payments separately through the supported gateway.
