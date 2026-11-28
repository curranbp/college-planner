# college-planner

A single-page tool for planning how much cash you'll need to put two kids through college when they start in different years, and how to split each year's bill between cash, 529 plans and family gifts.

Open `index.html` in a browser (or the GitHub Pages site). Your inputs are saved in that browser, and sync across devices when you sign in.

## What it does

- Takes each child's start year, years of school, tuition, room and board, 529 balance, ongoing 529 contributions and a yearly family gift.
- Fixed scholarship amounts per child (separate undergrad and grad amounts, editable per year), applied to tuition first and netted out of the education credits.
- Optional grad school per child (start year, years, tuition and living costs), paid from cash, 529 or gifts like undergrad years, with the Lifetime Learning Credit in place of the AOTC.
- Grows costs with an inflation rate and 529 balances with an expected return.
- Draws the 529s with one of three strategies: **Spread evenly** (balance ÷ years remaining), **529 first**, or **Your plan** (you set the cash for each year).
- Shows cash required per student and per year (both students combined), the peak year, and the 529 balance left after each year.
- In years when both kids are enrolled, lets you fix the combined cash total: change one child's cash and the other's adjusts to keep the total.
- A **Trend** tab with one line chart of total cash outlay per year and 529 balances (combined, plus each child dashed).
- Lets you adjust the split by dragging the handle on any bar, or by editing the gift, 529 or cash cells in the year-by-year table. All views stay in sync.
- Optionally keeps $4,000 of tuition per student per year out of the 529 draw so it can count toward the American Opportunity Tax Credit, with the phase-out by filing status and MAGI.
- Can move a finished child's leftover 529 to the sibling.
- **Save as my defaults** stores the current plan as your own starting point (synced when signed in); Reset returns to it instead of the sample. Your numbers are never written into this public repo.
- Copies the year-by-year table to the clipboard as CSV.

## Install on a phone

On iPhone, open the GitHub Pages site in Safari, tap Share → **Add to Home Screen**. It opens full-screen with its own icon and works offline (cloud sync resumes when you're back online). Sign in once inside the installed app, since it keeps its own storage separate from Safari.

When you change the app files, bump `VERSION` in `sw.js` so installed copies pick up the update.

## Cloud sync

Sign in with the **Sign in to sync** button under the title to sync your plan across devices. It uses the same Firebase project as [training-log](https://github.com/curranbp/training-log), so the same email and password work for both. The plan is stored as one document at `users/{uid}/data/college`. When two devices disagree, the most recent edit wins. Sync only works from a web address Firebase allows (such as `curranbp.github.io`), not from a file opened straight off your computer.

## Notes

A planning model, not tax or financial advice. Returns are constant, and scholarships and state tax rules aren't modelled.
