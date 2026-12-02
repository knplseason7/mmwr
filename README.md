# Madhura Mavericks · KNPL-7 Auction War Room

Auction-day assistant for Madhura Mavericks at the KNPL-7 Mega Auction (12 Dec 2026).

**Open:** https://knplseason7.github.io/mmwr/

## What's in this repo
- `index.html` – the War Room (works offline after first load; data is kept only on your device).
- `apps-script/Code.gs` – a small read-only data service for the KNPL-7 registration Google Sheet, protected by your private access code.
- `logo.png`, `favicon.png` – Madhura Mavericks crest.

**No Skill Ratings, player stats or draft lists are stored in this repo.** They load at run time from the data service (after you log in) or from files you upload on your own device.

## One-time setup
1. **Data service**: script.google.com → New project → paste `apps-script/Code.gs` →
   Project Settings → Script properties → `LOGIN_USER` = your mobile number, `LOGIN_PASS` = your password →
   Deploy → New deployment → Web app → *Execute as: Me*, *Who has access: Anyone* → copy the URL.
2. Open the War Room → log in with your mobile number and password (paste the URL once on the login screen).
3. Upload your probable draft list (.xlsx) in the same screen (kept on this device only).

## Pool planner
Open **📋 Pool planner**: type your max points and a remark for each of the 200 players, tap **👥 Who can bid** to see which teams are allowed to bid for him in that round (1st round, 2nd round, Rising Star Core pool), and ☆ to mark a target. Marks are shared with the Players tab and My plan.

## Rules
Built on the KNPL-7 Mega Auction Rule Book **Rev. 4A (1 Dec 2026)** – see Setup → *Rules used*.

## Auction day
Open **🏏 Auction Mode**: pick the player as the coaster is drawn, enter the bid with the quick buttons, follow the traffic-light advice and record every sale.
Tap **💬 Ask** for quick answers (what we still need, who can outbid us, best keepers/bowlers available…).

## Squad board (Madhura plan)
- Tab **🦏 Squad board**: the 14 places in three pools — *The Mavericks' Eight* (Top 8, 80,000), *The Rogue Four* (Mid 4, 16,000), *The Lone Two* (Base 2, 4,000). Budgets are editable and soft: unspent points flow down to the next pool, an overspent pool borrows from the next.
- Mark players Target / Back-up / Not for me and give each a slot (WK-Bat, Batter, Bowler, Bat AR, Bowl AR, Fielder) in the **Pool planner** or on the Squad board; the slot menu suggests one from CricHeroes numbers (runs/wickets/catches per match vs the pool, plus your role mark and 🧤 tag).
- Per player: price band (±15% of the Madhura average per place), walk-away price (never above the Rev. 4A rule max, the pool headroom or the must-pick reserves), heat (how many rivals can reach his price), alternates for the slot.
- ⭐ must-pick reserves his money first; "Rival must-pick" assigns a team to predict price pressure (never changes the rules).
- Skill Rating envelope per pool, balance checklist (keeper, left-handers, fielders, hitter) and the three best complete squads, all within the Round 1 limits. Recalculated after every sale; the Live and Practice screens show a "Madhura plan" card for the player on the block.

## Tabs (simplified)
Final draft · ⭐ Madhura picks (all marking, ranking, who-can-bid panel, reset) · 🦏 Squad board · Teams · Practice auction · Live auction · Setup. The old Players & my marks, Pool planner and My plan tabs were merged into Madhura picks and the Squad board; links to them open the new tabs.
