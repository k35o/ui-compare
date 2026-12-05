---
"ui-compare": patch
---

When Chromium is missing, the error names the command that installs it for the Playwright that ui-compare depends on, such as `node ".../node_modules/playwright/cli.js" install chromium`, instead of `npx playwright install chromium`, which can fetch another Playwright whose Chromium build does not match.
