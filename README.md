# Playwright Framework

End-to-end test automation in **Playwright** (JavaScript) against the public demo store
[automationexercise.com](https://automationexercise.com/), organized with the Page Object Model and run in
GitHub Actions.

## What it covers

`tests/complete_e2e_flow.spec.js` walks a full purchase as a new user:

1. Open a product from the home page, add 30 units to the cart and check the cart total.
2. Go to checkout, register a new account with generated name, email and password, and return to the cart.
3. Add an order comment and place the order.
4. Pay with a generated (fake) card and read the confirmation message.

## Design

| Piece | Where | Notes |
|---|---|---|
| Page objects | `pages/` | One class per page (home, product, login, signup, checkout, payment, contact us, account created) plus a shared `navigation/` object. Tests talk to pages, not to selectors. |
| Custom fixture | `data/fixture.js` | Extends Playwright's `test` with a `blocker` fixture that enables an ad/tracker blocker (`@cliqz/adblocker-playwright`), because third-party ads on the demo site make runs flaky. |
| Test data | `data/address.js`, `@faker-js/faker` | Static address data plus generated user data, so each run registers a fresh account. |
| API helper | `api-calls/getLoginToken.js` | Example of fetching an auth token over HTTP to log in without the UI. |
| Global setup | `globalSetup.js` | Loads environment variables with `dotenv`. |
| Config | `playwright.config.js` | Base URL, Chromium project, retries and a single worker on CI, `forbidOnly` on CI, trace on first retry, HTML reporter. |

## Running

Requires Node.js 18+.

```bash
npm install
npx playwright install chromium
npm test                                    # all tests, headless
npx playwright test tests/complete_e2e_flow.spec.js --headed
npx playwright show-report                  # open the HTML report
```

## CI

`.github/workflows/main.yml` installs dependencies and Chromium, runs the suite on every push and pull request to
`main`, and uploads `playwright-report/` as a build artifact.

Note: the tests run against a live third-party demo site, so they depend on its availability and markup.
