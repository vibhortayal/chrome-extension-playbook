---
name: "chrome-extension-playbook"
description: "Engineering playbook for Chrome (MV3) extensions: setup, tests, logging, debugging, data migrations, lint, CI, releases and docs. Use with the chrome-extensions skill."
---

# Chrome extension playbook

This skill covers the engineering side of an extension: how it is built, tested, observed and released. It does not repeat API rules or store rules.

Use it whenever you start a new Chrome extension, add a feature or fix a bug in one, review an extension PR, prepare an extension release, or the user asks about extension quality, tests, regressions, logging, debugging or best practices, even if they do not say "playbook".

**Load the `chrome-extensions` skill (Modern Web Guidance) as well** when you write extension code or prepare a store listing. That skill is Google's own and holds the current API pitfalls (service worker state, `activeTab`, side panel, CSP, icons) and the Chrome Web Store work (`CHROMEWEBSTORE.md`, permission reasons, privacy policy). If it is not installed, say so and follow the official docs at developer.chrome.com/docs/extensions.

Why this split: API rules change with Chrome releases and Google keeps its skill current. The practices here change slowly and are the part most extensions skip, which is where most regressions and lost user data come from.

## How to use this skill

- **New extension:** set up everything in "Starter template" before the first feature. Each item is cheap on day one and costly to add later.
- **Change to an existing extension:** read "Architecture rules", make the change, then run "Before you open a PR".
- **Review:** use "Before you open a PR" as the review list, and the gap list approach in "Auditing an existing extension".
- **Release:** follow "Releases".

Keep changes small and reversible. When a practice here does not fit the project, say why in the PR rather than skipping it silently.

## Starter template

Set up these on day one:

```
my-extension/
  manifest.json          # MV3, smallest permissions, explicit content_security_policy
  src/
    worker/              # service worker: events, chrome.* calls, sensitive work
    content/             # content scripts: page DOM only, no secrets
    ui/                  # popup, options, side panel pages
    lib/                 # pure logic: no chrome.* calls, fully unit tested
    shared/
      messages.js        # every message type, its validator, allowed senders
      storage.js         # every storage key, defaults, schemaVersion, migrations
      log.js             # logger with levels + local error buffer
  test/
    unit/                # lib/ and shared/ with a fake chrome
    e2e/                 # real Chromium with the extension loaded
    fixtures/            # saved data from each past release (for update tests)
  scripts/release.mjs    # build clean zip, check version bump
  docs/ARCHITECTURE.md
  CHANGELOG.md
  CHROMEWEBSTORE.md      # created by the chrome-extensions skill
  README.md
  package.json + package-lock.json
  .github/workflows/ci.yml
  .github/dependabot.yml
```

Checklist:

- [ ] Manifest V3; only the permissions the first feature needs; extra features use `optional_permissions` / `optional_host_permissions`
- [ ] Explicit `content_security_policy` for extension pages; no remote code
- [ ] `shared/messages.js`, `shared/storage.js`, `shared/log.js` exist before the first feature
- [ ] TypeScript, or plain JS with `// @ts-check` and `tsc --checkJs` using `@types/chrome`
- [ ] ESLint and Prettier; `package-lock.json` committed; CI uses `npm ci`
- [ ] Unit tests, Playwright e2e tests, one service-worker-stop test, one update-path test
- [ ] CI runs lint, types and all tests on every push and blocks merge on failure
- [ ] README, `docs/ARCHITECTURE.md`, `CHANGELOG.md`
- [ ] Release script
- [ ] For agent work: Chrome DevTools MCP with `--categoryExtensions` if available

A framework such as WXT (wxt.dev) gives TypeScript, a build step, hot reload and an in-memory fake browser for tests. It is a good default for a new extension. For an existing plain-JS extension, do not migrate just for this; add `checkJs` instead.

## Architecture rules

- **Three trust levels.** The service worker is trusted. Extension pages (popup, options, side panel) are trusted. Content scripts run next to hostile page code: treat every message from them as attacker-controlled. Keep secrets, API keys and browsing history out of content scripts.
- **One message contract.** Every message type lives in `shared/messages.js` with a validator (types, lengths, allowed values) and the senders allowed to send it (`sender.tab` present for content scripts, `sender.url` starting with `chrome.runtime.getURL('')` for extension pages). The worker's `onMessage` rejects anything that fails. Content scripts must not be able to make the worker fetch any URL or pass any argument to a `chrome.*` API.
- **One storage contract.** Every key, its shape and default lives in `shared/storage.js`. Nothing else calls `chrome.storage` with string keys. This is what makes migrations possible.
- **Pure logic in `lib/`.** No `chrome.*` calls there. Pass in what it needs (dependency injection). This keeps most logic unit-testable without mocks.
- **The worker can stop at any time** (30 s idle). No state in globals except caches you can rebuild; listeners registered at the top level of the worker script; `chrome.alarms` instead of timers.
- **Small files.** Split a file when it passes about 400 lines or does more than one job. Large files are hard to review and hard for an agent to edit safely.
- **One purpose.** Before adding a feature, ask if it fits the extension's single purpose (Chrome Web Store rule). If not, propose a second extension that shares `lib/`.

## Stored data: versioning and migrations

Lost or broken user data is the worst extension bug, because you cannot get it back. Every extension that stores data gets a schema version from day one.

```js
// shared/storage.js  (ES module: set "type": "module" on background in manifest.json)
import { logger } from './log.js';
const log = logger('storage');

export const SCHEMA_VERSION = 2;

// Each step upgrades from (v - 1) to v. Steps must be safe to run twice.
const MIGRATIONS = {
  2: async () => {
    const { notes = [] } = await chrome.storage.local.get('notes');
    const byPage = {};
    for (const n of notes) (byPage[n.url] ||= []).push(n);
    await chrome.storage.local.set({ 'notes:v2': byPage }); // write new data first
    // remove old key only in the NEXT schema version, after one release in the wild
  },
};

let ready;
export function migrate() {
  ready ||= (async () => {
    const { schemaVersion = 1 } = await chrome.storage.local.get('schemaVersion');
    for (let v = schemaVersion + 1; v <= SCHEMA_VERSION; v++) {
      try {
        await MIGRATIONS[v]();
        await chrome.storage.local.set({ schemaVersion: v });
      } catch (err) {
        log.error('migration failed', { to: v, err });
        throw err; // stop: never run later steps on half-migrated data
      }
    }
  })();
  return ready;
}

// Call before any read in the worker, so an event that wakes the worker
// before onInstalled finishes still sees migrated data.
export async function get(key) { await migrate(); return (await chrome.storage.local.get(key))[key]; }
```

```js
// worker/index.js (top level)
chrome.runtime.onInstalled.addListener(({ reason }) => {
  if (reason === 'install' || reason === 'update') migrate();
});
```

Rules:

- Write new data before deleting old data. Keep the old key for one release.
- Each step is idempotent (safe to run twice), because the worker can stop mid-migration.
- Every release that changes a stored shape adds a step and a fixture in `test/fixtures/` (real data saved from the last release), plus an update-path test.
- Versioned formats that leave the extension (share links, exports) also carry a version field and a reader for every past version.
- Give users export and delete for their data.

## Logging and diagnostics

Silent failures are the second most common reason nobody can explain a bug. Every caught error leaves a trace.

```js
// shared/log.js
const LEVELS = { error: 0, warn: 1, info: 2, debug: 3 };
let level = 'warn';
chrome.storage.local.get('debug').then(({ debug }) => { if (debug) level = 'debug'; });

const MAX = 200;
async function remember(entry) {
  try {
    const { 'diag:errors': list = [] } = await chrome.storage.local.get('diag:errors');
    list.push(entry);
    await chrome.storage.local.set({ 'diag:errors': list.slice(-MAX) });
  } catch { /* storage full or worker stopping: console still has it */ }
}

function out(lvl, ctx) {
  return (msg, data = {}) => {
    if (LEVELS[lvl] > LEVELS[level]) return;
    const err = data.err;
    const safe = { ...data, err: err ? { name: err.name, message: String(err.message).slice(0, 300) } : undefined };
    console[lvl === 'debug' ? 'log' : lvl](`[${ctx}] ${msg}`, safe);
    if (lvl === 'error' || lvl === 'warn') remember({ t: Date.now(), lvl, ctx, msg, err: safe.err, v: chrome.runtime.getManifest().version });
  };
}

export const logger = (ctx) => ({ error: out('error', ctx), warn: out('warn', ctx), info: out('info', ctx), debug: out('debug', ctx) });
```

Rules:

- **No empty `catch`.** At minimum `log.warn('what failed', { err })`. If an error is truly expected (page blocks `history.replaceState`), log it at `debug` with a comment that says why.
- **Levels:** `error` = a feature failed for the user; `warn` = something odd that we recovered from; `info` = lifecycle (install, update, migration done); `debug` = detail, off by default.
- **Debug switch** in the options page sets `debug: true` in storage.
- **"Copy diagnostics" button** in the options page: copies version, Chrome version, enabled features, granted permissions and the last 200 errors. This is how you debug a problem on a real machine with no server.
- **Never log** page text, user notes or copied content, full URLs with query strings (keep origin only), tokens, keys. Logs end up pasted into bug reports.
- **Remote error reporting is optional and must be opt-in.** If used, do not init an SDK globally in content scripts: it mixes your errors with the page's. Sentry's guide for browser extensions uses a manual `BrowserClient` and `Scope`. State it in the privacy policy.

## Debugging

Tell the user (or check yourself) where each log lands:

- **Service worker:** chrome://extensions, the "service worker" link under Inspect views. Errors and warnings also show on the extension's **Errors** button.
- **Popup and extension pages:** right-click, Inspect.
- **Content scripts:** the web page's own DevTools; pick the extension in the context dropdown next to "top". These errors do not show on the Errors button.
- **Lifecycle bugs:** close the worker's DevTools first. An open inspector keeps the worker alive and hides "state lost after stop" bugs. Use the Application panel, Service workers, to stop it by hand.
- **Agent debugging:** Chrome DevTools MCP with `--categoryExtensions` can install, reload and trigger the extension and read console messages. It needs an absolute path to the unpacked folder inside its workspace roots.

When a bug is reported: reproduce with debug on, read diagnostics, write a failing test, then fix (see superpowers:systematic-debugging if available).

## Testing

Four layers. Each catches bugs the others miss.

1. **Unit tests** (`node --test`, Vitest or Jest) for `lib/` and `shared/`. Use a small fake `chrome` (or WXT's `fakeBrowser`) for storage and messages. Fast; run on every save.
2. **Real-browser tests** (Playwright) with the extension loaded:
   - `chromium.launchPersistentContext(dir, { channel: 'chromium', args: ['--disable-extensions-except=' + ext, '--load-extension=' + ext] })`; extension id from `serviceWorker.url().split('/')[2]`.
   - Serve fake sites from the test (no internet, no real sites).
   - Assert what the user sees, not internal state, so refactors do not break tests.
   - Open extension pages by URL (`chrome-extension://<id>/popup.html`).
3. **Service-worker-stop test:** do an action, stop the worker, do the next action, check it still works and state is intact. This is the most common Manifest V3 bug and normal tests miss it. Puppeteer: `worker.close()` (v22.1+), per Chrome's guide. Playwright: open a CDP session and call `Target.closeTarget` on the worker's target (check the exact steps on your Playwright version; fall back to Puppeteer for this one test if needed).
4. **Update-path test:** load a fixture saved from the last release into storage with `schemaVersion` of that release, start the new build, check the data reads correctly and `schemaVersion` is current.

Also:

- **Test the shipped manifest.** If tests use a build with extra permissions (because a test cannot click Chrome's permission prompt), keep at least one test group on an exact copy of the shipped build.
- **Hostile input tests** for anything a page or a link can feed in: HTML in text, bad colors, foreign image URLs, oversized input.
- **Regression rule:** every bug fix adds a test that fails before the fix.
- **Hard pages:** `chrome://` pages, a strict-CSP site, a page that changes layout after load.
- Keep e2e tests deterministic: no fixed sleeps where a wait-for-condition works; keep traces and screenshots on failure.
- **Host page shortcuts:** sites like Gmail use one-letter shortcuts that eat keys typed into injected UI. Isolate injected inputs (iframe or stopPropagation on key events) and keep an e2e test on a page that binds single-key shortcuts.
- **Removing your own iframe:** removing the extension's iframe synchronously inside its own key or click handler (Escape, Enter, a click) can hang the page on slower CI machines. Remove it on the next task (about 50 ms later).
- **Prove a flake fix:** run the suspect tests with `--repeat-each=10` (hundreds of runs) before you call a flake fixed.
- **Side panels and re-render races:** a panel that re-renders on navigation can draw its list twice. Guard renders with a token or clear before drawing, and test a navigation while the panel is open.
- **Local green is not CI green:** run every suite locally before each commit, then check CI on the PR's head commit before merging. CI machines are slower and expose timing bugs.

## Code quality and tooling

- ESLint (recommended rules plus `no-empty` and `no-unsanitized` or equivalent for `innerHTML`), Prettier.
- Type checking: TypeScript, or `// @ts-check` + `tsc --noEmit --checkJs` with `@types/chrome`. Catches wrong API calls and wrong message shapes without running the code.
- `package-lock.json` committed; CI uses `npm ci`, never `npm install`.
- Dependabot (or Renovate) for npm and GitHub Actions; `npm audit --omit=dev` in CI. Keep runtime dependencies near zero: each one ships to every user.
- Scripts in `package.json`: `lint`, `typecheck`, `test`, `test:e2e`, `check` (all of them), `release`.

## CI

One workflow on every push and pull request:

1. `npm ci`
2. `npm run lint` and `npm run typecheck`
3. `npm test` (unit)
4. `npx playwright install --with-deps chromium` and `npm run test:e2e` (headless Chromium can load extensions with Playwright's `chromium` channel)
5. Upload the Playwright report and traces on failure
6. On tags: run `npm run release` and attach the zip to the GitHub release

Protect `main`: require the workflow to pass before merge.

## Security and privacy checks

Detail lives in the `chrome-extensions` skill and Chrome's "Stay secure" and "Protect user privacy" pages. Check at least:

- No `innerHTML`, `outerHTML`, `insertAdjacentHTML` or `document.write` with any dynamic value; build nodes and use `textContent`.
- No `eval`, `new Function` or remote code.
- Injected UI lives in a (closed) Shadow DOM.
- `web_accessible_resources` and `externally_connectable` as small as possible.
- Features that record browsing (history, copies, time) skip incognito tabs (`tab.incognito`).
- HTTPS only for any network call; API keys belong to the user (options page) or a server, never in the bundle.
- Developer account has two-step sign-in.
- **Hide the extension from pages:** set `use_dynamic_url: true` on `web_accessible_resources` so sites cannot detect it by a fixed URL. It needs Chrome 130+, so set `minimum_chrome_version` to match and say so in the README.
- **Third-party media (GIFs, stickers):** never ship an API key in the bundle. Prefer linking media by id at view time over copying files into the repo or zip; read the provider's terms before bundling anything, and commit no stills of copyrighted media (screenshots of GIFs included).
- **Share links that carry data:** when notes are packed into the URL, show a warning before copy (anyone with the link can see them) and version the format.

## Releases

1. Bump `version` in `manifest.json` and `package.json` (must be higher than the last published version).
2. Add a `CHANGELOG.md` entry: what changed for the user, any data migration, any new permission.
3. If permissions or data use changed, update `CHROMEWEBSTORE.md` and the privacy policy (chrome-extensions skill).
4. `npm run check`, then `npm run release`: builds the zip from a clean tree (no tests, `node_modules`, `.git`, notes or secrets) and fails if the version did not go up.
5. Load the zip as unpacked once and click through the main flow.
6. Chrome Web Store: use deferred publishing (30 days to publish after review); with over 10,000 weekly users use partial rollout; know where rollback is before you need it.

**Zip release on GitHub (before or besides the store):**
- Ship in small versions, each on its own branch or worktree with a draft PR; the owner merges. Delete the branch after the merge.
- `scripts/package.js` builds the zip from an **allowlist**, never by excluding files. Include `LICENSE` (MIT asks for the notice to travel with every copy).
- The package check fails when: the manifest version does not match the tag and `package.json`, a file the manifest or pages name is missing, or anything developer-only (tests, docs source, CI files) is inside. Test the check itself with a broken zip.
- A workflow on `v*` tags runs all tests, requires the tag to be on `main`, builds and checks the zip, and attaches it plus `SHA256SUMS.txt` to a GitHub Release.
- Never move a released tag. A fix after release is a new patch version.
- Download the release zip once, check the SHA256, load it unpacked and click through.
- README: "Install from the zip" (Releases, unzip, chrome://extensions, Developer mode, Load unpacked, minimum Chrome version).

## Open source

- **Noreply email from the first commit:** set the repo's `user.email` to your GitHub noreply address. Old PR refs keep old commits forever, so a personal email in history can only be removed by publishing a fresh repo (rename the old one to `-dev`, keep it private, then archive it).
- **Before going public:** scan the whole git history for secrets (not only current files), check fixtures, screenshots and paths for personal data, list dependency licenses, and check every third-party asset's terms.
- **Files:** `LICENSE` (plain text, nothing added, so GitHub detects it), `"license"` in `package.json`, `SECURITY.md`, `CONTRIBUTING.md`, bug and feature issue templates. Turn on private vulnerability reporting after the repo is public (GitHub does not offer it on private repos).
- **After going public:** protect `main` (PR plus green CI, no force push), keep one working folder cloned from the public repo, and archive the old private repo so nothing is pushed there by mistake.

## Onboarding and demo

- **Welcome page on install** (`chrome.runtime.onInstalled`, reason `install` only): a sandbox page the user draws on, short quests for the main features, real shortcut keys, a pin step, a one-click skip, about 60 to 90 seconds. Updates get a dot on the icon and a "What's new" line in the popup, not a new tab.
- **Tooltips** on icon-only buttons only: "Name (key)", about 400 ms delay, hidden while drawing or presenting, same text as `aria-label`.
- **Demo video:** fresh browser profiles with no personal data, a second profile to show sharing, public pages only, and a caption for every shortcut. Automated recording (Playwright `recordVideo`) works but cannot press browser-level command shortcuts or capture the side panel, and draws no cursor, so plan for captions and a second tab. Keep each scene a separate take.
- **YouTube chapters:** the first starts at 0:00, at least three chapters, each at least 10 seconds; take the times from the final file, not from the script.

## Docs set

- `README.md`: what it does, install (unpacked), develop, test, file map, known limits.
- `docs/ARCHITECTURE.md`: the contexts and what runs where, the message table (type, sender, validator, reply), the storage table (key, shape, since version), the permission list and why.
- `CHANGELOG.md`: one entry per release.
- `CHROMEWEBSTORE.md` and privacy policy: when publishing.
- Keep docs in the same PR as the code change. A message or storage change without a docs change fails review.

## Before you open a PR

- [ ] New or changed stored data: migration step, fixture and update-path test added; `schemaVersion` bumped
- [ ] New message type: in `shared/messages.js` with validator and sender check; in `ARCHITECTURE.md`
- [ ] New permission: optional if possible; reason written down; shipped-manifest test still passes
- [ ] Every new `catch` logs; no page content in logs
- [ ] New behavior has a test; bug fix has a test that failed before
- [ ] Worker-stop test still passes (and covers the new flow if it keeps state)
- [ ] All suites run locally before the commit; lint, types, unit and e2e all green in CI on the PR's head commit
- [ ] Tested on a page with single-key shortcuts (such as Gmail) if the change touches injected input
- [ ] README / ARCHITECTURE / CHANGELOG updated
- [ ] PR description says what the user sees before and after

## Auditing an existing extension

When asked to review or audit an extension, check it against this skill and report a table: practice, status (has it / partly / missing), what you saw (file and line). Then give fixes in priority order with a rough size. Put data safety (migrations) and visibility (logging) first, because those are the failures users cannot recover from and you cannot diagnose.

## Sources

- Chrome for Developers: Stay secure; Protect user privacy; The extension service worker lifecycle; Events in service workers; Debug extensions; Unit testing; End-to-end testing; Test service worker termination with Puppeteer; Build extensions with coding agents; Chrome Web Store best practices; Quality guidelines FAQ; Update your Chrome Web Store item (developer.chrome.com/docs/extensions, developer.chrome.com/docs/webstore)
- Chrome DevTools: Debug Chrome extensions with AI agents
- Playwright: Chrome extensions (playwright.dev/docs/chrome-extensions)
- WXT: Unit testing (wxt.dev)
- Sentry: Best practices for browser extensions (docs.sentry.io)
