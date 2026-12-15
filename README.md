# 🔐 Fiori / SAPUI5 Secure Development Baseline

![UI5](https://img.shields.io/badge/SAPUI5-1.136%2B-0a6ed1)
![UI5 Tooling](https://img.shields.io/badge/UI5%20Tooling-v4-0a6ed1)
![Node](https://img.shields.io/badge/node-%3E%3D20.11-339933)
![ui5lint](https://img.shields.io/badge/ui5lint-0%20findings-success)
![npm audit](https://img.shields.io/badge/npm%20audit%20(runtime)-0%20vulnerabilities-success)

A ready-to-use reference repository showing **how to detect, fix and avoid security vulnerabilities in SAPUI5 / SAP Fiori applications during development**.

It maps every check to the **12 security dimensions** of our Fiori code review framework and automates them with:

- **`ui5lint`** – SAP's official UI5 linter (deprecated APIs, globals, CSP, manifest)
- **`npm audit`** – known vulnerabilities (CVEs) in npm dependencies
- **ESLint security rules** – XSS sinks, `eval`, console logging, swallowed errors
- **A Fiori pattern scanner** – secrets, hardcoded hosts, `sap-client`, PII, authorisation-by-visibility and more
- **A build artefact check** – debug files, source maps, mock data, version stamping
- **A GitHub Actions pipeline** – runs all of the above on every pull request

---

## 📑 Table of contents

1. [Why this repository](#-why-this-repository)
2. [Quick start](#-quick-start)
3. [Repository structure](#-repository-structure)
4. [Security dimensions](#-security-dimensions)
5. [Using the UI5 linter (`ui5lint`)](#-using-the-ui5-linter-ui5lint)
6. [Using `npm audit`](#-using-npm-audit)
7. [ESLint security rules](#-eslint-security-rules)
8. [Fiori pattern scanner](#-fiori-pattern-scanner)
9. [Build artefact check](#-build-artefact-check)
10. [CI/CD pipeline (GitHub Actions)](#-cicd-pipeline-github-actions)
11. [What to avoid – quick reference](#-what-to-avoid--quick-reference)
12. [What the tools cannot check](#-what-the-tools-cannot-check)
13. [Developer workflow and checklist](#-developer-workflow-and-checklist)
14. [Using this baseline in your own app](#-using-this-baseline-in-your-own-app)
15. [Troubleshooting](#-troubleshooting)
16. [References](#-references)

---

## 💡 Why this repository

A Fiori app runs entirely in the user's browser. Anything in the JavaScript, XML views, `manifest.json`, i18n files or `.change` files can be read by anyone who opens the app. Typical problems found in reviews:

- passwords, API keys or `sap-client` hardcoded in controllers
- absolute `http://` URLs to development systems
- `innerHTML`, `eval` or `core:HTML` bound to user data (XSS)
- authorisation enforced only by hiding a button
- deprecated `jQuery.sap.*` APIs and synchronous loading
- vulnerable or untracked third-party libraries
- `-dbg` files, source maps and mock data shipped to production

This repository turns those review findings into **automatic checks that run before code is merged**.

---

## 🚀 Quick start

### Prerequisites

| Tool | Version |
|---|---|
| Node.js | `^20.11.0` or `>= 22` |
| npm | `>= 8` |
| Git | any recent version |

### Install and run

```bash
git clone https://github.com/Annie092587/Fiori_SAPUI5_Secure_Development_Baseline.git
cd Fiori_SAPUI5_Secure_Development_Baseline
npm install

# Run all security checks (ui5lint + eslint + pattern scan + npm audit on runtime deps)
npm run security

# Full run: checks + production build + artefact check
npm run security:full

# Start the sample app locally
npm start
```

### See what insecure code looks like to the tools

```bash
# Pattern scanner on the deliberately insecure example (27 findings)
npm run scan:bad-examples

# UI5 linter on the insecure example (14 errors)
cd examples/bad && npx ui5lint && cd ../..
```

### All npm scripts

| Script | What it does | Dimensions |
|---|---|---|
| `npm start` | Serve the app locally with UI5 Tooling | – |
| `npm run build` | UI5 production build into `dist/` | BUILD |
| `npm run build:prod` | Build + remove `-dbg` / `.map` files + stamp version | BUILD, DELIVERY |
| `npm run lint:ui5` | Run `ui5lint` | UI5-API, CLIENT-SEC, CHANGE-MGMT |
| `npm run lint:ui5:details` | `ui5lint` with an explanation per finding | UI5-API |
| `npm run lint:ui5:report` | HTML report in `reports/ui5lint.html` | UI5-API |
| `npm run lint:ui5:fix` | Auto-fix linter findings | UI5-API |
| `npm run lint:js` | ESLint with security rules | CLIENT-SEC, CODE-QUALITY |
| `npm run scan` | Dimension pattern scanner on `webapp/` | All except DELIVERY |
| `npm run scan:dist` | Check the built artefact | BUILD, DELIVERY |
| `npm run scan:bad-examples` | Scanner on `examples/bad/` (demo) | – |
| `npm run audit` | `npm audit`, fails on high+ | SUPPLY-CHAIN |
| `npm run audit:prod` | `npm audit` on shipped dependencies only, fails on moderate+ | SUPPLY-CHAIN |
| `npm run audit:json` | Audit as JSON into `reports/npm-audit.json` | SUPPLY-CHAIN |
| `npm run audit:fix` | Safe (semver-compatible) fixes | SUPPLY-CHAIN |
| `npm run audit:signatures` | Verify npm registry signatures | SUPPLY-CHAIN |
| `npm run outdated` | List outdated packages | SUPPLY-CHAIN |
| `npm run security` | lint:ui5 + lint:js + scan + audit:prod | All |
| `npm run security:full` | security + build:prod + scan:dist | All |

---

## 📁 Repository structure

```
Fiori_SAPUI5_Secure_Development_Baseline/
├── webapp/                          ✅ Reference app written with SAFE patterns
│   ├── Component.js                 async component (IAsyncContentCreation)
│   ├── manifest.json                manifest v2, relative service URI, flexEnabled=false
│   ├── index.html                   async bootstrap, no inline script, frame-options=trusted
│   ├── controller/Main.controller.js  confirmation for mass actions, OData actions (CSRF handled), no swallowed errors
│   ├── util/Security.js             csvSafe(), escapeHtml(), isAllowedUrl()
│   ├── view/Main.view.xml           escaped Text controls, growing table, $select, FileUploader limits
│   └── i18n/i18n.properties         all UI texts
├── examples/
│   ├── bad/                         ❌ Deliberately INSECURE mini app – every line is an anti-pattern
│   └── good/                        pointer to the secure counterparts
├── scripts/
│   ├── security-scan.mjs            regex scanner for all 12 dimensions (zero dependencies)
│   ├── strip-debug.mjs              removes -dbg.js and .map files, stamps applicationVersion
│   └── check-dist.mjs               verifies dist/, writes a sha256 build fingerprint
├── docs/
│   ├── UI5-LINTER.md                full ui5lint guide
│   ├── NPM-AUDIT.md                 full npm audit guide
│   ├── DIMENSIONS.md                all 12 dimensions in detail
│   └── AVOID.md                     bad vs good code, pre-commit checklist
├── .github/workflows/security.yml   CI pipeline
├── ui5.yaml                         UI5 Tooling configuration
├── ui5lint.config.mjs               UI5 linter configuration
├── eslint.config.mjs                ESLint security configuration
├── .npmrc                           engine-strict, save-exact, audit-level
├── .gitignore                       excludes .env, keys, dist, reports, zips
└── package.json
```

---

## 🛡 Security dimensions

| Code | Dimension | What is checked | Automated by |
|---|---|---|---|
| **SECRETS** | Secrets and credentials | Passwords, tokens, API keys, `sap-client`, basic-auth headers in JS, manifest, i18n, `.change` files, preload and mock data | Scanner, gitleaks |
| **ENDPOINTS** | Endpoints and environment configuration | Hardcoded host names, system aliases, destinations, absolute or `http://` URLs, environment values baked into code | Scanner |
| **SUPPLY-CHAIN** | Third-party code and supply chain | Bundled libraries and versions, known CVEs, CDN or remote script loading, duplicate copies, integrity pinning | `npm audit`, scanner, `ui5lint` |
| **BUILD** | Build hygiene and artefact integrity | `-dbg` and source maps, mock servers, `localService`, test pages, double builds, zips, version stamping, preload consistency | `check-dist`, scanner |
| **CLIENT-SEC** | Client-side security | XSS sinks, CSRF on custom calls, upload validation, CSV/formula injection, console logging, browser storage, frame options | ESLint, scanner, `ui5lint` |
| **AUTHZ** | Authorisation assumptions and four eyes | Security by button visibility, mass actions without confirmation, maker-checker for financial actions, URL-addressable records | Scanner (partly) + **manual review** |
| **UI5-API** | UI5 currency and deprecated APIs | `minUI5Version`, `jQuery.sap.*`, synchronous XHR, private framework internals, undeclared library dependencies | **`ui5lint`**, ESLint, scanner |
| **CODE-QUALITY** | Code quality and error handling | Empty error handlers, swallowed failures, dead or duplicated code, missing handlers, hardcoded texts | ESLint, scanner, `ui5lint` |
| **PRIVACY** | Data protection | Personal, tax and financial data on screen and in exports, unbounded fetches, PII in logs, service over-exposure | Scanner (partly) + **manual review** |
| **CHANGE-MGMT** | Configuration and change management | Key-user `.change` files, flexibility bundles, `$TMP` changes, app variants, launchpad plugins, adaptation enabled in production | Scanner, `ui5lint` |
| **DELIVERY** | Delivery path and Golden Path conformance | Traceability to a reviewed commit, pinned dependencies, build once, protected deploy, rollback | CI pipeline, `check-dist` |
| **AI** | AI-specific exposure | AI agents in the page, inputs that could carry prompt injection into AI tools, AI-written code defects | Scanner (partly) + **manual review** |

👉 Full details, with what to avoid and what to do instead for every dimension: [`docs/DIMENSIONS.md`](docs/DIMENSIONS.md)

---

## 🧹 Using the UI5 linter (`ui5lint`)

[`@ui5/linter`](https://github.com/UI5/linter) is SAP's official static analysis tool for UI5 projects. It finds deprecated APIs, global access, synchronous loading, CSP-unsafe code and outdated manifest settings, which are blockers for UI5 2.x and a source of unpatched code.

### Install

```bash
npm install --save-dev @ui5/linter     # per project (recommended)
npx @ui5/linter                        # one-off, no install
npm install --global @ui5/linter       # global
```

### Run

Run from the folder that contains `ui5.yaml`:

| Goal | Command |
|---|---|
| Lint the whole project | `npx ui5lint` |
| Lint specific files | `npx ui5lint "webapp/controller/**/*.js" webapp/manifest.json` |
| Explain each finding | `npx ui5lint --details` |
| Errors only | `npx ui5lint --quiet` |
| Auto-fix | `npx ui5lint --fix` |
| HTML report | `npx ui5lint --format html > reports/ui5lint.html` |
| Markdown (for PRs) | `npx ui5lint --format markdown > ui5lint.md` |
| JSON | `npx ui5lint --format json > ui5lint.json` |
| Ignore a path | `npx ui5lint --ignore-pattern "webapp/localService/**"` |

The command exits with code `1` when it finds errors, so it can block CI.

### Configuration – `ui5lint.config.mjs`

```js
export default {
  ignores: [
    "webapp/test/**",
    "webapp/localService/**",
    "!webapp/test/integration/**"
  ]
};
```

### Suppressing a finding (always with a reason)

```js
// ui5lint-disable-next-line no-deprecated-api -- needed until ZGRC_LEGACY is migrated
jQuery.sap.require("zgrc.legacy.Util");
```

```xml
<!-- ui5lint-disable-next-line no-deprecated-api --> <!-- reason: legacy event -->
```

### Common rules

| Rule | Example | Fix |
|---|---|---|
| `no-deprecated-api` | `jQuery.sap.require`, `sap.ui.getCore()`, `sap.ui.controller` | Use `sap.ui.define` and the replacement shown by `--details` |
| `no-globals` | `sap.m.MessageBox.show()`, `jQuery.ajax`, `$` | Declare the module in `sap.ui.define([...])` |
| `no-pseudo-modules` | Enums loaded as modules | Import the library, read the enum |
| `async-component-flags` | Component without `IAsyncContentCreation` | Add the interface |
| `csp-unsafe-inline-script` | Inline `<script>` in `index.html` | Move code to a module |
| `no-outdated-manifest-version` | `"_version": "1.12.0"` | Migrate to manifest v2 |
| `no-legacy-ui5-version-in-manifest` | `minUI5Version` 1.71 | Raise to 1.136+ |
| `no-deprecated-library` / `no-deprecated-theme` | `sap.ui.commons`, `sap_belize` | `sap.m`, `sap_horizon` |

### Example output (from `examples/bad`)

```
examples/bad/webapp/controller/Bad.controller.js
   4:1  error Use of deprecated API 'jQuery.sap.require'           no-deprecated-api
   7:8  error Call to deprecated function 'controller'             no-deprecated-api
  16:3  error Access of global variable 'jQuery' (jQuery.ajax)     no-globals
  38:11 error Call to deprecated function 'getCore'                no-deprecated-api

examples/bad/webapp/manifest.json
   2:3  error manifest.json must be migrated to Version 2          no-outdated-manifest-version
   6:23 error Use UI5 version 1.136.0 or higher in manifest.json   no-legacy-ui5-version-in-manifest

14 problems (14 errors, 0 warnings)
```

> ⚠️ "0 ui5lint findings" does **not** mean "secure". The linter does not look for secrets, XSS, authorisation or data exposure. Combine it with the other checks.

👉 Full guide: [`docs/UI5-LINTER.md`](docs/UI5-LINTER.md)

---

## 📦 Using `npm audit`

`npm audit` compares every package in `package-lock.json` with the GitHub Advisory Database and lists known vulnerabilities.

### Where vulnerabilities come from in a Fiori project

| Dependency type | Example | Shipped to browser? | Priority |
|---|---|---|---|
| Runtime libraries bundled into `webapp` | `xlsx`, `chart.js`, `pdfmake`, `moment` | ✅ Yes | 🔴 Highest |
| Build / dev tooling | `@ui5/cli`, `@ui5/linter`, `@sap/ux-ui5-tooling`, `eslint` | ❌ No | 🟠 Medium (CI and laptops) |
| UI5 framework | SAPUI5 from ABAP / CDN | ✅ Yes | Patched by SAP – keep versions current |
| Files copied into `webapp/libs` | `jquery-1.8.min.js` | ✅ Yes | 🔴 **Invisible to npm audit** |

### Commands

| Goal | Command |
|---|---|
| Full report | `npm audit` |
| Only shipped dependencies | `npm audit --omit=dev` |
| Fail from a severity upwards | `npm audit --audit-level=high` |
| JSON output | `npm audit --json > reports/npm-audit.json` |
| Safe fixes | `npm audit fix` |
| Preview fixes | `npm audit fix --dry-run` |
| Verify signatures | `npm audit signatures` |
| Who pulls in a package? | `npm explain <package>` / `npm ls <package>` |
| Outdated packages | `npm outdated` |

### ⚠️ A real result from this repository

When this baseline was built (December 2026):

```
npm audit              → 32 vulnerabilities (26 moderate, 6 high)  – all in UI5 build tooling
npm audit --omit=dev   → found 0 vulnerabilities
```

`npm audit` proposed **`npm audit fix --force` → install `@ui5/cli@2.14.20`**, which is a **downgrade by two major versions** to an unsupported release. That's the classic trap.

### How to fix, in order of preference

1. `npm audit fix` – semver-compatible updates only.
2. Update the direct dependency: `npm install -D @ui5/cli@latest @ui5/linter@latest`.
3. Pin a patched transitive version with `overrides`, then rebuild and test:
   ```json
   "overrides": {
     "<package>": "<first patched version from the advisory>"
   }
   ```
4. Replace abandoned libraries with UI5 built-ins (`sap/ui/export/Spreadsheet`, `sap/ui/core/format/DateFormat`, `sap/viz`).
5. Accept the risk temporarily, **documented with an owner and a review date**.

### Policy used in this repo

- **Blocking:** `npm audit --omit=dev --audit-level=moderate` (what users run)
- **Report only:** full `npm audit` (dev tooling, reviewed and fixed by upgrading)
- **Weekly:** scheduled re-audit, because new CVEs appear without code changes

👉 Full guide: [`docs/NPM-AUDIT.md`](docs/NPM-AUDIT.md)

---

## 🧪 ESLint security rules

`eslint.config.mjs` combines [`eslint-plugin-security`](https://github.com/eslint-community/eslint-plugin-security), [`eslint-plugin-no-unsanitized`](https://github.com/mozilla/eslint-plugin-no-unsanitized) and core rules:

| Rule | Catches | Dimension |
|---|---|---|
| `no-unsanitized/property`, `no-unsanitized/method` | `innerHTML`, `insertAdjacentHTML` with variables | CLIENT-SEC |
| `no-eval`, `no-implied-eval`, `no-new-func`, `no-script-url` | Code injection | CLIENT-SEC |
| `no-console`, `no-debugger`, `no-alert` | Logging of data, debug leftovers | CLIENT-SEC, PRIVACY |
| `no-restricted-properties` | `document.write`, `localStorage`, `sessionStorage` | CLIENT-SEC, PRIVACY |
| `no-restricted-globals` | Global `jQuery` / `$` | UI5-API |
| `no-empty`, `no-unused-vars`, `no-unreachable`, `eqeqeq` | Swallowed errors, dead code | CODE-QUALITY |

```bash
npm run lint:js
```

---

## 🔎 Fiori pattern scanner

`scripts/security-scan.mjs` is a zero-dependency Node script with Fiori-specific rules that generic linters don't have. It scans `.js`, `.ts`, `.xml`, `.json`, `.properties`, `.html` and `.change` files.

```bash
node scripts/security-scan.mjs webapp          # human-readable
node scripts/security-scan.mjs webapp --json   # for dashboards / Excel
```

### Rules by dimension

| Dim | Rules |
|---|---|
| SECRETS | `hardcoded-password`, `basic-auth`, `bearer-token`, `api-key`, `private-key`, `sap-client` |
| ENDPOINTS | `http-url`, `absolute-host`, `host-port`, `env-literal` |
| SUPPLY-CHAIN | `remote-script`, `getscript`, `vendored-lib` |
| BUILD | `sourcemap-ref`, `mockserver` |
| CLIENT-SEC | `innerhtml`, `eval`, `jquery-html`, `core-html`, `formattedtext`, `sanitize-off`, `console`, `web-storage`, `raw-ajax`, `frame-options`, `csv-build`, `window-open` |
| AUTHZ | `visibility-auth`, `user-id-check`, `mass-delete` |
| UI5-API | `jquery-sap`, `sync-xhr`, `getcore`, `global-access`, `private-api` |
| CODE-QUALITY | `empty-catch`, `todo`, `hardcoded-text-xml` |
| PRIVACY | `pii-fields`, `top-huge`, `read-all` |
| CHANGE-MGMT | `flex-enabled`, `tmp-package` |
| AI | `llm-endpoint`, `prompt-concat` |

### Example output

```
HIGH   SECRETS   examples/bad/webapp/controller/Bad.controller.js:11  Hardcoded password/secret [hardcoded-password]
HIGH   CLIENT-SEC   examples/bad/webapp/controller/Bad.controller.js:23  DOM XSS sink [innerhtml]
MEDIUM ENDPOINTS   examples/bad/webapp/controller/Bad.controller.js:13  Internal host name hardcoded [absolute-host]
MEDIUM AUTHZ   examples/bad/webapp/controller/Bad.controller.js:31  Authorisation by button visibility [visibility-auth]

27 finding(s): 6 high, 17 medium, 4 low
```

The script **fails (exit code 1) on high or medium findings**. To accept a justified false positive, add a reason on the same line:

```js
var sUri = "/sap/opu/odata/sap/ZGRC_SRV/"; // sec-scan-ignore ENDPOINTS relative path, resolved by the launchpad
```

> The scanner uses patterns and can produce false positives. It complements, and does not replace, code review, gitleaks and `ui5lint`.

---

## 🏗 Build artefact check

```bash
npm run build:prod     # ui5 build + strip-debug.mjs
npm run scan:dist      # check-dist.mjs
```

| Check | Why |
|---|---|
| No `-dbg.js` / `.map` files | Don't ship readable sources and maps by default (BUILD). Use `--keep-dbg` if support needs `sap-ui-debug=true` |
| No `localService`, `test`, mock server | Mock data and test pages must not reach production (BUILD) |
| No `.zip`, `.env`, `.pem`, `.key`, `.log` | Accidental secrets or leftovers (SECRETS, BUILD) |
| `Component-preload.js` present | Preload consistency and performance (BUILD) |
| `applicationVersion` is semver | Traceability (DELIVERY). CI stamps `BUILD_VERSION=1.0.<run>+<commit>` |
| sha256 fingerprint in `build-fingerprint.txt` | Proves which build was deployed (DELIVERY) |

---

## ⚙️ CI/CD pipeline (GitHub Actions)

`.github/workflows/security.yml` runs on every pull request, on push to `main`, and every Monday:

```
checkout
  → npm ci --ignore-scripts            (SUPPLY-CHAIN, DELIVERY: locked, no install scripts)
  → gitleaks                           (SECRETS: secrets in the full git history)
  → ui5lint                            (UI5-API, CLIENT-SEC, CHANGE-MGMT)
  → eslint                             (CLIENT-SEC, CODE-QUALITY)
  → pattern scan                       (all dimensions)
  → npm audit --omit=dev  [blocking]   (SUPPLY-CHAIN)
  → npm audit             [report]     (SUPPLY-CHAIN)
  → npm audit signatures               (SUPPLY-CHAIN)
  → build:prod with BUILD_VERSION      (BUILD, DELIVERY)
  → check-dist                         (BUILD, DELIVERY)
  → upload artefact + fingerprint      (DELIVERY: build once, promote the same artefact)
```

**Recommended repository settings**

- Protect `main`: require pull request review and a passing `fiori-security` check
- Enable **Dependabot alerts** and **secret scanning** in *Settings → Code security*
- Store credentials only in *Settings → Secrets and variables → Actions*

---

## 🚫 What to avoid – quick reference

| Dim | ❌ Avoid | ✅ Do instead |
|---|---|---|
| SECRETS | `var sPwd = "Welcome@123";` | No credentials in UI code. Launchpad SSO + destination / system alias |
| SECRETS | `Authorization: "Basic " + btoa(u + ":" + p)` | Let the OData model use the session |
| ENDPOINTS | `"http://s4hdev.corp.local:8000/...?sap-client=100"` | Relative URI: `"/sap/opu/odata/sap/ZGRC_SRV/"` |
| SUPPLY-CHAIN | `<script src="https://random-cdn/...">`, `$.getScript()` | UI5 built-ins or a pinned npm package |
| SUPPLY-CHAIN | `npm audit fix --force` | `npm audit fix`, update the tool, `overrides` + test |
| BUILD | Deploying `webapp/` unbuilt, with `localService/` or `.map` | `npm run build:prod && npm run scan:dist` |
| CLIENT-SEC | `oDiv.innerHTML = sComment;` | `<Text text="{Comment}"/>` or `encodeXML()` |
| CLIENT-SEC | `<core:HTML content="{Comment}"/>` | `Text`; `FormattedText` only with sanitizer on |
| CLIENT-SEC | `eval()`, `new Function()`, `setTimeout("code")` | Plain functions |
| CLIENT-SEC | `jQuery.ajax({ type: "POST" })` | OData model actions (CSRF handled) |
| CLIENT-SEC | `csv += row.Title + ","` | `Security.csvSafe()` or `sap/ui/export/Spreadsheet` |
| CLIENT-SEC | `console.log(oData)` | `sap/base/Log` without personal data |
| CLIENT-SEC | `localStorage.setItem("token", t)` | Nothing sensitive in browser storage |
| CLIENT-SEC | `FileUploader` with no limits | `fileType`, `mimeType`, `maximumFileSize` **+ backend validation** |
| AUTHZ | `btnApprove.setVisible(isAdmin)` as the only control | Backend authority check on every action |
| AUTHZ | One-click "Approve all" | `MessageBox.confirm` with count + backend maker-checker |
| UI5-API | `jQuery.sap.*`, `sap.ui.getCore()`, global `sap.m.*` | `sap.ui.define` dependencies |
| UI5-API | `async: false`, `oControl.mAggregations` | Async APIs, public APIs only |
| CODE-QUALITY | `catch (e) {}` | Log + user message, or re-throw |
| CODE-QUALITY | `<Button text="Approve"/>` | `<Button text="{i18n>approve}"/>` |
| PRIVACY | `setSizeLimit(100000)`, reading whole entity sets | `$select`, `$top`, growing tables, server-side value help |
| PRIVACY | Exporting all columns incl. bank / tax data | Export only permitted columns; mask sensitive data |
| CHANGE-MGMT | `flexEnabled: true` by default, objects in `$TMP` | Explicit decision; transportable package |
| DELIVERY | Deploy from a laptop, rebuild per system | CI builds once, same artefact promoted DEV → QA → PRD |
| AI | Calling an LLM API from the browser with a key | AI calls server-side only; review AI-written code like any other |

👉 Side-by-side code: [`docs/AVOID.md`](docs/AVOID.md) · Insecure sample: [`examples/bad/`](examples/bad/) · Secure sample: [`webapp/`](webapp/)

---

## ⚠️ What the tools cannot check

Front-end scanners only see front-end code. These **must** be verified in the backend or by manual review:

- **Authorisation (AUTHZ)** – every OData entity, action and function import checks authority (RAP authorisation, CDS access controls, `AUTHORITY-CHECK`).
- **Four eyes / maker-checker** – for GRC approvals and financial actions, enforced in the backend (creator ≠ approver).
- **CSRF, CSP and frame options** – configured on Gateway / ICF and the launchpad.
- **Data minimisation (PRIVACY)** – the service must not expose fields the UI does not need. Exports must apply the same authorisation as the list.
- **URL-addressable records (AUTHZ)** – deep links must not bypass backend checks.
- **AI exposure (AI)** – prompt injection and AI output handling are design questions.

---

## ✅ Developer workflow and checklist

```
 Code  →  npm run lint:ui5 + npm run scan  →  commit
       →  npm run security                 →  pull request
       →  CI: full pipeline + review       →  merge
       →  CI: build once → transport       →  DEV → QA → PRD
```

**Before every commit / pull request**

- [ ] `npm run lint:ui5` → 0 errors
- [ ] `npm run lint:js` → 0 errors
- [ ] `npm run scan` → 0 high / medium
- [ ] `npm run audit:prod` → 0 moderate or higher
- [ ] No new `ui5lint-disable` / `sec-scan-ignore` without a reason
- [ ] New OData action → backend authority check, plus four-eyes where approvals or money are involved
- [ ] New export / upload → CSV injection guard, file limits, backend validation
- [ ] No credentials, hosts or `sap-client` anywhere in `webapp/`

---

## 🔁 Using this baseline in your own app

1. Copy these files into your Fiori project root:
   ```
   scripts/  eslint.config.mjs  ui5lint.config.mjs  .npmrc  .gitignore  .github/workflows/security.yml
   ```
2. Install the dev dependencies:
   ```bash
   npm install -D @ui5/cli @ui5/linter eslint eslint-plugin-security eslint-plugin-no-unsanitized globals
   ```
3. Copy the `scripts` section of `package.json` into your `package.json`.
4. Run a **baseline** on the existing app and save it:
   ```bash
   npx ui5lint --format html > reports/ui5lint-baseline.html
   node scripts/security-scan.mjs webapp --json > reports/scan-baseline.json
   npm audit --json > reports/npm-audit-baseline.json
   ```
5. Fix in this order: **SECRETS** (rotate them!) → **CLIENT-SEC** (XSS) → **AUTHZ** (authorisation) → **ENDPOINTS** (hosts) → **SUPPLY-CHAIN** (dependencies) → **UI5-API** (deprecated APIs).
6. Turn on the CI gate for new code, then reduce the old findings step by step.

**For ABAP-deployed (embedded / co-deployed) apps:** deploy the built `dist/` with `npx fiori deploy` (or `ui5-deploy.yaml`) into a real package with a transport request, never `$TMP`.

---

## 🛠 Troubleshooting

| Problem | Solution |
|---|---|
| `ui5lint`: *Specified file pattern did not match any resource* | Run it from the folder with `ui5.yaml`; only files inside the UI5 project are linted |
| `ui5lint`: *manifest.json must be migrated to Version 2* | Set `"_version": "2.0.0"` and `minUI5Version` ≥ 1.136, or run `npx ui5lint --fix` and review |
| `npm audit` shows many findings in `@ui5/cli` | Check `npm audit --omit=dev`; update the tooling; **don't** use `--force` |
| `npm audit signatures` fails behind a proxy | Allow access to `tuf-repo-cdn.sigstore.dev` or run that step in CI only |
| `engine-strict` error on install | Upgrade Node.js to 20.11+ or 22+ |
| Scanner false positive | Add `// sec-scan-ignore <DIMENSION> <reason>` (e.g. `ENDPOINTS`) on that line |
| `check-dist` fails on `-dbg` files | Use `npm run build:prod` instead of `npm run build` |

---

## 📚 References

- UI5 linter – https://github.com/UI5/linter
- UI5 Tooling – https://sap.github.io/ui5-tooling/
- UI5 security documentation – https://ui5.sap.com (Documentation → Essentials → Securing Apps)
- npm audit – https://docs.npmjs.com/cli/commands/npm-audit
- GitHub Advisory Database – https://github.com/advisories
- OWASP Top 10 – https://owasp.org/www-project-top-ten/
- OWASP CSV Injection – https://owasp.org/www-community/attacks/CSV_Injection
- gitleaks – https://github.com/gitleaks/gitleaks

---

## 🤝 Contributing

1. Create a branch: `git checkout -b feature/new-rule`
2. Add or change a rule in `scripts/security-scan.mjs` and add a matching bad line to `examples/bad/`
3. Run `npm run security` and `npm run scan:bad-examples`
4. Open a pull request describing the dimension (e.g. SECRETS, CLIENT-SEC) and the threat it covers

## 📄 License

Add your organisation's license here (for example MIT or internal use only).
