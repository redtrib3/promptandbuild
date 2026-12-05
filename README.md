# Zero-Leak Budget Audit Radar

Zero-Leak Budget Audit Radar is a browser-based budget auditing and expense verification application designed for college festivals, student clubs, organizations, and treasury teams.

It helps treasurers manage approved budgets, review expense claims, detect suspicious transactions, quarantine potentially fraudulent claims, and maintain an audit activity trail.

## Features

### 1. Workspace Setup
- Create a workspace for an organization, college fest, or student club.
- Configure the total approved budget.
- Select a currency: INR, USD, EUR, or GBP.
- Define the valid audit date window.
- Create custom expense categories and assign individual budget caps.
- Use predefined category templates for college festivals and student clubs.

### 2. Five-Rule Audit Engine

Every submitted expense claim is evaluated against five automated checks:

| Rule | Purpose |
|---|---|
| Duplicate Reference ID | Detects reused or blacklisted payment reference IDs. |
| Date Mismatch | Flags future dates, receipt dates after submission dates, and expenses outside the configured audit window. |
| Category Budget Breach | Detects claims that exceed their category allocation or total approved budget. |
| Duplicate Receipt Hash | Uses SHA-256 fingerprints to identify previously submitted receipt images. |
| Suspicious Split Bill | Flags claims involving the same vendor and receipt date but different payment reference IDs. |

Claims that pass all five checks are approved. Claims that fail one or more checks are sent to quarantine for further inspection.

### 3. Expense Claim Management
- Submit claims through quick-entry and detailed claim forms.
- Record claimant, vendor, category, amount, payment reference ID, and receipt dates.
- Attach receipt images.
- Generate SHA-256 fingerprints for uploaded receipts.
- Import multiple expense claims using CSV files.
- Download CSV templates for structured data entry.

### 4. Quarantine and Forensic Inspection
- Keep suspicious claims separate from approved transactions.
- View the specific rules that caused a claim to be flagged.
- Inspect matching transactions and potential duplicates.
- Copy a generated dispute notice for a quarantined claim.
- Permanently reject claims and blacklist their payment reference IDs.
- Allow treasurer overrides with a mandatory written justification, subject to budget checks.

### 5. Interactive Audit Radar
- HTML5 Canvas-based radar visualization.
- Visual representation of approved and quarantined claims.
- Interactive claim markers with additional information.
- Animated radar scanning effect.

### 6. Dashboard and Reporting
- Monitor total approved budget and spending.
- Track remaining budget and quarantined amounts.
- View category-wise spending and budget allocation.
- Search, filter, and sort approved transactions.
- Review quarantined claims.
- Inspect the audit activity trail.
- Export the approved ledger as CSV.
- Export and import workspace backups as JSON.
- Generate a printable executive report.

### 7. Demo Sandbox
- Launch an isolated demonstration workspace.
- Test the five-rule audit engine using sample expense claims.
- Simulate a live audit stream.
- Demonstrate duplicate reference IDs, date mismatches, budget breaches, and suspicious split-bill patterns.
- Switch between the sandbox and the real workspace without replacing the saved real workspace data.

### 8. User Interface
- Dark and light themes.
- Responsive dashboard layout.
- Interactive navigation and modals.
- Toast notifications.
- Visual budget progress indicators.

## Technology Stack

| Technology | Usage |
|---|---|
| HTML5 | Application structure and interface. |
| CSS3 | Custom styling, animations, and visual effects. |
| JavaScript | Application logic, state management, and audit engine. |
| Tailwind CSS | Utility-based styling, loaded through CDN. |
| Lucide Icons | Interface icons, loaded through CDN. |
| HTML5 Canvas | Interactive audit radar visualization. |
| Web Crypto API | SHA-256 receipt fingerprinting. |
| Browser LocalStorage | Persistent workspace data. |
| Google Fonts | Inter and JetBrains Mono typography. |

## Project Structure

The original version is intentionally maintained as a single-file application.

```text
zero-leak-budget-audit-radar/
└── index.html
```

The `index.html` file contains:

- HTML markup for the complete application interface.
- CSS styles and animations inside the `<style>` section.
- JavaScript functions and application logic inside the `<script>` section.
- Workspace setup, dashboard, expense forms, modals, and reporting components.

No separate CSS or JavaScript files are required.

## Getting Started

### Run Locally

1. Download or clone the repository.
2. Open the project directory.
3. Open `index.html` in a modern web browser.
4. Complete the workspace setup wizard.
5. Start submitting and auditing expense claims.

Alternatively, run a local HTTP server:

```bash
python3 -m http.server 8000
```

Open the following address in your browser:

```text
http://localhost:8000
```

No build process, package manager, or backend server is required.

## Data Storage

The application uses browser LocalStorage to persist workspace information.

- Workspace configuration and transaction data are stored locally.
- Data remains available when reopening the application in the same browser.
- Data is not automatically synchronized across devices or browsers.
- Clearing browser storage can permanently remove saved workspace information.
- JSON backup and restore functionality is available within the application.

## Security Considerations

This is a client-side demonstration application. It does not provide server-side authentication, authorization, or independently verified financial records.

Although the application includes SHA-256 receipt fingerprinting and a hash-linked audit activity trail, these mechanisms should not be treated as tamper-proof financial controls. Browser storage can be modified by someone with access to the device.

For production use, the application would require backend authentication, role-based access control, server-side validation, database persistence, and independently maintained audit records.

## External Resources

The application loads the following resources through public CDNs:

- Tailwind CSS
- Lucide Icons
- Google Fonts

An internet connection is required for these external resources to load correctly.

## License

No license has been specified for this project.
