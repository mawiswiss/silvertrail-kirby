# Leak check

This copy of Silvertrail's docs holds only what applies to Kirby. The other platforms have their own, listed in https://silvertrail.marcwieland.name/llms.txt.

The Leak check shows what a page loads from other servers before and after consent, so a site can see that nothing slips through. The same scenarios run in a Playwright suite.

## In the admin

A Panel user opens the Leak check at `/silvertrail/leak-check`, which the Privacy tab links to, and anyone without Panel access is sent to the Panel's login. It opens each page you list in a frame, as a first-time visitor, and scans as if Silvertrail were on, also while `enabled` is off. Its choices are not recorded.

It looks at every page four times: before a choice, after declining, after agreeing to everything, and after loading the page again with that consent. Then it agrees to each service on its own. The report shows:

- What needs guarding: every other server contacted before a choice or after declining, with what to do about it.
- Each service, whether it stays quiet until the visitor agrees, whether it then starts at once, and whether agreeing to it also starts another service. Two services that grant the same Consent Mode type do that, such as Google Tag Manager next to Google Analytics.
- Services that start only after a reload. That happens when server code checks the choice before printing a tag, or when a gated script waits for `DOMContentLoaded`, which has passed by the time the visitor agrees. A visitor who agrees then misses the service until the next page.
- Hosts contacted after agreeing that no service lists, with the service that seems to own them.

## On the shell

`kirby silvertrail:html-check` renders the home page and the listed pages, or the page IDs it gets separated by commas, and lists what their HTML loads from other hosts before consent: scripts, frames, styles, fonts, images and media, each with the service it belongs to. `--url` names the site's address when the config has no `url`, so the command can tell the site's own files apart.

It runs no JavaScript, so a clean result says nothing about what scripts load once they run. The Leak check in the Panel and the Playwright helpers [below](#in-ci) see that.

## In CI

`testing/expect-no-leaks.mjs` runs the same scenarios in a Playwright suite. Import it from the plugin's or the package's folder, because it shares the analysis in `assets/scan-findings.js`, and use a fresh browser context, so no consent cookie is set.

```js
import { expectConsentWorks } from '../site/plugins/silvertrail/testing/expect-no-leaks.mjs';
```

Then:

```js
test('consent works on the pages that matter', async ({ page }) => {
	await expectConsentWorks(page, ['/', '/contact/'], { allow: ['cdn.example.com'] });
});
```

| Function | Does |
| --- | --- |
| `expectConsentWorks(page, urls, { allow, wait })` | Runs every scenario on each page and fails with one line per finding. |
| `checkConsent(page, urls, { wait })` | Runs the same scenarios and returns the findings instead of failing, in the shape the Leak check's report uses. |
| `describeFindings(result, { allow })` | Turns the findings of `checkConsent` into the lines `expectConsentWorks` fails with. |
| `expectNoLeaks(page, url, { allow, wait })` | Checks only the first visit and fails when the page contacts another host. |
| `collectLeaks(page, url, { allow, wait })` | Returns the other hosts a first visit contacts, sorted. |

`allow` lists hosts, or service IDs for `expectConsentWorks` and `describeFindings`, that may load. A host also allows its subdomains. `wait` is the time in milliseconds to wait after each load or choice for late requests, 1500 by default. The page needs Silvertrail running, or `checkConsent` throws.
