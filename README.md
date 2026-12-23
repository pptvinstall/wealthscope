# WealthScope

> **Moved:** This repository is archived. The live app is now at https://pptvinstall.github.io/jwood-tools/wealthscope/ and its source lives in the `jwood-tools` repo under `wealthscope/`. The old URL redirects there.

A wealth calculator that runs in your browser. Enter a starting amount, where the money came from, your filing status and state, and an investment plan. WealthScope shows what you keep after taxes, how the money could grow, and what it's worth in today's dollars.

## Use it

Open `index.html` in a browser. There's nothing to install and no account needed. Saved scenarios stay in your own browser.

## What it shows

- **Simple or Advanced mode.** Simple covers the basics. Advanced lets you change tax, investment, income and allocation settings.
- **Overview:** money available to invest, ending portfolio, value after selling, and value in today's dollars.
- **Tabs:** Allocation, Taxes, Income, Growth, Lump sum vs. annuity, and a year-by-year Schedule.
- **Save, load and export** scenarios.

Results are estimates for planning only, not tax or financial advice.

## Files

| File | What it holds |
| --- | --- |
| `index.html` | The page |
| `app.js` | All the calculations and screens |
| `styles.css` | The look |
| `data/federal-2026.js` | 2026 federal tax brackets |
| `data/states.js` | State tax rates (simple planning estimates) |
| `data/assets.js` | Investment types and allocation profiles |

<details>
<summary>Advanced details</summary>

- Charts use Chart.js 4.4.7 from the jsDelivr CDN.
- Script tags carry a `?v=` version so browsers pick up new files after an update. Bump it when you change a file.
</details>
