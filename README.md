# college-planner

A single-page tool for planning how much cash you'll need to put two kids through college when they start in different years, and how to split each year's bill between cash, 529 plans and family gifts.

Open `index.html` in a browser. Everything runs locally, and your inputs are saved in that browser's local storage.

## What it does

- Takes each child's start year, years of school, tuition, room and board, 529 balance, ongoing 529 contributions and a yearly family gift.
- Grows costs with an inflation rate and 529 balances with an expected return.
- Draws the 529s with one of three strategies: **Spread evenly** (balance ÷ years remaining), **529 first**, or **Your plan** (you set the cash for each year).
- Shows cash required per student and per year (both students combined), the peak year, and the 529 balance left after each year.
- Lets you adjust the split by dragging the handle on any bar, or by editing the gift, 529 or cash cells in the year-by-year table. All views stay in sync.
- Optionally keeps $4,000 of tuition per student per year out of the 529 draw so it can count toward the American Opportunity Tax Credit, with the phase-out by filing status and MAGI.
- Can move a finished child's leftover 529 to the sibling.
- Copies the year-by-year table to the clipboard as CSV.

## Notes

A planning model, not tax or financial advice. Returns are constant, and scholarships and state tax rules aren't modelled.
