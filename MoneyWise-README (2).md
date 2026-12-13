# MoneyWise — Student Financial Literacy App

**IAIB 2026 Screening Project | Stage 3 — Screening + Project**

MoneyWise is a student-focused money management app. It helps users record pocket money and expenses, understand where money goes, set a savings goal, and practise everyday financial literacy.

**Live app:** https://radhakrishnasitaram001-spec.github.io/moneywise/  
**GitHub repository:** https://github.com/radhakrishnasitaram001-spec/moneywise

---

## 1. Six mandatory IAIB features

The following six features are the core requirements of the IAIB project brief. They are listed first because all six are mandatory.

| ID | Required feature | How MoneyWise implements it |
|---|---|---|
| F1 | **Add an entry** | Form to add money received or spent, with date, category, amount and optional note. It validates required fields, positive amounts and dates. |
| F2 | **Saved history** | Displays saved transactions newest first. Data is stored in the browser using `localStorage` and remains after refresh/reopening the same browser. |
| F3 | **Edit and delete** | Users can edit or delete a transaction. Dashboard totals, charts, goal progress and messages are recalculated. |
| F4 | **Filter or search** | Search transaction notes/categories, filter by category, and narrow records by a date range. |
| F5 | **Goal and dashboard** | Set a savings goal and target date. Dashboard shows income, expenses, balance, a category chart and a goal progress bar. |
| F6 | **Smart alerts** | Data-based messages update when entries, goals or budgets change. The dated savings-goal message calculates the daily amount needed to reach the target. |

## 2. ✨ Extra features — MoneyWise highlights

These additions go beyond the six mandatory requirements and are designed to make the app more engaging and useful.

- **Monthly Budget Planner:** Set a monthly spending limit and view spending against the limit, remaining budget or overspend.
- **No-Spend Streak:** Shows consecutive completed days without a recorded expense, counted backwards from yesterday.
- **Savings Badges & Milestones:** Unlock visual badges for adding a first entry, setting a savings goal, setting a budget and reaching a three-day no-spend streak.
- **Smart Money Coach:** Gives locally generated, rule-based tips using the user's recorded spending, largest category, balance and goal. It does not call a generative-AI API.
- **What-if Savings Simulator:** Enter a daily saving amount and estimate the total after 7 days, 30 days and 365 days.
- **Financial Literacy Quiz:** Short multiple-choice questions with instant feedback and in-app XP points.
- **Gamification:** XP, levels, progress indicators and colourful achievement cards encourage users to build consistent money habits.
- **English/Hindi interface labels:** Switch the available interface labels using the language selector.

> **Important distinction:** The Money Coach is currently rule-based, not a live AI chatbot. The simulator is an estimate, not a guarantee of future savings.

## 3. Design and user experience

- Bright, friendly visual style inspired by gamified learning apps.
- Responsive layout for laptop, tablet and mobile screens.
- Clear dashboard cards, category chart, progress bars and transaction history.
- No login or sign-up screen; the live app can be opened directly.

## 4. Privacy and data storage

- No account, backend server or API key is required.
- Transactions, savings goal and monthly budget are stored in the current browser's local storage.
- Data does not automatically sync between devices or browsers.
- Clearing browser/site data may remove locally saved information.
- Use fictional/sample data for the IAIB demonstration. Do not enter real personal or financial details.
- MoneyWise provides educational information, not professional financial advice.

## 5. Technology, tools and libraries used

- **HTML5** — page structure and forms.
- **CSS3** — responsive layout, styling and visual components.
- **Vanilla JavaScript** — app logic, validation, calculations, filters, quiz and local storage.
- **Browser localStorage** — saves app data locally in the browser.
- **Google Fonts (DM Sans and Manrope)** — typography, with system-font fallbacks.
- **GitHub** — source-code repository and version control.
- **GitHub Pages** — static website hosting.
- **OpenAI ChatGPT** — AI-assisted coding support, debugging assistance and README drafting.

If you use any additional AI tool, app builder, library or development tool while editing this project, add its name here and in the IAIB submission form. Only list tools that you actually used.

## 6. Project files

```text
moneywise/
├── index.html     # App structure and content
├── styles.css     # Styling and responsive design
├── app.js         # App functionality and data handling
└── README.md      # Project documentation
```

## 7. Run the app locally

1. Download all four project files.
2. Keep `index.html`, `styles.css`, `app.js` and `README.md` together in the same folder.
3. Open `index.html` in a modern web browser.
4. Add fictional sample income and expense entries.
5. Try the goal, budget, filters, simulator and quiz.

No package installation or build command is needed.

## 8. Publish using GitHub Pages

1. Open the [MoneyWise GitHub repository](https://github.com/radhakrishnasitaram001-spec/moneywise).
2. Upload or replace all four files in the repository root.
3. Commit the changes to the `main` branch.
4. Open **Settings → Pages**.
5. Under **Build and deployment**, select **Deploy from a branch**.
6. Select branch **main** and folder **/(root)**, then save.
7. Wait for deployment and open the live app URL.
8. Test the link in a private/incognito browser window to confirm that it opens without login.

## 9. Testing checklist before submission

- [ ] Add income and expense entries; confirm the balance changes.
- [ ] Try blank fields, a negative amount and a future date; confirm invalid entries are rejected.
- [ ] Refresh the browser; confirm saved entries remain.
- [ ] Edit and delete an entry; confirm dashboard values update.
- [ ] Search by note/category and test category/date filters.
- [ ] Set a savings goal with a target date; check progress and daily saving guidance.
- [ ] Change the monthly budget; check the budget status.
- [ ] Test the streak, badges, simulator and quiz.
- [ ] Test the layout on a narrow phone screen and a laptop.
- [ ] Open the public live link in incognito mode without signing in.

## 10. IAIB submission reminder

According to the IAIB project brief:

- Submit a **public GitHub repository** containing the app code and a README with the app description, features, screenshots and tools/libraries used.
- Submit a **live app link** that opens without login or password. The brief says to keep it live until **27 December 2026**.
- Submit a **2–3 minute explanation video** (maximum 3 minutes watched), using an Unlisted YouTube link or a Google Drive link accessible to anyone with the link.
- The brief's suggested video flow is: introduction and problem, who the app helps, demonstration of all six mandatory features, how it was built and one problem solved, and what could be added next.

Always follow the latest official IAIB instructions if they differ from this README.
