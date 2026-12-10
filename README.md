# MoneyWise — Pocket Money and Savings Tracker

A responsive, browser-based pocket money tracker created for the **IAIB 2026 Screening Project** problem statement. MoneyWise helps students record money received and spent, understand spending categories, and track a dated savings goal.

## Live app

After publishing with GitHub Pages, add your public URL here:

`https://YOUR-GITHUB-USERNAME.github.io/YOUR-REPOSITORY-NAME/`

## Features

This project implements all six mandatory features from the supplied problem statement:

1. **Add an entry** — record date, money in/out, category, positive amount in rupees, and an optional note. Required fields, positive amounts, and future transaction dates are validated.
2. **Saved history** — transactions are saved in the browser's `localStorage` and remain after refresh or reopening the same browser.
3. **Edit and delete** — update or remove any transaction; totals, category chart, goal progress and insights recalculate immediately.
4. **Filter and search** — search notes/categories, filter by category, and choose a date range.
5. **Goal and dashboard** — view received, spent and current balance; see a category spending chart; set a savings target and date with a progress bar.
6. **Smart alerts** — the app calculates the daily amount needed to reach a dated savings goal and the percentage of spending represented by the largest category.

## Technology

- HTML5
- CSS3 (responsive layout)
- Vanilla JavaScript
- Browser `localStorage` for local persistence
- CSS `conic-gradient` for the spending chart
- Google Fonts: DM Sans and Manrope (loaded online; system sans-serif fallback is provided)

## Run locally

No installation or build step is required.

1. Download or clone this repository.
2. Open `index.html` in a modern browser.
3. Add transactions and a savings goal.

For a local development server, you may also use VS Code with the Live Server extension.

## Publish with GitHub Pages

1. Sign in to GitHub and create a **Public** repository, for example `moneywise`.
2. On the repository page, choose **Add file → Upload files**.
3. Upload `index.html`, `styles.css`, `app.js`, and `README.md` (upload the files themselves, not a nested project folder).
4. Scroll down and click **Commit changes**.
5. Open **Settings → Pages**.
6. Under **Build and deployment**, choose **Deploy from a branch**.
7. Select branch **main** and folder **/(root)**, then click **Save**.
8. Wait for GitHub Pages to finish publishing. Your link will look like:
   `https://YOUR-GITHUB-USERNAME.github.io/moneywise/`
9. Open that link in a private/incognito browser window to confirm it loads without signing in. Keep the app available until the date required by the project brief.

If the repository has a different name, replace `moneywise` in the URL with that repository name.

## Important notes

- No login, sign-up, backend, or API key is required.
- Each browser/device has its own separate local data. Transactions are not synced between devices and clearing browser data can remove them.
- Use fictional/sample information only, as required by the project brief. Do not enter real personal or financial details.
- The app is designed for laptop and small-screen mobile browsers.
- The app starts with an empty ledger; add sample/fictional entries to demonstrate the dashboard and alerts.

## Tools and libraries used

- OpenAI ChatGPT (GPT-6) — AI-assisted project implementation and documentation.
- HTML, CSS and vanilla JavaScript — application code.
- Browser localStorage and built-in browser APIs — local data persistence and interface behaviour.
- Google Fonts — DM Sans and Manrope typefaces.
- GitHub — source-code repository.
- GitHub Pages — static website hosting.

No third-party JavaScript framework, charting library, database, or paid service is used.

## Project files

```text
moneywise/
├── index.html
├── styles.css
├── app.js
└── README.md
```
