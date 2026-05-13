# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: verify_pages.spec.js >> capture screenshots of all pages
- Location: verify_pages.spec.js:3:5

# Error details

```
Error: page.goto: Navigation to "http://localhost:5173/" is interrupted by another navigation to "http://localhost:5173/"
Call log:
  - navigating to "http://localhost:5173/", waiting until "load"

```

# Page snapshot

```yaml
- generic [ref=e3]:
  - img [ref=e5]
  - paragraph [ref=e9]: Loading VisionAttend…
```

# Test source

```ts
  1  | import { test, expect } from '@playwright/test';
  2  |
  3  | test('capture screenshots of all pages', async ({ page }) => {
  4  |   // Login
  5  |   await page.goto('http://localhost:5173/login');
  6  |   await page.fill('input[type="text"]', 'admin');
  7  |   await page.fill('input[type="password"]', 'VisionAdmin@2026');
  8  |   await page.click('button[type="submit"]');
  9  |   await page.waitForURL('http://localhost:5173/');
  10 |
  11 |   const pages = [
  12 |     { name: 'dashboard', url: '/' },
  13 |     { name: 'attendance', url: '/attendance' },
  14 |     { name: 'undetected', url: '/undetected-faces' },
  15 |     { name: 'persons', url: '/persons' },
  16 |     { name: 'training', url: '/training' },
  17 |     { name: 'audit', url: '/audit-logs' },
  18 |     { name: 'users', url: '/admin/users' },
  19 |   ];
  20 |
  21 |   for (const p of pages) {
> 22 |     await page.goto(`http://localhost:5173${p.url}`);
     |                ^ Error: page.goto: Navigation to "http://localhost:5173/" is interrupted by another navigation to "http://localhost:5173/"
  23 |     // Wait for content to load or just wait a bit for animations
  24 |     await page.waitForTimeout(1000);
  25 |     await page.screenshot({ path: `screenshots/page-${p.name}.png`, fullPage: true });
  26 |   }
  27 | });
  28 |
```