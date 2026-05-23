# ELF Browser — Privacy Policy

_Last updated: 24 May 2026_

ELF Browser is a Chrome extension that lets a Salesforce user query their own Salesforce Event Log Files (the `EventLogFile` SObject) with SQL inside the browser. This policy describes exactly what data the extension reads, what it stores, and where it sends data.

## 1. What the extension reads from the browser

- **Salesforce session cookie (`sid`)** — When the user clicks the toolbar icon while on a Salesforce tab, the extension reads the `sid` cookie that Salesforce has already set for that domain. This is the same session identifier the Salesforce UI uses to authenticate the user. The extension does not set, modify, or delete cookies.
- **Active tab URL at click time** — The hostname of the user's currently-active tab is inspected so the extension knows which Salesforce org to address (e.g. converting `mycompany.lightning.force.com` to `mycompany.my.salesforce.com` for the REST API). The URL is used in memory at click time only; it is not stored or transmitted.

## 2. What the extension stores, locally on the user's device only

All data described here lives only inside the user's own browser, on their own device. None of it is synced via Chrome Sync, uploaded, or shared.

- **Session reference** — the captured `sid` and instance URL, stored in `chrome.storage.local` under the key `sfSession`. Used to call the Salesforce REST API on the user's behalf. Cleared on uninstall or when the session expires.
- **Preferences** — `download_strategy`, `max_days` window, and `interval` filter, stored in `chrome.storage.local` under the key `settings`.
- **Event Log File cache** — the raw CSV bodies of `EventLogFile` records the user has queried, stored in IndexedDB under the database `elf_browser_cache`. This is a performance cache so the same file is not re-downloaded from Salesforce on every query. The user can clear it at any time from the Settings page inside the extension.

## 3. What the extension sends, and where

The extension communicates **only** with the user's own Salesforce instance and Salesforce-owned subdomains listed in the manifest (`*.salesforce.com`, `*.my.salesforce.com`, `*.salesforce-setup.com`, `*.my.salesforce-setup.com`, `*.force.com`, `*.lightning.force.com`).

Requests are standard authenticated REST API calls (`/services/data/v59.0/query` for `EventLogFile` metadata and the `LogFile` download path for log bodies), using the user's `sid` as a bearer token.

**Nothing is sent to the extension authors or to any third party.** There is no analytics, telemetry, advertising network, crash reporter, or external logging service of any kind.

## 4. Remote code

The extension does not load remote code. All JavaScript and WebAssembly is bundled inside the extension package, including the React UI bundle and the four DuckDB-WebAssembly files. The manifest's Content Security Policy enforces this: `script-src 'self' 'wasm-unsafe-eval'; object-src 'self'`.

## 5. Permissions and why they exist

| Permission | Why |
| --- | --- |
| `cookies` | Read the existing Salesforce `sid` cookie so the user does not have to OAuth into the org a second time. |
| `storage` | Persist the session reference, user preferences, and a local cache between extension invocations. |
| `activeTab` | Read the active tab's URL at click time to detect which Salesforce org to address. |
| Host permissions for Salesforce-owned domains | Required for the cookie read above and for `fetch()` calls to the Salesforce REST API. |

The extension requests no other permissions.

## 6. Data retention and deletion

- **Session reference and preferences** — removed automatically when the user uninstalls the extension. The session reference is also cleared when the Salesforce session expires (HTTP 401) or when the user clears extension data from `chrome://extensions`.
- **CSV cache** — cleared on demand from the extension's Settings page, or by uninstalling the extension.

## 7. Children

The extension is not directed at children. It is a developer/admin tool for use by Salesforce platform users on their own organisation's data.

## 8. Changes to this policy

If this policy changes, the updated date at the top of this document will reflect the change, and the updated policy will be published in the same location.

## 9. Contact

For questions about this policy or how the extension handles data, please open an issue on the project repository, or contact the maintainer at the email address listed in the Chrome Web Store listing.
