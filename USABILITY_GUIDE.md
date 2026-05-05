# Playwright POM Base Framework — Usability Guide

> **Purpose**: This document is the single reference guide for any project team adopting this
> Playwright + TypeScript + Page Object Model base framework. It covers everything from
> first-time setup to writing your first test, extending the framework for your application,
> running in CI/CD, and generating reports. No prior framework knowledge is required.

---

## Table of Contents

1. [What Is This Framework?](#1-what-is-this-framework)
2. [Architecture Overview](#2-architecture-overview)
3. [Prerequisites](#3-prerequisites)
4. [First-Time Setup (Step-by-Step)](#4-first-time-setup-step-by-step)
5. [Project Structure Explained](#5-project-structure-explained)
6. [Environment & Credential Configuration](#6-environment--credential-configuration)
7. [How to Adapt This Framework for Your Project](#7-how-to-adapt-this-framework-for-your-project)
   - 7.1 [Step 1: Update Base URL](#71-step-1-update-base-url)
   - 7.2 [Step 2: Create Your Page Objects](#72-step-2-create-your-page-objects)
   - 7.3 [Step 3: Register Page Objects as Fixtures](#73-step-3-register-page-objects-as-fixtures)
   - 7.4 [Step 4: Customize Spinners & Overlays](#74-step-4-customize-spinners--overlays)
   - 7.5 [Step 5: Write Your First Test](#75-step-5-write-your-first-test)
   - 7.6 [Step 6: Remove Sample SauceDemo Files](#76-step-6-remove-sample-saucedemo-files)
8. [Page Object Model — Complete Guide](#8-page-object-model--complete-guide)
   - 8.1 [BasePage — What You Inherit](#81-basepage--what-you-inherit)
   - 8.2 [Creating a Page Object](#82-creating-a-page-object)
   - 8.3 [Locator Priority](#83-locator-priority)
   - 8.4 [Method Naming Conventions](#84-method-naming-conventions)
9. [Test Writing — Complete Guide](#9-test-writing--complete-guide)
   - 9.1 [Required Imports](#91-required-imports)
   - 9.2 [Test Structure Template](#92-test-structure-template)
   - 9.3 [Screenshot Fixture](#93-screenshot-fixture)
   - 9.4 [Allure Step Wrapping](#94-allure-step-wrapping)
   - 9.5 [Assertion Strategy (Soft vs Hard)](#95-assertion-strategy-soft-vs-hard)
   - 9.6 [Test Tags](#96-test-tags)
   - 9.7 [Test Data Generation](#97-test-data-generation)
10. [Built-In Utilities Reference](#10-built-in-utilities-reference)
    - 10.1 [Logger](#101-logger)
    - 10.2 [WaitHelper](#102-waithelper)
    - 10.3 [StepRetryHelper](#103-stepretryhelper)
    - 10.4 [SelfHealer](#104-selfhealer)
    - 10.5 [ApiClient](#105-apiclient)
    - 10.6 [AllureHelper (Screenshot Engine)](#106-allurehelper-screenshot-engine)
    - 10.7 [Mock Data & Network Mocking](#107-mock-data--network-mocking)
    - 10.8 [Global Setup / Teardown](#108-global-setup--teardown)
11. [Running Tests](#11-running-tests)
    - 11.1 [npm Scripts Quick Reference](#111-npm-scripts-quick-reference)
    - 11.2 [Running Specific Tests](#112-running-specific-tests)
    - 11.3 [Running by Tag](#113-running-by-tag)
    - 11.4 [Headed / Debug / UI Mode](#114-headed--debug--ui-mode)
    - 11.5 [Cross-Browser Testing](#115-cross-browser-testing)
12. [Reports & Artifacts](#12-reports--artifacts)
    - 12.1 [Playwright HTML Report](#121-playwright-html-report)
    - 12.2 [Allure Report](#122-allure-report)
    - 12.3 [Email Report](#123-email-report)
    - 12.4 [JSON Results](#124-json-results)
13. [CI/CD Integration (GitLab)](#13-cicd-integration-gitlab)
14. [Genify Dashboard](#14-genify-dashboard)
15. [Cursor AI Rules (For AI-Assisted Development)](#15-cursor-ai-rules-for-ai-assisted-development)
16. [Do's and Don'ts — Quick Reference](#16-dos-and-donts--quick-reference)
17. [Troubleshooting & FAQ](#17-troubleshooting--faq)
18. [Complete Workflow Example (End-to-End)](#18-complete-workflow-example-end-to-end)

---

## 1. What Is This Framework?

This is a **reusable, production-ready base template** for test automation using:

| Technology | Purpose |
|---|---|
| **Playwright** | Browser automation (Chromium, Firefox, WebKit, Mobile) |
| **TypeScript** | Type-safe test code |
| **Page Object Model (POM)** | All locators and interactions encapsulated in page classes |
| **Allure** | Rich reporting with screenshots, steps, and failure diagnostics |
| **axe-core** | Automated accessibility (WCAG 2.1) testing |

**It is NOT tied to any specific application.** The included SauceDemo tests are sample/reference
tests that demonstrate every framework capability. When adopting for your project, you replace the
sample page objects and tests with your own.

### Key Design Principles

- **Reliability over speed** — stable tests beat fast flaky ones
- **Parallel execution by default** — credential pools, isolated browser contexts, unique test data
- **Self-healing capabilities** — automatic retry, overlay dismissal, locator healing
- **Full visual evidence** — screenshot after every step, URL bar overlay, Allure attachments
- **POM-first enforcement** — zero raw Playwright calls in test spec files

---

## 2. Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                        TEST SPEC FILES                          │
│  tests/e2e/  tests/smoke/  tests/a11y/  tests/data-driven/     │
│  (Call POM methods only — never use raw locators)               │
├─────────────────────────────────────────────────────────────────┤
│                     FIXTURE LAYER                               │
│  src/fixtures/PageFixtures.ts                                   │
│  (Injects page objects, helpers, screenshot fn into tests)      │
├─────────────────────────────────────────────────────────────────┤
│                    PAGE OBJECT LAYER                             │
│  src/pages/BasePage.ts  ← Abstract foundation (all POs extend)  │
│  src/pages/YourPage.ts  ← Your app-specific page objects        │
├─────────────────────────────────────────────────────────────────┤
│                     UTILITY LAYER                               │
│  Logger │ WaitHelper │ StepRetryHelper │ SelfHealer │ ApiClient │
│  AllureHelper │ TestData │ MockData │ Environment               │
├─────────────────────────────────────────────────────────────────┤
│                   CONFIGURATION LAYER                           │
│  playwright.config.ts │ .env │ environment.ts │ tsconfig.json   │
├─────────────────────────────────────────────────────────────────┤
│                   CI/CD & REPORTING                             │
│  .gitlab-ci.yml │ Allure │ Email Report │ Genify Dashboard      │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. Prerequisites

| Requirement | Version | Check Command |
|---|---|---|
| **Node.js** | >= 18.x (20+ recommended) | `node --version` |
| **npm** | >= 8.x | `npm --version` |
| **Git** | Any recent version | `git --version` |
| **Java** (for Allure reports only) | >= 8 | `java -version` |

> **Note**: Java is only needed if you want to view Allure reports locally. The Playwright HTML
> report works without Java.

---

## 4. First-Time Setup (Step-by-Step)

### 4.1 Clone the Repository

```bash
git clone <repo-url> my-project-tests
cd my-project-tests
```

### 4.2 Install Dependencies

```bash
npm install
```

### 4.3 Install Playwright Browsers

```bash
npx playwright install --with-deps
```

This downloads Chromium, Firefox, and WebKit browser binaries (~500 MB).

### 4.4 Create Your `.env` File

```bash
cp .env.example .env
```

Then edit `.env` with your application's URL and credentials:

```env
BASE_URL=https://your-app.example.com
CRED_USER_1=your_username
CRED_PASS_1=your_password
```

### 4.5 Verify Installation — Run Sample Tests

```bash
npx playwright test tests/e2e/login-flow.spec.ts --project=chromium
```

If tests pass against SauceDemo, your setup is correct.

### 4.6 View the Report

```bash
npx playwright show-report
```

---

## 5. Project Structure Explained

```
playwright-base-framework/
│
├── src/                              # Framework source code (DO NOT put tests here)
│   ├── api/
│   │   ├── ApiClient.ts              # Generic REST API client (GET, POST, PUT, DELETE)
│   │   └── index.ts                  # Barrel export
│   │
│   ├── config/
│   │   └── environment.ts            # Typed env config + credential pool manager
│   │
│   ├── data/
│   │   └── TestData.ts               # Unique customer data generator (parallel-safe)
│   │
│   ├── fixtures/
│   │   └── PageFixtures.ts           # Playwright test fixture composition (DI for POs)
│   │
│   ├── mocks/
│   │   └── mock-data.ts              # Mock API responses for page.route() testing
│   │
│   ├── pages/                        # Page Object classes
│   │   ├── BasePage.ts               # Abstract base — inherited by all page objects
│   │   ├── LoginPage.ts              # [Sample] SauceDemo login page
│   │   ├── InventoryPage.ts          # [Sample] SauceDemo products page
│   │   ├── CartPage.ts               # [Sample] SauceDemo cart page
│   │   ├── CheckoutPage.ts           # [Sample] SauceDemo checkout page
│   │   └── index.ts                  # Barrel export for all page objects
│   │
│   ├── utils/
│   │   ├── Logger.ts                 # Singleton logger (DEBUG/INFO/WARN/ERROR + file output)
│   │   ├── WaitHelper.ts             # Smart waits (DOM stability, element count, text change)
│   │   ├── StepRetryHelper.ts        # Step-level retry with diagnostics and recovery
│   │   ├── SelfHealer.ts             # Auto-healing engine (locator, overlay, timeout, nav)
│   │   ├── AllureHelper.ts           # Screenshot capture with URL bar overlay
│   │   └── index.ts                  # Barrel export
│   │
│   ├── global-setup.ts              # [Optional] Pre-authenticate and save storage state
│   └── global-teardown.ts           # [Optional] Cleanup after all tests complete
│
├── tests/                            # All test spec files
│   ├── e2e/                          # End-to-end tests
│   │   ├── login-flow.spec.ts        # [Sample] Login scenarios
│   │   ├── product-purchase.spec.ts  # [Sample] Full purchase journey
│   │   ├── api-example.spec.ts       # [Sample] API testing with ApiClient
│   │   └── network-mocking.spec.ts   # [Sample] Network interception/mocking
│   ├── smoke/
│   │   └── add-to-cart.spec.ts       # [Sample] Quick cart validation
│   ├── a11y/
│   │   └── accessibility.spec.ts     # [Sample] WCAG 2.1 axe-core scanning
│   └── data-driven/
│       └── parameterized-login.spec.ts # [Sample] Data-driven test pattern
│
├── scripts/
│   └── generate-email-report.js      # Generates Outlook-safe email + interactive HTML reports
│
├── tools/                            # Genify Dashboard (test runner, reports, AI tools)
│   ├── dashboard-server.js           # Dashboard HTTP server
│   ├── dashboard.html                # Dashboard UI
│   ├── package.json                  # Dashboard dependencies
│   └── ...                           # JS modules for each dashboard feature
│
├── .cursor/rules/                    # 6 AI development rules (auto-applied in Cursor IDE)
├── playwright.config.ts              # Playwright configuration (browsers, timeouts, reporters)
├── tsconfig.json                     # TypeScript configuration with path aliases
├── .env.example                      # Environment variable template (copy to .env)
├── .gitlab-ci.yml                    # GitLab CI/CD pipeline template
├── .eslintrc.json                    # ESLint configuration
├── .prettierrc.json                  # Prettier code formatting config
├── .gitignore                        # Git ignore rules
└── package.json                      # npm scripts and dependencies
```

### What to Keep vs Replace

| Keep As-Is | Replace/Customize |
|---|---|
| `src/pages/BasePage.ts` | `src/pages/LoginPage.ts` and other sample POs |
| `src/fixtures/PageFixtures.ts` (structure) | Fixture entries (add your POs) |
| `src/utils/*` (all utilities) | Nothing — use as-is |
| `src/config/environment.ts` | Default credentials |
| `src/data/TestData.ts` (generators) | Add project-specific data |
| `playwright.config.ts` (structure) | `BASE_URL`, timeouts, projects |
| `.gitlab-ci.yml` (structure) | Variables, stages as needed |
| `scripts/*` | Nothing — use as-is |
| `tools/*` | Nothing — use as-is |

---

## 6. Environment & Credential Configuration

### 6.1 Environment Variables

Create `.env` in the project root (it is gitignored):

```env
# Your application URL
BASE_URL=https://your-app.example.com

# Environment name (informational)
TEST_ENV=staging

# Browser headless mode (true = no browser window, faster; false = see the browser)
HEADLESS=true

# Log level: DEBUG, INFO, WARN, ERROR
LOG_LEVEL=INFO

# Optional: save logs to file
# LOG_FILE=test-results/test-run.log

# Optional: API base URL (if different from web BASE_URL)
# API_BASE_URL=https://api.your-app.example.com
```

### 6.2 Credential Management

The framework provides **three ways** to supply credentials, resolved in priority order:

#### Option A: Single User Override (Highest Priority)

```env
APP_USERNAME=your_user
APP_PASSWORD=your_pass
```

Best for: local development with one user.

#### Option B: JSON Array (Best for CI)

```env
CREDENTIALS_JSON=[{"username":"user1","password":"pass1"},{"username":"user2","password":"pass2"}]
```

Best for: CI pipelines running multiple parallel workers.

#### Option C: Numbered Variables

```env
CRED_USER_1=user_one
CRED_PASS_1=password_one
CRED_USER_2=user_two
CRED_PASS_2=password_two
```

Best for: simple local setup with multiple users.

### 6.3 How Credentials Work in Tests

```typescript
import { getCredentials } from '../../src/config/environment';

test('my test', async ({ loginPage }, testInfo) => {
  // Each parallel worker gets a different credential from the pool
  const creds = getCredentials(testInfo.workerIndex);
  await loginPage.login(creds.username, creds.password);
});
```

**How it works**: `getCredentials(workerIndex)` cycles through the credential pool using modulo.
If you have 3 credentials and 6 workers, workers 0-2 use creds 0-2, workers 3-5 reuse creds 0-2.

---

## 7. How to Adapt This Framework for Your Project

### 7.1 Step 1: Update Base URL

**File**: `.env`

```env
BASE_URL=https://your-app.example.com
```

The `playwright.config.ts` reads this automatically — no code changes needed.

### 7.2 Step 2: Create Your Page Objects

Every page in your application should have a corresponding Page Object class.

**File**: `src/pages/DashboardPage.ts` (example)

```typescript
import { Page, Locator, expect } from '@playwright/test';
import { BasePage } from './BasePage';
import { logger } from '../utils/Logger';

export class DashboardPage extends BasePage {
  // Step A: Define locators as readonly properties
  readonly welcomeHeading: Locator;
  readonly userAvatar: Locator;
  readonly notificationBell: Locator;
  readonly searchInput: Locator;
  readonly logoutButton: Locator;

  constructor(page: Page) {
    super(page);
    // Step B: Initialize locators using Playwright's locator API
    this.welcomeHeading = page.getByRole('heading', { name: /welcome/i });
    this.userAvatar = page.getByTestId('user-avatar');
    this.notificationBell = page.getByRole('button', { name: 'Notifications' });
    this.searchInput = page.getByPlaceholder('Search...');
    this.logoutButton = page.getByRole('button', { name: 'Log out' });
  }

  // Step C: Create methods for interactions
  async verifyPageLoaded(): Promise<void> {
    logger.info('Verifying dashboard loaded');
    await expect(this.welcomeHeading, 'Welcome heading visible').toBeVisible();
  }

  async search(query: string): Promise<void> {
    logger.info(`Searching for: ${query}`);
    await this.fill(this.searchInput, query);
    await this.pressKey('Enter');
    await this.waitForSpinnerToDisappear();
  }

  async clickNotifications(): Promise<void> {
    logger.info('Opening notifications');
    await this.resilientClick(this.notificationBell, {
      description: 'Notification bell',
    });
  }

  async logout(): Promise<void> {
    logger.info('Logging out');
    await this.resilientClick(this.logoutButton, { description: 'Logout button' });
  }

  async getWelcomeText(): Promise<string> {
    return await this.getText(this.welcomeHeading);
  }
}
```

Then export it from `src/pages/index.ts`:

```typescript
export { BasePage } from './BasePage';
export { DashboardPage } from './DashboardPage';
// ... other page objects
```

### 7.3 Step 3: Register Page Objects as Fixtures

**File**: `src/fixtures/PageFixtures.ts`

Add your new page object to the fixture composition:

```typescript
import { DashboardPage } from '../pages/DashboardPage';

export interface PageFixtures {
  // ... existing fixtures ...
  dashboardPage: DashboardPage;    // Add this
}

export const test = base.extend<PageFixtures>({
  // ... existing fixture definitions ...

  dashboardPage: async ({ page }, use) => {       // Add this
    await use(new DashboardPage(page));
  },
});
```

Now `dashboardPage` is available in all tests via destructuring:

```typescript
test('my test', async ({ dashboardPage }) => {
  await dashboardPage.verifyPageLoaded();
});
```

### 7.4 Step 4: Customize Spinners & Overlays

**File**: `src/pages/BasePage.ts` — edit the constants at the top:

```typescript
// Match YOUR application's loading indicators
export const SPINNER_SELECTORS = [
  '.your-app-spinner',
  '#loading-overlay',
  '[class*="loader"]',
  '[data-testid="loading"]',
] as const;

// Match YOUR application's cookie/consent banners
export const OVERLAY_SELECTORS = {
  container: '[id*="cookie-consent"], .your-consent-banner',
  acceptButton: 'button:has-text("Accept All"), button:has-text("OK")',
} as const;
```

These are used by `waitForSpinnerToDisappear()` and `dismissOverlayIfPresent()` which run
automatically during `resilientClick()` and `waitForPageLoad()`.

### 7.5 Step 5: Write Your First Test

**File**: `tests/e2e/dashboard.spec.ts`

```typescript
import { test, expect } from '../../src/fixtures/PageFixtures';
import * as allure from 'allure-playwright';
import { logger } from '../../src/utils/Logger';
import { getCredentials } from '../../src/config/environment';

test.describe('Dashboard - E2E @e2e @dashboard @critical', () => {
  test.beforeEach(async () => {
    await allure.allure.epic('Dashboard');
    await allure.allure.feature('Main Dashboard');
    await allure.allure.severity('critical');
  });

  test('User can view dashboard after login @e2e @dashboard', async ({
    loginPage,
    dashboardPage,
    captureScreenshot,
  }, testInfo) => {
    await allure.allure.story('Dashboard Load');
    const creds = getCredentials(testInfo.workerIndex);

    await allure.allure.step('Step 1: Login', async () => {
      logger.step(1, 'Login to application');
      await loginPage.goto();
      await loginPage.login(creds.username, creds.password);
      await captureScreenshot('01_After_Login');
    });

    await allure.allure.step('Step 2: Verify dashboard loaded', async () => {
      logger.step(2, 'Verify dashboard page is displayed');
      await dashboardPage.verifyPageLoaded();
      const welcomeText = await dashboardPage.getWelcomeText();
      expect.soft(welcomeText, 'Welcome text is not empty').toBeTruthy();
      await captureScreenshot('02_Dashboard_Loaded');
    });
  });
});
```

### 7.6 Step 6: Remove Sample SauceDemo Files

Once your own page objects and tests are working, remove the sample files:

**Delete these sample page objects** (keep `BasePage.ts` and `index.ts`):
- `src/pages/LoginPage.ts`
- `src/pages/InventoryPage.ts`
- `src/pages/CartPage.ts`
- `src/pages/CheckoutPage.ts`

**Delete these sample tests**:
- `tests/e2e/login-flow.spec.ts`
- `tests/e2e/product-purchase.spec.ts`
- `tests/smoke/add-to-cart.spec.ts`
- `tests/a11y/accessibility.spec.ts` (or keep and customize)
- `tests/data-driven/parameterized-login.spec.ts` (or keep the pattern)

**Update** `src/pages/index.ts` and `src/fixtures/PageFixtures.ts` to remove references to
deleted sample page objects.

**Update** `src/config/environment.ts` to remove the `DEFAULT_CREDENTIALS` SauceDemo defaults.

---

## 8. Page Object Model — Complete Guide

### 8.1 BasePage — What You Inherit

Every page object extends `BasePage`, which provides these methods out of the box:

| Method | Description |
|---|---|
| `navigate(path)` | Navigate to a URL path relative to `BASE_URL` |
| `waitForPageLoad()` | Wait for `load` event + spinner disappearance |
| `waitForSpinnerToDisappear()` | Two-phase wait: spinner appear → spinner disappear |
| `dismissOverlayIfPresent()` | Dismiss cookie/consent banners automatically |
| `click(locator, options?)` | Wait for visibility + click |
| `resilientClick(locator, options?)` | Scroll + dismiss overlay + spinner wait + click with retries |
| `fill(locator, text)` | Clear + fill input field |
| `fillWithReactFallback(locator, value)` | Three-strategy fill for React/SPA apps |
| `type(locator, text, delay?)` | Type character by character (for autocomplete fields) |
| `selectByValue(locator, value)` | Select dropdown by value |
| `selectByLabel(locator, label)` | Select dropdown by visible label text |
| `getText(locator)` | Get text content of an element |
| `getAttribute(locator, attr)` | Get attribute value |
| `isVisible(locator, timeout?)` | Check if element is visible (returns boolean) |
| `waitForElement(locator, timeout?)` | Wait for element to become visible |
| `waitForElementHidden(locator, timeout?)` | Wait for element to disappear |
| `waitForText(text, timeout?)` | Wait for text to appear on page |
| `hover(locator)` | Mouse hover |
| `check(locator)` / `uncheck(locator)` | Checkbox interactions |
| `scrollIntoView(locator)` | Scroll element into viewport |
| `pressKey(key)` | Keyboard press (Enter, Tab, Escape, etc.) |
| `handleDialog(action, promptText?)` | Handle alert/confirm/prompt dialogs |
| `waitForResponse(urlPattern)` | Wait for a specific network response |
| `getElements(locator)` | Get all matching elements as Locator array |
| `getElementCount(locator)` | Count matching elements |
| `captureScreenshot(name)` | Capture screenshot with URL bar overlay |
| `allureStep(name, fn, screenshot?)` | Wrap action in Allure step + auto screenshot |
| `verifyVisible(locator)` | Assert element is visible |
| `verifyContainsText(locator, text)` | Assert element contains text |
| `verifyHasText(locator, text)` | Assert element has exact text |
| `verifyUrlContains(text)` | Assert URL contains text |
| `getPageTitle()` | Get page title |
| `getCurrentUrl()` | Get current URL |

### 8.2 Creating a Page Object

**Mandatory structure:**

```typescript
import { Page, Locator, expect } from '@playwright/test';
import { BasePage } from './BasePage';
import { logger } from '../utils/Logger';

export class MyPage extends BasePage {
  // 1. Declare locators as readonly
  readonly myButton: Locator;
  readonly myInput: Locator;

  constructor(page: Page) {
    super(page);
    // 2. Initialize locators
    this.myButton = page.getByRole('button', { name: 'Submit' });
    this.myInput = page.getByLabel('Email');
  }

  // 3. Create verifyPageLoaded() — every PO should have this
  async verifyPageLoaded(): Promise<void> {
    logger.info('Verifying MyPage loaded');
    await expect(this.myButton, 'Submit button visible').toBeVisible();
  }

  // 4. Create action methods
  async enterEmail(email: string): Promise<void> {
    logger.info(`Entering email: ${email}`);
    await this.fill(this.myInput, email);
  }

  async clickSubmit(): Promise<void> {
    logger.info('Clicking Submit');
    await this.resilientClick(this.myButton, { description: 'Submit button' });
  }
}
```

**Checklist for every page object:**
- [ ] Extends `BasePage`
- [ ] All locators are `readonly` properties
- [ ] Has a `verifyPageLoaded()` method
- [ ] Every public method has a `logger.info()` call
- [ ] Uses `resilientClick()` for important button clicks
- [ ] Uses `this.fill()` instead of raw `locator.fill()`
- [ ] No `page.waitForTimeout()` calls

### 8.3 Locator Priority

Use this order when choosing how to locate elements:

| Priority | Method | When to Use | Example |
|---|---|---|---|
| 1 (Best) | `getByRole()` | Buttons, links, headings, inputs with labels | `page.getByRole('button', { name: 'Submit' })` |
| 2 | `getByTestId()` | Elements with `data-testid` attribute | `page.getByTestId('user-avatar')` |
| 3 | `getByText()` | Static text content | `page.getByText('Welcome back')` |
| 4 | `getByLabel()` | Form fields with labels | `page.getByLabel('Email address')` |
| 5 | `getByPlaceholder()` | Inputs with placeholder text | `page.getByPlaceholder('Search...')` |
| 6 (Last Resort) | CSS selector | When nothing else works | `page.locator('.custom-widget')` |

**Never use:**
- XPath selectors
- Generated class names (`.css-abc123`, `.Mui-focused`)
- Deep nesting (`div > div > div > span`)
- Index-only selectors (`:nth-child(3)` without other context)

### 8.4 Method Naming Conventions

| Action | Prefix | Example |
|---|---|---|
| Navigate/open | `goto`, `navigate` | `goto()`, `navigateToSettings()` |
| Verify/assert | `verify...` | `verifyPageLoaded()`, `verifyErrorMessage()` |
| Click | `click...` | `clickSubmit()`, `clickContinue()` |
| Fill/type | `enter...` | `enterEmail()`, `enterPassword()` |
| Select dropdown | `select...` | `selectCountry()`, `selectSize()` |
| Get value | `get...` | `getOrderTotal()`, `getItemCount()` |
| Toggle/check | `toggle...` | `toggleNewsletter()`, `checkTerms()` |

---

## 9. Test Writing — Complete Guide

### 9.1 Required Imports

Every test file must start with:

```typescript
import { test, expect } from '../../src/fixtures/PageFixtures';
import { logger } from '../../src/utils/Logger';
import * as allure from 'allure-playwright';
```

**Important**: Import `test` and `expect` from `PageFixtures`, NOT from `@playwright/test`.
This gives you access to all page object fixtures.

### 9.2 Test Structure Template

```typescript
test.describe('Feature Name - Journey Type @e2e @feature', () => {
  // Allure metadata (applied to all tests in this describe block)
  test.beforeEach(async () => {
    await allure.allure.epic('Epic Name');
    await allure.allure.feature('Feature Name');
    await allure.allure.severity('critical');
  });

  test('Descriptive test name @e2e @feature @priority', async ({
    // Destructure fixtures you need
    page,
    loginPage,
    dashboardPage,
    captureScreenshot,
  }, testInfo) => {
    await allure.allure.story('User Story Name');

    // Step 1
    await allure.allure.step('Step 1: Login to application', async () => {
      logger.step(1, 'Login to application');
      await loginPage.goto();
      await loginPage.login(creds.username, creds.password);
      await captureScreenshot('01_After_Login');
    });

    // Step 2
    await allure.allure.step('Step 2: Verify dashboard', async () => {
      logger.step(2, 'Verify dashboard loaded');
      await dashboardPage.verifyPageLoaded();
      await captureScreenshot('02_Dashboard');
    });
  });
});
```

### 9.3 Screenshot Fixture

**Always** use the `captureScreenshot` fixture from `PageFixtures`. Never define your own.

```typescript
test('my test', async ({ captureScreenshot }) => {
  // This captures a full-page screenshot, injects a URL bar overlay,
  // and attaches it to Allure + Playwright HTML report + saves to disk
  await captureScreenshot('descriptive_name');
});
```

**Naming convention**: `NN_Description` (e.g., `01_Login_Page`, `02_After_Click`)

### 9.4 Allure Step Wrapping

Every logical step must be wrapped in `allure.allure.step()`:

```typescript
await allure.allure.step('Step 3: Add item to cart', async () => {
  logger.step(3, 'Add item to cart');
  await inventoryPage.addItemToCart('Widget A');
  await captureScreenshot('03_Item_Added');
});
```

This enables "Failed At" reporting — when a test fails, you can see exactly which step failed.

### 9.5 Assertion Strategy (Soft vs Hard)

| Scenario | Use | Why |
|---|---|---|
| Page loads / navigation gates | `expect()` (HARD) | Test cannot continue if page didn't load |
| Critical prerequisites | `expect()` (HARD) | Items must exist before proceeding |
| UI element visible | `expect.soft()` (SOFT) | Test continues to check other elements |
| Text matches expected | `expect.soft()` (SOFT) | Collect all mismatches in one run |
| Count/value checks | `expect.soft()` (SOFT) | Report all issues, not just the first |

```typescript
// HARD — stops test if this fails (page must load to continue)
await expect(heading, 'Dashboard heading visible').toBeVisible();

// SOFT — test continues even if this fails
await expect.soft(badge, 'Cart badge shows 3').toHaveText('3');
await expect.soft(price, 'Price is displayed').toBeVisible();
```

**Critical rule**: Always use `await expect(locator).toBeVisible()`, never
`expect(await locator.isVisible()).toBeTruthy()`. The first form uses Playwright's auto-wait
retry engine. The second evaluates immediately and is flaky.

### 9.6 Test Tags

Add tags to test names for selective execution:

| Tag | Purpose | Example |
|---|---|---|
| `@e2e` | End-to-end test | Full user journey |
| `@smoke` | Smoke test (critical path) | Login + basic check |
| `@regression` | Full regression suite | All tests |
| `@a11y` | Accessibility test | WCAG scanning |
| `@api` | API test | Backend validation |
| `@data-driven` | Parameterized test | Multiple data sets |
| `@mock` | Network mocking test | Intercepted APIs |
| `@critical` / `@high` / `@medium` / `@low` | Priority | Test importance |

Run tests by tag:

```bash
npx playwright test --grep "@smoke"
npx playwright test --grep "@e2e"
npx playwright test --grep "@critical"
```

### 9.7 Test Data Generation

**Never hardcode** customer data (names, emails, phones). Use the built-in generator:

```typescript
import { generateUniqueCustomer } from '../../src/data/TestData';

test('checkout test', async ({ checkoutPage }, testInfo) => {
  const customer = generateUniqueCustomer(testInfo.workerIndex);
  // customer = { firstName, lastName, email, phone, postalCode, address, city, dateOfBirth }

  await checkoutPage.fillShippingInfo(
    customer.firstName,
    customer.lastName,
    customer.postalCode
  );
});
```

Each parallel worker generates different data, preventing test conflicts.

**Product constants** (for the SauceDemo sample):

```typescript
import { PRODUCTS } from '../../src/data/TestData';
// PRODUCTS.BACKPACK, PRODUCTS.BIKE_LIGHT, etc.
```

Replace these with your application's test data constants.

---

## 10. Built-In Utilities Reference

### 10.1 Logger

**Singleton logger** with four levels and optional file output.

```typescript
import { logger } from '../utils/Logger';

logger.debug('Detailed debug info');       // Only in DEBUG mode
logger.info('Normal operation');            // Default level
logger.warn('Something unexpected');        // Warnings
logger.error('Something failed');           // Errors

logger.step(1, 'Navigate to login');       // Step logging
logger.action('click', 'Submit button');   // Action logging
logger.verification('Page loaded', true);  // Verification logging
```

**Configuration** via environment variables:

```env
LOG_LEVEL=DEBUG          # DEBUG, INFO (default), WARN, ERROR
LOG_FILE=test-results/test-run.log   # Optional file output
```

In CI, the default level is WARN for cleaner output.

### 10.2 WaitHelper

Available as a fixture: `waitHelper`

```typescript
test('my test', async ({ waitHelper }) => {
  // Wait for an element to be clickable (visible + enabled)
  await waitHelper.waitForClickable(locator, 30000);

  // Wait for DOM to stop changing (3 consecutive stable checks)
  await waitHelper.waitForStableDOM(5000);

  // Wait for element count to reach a specific number
  await waitHelper.waitForElementCount(locator, 5, 30000);

  // Wait for text to change from a known value
  await waitHelper.waitForTextChange(locator, 'Loading...', 30000);

  // Retry an action up to N times
  await waitHelper.retryAction(async () => {
    await someFlickeringAction();
  }, 3, 1000);
});
```

### 10.3 StepRetryHelper

Available as a fixture: `stepRetryHelper`

Use for steps that may fail due to transient issues (network, animations, race conditions):

```typescript
test('my test', async ({ page, loginPage, stepRetryHelper, captureScreenshot }, testInfo) => {
  await stepRetryHelper.executeWithRetry(
    'Step 3: Select Product',
    async () => {
      logger.step(3, 'Select Product');
      await inventoryPage.addItemToCart('Widget A');
      await captureScreenshot('03_Product_Selected');
    },
    {
      maxRetries: 2,           // Retry up to 2 times (3 total attempts)
      stepNumber: 3,           // For logging
      retryDelay: 3000,        // Wait 3s between retries
      critical: true,          // Throw on final failure (default)
      recoveryAction: async () => {
        // Run this before each retry
        logger.warn('Recovery: Reloading page...');
        await page.reload({ waitUntil: 'load' });
        await inventoryPage.verifyPageLoaded();
      },
      selfHealer: selfHealer,  // Optional: attach self-healing engine
    }
  );
});
```

**What happens on failure:**
1. Captures failure screenshot
2. Logs page URL, title, visible errors
3. Runs self-healer diagnosis (if provided)
4. Runs recovery action (if provided)
5. Retries the step
6. On final failure: generates detailed failure report in Allure

### 10.4 SelfHealer

Available as a fixture: `selfHealer`

The self-healing engine automatically diagnoses and attempts to fix five failure types:

| Failure Type | Healing Strategy |
|---|---|
| `LOCATOR_BROKEN` | Searches DOM for alternative elements (by text, testid, id, role) |
| `ELEMENT_BLOCKED` | Dismisses cookie banners, modals, spinners; scrolls to element |
| `TIMEOUT` | Waits for page load; reloads on error pages (502, 503, 504) |
| `TEXT_MISMATCH` | Informational — collects live DOM text for debugging |
| `NAVIGATION_FAILED` | Reloads or navigates back on connection errors |

The healer maintains a **cache** (`test-data/healing-cache.json`) of previously healed selectors,
so repeated failures are resolved faster.

**Usage**: Pass `selfHealer` to `StepRetryHelper` (see above). The healer runs automatically
during retries.

### 10.5 ApiClient

Available as a fixture: `apiClient`

```typescript
test('api test', async ({ apiClient }) => {
  // GET
  const getResponse = await apiClient.get<{ id: number; name: string }>('/api/users/1');
  expect(getResponse.status).toBe(200);
  expect(getResponse.body.name).toBe('John');

  // POST
  const postResponse = await apiClient.post<{ id: number }>('/api/users', {
    name: 'Jane',
    email: 'jane@example.com',
  });
  expect(postResponse.status).toBe(201);

  // PUT
  const putResponse = await apiClient.put('/api/users/1', { name: 'Updated' });
  expect(putResponse.status).toBe(200);

  // DELETE
  const deleteResponse = await apiClient.delete('/api/users/1');
  expect(deleteResponse.status).toBe(204);
});
```

**Response shape:**

```typescript
interface ApiResponse<T> {
  status: number;        // HTTP status code
  ok: boolean;           // true if 2xx
  body: T;               // Parsed JSON body
  headers: Record<string, string>;
}
```

**Custom API client** (e.g., with auth token):

```typescript
const api = new ApiClient('https://api.example.com', {
  Authorization: 'Bearer your-token-here',
  'X-Custom-Header': 'value',
});
```

### 10.6 AllureHelper (Screenshot Engine)

The `captureScreenshot` fixture (from `PageFixtures.ts`) uses `AllureHelper` internally. It:

1. Injects a **URL bar overlay** at the top of the page (shows current URL, like a browser address bar)
2. Takes a **full-page screenshot** (15s timeout)
3. Removes the URL bar overlay
4. Attaches the screenshot to **Allure report**, **Playwright HTML report**, and **saves to disk**
5. On failure, falls back to **viewport-only** screenshot (10s timeout)
6. **Never throws** — screenshot failure is silently handled

### 10.7 Mock Data & Network Mocking

**Pre-built mock data** (`src/mocks/mock-data.ts`):

```typescript
import { mockResponses, createMockHandler } from '../../src/mocks/mock-data';

// Use with page.route() to intercept API calls
await page.route('**/api/products', createMockHandler(mockResponses.productList));
await page.route('**/api/error', createMockHandler(mockResponses.serverError, 500));
```

**Custom mocking in tests:**

```typescript
await page.route('**/api/users', (route) => {
  return route.fulfill({
    status: 200,
    contentType: 'application/json',
    body: JSON.stringify({ users: [] }),
  });
});
```

### 10.8 Global Setup / Teardown

**Pre-authenticated storage state** — skip login in every test:

1. Uncomment in `playwright.config.ts`:

```typescript
export default defineConfig({
  globalSetup: require.resolve('./src/global-setup'),
  globalTeardown: require.resolve('./src/global-teardown'),
  // ...
});
```

2. Edit `src/global-setup.ts` to match your app's login flow

3. Add to project config:

```typescript
projects: [
  {
    name: 'chromium',
    use: {
      ...devices['Desktop Chrome'],
      storageState: 'test-data/auth-state.json',
    },
  },
],
```

Now all tests start already logged in.

---

## 11. Running Tests

### 11.1 npm Scripts Quick Reference

| Command | What It Does |
|---|---|
| `npm test` | Run ALL tests across all configured browsers |
| `npm run test:e2e` | Run E2E tests (`tests/e2e/`) on Chromium only |
| `npm run test:smoke` | Run smoke tests (`tests/smoke/`) on Chromium only |
| `npm run test:a11y` | Run accessibility tests on Chromium |
| `npm run test:api` | Run API tests |
| `npm run test:data-driven` | Run data-driven/parameterized tests |
| `npm run test:regression` | Run all tests on Chromium + Firefox + WebKit |
| `npm run test:headed` | Run with visible browser window |
| `npm run test:debug` | Run in Playwright Inspector (step through) |
| `npm run test:ui` | Open Playwright UI mode (interactive test explorer) |
| `npm run test:report` | Open Playwright HTML report in browser |
| `npm run allure:serve` | Generate and open Allure report |
| `npm run allure:generate` | Generate Allure report (without opening) |
| `npm run report:email` | Generate email + interactive HTML reports |
| `npm run typecheck` | Run TypeScript type checking |
| `npm run lint` | Run ESLint |
| `npm run lint:fix` | Auto-fix ESLint errors |
| `npm run format` | Format code with Prettier |
| `npm run format:check` | Check code formatting |
| `npm run clean` | Delete all report/result folders |
| `npm run pw:install` | Install Playwright browsers |

### 11.2 Running Specific Tests

```bash
# Run a single test file
npx playwright test tests/e2e/login-flow.spec.ts

# Run all tests in a folder
npx playwright test tests/e2e/

# Run a specific test by name
npx playwright test -g "Successful login"

# Run with specific browser
npx playwright test --project=firefox

# Run with multiple workers
npx playwright test --workers=4
```

### 11.3 Running by Tag

```bash
# Run smoke tests
npx playwright test --grep "@smoke"

# Run critical priority tests
npx playwright test --grep "@critical"

# Run all tests EXCEPT API tests
npx playwright test --grep-invert "@api"

# Combine tags
npx playwright test --grep "(?=.*@e2e)(?=.*@login)"
```

### 11.4 Headed / Debug / UI Mode

```bash
# See the browser while tests run
npm run test:headed

# Step through tests with Playwright Inspector
npm run test:debug

# Interactive UI with test explorer, trace viewer, watch mode
npm run test:ui
```

### 11.5 Cross-Browser Testing

The framework is pre-configured with four browser projects in `playwright.config.ts`:

| Project | Browser |
|---|---|
| `chromium` | Google Chrome / Chromium |
| `firefox` | Mozilla Firefox |
| `webkit` | Safari (WebKit) |
| `mobile-chrome` | Mobile Chrome (Pixel 5 viewport) |

```bash
# Run on all browsers
npm test

# Run on specific browser
npx playwright test --project=chromium
npx playwright test --project=firefox

# Run on multiple browsers
npx playwright test --project=chromium --project=firefox
```

---

## 12. Reports & Artifacts

### 12.1 Playwright HTML Report

Generated automatically after every test run.

```bash
npm run test:report
# Opens http://localhost:9323 with an interactive report
```

Includes: test results, screenshots, traces, video (on failure).

### 12.2 Allure Report

Rich reporting with step-by-step breakdown, screenshots, failure history.

```bash
# Generate + open
npm run allure:serve

# Or: generate first, open separately
npm run allure:generate
npm run allure:open
```

**Requires Java** to be installed. Allure results are saved in `allure-results/`.

### 12.3 Email Report

Generates two HTML files from `test-results/results.json`:

```bash
npm run report:email
```

| File | Purpose |
|---|---|
| `email-report.html` | Outlook-safe table (paste directly into email) |
| `full-report.html` | Interactive browser report with expandable rows |

### 12.4 JSON Results

Raw JSON results are saved to `test-results/results.json` (configured in `playwright.config.ts`).

---

## 13. CI/CD Integration (GitLab)

The `.gitlab-ci.yml` template has four stages:

| Stage | What It Does |
|---|---|
| **build** | `npm ci` + Playwright browser install |
| **test** | Run tests (configurable browser, workers, retries, files, tags) |
| **report** | Generate Allure report from results |
| **deploy** | Publish reports to GitLab Pages |

### Setting Up CI/CD

1. **Set credentials** in GitLab → Settings → CI/CD → Variables:

```
Variable: CREDENTIALS_JSON
Value: [{"username":"user1","password":"pass1"},{"username":"user2","password":"pass2"}]
Type: Variable
Protected: Yes
Masked: Yes
```

2. **Customize pipeline variables** when triggering:

```yaml
variables:
  BROWSER: "chromium"        # chromium, firefox, webkit
  WORKERS: "4"               # Parallel workers
  RETRIES: "1"               # Retry count
  TEST_FILE: ""              # Specific file (empty = all)
  TAGS: "@smoke"             # Tag filter (empty = all)
```

3. **For parallel sharding** (speed up large suites), uncomment the shard jobs in `.gitlab-ci.yml`.

4. **Reports** are deployed to GitLab Pages at:
   - `https://<group>.gitlab.io/<project>/playwright-report/`
   - `https://<group>.gitlab.io/<project>/allure-report/`

---

## 14. Genify Dashboard

A web-based dashboard for test management, available in the `tools/` folder.

### Starting the Dashboard

```bash
cd tools
npm install
npm start
# Open http://localhost:8000
```

### Dashboard Features

| Feature | Description |
|---|---|
| **Test Runner** | Select and run tests from a browser UI |
| **Executions** | View test run history |
| **Reports** | Links to Playwright HTML and Allure reports |
| **Script Generator** | AI-powered test script generation |
| **AI Failure Analyzer** | Send failures to Ollama LLM for root cause analysis |
| **Pipeline Watcher** | Monitor CI/CD pipeline status |
| **Smart Scheduler** | Schedule periodic test runs |

### Docker Deployment

```bash
cd tools
docker-compose up -d --build
```

---

## 15. Cursor AI Rules (For AI-Assisted Development)

The `.cursor/rules/` folder contains **6 rules** that automatically guide AI coding assistants:

| Rule File | What It Enforces |
|---|---|
| `qa-expert-automation.mdc` | POM-first spec generation, assertion strategy, test structure, prohibited patterns |
| `playwright-locators.mdc` | Selector priority order, anti-patterns, DOM type safety |
| `playwright-test.mdc` | Required imports, step structure, Allure wrapping, screenshot fixture |
| `playwright-page-object.mdc` | BasePage extension, readonly locators, method naming, wait strategy |
| `playwright-resilience.mdc` | StepRetryHelper pattern, recovery actions, wait rules |
| `code-reviewer.mdc` | Pre-push code review checklist (8 checks: POM, assertions, waits, security) |

These rules are **automatically active** when the project is opened in Cursor IDE.
They prevent common mistakes like hardcoding locators in spec files or using `waitForTimeout()`.

---

## 16. Do's and Don'ts — Quick Reference

### DO

| Practice | Why |
|---|---|
| All locators in Page Objects, never in spec files | Single point of maintenance |
| Use `expect.soft()` for UI validations | Test continues after failure, shows all issues |
| Use `expect()` (hard) for page load / navigation gates | Stop early if page doesn't load |
| `captureScreenshot()` after every step | Full visual evidence trail |
| Wrap every step in `allure.allure.step()` | "Failed At" reporting |
| Use `generateUniqueCustomer(workerIndex)` | Parallel-safe test data |
| Use `resilientClick()` for important actions | Auto-retry, spinner wait, overlay dismiss |
| Tag every test (`@e2e`, `@smoke`, `@critical`, etc.) | Selective execution |
| Import `test, expect` from `PageFixtures` | Access to all fixture injections |
| Keep credentials in `.env` or CI variables | Security |

### DON'T

| Anti-Pattern | Why It's Bad |
|---|---|
| `page.waitForTimeout(3000)` | Causes flaky tests — use element-based waits |
| `page.waitForLoadState('networkidle')` | SPAs never reach idle |
| `page.getByText(...)` in spec files | Locators belong in Page Objects |
| `expect(await locator.isVisible()).toBeTruthy()` | No auto-wait retry — use `await expect(locator).toBeVisible()` |
| Hardcoded customer data | Conflicts in parallel, data pollution |
| XPath selectors | Brittle, breaks on DOM changes |
| CSS class selectors (`.Mui-xxx`, `.css-abc`) | Generated names change |
| Defining `captureScreenshot` inline in specs | Use the fixture from `PageFixtures` |
| Creating new page object files unnecessarily | Add methods to existing POs |
| `page.screenshot()` without the framework helper | Missing URL bar, Allure attachment, disk save |

---

## 17. Troubleshooting & FAQ

### Q: Tests fail with "browser not found"

```bash
npx playwright install --with-deps
```

### Q: Tests pass locally but fail in CI

- Check that `HEADLESS=true` in CI (default)
- Ensure credentials are set in CI/CD variables
- Check `BASE_URL` is accessible from the CI runner
- Use `retries: 1` in CI (already configured in `playwright.config.ts`)

### Q: How do I debug a failing test?

```bash
# Option 1: Debug mode (Playwright Inspector)
npx playwright test tests/e2e/my-test.spec.ts --debug

# Option 2: UI mode (interactive test explorer with trace viewer)
npx playwright test --ui

# Option 3: View trace from failed test
npx playwright show-trace test-results/<test-folder>/trace.zip
```

### Q: Allure report is empty

1. Run tests first: `npx playwright test`
2. Then generate: `npm run allure:serve`
3. Ensure Java is installed: `java -version`

### Q: How do I run only my team's tests?

Use tags:

```bash
npx playwright test --grep "@my-feature"
```

### Q: Tests are slow — how to speed up?

1. **Parallel workers**: `npx playwright test --workers=8`
2. **Single browser**: `npx playwright test --project=chromium`
3. **Pre-authenticated state**: Enable `globalSetup` (Section 10.8)
4. **Skip screenshots in dev**: Set `screenshotOnAction(false)` on page objects
5. **Tag and run subset**: `npx playwright test --grep "@smoke"`

### Q: How do I add a new browser/device?

Edit `playwright.config.ts`:

```typescript
projects: [
  // ... existing ...
  {
    name: 'iphone-13',
    use: { ...devices['iPhone 13'] },
  },
  {
    name: 'galaxy-s9',
    use: { ...devices['Galaxy S9+'] },
  },
],
```

See all devices: `npx playwright show-devices`

### Q: Element is blocked by a cookie banner

The framework handles this automatically via `resilientClick()` and `dismissOverlayIfPresent()`.
If your app's banner isn't detected, update `OVERLAY_SELECTORS` in `BasePage.ts` (Section 7.4).

### Q: How do I handle file uploads?

```typescript
// In your Page Object:
async uploadFile(filePath: string): Promise<void> {
  logger.info(`Uploading file: ${filePath}`);
  await this.page.locator('input[type="file"]').setInputFiles(filePath);
}
```

### Q: How do I handle iframes?

```typescript
// In your Page Object:
async switchToIframe(iframeSelector: string): Promise<void> {
  const frame = this.page.frameLocator(iframeSelector);
  // Use frame.locator() to interact with elements inside the iframe
  await frame.locator('#submit-btn').click();
}
```

### Q: How do I mock an API response?

```typescript
// In your test (this is an allowed exception to the POM-first rule):
await page.route('**/api/endpoint', (route) => {
  return route.fulfill({
    status: 200,
    contentType: 'application/json',
    body: JSON.stringify({ data: 'mocked' }),
  });
});
```

---

## 18. Complete Workflow Example (End-to-End)

Here's the complete flow for adding a new feature test to your project:

### Step 1: Create the Page Object

`src/pages/ProfilePage.ts`:

```typescript
import { Page, Locator, expect } from '@playwright/test';
import { BasePage } from './BasePage';
import { logger } from '../utils/Logger';

export class ProfilePage extends BasePage {
  readonly heading: Locator;
  readonly nameField: Locator;
  readonly emailField: Locator;
  readonly saveButton: Locator;
  readonly successMessage: Locator;

  constructor(page: Page) {
    super(page);
    this.heading = page.getByRole('heading', { name: 'Profile' });
    this.nameField = page.getByLabel('Full name');
    this.emailField = page.getByLabel('Email address');
    this.saveButton = page.getByRole('button', { name: 'Save changes' });
    this.successMessage = page.getByText('Profile updated successfully');
  }

  async verifyPageLoaded(): Promise<void> {
    logger.info('Verifying profile page loaded');
    await expect(this.heading, 'Profile heading visible').toBeVisible();
  }

  async enterName(name: string): Promise<void> {
    logger.info(`Entering name: ${name}`);
    await this.fill(this.nameField, name);
  }

  async enterEmail(email: string): Promise<void> {
    logger.info(`Entering email: ${email}`);
    await this.fill(this.emailField, email);
  }

  async clickSave(): Promise<void> {
    logger.info('Clicking Save changes');
    await this.resilientClick(this.saveButton, { description: 'Save changes button' });
  }

  async verifySuccessMessage(): Promise<void> {
    logger.info('Verifying success message');
    await expect.soft(this.successMessage, 'Success message visible').toBeVisible();
  }
}
```

### Step 2: Export from Index

`src/pages/index.ts`:

```typescript
export { ProfilePage } from './ProfilePage';
```

### Step 3: Register Fixture

`src/fixtures/PageFixtures.ts`:

```typescript
import { ProfilePage } from '../pages/ProfilePage';

export interface PageFixtures {
  // ...
  profilePage: ProfilePage;
}

export const test = base.extend<PageFixtures>({
  // ...
  profilePage: async ({ page }, use) => {
    await use(new ProfilePage(page));
  },
});
```

### Step 4: Write the Test

`tests/e2e/profile-update.spec.ts`:

```typescript
import { test, expect } from '../../src/fixtures/PageFixtures';
import * as allure from 'allure-playwright';
import { logger } from '../../src/utils/Logger';
import { getCredentials } from '../../src/config/environment';
import { generateUniqueCustomer } from '../../src/data/TestData';

test.describe('Profile Update - E2E @e2e @profile @high', () => {
  test.beforeEach(async () => {
    await allure.allure.epic('User Management');
    await allure.allure.feature('Profile');
    await allure.allure.severity('normal');
  });

  test('User can update profile information @e2e @profile', async ({
    loginPage,
    profilePage,
    captureScreenshot,
  }, testInfo) => {
    await allure.allure.story('Edit Profile');
    const creds = getCredentials(testInfo.workerIndex);
    const customer = generateUniqueCustomer(testInfo.workerIndex);

    await allure.allure.step('Step 1: Login', async () => {
      logger.step(1, 'Login');
      await loginPage.goto();
      await loginPage.login(creds.username, creds.password);
      await captureScreenshot('01_Logged_In');
    });

    await allure.allure.step('Step 2: Navigate to profile', async () => {
      logger.step(2, 'Navigate to profile page');
      await profilePage.navigate('/profile');
      await profilePage.verifyPageLoaded();
      await captureScreenshot('02_Profile_Page');
    });

    await allure.allure.step('Step 3: Update profile', async () => {
      logger.step(3, 'Update profile fields');
      await profilePage.enterName(`${customer.firstName} ${customer.lastName}`);
      await profilePage.enterEmail(customer.email);
      await captureScreenshot('03_Fields_Filled');
    });

    await allure.allure.step('Step 4: Save and verify', async () => {
      logger.step(4, 'Save and verify success');
      await profilePage.clickSave();
      await profilePage.verifySuccessMessage();
      await captureScreenshot('04_Profile_Saved');
    });
  });
});
```

### Step 5: Run It

```bash
npx playwright test tests/e2e/profile-update.spec.ts --project=chromium
```

### Step 6: View Report

```bash
npx playwright show-report
```

---

## Author

**Rohit Singh** — [rohit.singh5@amdocs.com](mailto:rohit.singh5@amdocs.com)

## License

ISC
