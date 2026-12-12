# A23. `playwright.config.js` template

Part of [Step 7: Test](README.md). Save as `playwright.config.js` in the frontend repo.

```js
import { defineConfig } from "@playwright/test";

export default defineConfig({
  testDir: "./tests",
  testMatch: "**/*.spec.js",
  outputDir: ".context/test-results",
  reporter: "list",
  projects: [
    { name: "chromium", use: { browserName: "chromium" } },
    { name: "webkit-mobile", testMatch: /mobile\.spec\.js/, use: { browserName: "webkit" } },
  ],
  use: {
    baseURL: "http://127.0.0.1:4174",
    viewport: { width: 1440, height: 1000 },
    screenshot: "only-on-failure",
  },
  webServer: {
    command: "python3 -m http.server 4174 --bind 127.0.0.1 --directory dist",
    url: "http://127.0.0.1:4174",
    reuseExistingServer: !process.env.CI,
  },
});
```

`package.json` scripts: `"test": "npm run test:unit && npm run build && playwright test"`
and `"test:unit": "node --test tests/unit/*.test.mjs"`. Use ARIA roles and accessible
names as selectors, not CSS positions.
