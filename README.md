# SauceDemo – Playwright E2E Tests

Automated end-to-end tests for [SauceDemo](https://www.saucedemo.com), built with Playwright and JavaScript.

The project demonstrates UI test automation using the Page Object Model, reusable fixtures, session-based authentication, and Jenkins CI integration.

## Test Coverage

The project covers the following scenarios:

- **Login** – successful login with valid credentials.
- **Cart** – add an item to the cart and remove an item.
- **Checkout** – complete checkout with one or multiple items.
- **Order verification** – verify checkout details, item information, and order totals.
- **Authentication** – authenticate once during setup and reuse the saved browser session across tests.

## Test Architecture

The project follows the **Page Object Model (POM)** pattern to separate test scenarios from page-specific interactions.

Page Objects:

- `InventoryPage` – inventory page interactions, adding products to the cart, and navigating to the cart.
- `CartPage` – cart interactions, removing products, and starting checkout.
- `CheckoutPage` – checkout form interactions and order completion.

The project also uses **custom Playwright fixtures** to initialize and provide Page Object instances to tests.

Assertions remain in test files, while page-specific interactions are encapsulated in Page Objects.

## Authentication Strategy

Authentication is handled through a Playwright setup project:

1. The setup test logs in with valid credentials.
2. The authenticated browser state is saved to `playwright/.auth/user.json`.
3. The Chromium project reuses this saved state through `storageState`.
4. The login test runs separately to verify authentication independently.

This approach avoids unnecessary repeated logins across shopping tests.

## Tech Stack

- JavaScript
- Playwright Test
- Page Object Model (POM)
- Custom Playwright fixtures
- Git and GitHub
- Jenkins CI

## Getting Started

Clone the repository:

```bash
git clone https://github.com/Bbed1989/saucedemo-playwright.git
cd saucedemo-playwright
```

Install dependencies:

```bash
npm ci
```

Install Playwright browsers:

```bash
npx playwright install
```

Run all tests:

```bash
npx playwright test
```

Run a specific test file:

```bash
npx playwright test tests/shopping.spec.js
```

Open the HTML report:

```bash
npx playwright show-report
```

## Jenkins CI Integration

The project is integrated with Jenkins using a Pipeline job.

The pipeline performs the following steps:

1. Checks out the latest code from GitHub.
2. Installs project dependencies using `npm ci`.
3. Installs the Chromium browser.
4. Executes Playwright tests.
5. Archives test reports and test result artifacts.
6. Publishes the Playwright HTML report.

**Automatic execution:** Jenkins uses Poll SCM to check the GitHub repository for new commits every five minutes and triggers the pipeline when changes are detected.

### Test Reports and Artifacts

Each Jenkins build archives:

- `playwright-report/` – interactive Playwright HTML report.
- `test-results/` – test result files and available diagnostic artifacts, such as screenshots and traces.

Build history is retained in Jenkins for reviewing previous test runs.

## Project Structure

```text
.
├── pages/
│   ├── InventoryPage.js
│   ├── CartPage.js
│   └── CheckoutPage.js
├── tests/
│   ├── auth.setup.js
│   ├── login.spec.js
│   └── shopping.spec.js
├── playwright/
│   └── .auth/
│       └── user.json
├── fixtures.js
├── playwright.config.ts
└── README.md
```

*Note: Authentication state and generated test reports are created during test execution and are not intended to be committed to the repository.*