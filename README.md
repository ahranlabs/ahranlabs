# Ahran Labs

We fix, connect and automate the systems your business runs on: AI automation, Python, Excel, SQL, Power BI and APIs.

## What we build

- **Invoice and document automation:** emails and documents are read, the details checked, and Excel, Google Sheets or the accounting system updated. Anything unclear goes to a person.
- **Reports and KPI dashboards** in Excel and Power BI, fed from the systems a team already uses.
- **Connections between systems** through their APIs, in Python or with n8n and Make.
- **Fixes** for scripts, spreadsheets and workflows that have stopped working or were never finished.

## Sample projects

Each sample runs and is tested. All companies, people, figures, emails and documents in them are invented.

| Project | Built with | What it shows |
|---|---|---|
| [Invoice email to Excel](https://github.com/ahranlabs/invoice-email-to-excel) | Python | Reads invoice emails and PDFs and keeps an accounts-payable register in Excel: tax, due dates from payment terms, totals checked, no duplicates, unclear invoices flagged. 49 automated tests |
| [Warehouse KPI dashboard](https://github.com/ahranlabs/warehouse-kpi-dashboard) | Excel | On-time shipping, pick rate and pick accuracy against targets, week by week, with four charts and built-in checks. No macros |
| [Invoice intake workflow](https://github.com/ahranlabs/invoice-intake-workflow-n8n) | n8n, Docker | The same intake as a workflow: a person reviews unclear invoices through an email form, and failed steps are retried and reported |
| [3PL billing leakage finder](https://github.com/ahranlabs/3pl-billing-leakage-finder) | Python, LLM APIs | Reads client contracts with an AI model into checked rate cards, then matches a month of warehouse activity against the invoices: unbilled and over-billed charges, each with its evidence, in an Excel report. 14 automated tests |
| [AI operations assistant](https://github.com/ahranlabs/ai-operations-assistant) | Python, LLM APIs | Answers staff questions from company documents and live order data, checks every quote against its source, refuses confidential HR questions and passes what it can't confirm to a person with a ticket. 26 automated tests |

Built with AI-assisted development, and tested before release.
