# MoneyWise
# 💸 MoneyWise – Pocket Money & Savings Tracker

MoneyWise helps students track their pocket money, see where it goes, and save for something they want. You log money received and money spent, set a savings goal with a target date, and get simple alerts such as how much to save each 


**Live link**: https://jaiswalilina-arch.github.io/MoneyWise/
**Demo video:** https://drive.google.com/file/d/1Tftduzecn2EF_c12WDzxqxWwLRvcVx_c/view?usp=drivesdk

| Mobile | Desktop |
|---|---|
| ![Mobile view](screenshots/mobile.png) | ![Desktop view](screenshots/desktop.png) |

## The problem

Many students receive pocket money but never see how fast it disappears. Small daily spends on snacks, travel and outings add up, and saving for a goal like headphones feels impossible without a clear plan. MoneyWise makes spending visible and turns a goal into a daily amount.

## Features

1. **Add an entry:** record money in or out with a date, category, amount and optional note. Blank fields, zero or negative amounts, invalid dates and future dates are rejected with a clear message.
2. **History:** every entry is listed newest first and saved in the browser, so it is still there after a refresh.
3. **Edit and delete:** fix mistakes or remove entries (delete needs a second tap to confirm). Totals, chart, goal progress and alerts update immediately.
4. **Filter and search:** narrow the history by category, date range or a word in the note.
5. **Dashboard and savings goal:**
   - Cards for money received, money spent and current balance.
   - A spending-by-category chart.
   - A savings goal (name, amount, date) with a progress bar.
6. **Smart alerts:**
   - Daily saving needed to reach the goal by the target date (for example, "Save ₹54 a day to reach your goal in 20 days").
   - Which category takes the biggest share of spending (for example, "Food and snacks are 45% of your spending").
   - Warnings for overspending and for several days without any entries, plus a message when the goal is reached.

Extras: light and dark themes, phone-friendly layout, and a "Load sample data" button for trying the app quickly.

## How to run

No installation is needed. Open `index.html` in any modern browser, or visit the live link above.

## How it works

- **HTML/CSS/JavaScript only:** one file (`index.html`), no frameworks and no external libraries.
- **Storage:** data is kept in the browser's `localStorage`, so it stays on the user's own device and nothing is sent to a server.
- **Rendering:** all data lives in one object. After every change a single `renderAll()` function redraws the stats, chart, goal, alerts and history from that data, which keeps every part consistent.
- **Safety:** notes are escaped before being shown, so typed HTML cannot break the page.

## Tools and AI used

- **Claude (Anthropic):** used to generate the code for the app, review it, and run browser tests (add, edit, delete, filter, validation, persistence and mobile layout). I reviewed the code and tested the app myself.
- **GitHub and GitHub Pages:** to store the code and host the live app.
- **Libraries:** none.

## Possible future improvements

- A monthly budget limit with a warning when it is near.
- A "no-spend day" streak.
- Export of entries to CSV.

## Author

Ilina Jaiswal– Indian AI Builder Challenge 2026, Screening Round

