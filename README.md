# Playwright POM Framework — Base Template

A production-ready **Playwright + TypeScript** test automation framework using the **Page Object Model (POM)** pattern. Clone this repo and start writing tests immediately.

## Features

- **Page Object Model** with abstract `BasePage` (resilient clicks, spinner waits, screenshot capture)
- **Playwright Test Fixtures** for dependency injection of page objects
- **Allure Reporting** with screenshots at every step, URL bar overlay, and disk save
- **Self-Healing Engine** that auto-diagnoses broken locators and applies fixes at runtime
- **Step Retry Helper** with detailed failure diagnostics and recovery actions
- **Credential Pool** pattern for parallel execution (supports env vars, JSON, and numbered creds)
- **API Testing Layer** with generic `ApiClient` wrapping Playwright's `APIRequestContext`
- **Network Mocking** examples using `page.route()` for testing without external dependencies
- **Global Setup/Teardown** for pre-authenticated storage state reuse
- **Email Reporter** generating Outlook-safe HTML and interactive full reports from JSON results
- **Accessibility Testing** with `@axe-core/playwright` for WCAG 2.1 compliance scanning
- **Data-Driven Testing** with parameterized test examples
- **Cursor Rules** (6 rules) for AI-assisted development — POM enforcement, locator standards, resilience patterns, code review checklist
- **Genify Dashboard** with Test Runner, Reports, Script Generator, and AI Failure Analyzer
- **GitLab CI/CD** template with sharding, Allure report generation, and GitLab Pages deploy
- **Docker Support** for the dashboard via docker-compose

## Quick Start

```bash
# 1. Clone the template
git clone <this-repo-url> my-project
cd my-project

# 2. Install dependencies
npm install
npx playwright install --with-deps

# 3. Copy and configure environment
cp .env.example .env
# Edit .env with your app's BASE_URL and credentials

# 4. Run the sample tests
npx playwright test

# 5. View reports
npx playwright show-report
# or: npm run allure:serve
```

## Project Structure

```
playwright-base-framework/
  .cursor/
    rules/              6 Cursor rules (QA expert, locators, test standards, POM, resilience, code reviewer)
  src/
    api/                ApiClient.ts (generic REST client wrapping Playwright APIRequestContext)
    pages/              BasePage.ts + sample SauceDemo Page Objects
    fixtures/           PageFixtures.ts (PO injection + screenshot fixture)
    utils/              Logger, StepRetryHelper, SelfHealer, WaitHelper, AllureHelper
    config/             environment.ts (typed env config + credential pool)
    data/               TestData.ts (unique data generators)
    mocks/              mock-data.ts (mock API responses for page.route())
    global-setup.ts     Pre-authenticated storage state (opt-in)
    global-teardown.ts  Cleanup after all tests (opt-in)
  tests/
    e2e/                login-flow, product-purchase, api-example, network-mocking
    smoke/              add-to-cart.spec.ts
    a11y/               accessibility.spec.ts (WCAG 2.1 axe-core scanning)
    data-driven/        parameterized-login.spec.ts (data-driven pattern)
  scripts/              generate-email-report.js (email + interactive HTML reports)
  tools/                Genify Dashboard (Test Runner, Reports, Script Generator, AI Analyzer)
  playwright.config.ts  Multi-browser configuration (global setup hooks commented out)
  .gitlab-ci.yml        CI/CD pipeline template
  .env.example          Environment variable template
```

## Onboarding a New Project

### Step 1: Update Base URL

Edit `.env` and `playwright.config.ts`:

```env
BASE_URL=https://your-app.example.com
```

### Step 2: Replace Sample Page Objects

The template includes 4 SauceDemo page objects as examples. Replace them with your app's pages:

1. Create your page classes extending `BasePage` in `src/pages/`
2. Use `getByRole()` > `getByTestId()` > `getByText()` selector priority
3. Add them to `src/pages/index.ts`
4. Register them as fixtures in `src/fixtures/PageFixtures.ts`

```typescript
// src/pages/YourPage.ts
import { Page, Locator, expect } from '@playwright/test';
import { BasePage } from './BasePage';
import { logger } from '../utils/Logger';

export class YourPage extends BasePage {
  readonly heading: Locator;
  readonly submitButton: Locator;

  constructor(page: Page) {
    super(page);
    this.heading = page.getByRole('heading', { name: 'Welcome' });
    this.submitButton = page.getByRole('button', { name: 'Submit' });
  }

  async verifyPageLoaded(): Promise<void> {
    logger.info('Verifying page loaded');
    await expect(this.heading, 'Page heading visible').toBeVisible();
  }

  async clickSubmit(): Promise<void> {
    logger.info('Clicking Submit');
    await this.resilientClick(this.submitButton, { description: 'Submit button' });
  }
}
```

### Step 3: Configure Spinners/Overlays

Edit `SPINNER_SELECTORS` and `OVERLAY_SELECTORS` in `src/pages/BasePage.ts` to match your app:

```typescript
export const SPINNER_SELECTORS = [
  '.your-spinner-class',
  '#your-loader-id',
  '[class*="loading"]',
] as const;
```

### Step 4: Set Up Credentials

**Local development:**

```env
# .env (gitignored)
APP_USERNAME=your_user
APP_PASSWORD=your_pass
```

**CI/CD (GitLab):**

Set `CREDENTIALS_JSON` in GitLab CI/CD Variables:
```json
[{"username":"user1","password":"pass1"},{"username":"user2","password":"pass2"}]
```

### Step 5: Write Tests

Follow the test pattern in the sample specs:

```typescript
import { test, expect } from '../../src/fixtures/PageFixtures';
import * as allure from 'allure-playwright';
import { logger } from '../../src/utils/Logger';

test.describe('Your Feature @e2e @feature', () => {
  test('Your test @e2e', async ({
    yourPage,            // PO from fixtures
    captureScreenshot,   // Screenshot fixture (saves to Allure + disk)
  }, testInfo) => {
    await allure.allure.step('Step 1: Navigate', async () => {
      logger.step(1, 'Navigate');
      await yourPage.goto();
      await captureScreenshot('01_Page_Loaded');
    });
  });
});
```

## Key Conventions

| Rule | Why |
|------|-----|
| ALL locators in Page Objects, NEVER in specs | Single maintenance point |
| `expect.soft()` for UI validations | Test continues after failure |
| `expect()` (hard) for navigation gates only | Test stops if page can't load |
| `captureScreenshot()` after every step | Full visual evidence |
| `allure.step()` wrapping every step | "Failed At" reporting |
| `generateUniqueCustomer(workerIndex)` | Parallel-safe test data |
| NEVER use `page.waitForTimeout()` | Causes flaky tests |

## Available npm Scripts

| Command | Description |
|---------|-------------|
| `npm test` | Run all tests |
| `npm run test:e2e` | Run E2E tests on Chromium |
| `npm run test:smoke` | Run smoke tests on Chromium |
| `npm run test:a11y` | Run accessibility tests |
| `npm run test:api` | Run API tests |
| `npm run test:headed` | Run tests in headed browser |
| `npm run test:debug` | Run in debug mode (step through) |
| `npm run test:ui` | Open Playwright UI mode |
| `npm run test:report` | Show Playwright HTML report |
| `npm run allure:serve` | Generate & open Allure report |
| `npm run report:email` | Generate email + interactive HTML reports |
| `npm run typecheck` | TypeScript compilation check |
| `npm run lint` | Run ESLint |
| `npm run format` | Format code with Prettier |

## Cursor Rules

The `.cursor/rules/` folder contains **6 rules** that guide AI assistants (Cursor, Copilot, etc.) to follow framework conventions:

| Rule File | Scope | Key Enforcement |
|-----------|-------|-----------------|
| `qa-expert-automation.mdc` | All `.ts` files (always on) | POM-first spec generation, assertion strategy, test structure, prohibited patterns |
| `playwright-locators.mdc` | All `.ts` files | Selector priority (getByRole > getByTestId > getByText), anti-patterns, DOM type safety |
| `playwright-test.mdc` | `tests/**/*.spec.ts` | Required imports, step structure, allure wrapping, screenshot fixture, banned patterns |
| `playwright-page-object.mdc` | `src/pages/*.ts` | BasePage extension, readonly locators, resilientClick, method naming, wait strategy |
| `playwright-resilience.mdc` | All `.ts` files | StepRetryHelper pattern, recovery actions, screenshot safety, wait rules |
| `code-reviewer.mdc` | All `.ts` files (always on) | Pre-push code review checklist (8 checks: POM, assertions, waits, security, structure) |

These rules are automatically picked up when the project is opened in Cursor.

## Dashboard

```bash
cd tools
npm install
npm start
# Open http://localhost:8000
```

Features:
- **Test Runner**: Select and run tests from the browser
- **Executions**: View test run history
- **Reports**: Links to Playwright HTML and Allure reports
- **Script Generator**: AI-powered test script generation
- **AI Failure Analyzer**: Send failures to Ollama LLM for root cause analysis

## CI/CD

The `.gitlab-ci.yml` template includes:
- `build` stage: npm install + Playwright browser install
- `test` stage: configurable browser, workers, retries, test file, and tags
- `report` stage: Allure report generation
- `deploy` stage: GitLab Pages (Playwright + Allure reports)

Override variables when triggering pipelines:
```yaml
variables:
  BROWSER: "firefox"
  WORKERS: "8"
  TEST_FILE: "tests/e2e/login-flow.spec.ts"
  TAGS: "@smoke"
```

## Author

**Rohit Singh** — [rohit.singh5@amdocs.com](mailto:rohit.singh5@amdocs.com)

## License

ISC
