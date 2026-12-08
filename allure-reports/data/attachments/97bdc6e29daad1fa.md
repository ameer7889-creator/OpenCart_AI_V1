# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: web/login-data-driven.spec.ts >> Login Data Driven - Invalid login [row 3] @datadriven @master @web
- Location: tests/web/login-data-driven.spec.ts:29:5

# Error details

```
Error: page.goto: net::ERR_CONNECTION_REFUSED at http://localhost/opencart/upload/
Call log:
  - navigating to "http://localhost/opencart/upload/", waiting until "load"

```

# Page snapshot

```yaml
- generic [ref=f5e3]:
  - generic [ref=f5e6]:
    - heading "This site can’t be reached" [level=1] [ref=f5e7]
    - paragraph [ref=f5e8]:
      - strong [ref=f5e9]: localhost
      - text: refused to connect.
    - generic [ref=f5e10]:
      - paragraph [ref=f5e11]: "Try:"
      - list [ref=f5e12]:
        - listitem [ref=f5e13]: Checking the connection
        - listitem [ref=f5e14]:
          - link "Checking the proxy and the firewall" [ref=f5e15] [cursor=pointer]:
            - /url: "#buttons"
    - generic [ref=f5e16]: ERR_CONNECTION_REFUSED
  - generic [ref=f5e17]:
    - button "Reload" [ref=f5e19] [cursor=pointer]
    - button "Details" [ref=f5e20] [cursor=pointer]
```

# Test source

```ts
  1  | import { test as base } from '@playwright/test';
  2  | import dotenv from 'dotenv';
  3  | 
  4  | import { HomePage } from '../pages/HomePage';
  5  | import { RegisterPage } from '../pages/RegisterPage';
  6  | import { LoginPage } from '../pages/LoginPage';
  7  | import { MyAccountPage } from '../pages/MyAccountPage';
  8  | import { SuccessPage } from '../pages/SuccessPage';
  9  | import { LogoutPage } from '../pages/LogoutPage';
  10 | import { SearchResultsPage } from '../pages/SearchResultsPage';
  11 | import { ProductPage } from '../pages/ProductPage';
  12 | import { CartPage } from '../pages/CartPage';
  13 | import { AdminLoginPage } from '../pages/AdminLoginPage';
  14 | import { AdminCustomersPage } from '../pages/AdminCustomersPage';
  15 | import { AdminCustomerEditPage } from '../pages/AdminCustomerEditPage';
  16 | 
  17 | dotenv.config();
  18 | 
  19 | const APP_URL = process.env.WEB_APP_URL || 'http://localhost/opencart/upload/';
  20 | 
  21 | type PageFixtures = {
  22 |     homePage: HomePage;
  23 |     registerPage: RegisterPage;
  24 |     loginPage: LoginPage;
  25 |     myAccountPage: MyAccountPage;
  26 |     successPage: SuccessPage;
  27 |     logoutPage: LogoutPage;
  28 |     searchResultsPage: SearchResultsPage;
  29 |     productPage: ProductPage;
  30 |     cartPage: CartPage;
  31 |     adminLoginPage: AdminLoginPage;
  32 |     adminCustomersPage: AdminCustomersPage;
  33 |     adminCustomerEditPage: AdminCustomerEditPage;
  34 | };
  35 | 
  36 | export const test = base.extend<PageFixtures>({
  37 |     homePage: async ({ page }, use) => {
> 38 |         await page.goto(APP_URL);
     |                    ^ Error: page.goto: net::ERR_CONNECTION_REFUSED at http://localhost/opencart/upload/
  39 |         await use(new HomePage(page));
  40 |     },
  41 |     registerPage: async ({ page }, use) => {
  42 |         await use(new RegisterPage(page));
  43 |     },
  44 |     loginPage: async ({ page }, use) => {
  45 |         await use(new LoginPage(page));
  46 |     },
  47 |     myAccountPage: async ({ page }, use) => {
  48 |         await use(new MyAccountPage(page));
  49 |     },
  50 |     successPage: async ({ page }, use) => {
  51 |         await use(new SuccessPage(page));
  52 |     },
  53 |     logoutPage: async ({ page }, use) => {
  54 |         await use(new LogoutPage(page));
  55 |     },
  56 |     searchResultsPage: async ({ page }, use) => {
  57 |         await use(new SearchResultsPage(page));
  58 |     },
  59 |     productPage: async ({ page }, use) => {
  60 |         await use(new ProductPage(page));
  61 |     },
  62 |     cartPage: async ({ page }, use) => {
  63 |         await use(new CartPage(page));
  64 |     },
  65 |     adminLoginPage: async ({ page }, use) => {
  66 |         await use(new AdminLoginPage(page));
  67 |     },
  68 |     adminCustomersPage: async ({ page }, use) => {
  69 |         await use(new AdminCustomersPage(page));
  70 |     },
  71 |     adminCustomerEditPage: async ({ page }, use) => {
  72 |         await use(new AdminCustomerEditPage(page));
  73 |     },
  74 | });
  75 | 
  76 | export { expect } from '@playwright/test';
```