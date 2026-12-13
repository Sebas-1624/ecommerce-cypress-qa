# E-Commerce Cypress QA

[![Cypress E2E](https://github.com/Sebas-1624/ecommerce-cypress-qa/actions/workflows/cypress.yml/badge.svg)](https://github.com/Sebas-1624/ecommerce-cypress-qa/actions/workflows/cypress.yml)

End-to-end test suite for a React e-commerce store that was seeded with **18 intentional bugs**. The suite documents each bug as a Gherkin scenario and automates it with Cypress, Cucumber and the Page Object Model.

This is a personal practice project: I built the store, planted the bugs, and then wrote the tests to detect them.

## What is tested

24 scenarios across 4 feature files. 18 of them target a seeded bug; the other 6 are smoke checks.

| Feature | Scenarios | Seeded bugs covered |
| --- | --- | --- |
| `cart.feature` | 5 | Wrong total, clear-cart button, negative quantities, remove-one deletes all, badge stuck at zero |
| `search.feature` | 6 | Search on wrong field, case-sensitive search, category filter mismatch, "all categories" shows 3 items |
| `validation.feature` | 6 | Email without `@`, 2-character password, empty required checkout fields, letters in phone field |
| `navigation.feature` | 7 | Broken Products link, back button, broken product image, missing footer, prices shown as $0 |

Each bug scenario is tagged with its id and severity (for example `@bug-4 @critical`).

### How the scenarios are written

Every bug scenario states the expected behaviour and then the actual, buggy behaviour:

```gherkin
@bug-1 @high
Scenario: Cart total calculation is incorrect
  When I add a product with price "$ 2.500.000" to the cart
  Then the cart total should be "$ 2.500.000"
  But the cart total shows "$ 3.750.000"
```

- `Then` steps record the expected behaviour in the Cypress log. They do not fail the test.
- `But` steps hold the real assertions: they pass when the seeded bug is reproduced.

So a green run means "all 18 known bugs were reproduced", not "the store is bug-free".

## Tech stack

- **Tests:** Cypress 13, `@badeball/cypress-cucumber-preprocessor`, esbuild preprocessor
- **App under test:** React 19, React Router, Tailwind CSS (Create React App)
- **Mock API:** JSON Server (`db.json`, 34 products). The tests intercept API calls and serve `cypress/fixtures/products.json`.

## Project structure

```
cypress/
  e2e/features/            Gherkin feature files
  fixtures/                Product data served by the API interceptors
  support/
    pages/                 Page objects (Home, Products, ProductDetail, Cart, Checkout, Login)
    step_definitions/      Step implementations, one file per feature
    e2e.js                 Global hooks and API interceptors
frontend/                  React store (the app under test)
db.json                    JSON Server data
server.js                  JSON Server CORS middleware
cypress.config.js          Cypress and Cucumber configuration
```

## Run it locally

Requires Node.js 18 or newer.

```bash
# 1. Install dependencies
npm ci
npm ci --prefix frontend

# 2. Start the store (http://localhost:3000) and the mock API (http://localhost:3001)
npm run frontend
npm run backend

# 3. In another terminal, run the tests
npm run cy:run     # headless
npm run cy:open    # interactive runner
```

Run a single feature:

```bash
npx cypress run --spec cypress/e2e/features/cart.feature
```

## Continuous integration

The [Cypress E2E workflow](.github/workflows/cypress.yml) installs both packages, starts the store and the mock API, and runs the full suite on every push and pull request to `main`.

## Author

Sebastian Gómez · [LinkedIn](https://linkedin.com/in/sebastian-felipe-gomez-suarez) · [GitHub](https://github.com/Sebas-1624)
