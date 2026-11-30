# 🎁 Box Rewards — Customer Loyalty Rewards System

A secure and user-friendly **Customer Loyalty Rewards System** designed for factories that sell products in boxes.

Box Rewards allows customers to earn loyalty points by entering unique verification codes printed inside product boxes. Customers can collect points and redeem them for exciting rewards, while factory administrators can manage products, monitor customer activity, prevent fraud, and manage reward claims.

---

## ✨ Key Features

### 👤 Customer Features
- Customer registration and login.
- Secure password hashing.
- Redeem unique product box codes.
- Earn loyalty points for every valid purchase.
- View available points balance.
- Browse available rewards.
- Redeem points for rewards.
- View transaction and redemption history.
- Manage customer profile.
- Track reward claim status.
- Loyalty tiers: Bronze, Silver, Gold, and Platinum.

### 🛠️ Admin Features
- Admin dashboard with system statistics.
- Manage customers and customer accounts.
- Add, update, and manage products.
- Manage rewards and reward stock.
- Generate unique product verification codes.
- Download generated codes as CSV files.
- Void unused codes and batches.
- Inspect product code status.
- View customer points and transaction history.
- Manually adjust customer points.
- Approve, fulfil, or reject reward claims.
- Monitor suspicious activities.
- Block suspicious customer accounts.
- Reverse fraudulent point redemptions.

### 🔐 Security & Fraud Prevention
- Unique one-time product verification codes.
- HMAC-SHA256 hashing for stored product codes.
- Prevents duplicate code redemption.
- Account-based and IP-based lockout protection.
- Daily redemption limits.
- Atomic database operations to prevent duplicate point credits.
- Secure password hashing.
- Suspicious activity tracking.

---

## 🖥️ Technology Stack

| Technology | Purpose |
|---|---|
| PHP 8.1+ | Backend development |
| SQLite / MySQL | Database management |
| PDO | Secure database connectivity |
| HTML5 | Webpage structure |
| CSS3 | Styling and responsive design |
| JavaScript | Interactive functionality |

**Architecture:** Server-rendered PHP application with vanilla JavaScript enhancements.

**Dependencies:** No PHP framework or Composer packages required.

---

## 📂 Project Structure

```text
asignment-2/
│
├── bin/
│   ├── migrate.php
│   └── set_admin.php
│
├── database/
│   └── database.sql
│
├── public/
│   ├── index.php
│   ├── admin.php
│   ├── check.php
│   ├── app.js
│   ├── style.css
│   └── lib.php
│
├── src/
│   ├── bootstrap.php
│   ├── Db.php
│   ├── Env.php
│   ├── Loyalty.php
│   └── schema.sql
│
├── storage/
│
├── tests/
│   ├── run.php
│   └── e2e.sh
│
├── env
├── env.example
└── README.md
```

---

## ⚙️ Installation & Setup

### Requirements

- PHP 8.1 or newer.
- PDO PHP extension.
- PDO SQLite extension (for SQLite).
- PDO MySQL extension (for MySQL).
- VS Code or any code editor.

### Option 1: Run Using SQLite (Recommended)

SQLite does not require a separate database server.

**Step 1: Clone the repository**

```bash
git clone https://github.com/YOUR-USERNAME/customer-loyalty-rewards-system.git
```

**Step 2: Open the project folder**

```bash
cd customer-loyalty-rewards-system
```

**Step 3: Configure the environment**

The included `env` file is configured for SQLite.

Make sure it contains:

```env
APP_ENV=development
DB_DRIVER=sqlite
DB_PATH=storage/loyalty.sqlite
```

**Step 4: Check PHP and SQLite support**

```bash
php -v
php -m
```

Make sure `PDO` and `pdo_sqlite` are enabled.

**Step 5: Initialize the database**

```bash
php bin/migrate.php --seed
```

**Step 6: Start the development server**

```bash
php -S 127.0.0.1:8000 -t public
```

**Step 7: Open the application**

```text
http://127.0.0.1:8000/
```

### Option 2: Run Using MySQL with XAMPP

1. Install and open XAMPP.
2. Start Apache and MySQL.
3. Create a database named `loyalty` by importing `database/database.sql` through phpMyAdmin.
4. Configure the `env` file:

```env
DB_DRIVER=mysql
DB_HOST=localhost
DB_PORT=3306
DB_NAME=loyalty
DB_USER=root
DB_PASS=
```

5. Place the project inside `C:\xampp\htdocs\loyalty`.
6. Open the application:

```text
http://localhost/loyalty/public/
```

---

## 🔑 Default Admin Credentials

For the local demo installation:

| Field | Value |
|---|---|
| Email | admin@example.com |
| Password | ChangeMe123! |

**Important:** Change the default admin password before using the application with real customer data.

---

## 🧪 Testing

Run the automated test suite:

```bash
php tests/run.php
```

The tests cover:

- Product code generation.
- Unique code validation.
- Duplicate redemption prevention.
- Points calculation.
- Fraud prevention and account lockout.
- Daily redemption limits.
- Reward redemption.
- Claim fulfilment and rejection.
- Points reversal.
- Customer profile management.
- Loyalty tier calculations.

---

## 🛡️ Important Security Notes

- Never commit your private `.env` file or database credentials to GitHub.
- Use a strong `CODE_PEPPER` secret.
- Change the default admin password.
- Use HTTPS when deploying publicly.
- Back up the SQLite database regularly.
- Use persistent storage when hosting the SQLite database online.

---

## 🎯 Project Objective

The main objective of Box Rewards is to create a reliable customer loyalty platform that encourages repeat purchases, rewards loyal customers, and helps factory owners monitor product verification and prevent fraudulent activities.

---

## 👨‍💻 Developer

**Project:** Box Rewards — Customer Loyalty Rewards System

**Developed using:** PHP, SQLite, HTML, CSS, and JavaScript.

---

⭐ If you find this project useful, consider giving the repository a star on GitHub!