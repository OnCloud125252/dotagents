# Browser Tools

Two kinds of browser tools are available: Yab (`yab-browser_*` tools) and the Playwright MCP servers (`Playwright:*`).
Pick one by the task, not by trial.

## Pick the tool

- **Use Yab to read and work in web pages.**
  Use it for a page that needs the user's sign-ins, for an action on a site, and for a screenshot that the user wants to see.
  Load the `yab-browser` skill first.
- **Use `Playwright:Chrome:Headless` for scripted checks.**
  Use it when the task runs code in the page: layout measurements, a loop over viewport sizes, cookies set by code, or many pages in one call.
  `browser_run_code_unsafe` runs such code in one call.
- **Use `Playwright:Firefox` or `Playwright:WebKit` only to compare browser engines.**
  They are not a fallback when Chromium fails.
- **Use `Playwright:Chrome` only when the user must see the browser window.**
- **Use Playwright for a 1Password login.**
  The `op-login` skill works only with `Playwright:Chrome` and `Playwright:Chrome:Headless`.

## Playwright

- **Serve a local file over HTTP.**
  Playwright blocks the `file:` protocol.
- **Close the browser when the check is done.**
  Call `browser_close`.
- **Install the browser when Playwright says it is not installed.**
  The error `Browser "<browser>" is not installed` means that the `@playwright/mcp` version needs a browser build that is not in the cache.
  Read `<version>` from the server `args` in the MCP adapter config.
  Then run `bunx @playwright/mcp@<version> install-browser <browser>`.
  Do not use `npx` or `@latest`, because they can install the build for a different version.
  Do not try the other Playwright servers instead.
- **Keep `@playwright/mcp` pinned to one version.**
  Never change it to `@latest`.
  A new release can need a new browser build, and then every call fails until someone installs that build.
- **Upgrade all Playwright servers together.**
  Change `<version>` in every `Playwright:*` server.
  Then run `bunx @playwright/mcp@<version> install-browser chromium chromium-headless-shell firefox webkit`.
  Test one page in each server before you finish.
