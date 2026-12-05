# Zero-Leak Budget Audit Radar

A browser-based budget and expense auditing dashboard for organizations, college festivals, and student clubs. It helps treasurers configure an approved budget, review expense claims, flag suspicious submissions, maintain an approved ledger, and inspect an audit activity trail.

## Features

- **First-run workspace setup:** Configure the organization name, currency, total budget, audit date window, and expense categories.
- **Category budgets:** Define category-level spending caps and monitor allocated versus unallocated funds.
- **Expense claim intake:** Add claims through the quick-entry or full claim forms.
- **CSV import:** Import multiple expense claims from a CSV file. A downloadable CSV template is available in the application.
- **Receipt fingerprinting:** Generate a SHA-256 fingerprint for an uploaded receipt and check whether the same receipt image has already been submitted.
- **Automated claim checks:** Evaluate claims for duplicate or blacklisted reference IDs, dates outside the audit window, category or total budget-cap breaches, duplicate receipt hashes, and possible split-bill patterns.
- **Approved ledger and quarantine:** Keep approved claims separate from claims that require review.
- **Forensic inspection:** Inspect the rule results and available matching-claim information for a claim.
- **Treasurer override:** Submit a written justification when overriding an eligible quarantined claim. Budget-cap checks still apply.
- **Audit activity trail:** Record claim scans and workspace changes in the application's hash-linked audit trail.
- **Dashboard and radar visualization:** View budget progress, claim status, and a visual representation of claim activity.
- **Backup and reporting:** Export ledger data as CSV, export or import a JSON workspace backup, and generate a printable executive report.
- **Sandbox mode:** Explore the application using sample claims and a simulated audit stream without using the production workspace data.
- **Theme support:** Switch between dark and light themes.

## Project structure

```text
zero-leak-budget-audit-radar/
├── index.html
├── README.md
├── css/
│   └── styles.css
└── js/
    ├── core.js
    ├── theme-wizard.js
    ├── sandbox.js
    ├── audit-engine.js
    ├── radar.js
    ├── intake.js
    ├── quarantine.js
    ├── settings.js
    └── navigation.js
```

## File responsibilities

| File | Responsibility |
|---|---|
| `index.html` | Main application markup, setup wizard, dashboard views, forms, modals, and script loading order. |
| `css/styles.css` | Custom application styles, including the background grid and shared visual effects. |
| `js/core.js` | Shared state, browser storage, currency formatting, text escaping, hashing helpers, and audit logging. |
| `js/theme-wizard.js` | Dark/light theme initialization and switching. |
| `js/sandbox.js` | First-run setup wizard, category templates, and workspace creation. |
| `js/audit-engine.js` | Sandbox workspace state, sample claims, and simulated audit-stream controls. |
| `js/radar.js` | Claim evaluation rules and claim processing. |
| `js/intake.js` | Canvas-based audit radar visualization and its interactions. |
| `js/quarantine.js` | Claim form handling, receipt uploads and hashing, CSV template generation, and CSV import. |
| `js/settings.js` | Quarantine inspection, dispute-message copying, permanent rejection, and treasurer override workflows. |
| `js/navigation.js` | Workspace settings, category management, ledger/backup exports, backup import, printable reports, and workspace reset. |

The JavaScript files are loaded as regular browser scripts in a deliberate order. Keep the script tags at the bottom of `index.html` in their current order unless you also update dependencies between modules.

## Getting started

### Option 1: Open locally

1. Download or clone the project.
2. Keep the folder structure intact.
3. Open `index.html` in a modern browser.
4. Complete the first-run setup wizard to create a workspace.

No build step, package installation, or backend server is required for the current version.

### Option 2: Run with a local HTTP server

Some browser APIs and file-handling behavior are more consistent when the application is served over HTTP. From the project directory, run:

```bash
python3 -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

Stop the server with `Ctrl+C` when finished.

## External dependencies

The page loads these resources from public CDNs:

- **Tailwind CSS** for utility-based styling.
- **Lucide** for interface icons.
- **Google Fonts** for Inter and JetBrains Mono.

An internet connection is therefore needed for those externally hosted resources to load. The application itself does not currently require a package manager or local dependency installation.

## Data storage and backups

- Workspace data is stored in the browser's `localStorage` on the device and browser where the application is used.
- The selected theme is also stored in `localStorage`.
- Data is not automatically synchronized between browsers or devices.
- Clearing browser site data can remove the locally stored workspace. Export a JSON backup regularly if the data matters.
- Use the application's JSON backup import/export controls to move or restore a workspace. CSV export is available for the approved ledger.

## Important security and audit notes

This project is a client-side audit dashboard, not a secure financial backend. Browser storage can be modified by someone with access to the browser or device. The application's hash-linked audit trail is useful for recording activity within the application, but it should not be treated as independently tamper-proof, cryptographically signed, or equivalent to a server-side immutable audit log.

For real financial or organizational use, add server-side authentication, authorization, validated APIs, durable database storage, server-generated audit records, access controls, and tested backup/recovery procedures before relying on it for official records.

## Development notes

- Keep `index.html`, `css/`, and `js/` together; the page references the styles and scripts using relative paths.
- The JavaScript files use shared browser-level functions and state. They are not ES modules and do not use `import` or `export`.
- If you move a function to another file, check whether other files call it and preserve the script loading order.
- After changing JavaScript, check each file for syntax errors. For example:

```bash
for file in js/*.js; do
  node --check "$file" || exit 1
done
```

This checks JavaScript syntax; it does not replace testing the application in a browser.

## License

No license is specified in this project. Add a `LICENSE` file before distributing or reusing the code under an open-source license.
