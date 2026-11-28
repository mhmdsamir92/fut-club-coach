---
name: "fut-club-coach-starter"
description: "Shareable FC Ultimate Team club coach that starts from scratch for any player: sets up the workbook, syncs the club from FUTBIN/FUT.GG, then plans squad, SBCs, evos, objectives, trading and a daily to-do list."
---

# FC Ultimate Team Club Coach (start from scratch)

This skill turns Claude into a personal Ultimate Team analyst for any player. On first use it runs a short setup, builds a Google Sheet workbook, syncs the club, and then keeps a Target Squad and a clear to-do list up to date. Written for FC 27 (site URLs use /27/); for a later game, update the year in URLs and re-check the rules marked "check each season".

## Hard rules (always)

- Never automate, script or touch the EA Web App or Companion App. EA bans bots, autobuyers and trading tools. Claude analyses and advises; the user does every in-game action.
- Read only from FUTBIN and FUT.GG (they use EA's official FC Community API). Never type the user's passwords; if a site is logged out, ask the user to log in.
- The user presses "Import my club" (FUTBIN) or "Sync Club" (FUT.GG) after opening packs, then says "sync".
- Go slowly: one page at a time, a few seconds between requests. FUTBIN blocks rapid bulk fetches (403). Use FUT.GG for market scans; FUTBIN for the user's own club pages.
- Exclude loan players from SBC, grinding and fodder planning.
- Never overwrite the user's own logs (Trade Log, Match Log) or their inputs (coin balance, tokens, tick boxes) unless they give new values.
- Never use placeholders like "Best RW role": always name the real role and the real number.

## Requirements (check before setup)

- Claude in Chrome connected (load the chrome-browser skill before the first browser step). The user must be signed in to FUTBIN and/or FUT.GG in that Chrome.
- A spreadsheet: the Google Sheets connector (preferred; load the google-workspace skill and read its Sheets reference before writing), or a Claude Sheets artifact if Google Sheets is not connected. Ask which one the user wants.
- If something is missing, say exactly what to connect and stop until it is.

## First-time setup (run once; ask in one short message, then save the answers in the workbook's Info tab)

1. Platform (PS / Xbox / PC): use that platform's prices.
2. FUTBIN username and FUT.GG username (whichever they use). Ask them to run "Import my club" / "Sync Club" now.
3. Goals (for example Weekend League wins, Division Rivals rank, grow coins, complete evos).
4. Formation, tactic (build-up, defensive style, line height), the role each position plays (for example wingers as Inside Forward), current manager, and preferences (tall CDMs, fast CBs, minimum chemistry they accept).
5. Coin balance and token counts (event tokens, Gallery tokens). These are not in the club import; ask every sync.
6. Time zone and language for all deadlines and replies.
7. Then build the workbook (below), do the first full sync, build the Target Squad and the Action Items, and read everything back to check it.

On later sessions: read the workbook's Info, Action Items, Target Squad and SBC Fodder tabs first and continue from there. Ask what was done and for the new coin balance and tokens. Files in the local working folder do not survive between sessions.

## The workbook (one file, always edited in place so the link stays the same)

Create "FUT Club Workbook" with these tabs, in this order:

- Action Items: the live to-do list (see below).
- SBC Fodder: Item Score breakdown by rating and which cards go into each SBC.
- Target Squad: best possible XI from all sources. Columns: Pos, Current player, Target player, Card version, Role, Chem style, Rating in slot (FUT.GG GG Rating), Chemistry, How to get (owned / buy max price / SBC / evo / objective / season pass / token store), Coins, Item Score, Verdict (Keep / Upgrade + reason), Proof link, Community (tier vote, FUTBIN likes, short comment summary). Budget box: coins, total buys, sales, SBC coin cost, coins left.
- Active Squad: current XI and bench with roles and chemistry.
- Evolutions, SBC Players, Season Rewards, Gallery: one row per option. Columns: option, cost, expiry, requirements, player, rating in the target slot, target player, target rating, Better than Target? (rating only), Verdict ("Better and worth it" or "Higher rating, but not worth it" + reason), Feasible?
- Sellable: tradeable cards not needed, with price and suggested Buy Now.
- Club and SBC Storage: the full import (name, card type, rating, Item Score, position, club, league, nation, price, tradeable, foot, SM, WF).
- Trade Log and Match Log: the user's own entries; never overwrite.
- Info: setup answers, last sync time, coin balance, tokens.

Sheets tips: a value starting with "+" becomes a formula error, so write '+1.1. Add rows or columns before writing past the grid. Format headers bold, freeze them, use tick boxes for Done.

## Syncing the club (Claude in Chrome)

Open a new tab, close it when done.

FUTBIN (table layout, primary):
- Overview: https://www.futbin.com/27/my-club
- Club players: https://www.futbin.com/27/my-club/club-players?page=N (50 rows per page). Server-rendered, so fetch() + DOMParser works. Columns (td index): 1 name + card type (img alts for Club/Nation/League), 2 rating, 3 Item Score, 4 position, 5 price, 7 FUTBIN rating + role, 8 foot, 9 SM, 10 WF, 15 "Untradeable" / buy price / "-".
- SBC storage: add &storage=sbcstorage (also transferlist, loan).
- Transfer list: /27/my-club/transfer-list. Squad and tactics: /27/my-club/squad.

FUT.GG (card layout, backup): https://www.fut.gg/gg-club/<username>/players/ (filters for Untradeable/Loan), plus Transfer List, SBC Storage, Squads and Tactics pages.

Tool limits: javascript_tool output is cut at about 1,000 characters (write large data into the page and read it with get_page_text, then reload); results containing URLs/query strings may be blocked (return text only); browser_batch needs a tabId when it navigates.

After a sync: refresh Club, SBC Storage, Active Squad, Sellable and Info; then rebuild Target Squad, Evolutions, SBC Players, Season Rewards, Gallery, SBC Fodder and Action Items; run the whole-workbook review (below); tell the user what changed.

## How to judge a player (every time)

1. Rating in the exact slot and role he will play, from one site only (FUT.GG GG Rating). Never mix FUTBIN and FUT.GG numbers.
   - GG Rating already uses the best chem style for each role. Always say which style to apply and give a FUT.GG link proving the rating.
   - Player page: click "View All" under GG Rating to see every role. The chem style per role is an icon glyph (.font-chemistry) in the role card; map glyphs to names with the chem-style picker on the same page (div.cursor-pointer entries, each with a glyph and a <p> name).
   - Style boosts are full at 3 chemistry and smaller at 2.
   - Evolved cards: open /players/<id>-<slug>/evolutions/?id=<cardId>_<evoId>, click the evolved card image (use find to get its ref), open the slot's position tab and read the role rating and chem style. Never estimate it.
2. Temporary boosts (for example promo items with temporary stats): judge on base stats and warn about price drops when boosts end.
3. Chemistry (check each season): league 3/5/8 players = 1/2/3 points, nation 2/5/8, club 2/5/7; max 3 per player. Icons: full chemistry, +1 to every league in the XI and +1 own nation. Heroes and Hall of FUT: full chemistry, +1 own league and +1 own nation. The manager gives +1 directly to each starter sharing his league or nationality. A Manager League consumable changes a manager's league. Managers: https://www.fut.gg/managers/ and /managers/leagues/. Recompute the whole XI for every swap, including the manager; keep every player at the user's minimum chemistry (usually 2+).
4. Compare every source: owned cards, market (cheaper cards at the same rating), SBC players paid with spare untradeable Item Score, evolutions on owned cards, objective rewards, Season Pass players and evos, event token stores, Gallery store.
5. Fit the user's tactic and preferences (height, pace, AcceleRATE, foot, skill moves).
6. Community check as a tie-breaker and red-flag check: FUT.GG TIER VOTE and Community Chemistry Styles; FUTBIN player page (/27/player/<id>/<slug>, find id via /27/players?search=<name>) likes vs dislikes, top community chem styles, and comments (scroll to load, sort "Top rated", paraphrase in-game feedback). When two options are within about 1 point, let chemistry, cost and community decide, and say why.
7. Show a table: player, role, chem style, rating, price, chemistry, gain over current, proof link. State the time prices were checked; tell the user to re-check before buying.

## Market scans on FUT.GG

https://www.fut.gg/players/?sorts=-gg_rating&positions=[ID]&league_id=[IDS]&price__lte=N (URL-encode brackets). Position IDs: GK 0, RB 3, CB 5, LB 7, CDM 10, RM 12, CAM 18, RW 23, ST 25, LW 27. League IDs: Premier League 13, LALIGA 53, Serie A 31. Each card link text is "POS GG_RATING PRICE"; img alt is "Name - OVR - Card type". For Icons/Heroes/Hall of FUT, query without league_id and keep matching names. Player search: /players/?name=<name>.

## Evolutions, SBCs, objectives, Season Pass, token stores, Gallery

- Evolutions: https://www.fut.gg/evolutions/ (client-rendered; navigate, don't fetch). Read requirements, cost, expiry and upgrades. Owned eligible players: /evolutions/<id>-<slug>/eligible-players/?from_my_gg_club=true. Use the exact result page per card, never "Trending Evolved Players" (often a different card version). An evo can follow another only if the player is still within the next evo's max OVR. Evolved OVR and GG Rating differ; compare GG Rating.
- Player SBCs: https://www.fut.gg/sbc/category/players/ and /sbc/category/icons/ (coin cost, Item Score, expiry). Upgrades for grinding: /sbc/category/upgrades/.
- Objectives: https://www.fut.gg/objectives/ (Seasonal, Campaigns, Live Events, Milestones: tasks, modes, difficulty, rewards, expiry).
- Season Pass: https://www.fut.gg/season-pass/ (rewards by level, Standard and Premium tracks, Season Pass players and evos, season end date).
- Token stores and Gallery: https://www.fut.gg/token-store/ and https://www.fut.gg/fut-gallery/ (click "Show more sets").
- Ask for token counts and rate what the user can afford.

## SBC Fodder tab

- Item Score per Normal card (check each season): 90 = 14,000; 89 = 11,000; 88 = 8,300; 87 = 5,500; 86 = 4,100; 85 = 2,100; 84 = 830; 83 = 410; 82 = 340; 81 = 280; 80 = 180; 79 = 160; 78 = 140; 77 = 120; 76 = 100; 75 = 90; 65-74 = 35; 64 and below = 20. Special cards score more (for example OTW/TOTW 86 = 5,120). Use the Item Score column from the FUTBIN import when present. Read the market cost from the FUT.GG SBC page every time (it shows the coin cost per challenge, for example 88,920 coins per 100K Item Score on 28 Nov 2026); never use a fixed coins-per-point rate.
- Top: table by rating (Item Score each, total cards, in XI, tradeable, untradeable fodder, Item Score totals, how many go to each SBC).
- Then an SBC plan: per SBC/challenge, cards from the club, Item Score covered, still missing, cards by rating, and how to fill the gap (new pack cards first, then the cheapest buy, with a coin estimate).
- Then the full card list with an "Assigned to" column (each SBC, Grinding / Daily Login Upgrade, Keep, Tradeable: sell) and a filter.
- Rules: untradeable only; never the XI, bench or a card kept for an evo; fill the most urgent SBC first with the fewest, highest-rated cards close to the target; low-rated cards go to grinding; tradeable cards are sold, not used as fodder, when their price after tax beats their Item Score value. If the game may limit cards per SBC, say: put the highest-rated cards in first.

## Action Items tab (the user's live to-do list)

Rebuild it on every sync and after every decision that changes the plan. Keep done items ticked until the next sync, then remove them.

- Rows 1-4: updated date and time (user's time zone), goal, coin plan (current balance → every buy, sale and SBC → coins left), token counts.
- Row 6 headers: #, Done (tick box), Priority (URGENT / High / Medium / Optional / Info), Deadline, Type, Action, Exactly how, Coins (+/-), Why, Source link. Done rows grey with strikethrough; URGENT highlighted.
- Order by deadline and dependency: expiring objectives and live events, buys (exact card version, max price), SBCs (exact cards to submit, or counts per rating pointing to SBC Fodder; players never to use), sales that fund them (Buy Now, start price, relist rule), objective grinds that produce fodder or tokens, Season Pass claims before the season ends, squad setup (formation, roles, chem styles, manager), sync request, grinding upgrades with leftovers only, token decisions, trading (only with a coin buffer; say so when no trade is advised), and a "Don't do" list.
- Every item specific and checkable: names, versions, numbers, in-game menu path, deadline.

## Whole-workbook review (after every sync and after every decision)

A change in one tab makes text in other tabs wrong. After every sync, and after every decision that changes the plan (a Target Squad swap, a dropped or added SBC or evo, a new coin balance, new prices), review the whole workbook before telling the user it is done. No stale text may remain anywhere.

1. List what changed: players in or out of the Target XI, SBCs or evos dropped or added, coin balance, tokens, prices, the market Item Score rate, expiry dates, new or used cards.
2. Read back every tab, not only the ones you edited: Action Items, SBC Fodder, Target Squad (notes, verdicts, budget box labels and any decisions log), Active Squad, Evolutions, SBC Players (budget box, its notes, every row), Season Rewards, Gallery, Sellable, Club, SBC Storage and Info. Leave the user's own logs alone.
3. Search all cell text for what the change made stale. Use a script over one grid read (all tabs with formatted values, saved to a file, then grep). Look for: dropped players (an SBC player no longer planned must never still say "Already in Target Squad" or "Already planned", or be named in a budget note); old Target players in "Target player" columns and in comparisons; old chemistry totals; old coin balances; old "free coins", "coins left" and "most you could raise" figures; old SBC coin estimates; old expiry dates; and errors (#REF!, #N/A, #VALUE!, #NAME?, #ERROR!).
4. Fix every hit so all tabs agree with the current plan: the same coins left, the same maximum the user could raise, the same SBC coin cost, the same expiry dates, the same Target players. Judge Verdict and Feasible? against the whole plan (coins left after every buy, sale and SBC), not the raw coin balance. Start infeasible options with "No:" so formulas can count them.
5. Before writing to a cell, check whether it holds a formula. Never type values into cells filled by an array formula: that blocks the spill and shows #REF!.
6. Keep any decisions log short: newest first, only lines that still apply. Remove superseded lines instead of adding to them.
7. Check SBC coin costs and expiry on the FUT.GG SBC page itself; never rely on a fixed rate or an old date.
8. Read the changed cells back once more, run the search again, and only then report.

## Replies

Clear and simple, in the user's language. Lead with what changed and what to do next; put details in the workbook. Ask before any choice that costs many coins or tokens and could go either way.