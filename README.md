# Xpense upgraded

## First-time experience

New users now begin with a welcome screen, enter their name, complete monthly setup, and then arrive at the dashboard. Returning users and valid data saved by earlier versions skip onboarding automatically. The flow uses the existing `xpense-netlify-v1` data key plus a small `xpense-onboarding-v1` progress key; all data remains in the browser.

This Vercel-ready static app adds complete income tracking, combined transaction history, income and cash-flow analytics, and unified CSV import/export.

Existing data remains compatible: when the saved `xpense-netlify-v1` state has no `incomes` property, the app adds an empty income collection without resetting expenses, budgets, or profile details.

## Run locally

Serve this folder with any static web server. For example:

```powershell
python -m http.server 8080
```

Then open `http://localhost:8080`.

## Deploy to Vercel

See `VERCEL_DEPLOY.md` for the complete GitHub and Vercel deployment procedure.

The app keeps the existing `xpense-netlify-v1` localStorage key, so data already stored in a visitor's browser remains compatible.

## Dependency

Analytics uses a bundled copy of Chart.js 4.4.7, so charts also work offline after the site files are downloaded.
