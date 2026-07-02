# 🧪 Playwright UI Automation Framework - SauceDemo

This project is an end-to-end UI automation testing framework built using **Playwright + JavaScript** based on Page Object Model (POM) design pattern.

The test target application:
https://www.saucedemo.com/

---

# 🚀 Tech Stack

- Playwright Test Runner
- JavaScript (Node.js)
- Page Object Model (POM)
- Dotenv (Environment Config)

---

# 📁 Project Structure
playwright-saucedemo/
│
├── config/ # Environment configuration
│ └── env.js
│
├── pages/ # Page Object Model classes
│ ├── LoginPage.js
│ ├── InventoryPage.js
│ ├── CartPage.js
│ └── CheckoutPage.js
│
├── tests/ # Test cases
│ ├── checkout.spec.js
│ └── loginNegative.spec.js
│
├── utils/ # Helper utilities
│ ├── priceUtil.js
│ └── waitUtil.js
│
├── .env
├── package.json
└── playwright.config.js

---

# 🎯 Test Scenarios Covered

## ✅ Positive Flow (E2E Checkout)
- Open application
- Login with valid credentials
- Add 2 products to cart
- Verify cart badge count
- Verify cart item prices
- Calculate total price
- Complete checkout process
- Verify order success message

---

## ❌ Negative Scenario
- Login with invalid password
- Verify error message is displayed correctly

---

# ⚙️ Setup Instructions

## 1. Install dependencies
```bash
npm install

## 2. Install Playwright browsers
npx playwright install

## 3. Configure environment variables

Create .env file:

BASE_URL=https://www.saucedemo.com
USERNAME=standard_user
PASSWORD=secret_sauce

---

▶️ How to Run Tests
Run all tests
npx playwright test

---

Run specific test file
npx playwright test tests/checkout.spec.js

---

View HTML Report
npx playwright show-report

---

Framework Design Highlights
✔ Page Object Model (POM)

Each page of the application is separated into a dedicated class for better maintainability and reusability.

✔ Config-driven approach

Environment variables (URL, credentials) are stored in .env file.

✔ Reusable utilities

Common logic such as price calculation is separated into utility functions.

✔ Stable locators

Uses data-test attributes and text-based locators to improve test stability.

---

Example Test Flow (E2E)
Login
  ↓
Add Product 1
  ↓
Add Product 2
  ↓
Verify Cart Badge = 2
  ↓
Open Cart
  ↓
Validate Prices
  ↓
Checkout
  ↓
Verify "Thank you for your order!"

---

📌 Notes
This framework is designed for UI automation practice and QA interview assessment.


