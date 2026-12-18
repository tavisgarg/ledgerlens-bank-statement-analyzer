# LedgerLens Bank Statement Analyzer

A local-first browser tool for CA review of bank statements. Supports CSV and Excel imports, user-confirmed column mapping, transaction categorisation, party-wise and month-wise views, configurable review checks, and Excel export.

## Run locally

1. Download/extract this folder.
2. Open `index.html` in a recent Chrome, Edge, or Firefox browser.
3. Use **Load sample** to explore, or upload an Excel/CSV statement.

CSV import and sample data work without an internet connection. Excel import and Excel report export use SheetJS from its CDN, so this initial V1 requires internet access for those features. Statement bytes are read and analysed inside the browser; they are not sent to a backend. The browser does make a request to fetch the SheetJS library. For fully offline use, place a local copy of SheetJS next to the page and update the script tag in `index.html` to reference that local file.

## Live demo and source

- Live demo: https://tavisgarg.github.io/ledgerlens-bank-statement-analyzer/
- Source code: https://github.com/tavisgarg/ledgerlens-bank-statement-analyzer

This is a static site published on GitHub Pages. It has no application server or server-side file storage. GitHub Pages is the simplest no-server route:

1. Create a public GitHub repository (for example, `ledgerlens-bank-analyzer`).
2. Upload `index.html` and this README to the repository root.
3. In **Settings → Pages**, select deployment from the `main` branch and root folder.
4. GitHub will show the public demo URL after deployment.

The published page is a demo. Do not upload real client statements to a public website unless you have reviewed your firm's security and hosting requirements. Use synthetic data in screenshots and presentations. The app has no server-side storage or account system.

## V1 feature set

- Client name, Savings/Current account selection, configurable large-credit threshold, and return-filing setting.
- Excel/CSV input with detected header row and editable column mapping.
- Total credits, debits, opening/closing balance summary.
- Checks for cash deposits, cash receipts, cash withdrawals, large credits, round-value receipts, returned/failed entries, interest, tax payments, running balance, and negative balances.
- Month-wise, party-wise, category, tax-check, and transaction views.
- Editable transaction categories; search/filter transactions.
- Excel workbook with Summary, Transactions, Month-wise, Parties, Categories, and Review items sheets.
- Synthetic demo statement.

## Important limitations

This is a V1 prototype, not professional tax advice or an audit conclusion. Screening rules are heuristics, and tax treatment, threshold applicability, aggregation, financial year logic, narration patterns, and bank statement formats require CA review and further testing. The date/amount parser and party extraction are best-effort and may need mapping or correction. Always reconcile results to source records before relying on them.

## CV description

**LedgerLens | Local-first Bank Statement Analyzer** — Built a browser-based CA review tool that imports bank statements, normalises transactions, summarises monthly and party-wise flows, highlights configurable tax/audit exceptions, and exports review-ready Excel reports. Designed for local browser processing with a shareable static demo.
