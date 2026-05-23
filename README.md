# ELF Browser — Event Log File extension for Salesforce

## The problem with the default workflow

Salesforce's Event Monitoring product exposes almost everything you'd want to know about what's happening inside an org — Logins, API calls, Apex executions, Aura/LWC requests, Visualforce page loads, ReportExports, and dozens of other event types — through the `EventLogFile` SObject. The actual data lives in the `LogFile` field as a base64-encoded **CSV**, and the column schema is different for every `EventType`.

The supported ways to get at that data today are:

1. **Setup → Event Log File Browser** — filter by date/type and click "Download as CSV File". You get one CSV per file. That's it. No querying, no joining across days, no charts. ([Salesforce Trailhead — Download and Visualize Event Log Files](https://trailhead.salesforce.com/content/learn/modules/event_monitoring/event_monitoring_download))
2. **cURL or Python script** — flexible, but you set up OAuth and then juggle dozens of `.csv` files on disk.
3. **Workbench / Developer Console** — you can SOQL the `EventLogFile` object, but the `LogFile` field comes back as a base64 blob, not a queryable table.

Either way the chore is the same: **download CSVs, open them in Excel or Pandas, filter and aggregate by hand, repeat for every event type and every day**. That round-trip kills exploration. You can't easily ask "which users had the most failed Logins last week and what URIs were they hitting in API events the same hour?" without stitching multiple CSVs together in another tool.

ELF Browser removes that round-trip.

## What it does

ELF Browser is a Manifest V3 Chrome extension (React + Vite, DuckDB-WASM) that turns Event Log Files into a queryable SQL surface **inside your browser**, while you're already logged into the org.

### Under the hood

- **Auth** rides the existing Salesforce session cookie. The extension declares host permissions for `*.salesforce.com`, `*.lightning.force.com`, `*.force.com`, `*.my.salesforce.com`, plus `cookies` + `activeTab`. No connected app, no OAuth dialog, no pasted access tokens — if you're logged into the org, the extension is logged in too.
- **Fetching** uses Salesforce's REST API to list `EventLogFile` records matching your query's date and event-type filters, then pulls each matching `LogFile` body.
- **Querying** is done with **DuckDB-WASM** running entirely in the extension. Every ELF the extension fetches is parsed and registered as rows in a single virtual table called `elf_data`. You write standard DuckDB SQL against it; the WASM engine does the rest. No data ever leaves the browser.
- **Caching** — fetched ELFs are stored locally so repeated queries against the same day/event type don't re-pull the file from Salesforce.

### What you actually see

- **SQL editor** with sensible defaults and one-click example presets (login counts per user, top API URIs, Aura requests over time, etc.).
- **Results table** for raw rows.
- **Chart view** — append `| CHART <x> <y>` to your SQL and get a Chart.js bar/line chart on the spot.
- **Timechart view** — Splunk-style `| timechart span=1h count(URI) by URI` to bucket events into time windows and split by a field.
- **Time range picker** — pick a window and the extension figures out which `LogDate` files it needs.
- **Connection status** in the header so you always know which org you're talking to, with a dedicated Settings page for switching.

## Why it beats juggling CSVs

| Default workflow | ELF Browser |
| --- | --- |
| Download N CSVs, one per event type per day | One virtual `elf_data` table covering every event type and day in your query window |
| Open each in Excel, build pivots/VLOOKUPs to aggregate | Write one SQL query, get the answer |
| Joining Logins to API calls to ReportExports = manual copy/paste between sheets | `SELECT … FROM elf_data WHERE EVENT_TYPE IN ('Login','API') …` |
| Charts = build them yourself in Excel/Sheets | `\| CHART col1 col2` or `\| timechart span=1h count(field) by other_field` |
| Re-fetch the same files every time you tweak the question | Local cache; iteration is instant after the first pull |
| OAuth tokens + Python venvs to do anything programmatic | Click the toolbar icon, you're querying |

The Salesforce Setup ELF Browser stops at "here is your CSV." ELF Browser starts there and gives you the rest of the funnel — fetch → parse → SQL → visualize — without you ever touching a `.csv` file on disk.

## Who it's for

- **Salesforce platform engineers** debugging performance: filter `EVENT_TYPE = 'Apex'` or `'API'`, group by `RUN_TIME`, `CPU_TIME`, or `URI`.
- **Admins and security folks** auditing logins, failed logins, report exports, and data access without standing up a SIEM pipeline.
- **Integration developers** chasing API consumers — `EVENT_TYPE = 'API'`, group by `CLIENT_NAME` or `URI`, chart it over time.
- **Anyone evaluating Event Monitoring** before committing to a heavier downstream pipeline (Tableau, Splunk, Datadog).

## What it deliberately doesn't do

- It doesn't store ELF data outside your browser. No backend, no cloud relay — the data path is `your browser → Salesforce → DuckDB-WASM → you`.
- It doesn't replace long-term archival. Standard orgs only retain Event Log Files for 24 hours, so for retention you still want a scheduled cURL/Python pipeline. ELF Browser is the interactive exploration tool that sits on top of whatever live data your org currently exposes.

## TL;DR

> ELF Browser is a Chrome extension that lets Salesforce developers point a SQL query at `EventLogFile`s and get back a table or a chart — instead of downloading a stack of CSVs and wrestling them in Excel.

---

## Repository layout

```
.
├── src/                        React + TypeScript source
├── public/                     Static assets copied verbatim into the build
│   ├── manifest.json           Source manifest (MV3)
│   ├── background.js           Service worker
│   └── icons/
├── dist/                       Vite build output (gitignored)
├── release/                    Clean, ready-to-load copy of dist/ (gitignored)
├── elf-browser-extension-*.zip Distributable zip of release/ (gitignored)
├── index.html                  Vite entry
├── vite.config.ts              Build config (also copies DuckDB wasm into dist/)
├── tsconfig.json
└── package.json
```

## Build & install

```bash
npm install
npm run build           # produces dist/
rm -rf release && cp -R dist release
```

Then in Chrome:

1. `chrome://extensions` → enable **Developer mode**
2. **Load unpacked** → pick the `release/` folder
3. Log into your Salesforce org in another tab, then click the ELF Browser toolbar icon

For distribution, zip the contents of `release/` (not the folder itself) and upload the zip to the Chrome Web Store.
