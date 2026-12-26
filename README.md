# Inventory Management System

A web application to manage products, stock, suppliers, customers, purchases and sales, with Admin and Staff logins.

## Features
- Session-based login with BCrypt passwords and CSRF protection
- Role-based access (Admin, Staff)
- Dashboard: product count, total sales and purchases, low-stock alerts
- Product, category, supplier and customer management
- Purchases increase stock and sales decrease it, in a single transaction
- Product search and filtering by name, SKU, category and low stock
- Sales and purchase reports by date range

| Action | Admin | Staff |
|---|---|---|
| View dashboard and records | Yes | Yes |
| Record sales and purchases, add or edit customers | Yes | Yes |
| Add or edit products, categories, suppliers | Yes | No |
| Delete records, view reports | Yes | No |

## Technologies
Java 17, Spring Boot 3.5, Spring Security, Spring Data JPA (Hibernate), Maven, MySQL 8, HTML5, CSS3, JavaScript, Bootstrap 5.

## Setup
You need JDK 17, Maven 3.6.3 or newer, MySQL 8 and an internet connection (for Maven downloads and Bootstrap).

1. Create the tables and, optionally, the sample data (run the sample data only once):
   ```bash
   mysql -u root -p < database/schema.sql
   mysql -u root -p < database/sample-data.sql
   ```
   In MySQL Workbench, open and run the two files in the same order.
2. Set environment variables with your own values.

   Linux or macOS:
   ```bash
   export DB_PASSWORD='your-mysql-password'
   export ADMIN_PASSWORD='choose-an-admin-password'
   export STAFF_PASSWORD='choose-a-staff-password'
   ```
   Windows PowerShell:
   ```powershell
   $env:DB_PASSWORD='your-mysql-password'
   $env:ADMIN_PASSWORD='choose-an-admin-password'
   $env:STAFF_PASSWORD='choose-a-staff-password'
   ```
   `DB_USERNAME` (default `root`) and `DB_URL` can also be set. In an IDE, add these to the run configuration.
3. Start the application from the same terminal:
   ```bash
   cd backend
   mvn spring-boot:run
   ```
4. Open http://localhost:8080 and sign in as `admin` or `staff`.

The two accounts are created on the first start. Changing the variables later does not change existing passwords; delete the rows in the `users` table and restart.

## REST API
| Method | Endpoint |
|---|---|
| GET | `/api/auth/csrf`, `/api/auth/me` |
| POST | `/api/auth/login`, `/api/auth/logout` |
| GET | `/api/dashboard` |
| GET, POST | `/api/products` (filters: `q`, `categoryId`, `lowStock`) |
| PUT, DELETE | `/api/products/{id}` |
| GET, POST | `/api/categories`, `/api/suppliers`, `/api/customers` |
| PUT, DELETE | `/api/categories/{id}`, `/api/suppliers/{id}`, `/api/customers/{id}` |
| GET, POST | `/api/purchases`, `/api/sales` |
| GET | `/api/reports/sales`, `/api/reports/purchases` (`from`, `to` as `yyyy-MM-dd`) |

## Project layout
```
backend/src/main/java/com/inventory/  config, controller, dto, entity, exception, repository, service
backend/src/main/resources/static/    HTML, CSS and JavaScript
database/                             schema and sample data
```

## Limitations
Each purchase or sale holds one product, and records cannot be edited or cancelled. Lists are not paginated.

## Upload to GitHub
Create an empty repository on GitHub (without a README), then run this inside the project folder:
```bash
git init
git add .
git commit -m "Add Inventory Management System"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repository>.git
git push -u origin main
```
Never commit passwords.
