# Ledger – Personal Expense & Income Tracker

A lightweight, installable personal expense and income tracker built with HTML, CSS, and JavaScript. It uses Google Sheets as its data store and Google Apps Script as its backend.

The application is hosted on GitHub Pages and can be installed as a Progressive Web App (PWA).

## Features

### Expense and Income Management
- Add, edit, and delete expense records.
- Add, edit, and delete income records.
- Record dates, amounts, categories, and optional notes for expenses.
- Convert an existing expense into income or income into an expense.
- Automatically record when entries are added to preserve their original order.
- Display records with the newest entries first.

### Record Viewing and Organization
- View income and expenses in a consolidated transaction list.
- Filter records by date and category.
- View running totals, hidden by default.
- View category breakdowns.
- Display records in pages of 20 entries.

### Calculator
- Built-in calculator supporting addition, subtraction, multiplication, division, and percentage calculations.
- Insert calculated amounts directly into the amount field.

### Export
- Generate printable PDF statements through the browser's print dialog.

### Progressive Web App
- Installable on supported desktop and mobile devices.
- Uses a service worker to retrieve updated application files when online.
- Google Sheets requests are not cached.
- Requires an internet connection to access and modify records.

## Technology Stack

| Component | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Hosting | GitHub Pages |
| Backend | Google Apps Script |
| Database | Google Sheets |
| Authentication | Password verification through Apps Script |
| PWA | Web App Manifest and Service Worker |

No separate database server or frontend build process is required.

## Project Structure

```text
expense-tracker/
├── index.html       # Main application and frontend logic
├── manifest.json    # PWA configuration
├── sw.js            # Service worker
├── icon-192.png     # Application icon
├── icon-512.png     # Application icon
└── Code.gs          # Google Apps Script backend
