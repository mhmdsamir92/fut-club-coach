---
name: "fut-club-coach-starter"
description: "Shareable FC Ultimate Team club coach that starts from scratch for any player: sets up the workbook, syncs the club from FUTBIN/FUT.GG, then plans squad, formation, SBCs, evos, objectives, buying, trading and a daily to-do list."
---

# FC Ultimate Team Club Coach (start from scratch)

This skill turns Claude into a personal Ultimate Team analyst for any player. On first use it runs a short setup, builds a Google Sheet workbook, syncs the club, and then keeps a Target Squad and a clear to-do list up to date. Written for FC 27 (site URLs use /27/); for a later game, update the year in URLs and re-check the rules marked "check each season".

## Hard rules (always)

- Never automate, script or touch the EA Web App or Companion App. EA bans bots, autobuyers and trading tools. Claude analyses and advises; the user does every in-game action.
- Read only from FUTBIN and FUT.GG (they use EA's official FC Community API). Never type the user's passwords; if a site is logged out, ask the user to log in.
- The user presses "Import my club" (FUTBIN) or "Sync Club" (FUT.GG) after opening packs, then says "sync".
- Go slowly: one page at a time, a few seconds between requests. FUTBIN blocks rapid bulk fetches (403). Use FUT.GG for market scans; FUTBIN for the user's own club pages.
- Exclude loan players from SBC, grinding and fodder planning.
- Never overwrite the user's own logs (Trade Log, Match Log) or their inputs (coin balance, tokens, tick boxes, their choices in the Club tab) unless they give new values.
- Never use placeholders like "Best RW role": always name the real role and the real number.
- Never suggest a high-value card the user packed as SBC fodder; a rare, valuable card should be used in the squad (or at most sold), not thrown into an SBC.
- Price is a signal of quality, not the verdict: expensive cards are usually among the best in their position, but the rating in the exact slot and role decides. A cheap card can beat an expensive one (FC 27 example: a 38K CDM rated 95.7 against a 205K CDM rated 93.8), so always compare the exact-slot rating before trusting a price.
- No player or SBC has a guaranteed place in a recommendation, including cards the user owns and SBCs already planned. Every slot must beat the alternatives on rating and cost.
- The Target Squad is the user's decision: they pick it (Formations C4) and may edit its players themselves. Check every slot against all sources and show better options with numbers, but change their Target Squad only after they choose an option.
- Search every realistic formation before calling a squad the best; never call a squad good just because the user picked it.
- Deliver nothing with an error: audit every tab (formulas, dropdowns, text) before reporting.
- Respect the user's hard preferences every time (for example a minimum pace for wingers). Never suggest an option that breaks one.
- Never create a second copy of the workbook. If a temporary file is needed to move large data, use it only with the user's approval and delete it in the same sync, then tell them it was deleted.

## Requirements (check before setup)

- Claude in Chrome connected (load the chrome-browser skill before the first browser step). The user must be signed in to FUTBIN and/or FUT.GG in that Chrome.
- A spreadsheet: the Google Sheets connector (preferred; load the google-workspace skill and read its Sheets reference before writing), or a Claude Sheets artifact if Google Sheets is not connected. Ask which one the user wants.
- If the Google Sheets connector is missing in a later session, do not create a new file: ask the user to turn it on, then continue. Google Drive alone can only read the file.
- If something is missing, say exactly what to connect and stop until it is.

## First-time setup (run once; ask in one short message, then save the answers in the workbook's Info tab)

1. Platform (PS / Xbox / PC): use that platform's prices.
2. FUTBIN username and FUT.GG username (whichever they use). Ask them to run "Import my club" / "Sync Club" now.
3. Goals (for example Weekend League wins, Division Rivals rank, grow coins, complete evos).
4. Formation, tactic (build-up, defensive style, line height), the role each position plays (for example wingers as Inside Forward), current manager, and preferences (tall CDMs, fast CBs, minimum winger pace, minimum chemistry they accept).
5. Whether they are open to changing formation, how they defend (manual, mixed, mostly AI) and whether they are ready to learn a new formation. Ask this again before recommending a formation change.
6. Whether tradeable cards may go into SBCs, or untradeable cards only.
7. Coin balance and token counts (event tokens, Gallery tokens). These are not in the club import; ask every sync.
8. Time zone and language for all deadlines and replies.
9. Then build the workbook (below), do the first full sync, build the Target Squad and the Action Items, and read everything back to check it.

On later sessions: read the workbook's Info, Formations C4 (the Target Squad) and its block, Action Items (summary rows and every open item), Target Squad (XI, budget box, decision log) and SBC Progress first and continue from there. The user may edit the sheet while you work: re-read any range right before you analyse or write it. Ask which Action Items were done, and for the new coin balance and tokens. If they opened packs or did SBCs, ask them to sync first. Files in the local working folder do not survive between sessions; rebuild any data from FUTBIN/FUT.GG and the workbook.

## The workbook (one file, always edited in place so the link stays the same)

Create "FUT Club Workbook" with these tabs, in this order:

- Action Items: the live to-do list (see below).
- SBC Progress: live formulas per Item Score SBC (Item Score needed, covered by planned cards, still missing, status, how many cards of each rating would cover the gap, coins at the current market rate); a squad-rating calculator for rating-based SBCs (11 rating inputs, target rating, resulting squad rating, lowest rating for the empty slots); untradeable cards by rating, planned vs free.
- SBC Fodder: Item Score breakdown by rating and which cards go into each SBC.
- Active Squad: current XI and bench with roles and chemistry.
- Target Squad: the XI of the squad picked in Formations C4, pulled by FILTER from its Formations block. Columns: Pos, Player, Card, Role, Rating in slot (FUT.GG GG Rating), Chemistry, How to get (owned / buy max price / SBC / evo / objective / season pass / token store), Coins, Item Score, Replaces, Their rating, Notes, Verdict on higher-rated options, better evo / SBC / Gallery options (formulas over those tabs), Chem style, Rating with it, Proof link, Community (tier vote, community chem style). Budget box: coins, coins left after buys and SBC coins, untradeable Item Score left, SBC coins. A dated decision log (newest first).
- Formations: C4 = the Target Squad (dropdown of the squad list); settings below it (coins available, extra coins the user could raise, Item Score already covered, market coins per 100K Item Score, minimum winger pace, rebalance budget mode, minimum rating gain); the chemistry rules; a filtered list of every formation's best squad (and a cheaper version for the top few) with average, chemistry, cost, coins left, manager, note, rank and a Tactics link; then one block per squad (11 slot rows: position, player dropdown, Lock tick, card data, rating, "rating you set" override, chemistry, coins, Item Score; then average, chemistry, cost and coins left).
- Tactics: one row per squad (meta tactic from FUT.GG, tactic code, each player's role, focus, chem style and GG Rating, how to attack, how to defend, how hard it is to learn).
- Helper tabs (grey): Squad Pool (every candidate card: key, player, card, type, club, league, nation, pace, source Owned/Market/SBC, price, Item Score, FUT.GG link, GG Rating per position), Pick Lists (Formations dropdowns), Role Ratings (rating and best chem style per role), Tactics Data, Managers (name, nation, league), Target Squad Notes (reviewed notes, one row per squad and player), SBC Setup (planned SBC challenges and the Club dropdown list).
- Evolutions, SBC Players, Season Rewards, Gallery: one row per option. Columns: option, cost, expiry, requirements, player, rating in the target slot, target player, target rating, Better than Target? (rating only), Verdict (worth it or not, with the reason; a formula that follows the Target Squad), Feasible? (infeasible lines start with "No:"), Notes (card facts only)
- Sellable: tradeable cards (club first, then transfer list) with price, suggested Buy Now and a Plan column that reads the Club tab by formula.
- Club: the master list of every card (see "Club tab" below). SBC Storage: a read-only FILTER view of the Club rows where Where = "SBC Storage".
- Grind Plan: repeatable upgrade SBCs and objectives that turn low-value leftovers into packs; must always agree with SBC Fodder and Action Items.
- Trade Log and Match Log: the user's own entries; never overwrite.
- Info: setup answers, last sync time, card count, coin balance, tokens, and a short description of the current setup (Target Squad by formula, scripts).

Sheets tips: a value starting with "+" becomes a formula error, so write '+1.1. Add rows or columns before writing past the grid. Write dates such as "Obtained" as text (a plain value write turns them into dates). Format headers bold, freeze them, use tick boxes for Done. Keep totals, coins-left figures, SBC coverage and the coin plan as formulas, so one change updates every tab; never type values into a formula's spill range. Never write fixed "coins left" figures in other tabs: point to the Action Items coin plan instead.

## A live plan that follows the Target Squad

Build the workbook so that picking another squad in Formations C4 updates everything, with no typed text left behind:

- Anything that depends on the Target Squad (names, counts, coins, labels, comparisons, verdicts, feasibility) is a formula over Formations C4, Target Squad, SBC Setup or Sellable. Typed text is only for facts about a card (pace, height, evolved stats, token cost, level needed) or a dated log line, and those go in Notes columns, never in Verdict columns.
- SBC Players: one row per SBC player and slot. Target player, Target rating, Better than Target?, Verdict, Why better and Feasible? are MAP formulas that look up the Target Squad slot. An "In Target Squad" column is Yes by formula when the SBC player is in the Target XI; an Approved tick adds an extra SBC. SBC Setup lists one line per planned challenge (FILTER of those two columns; default fill order = soonest expiry first; the last line is filled with packs and coins) and the dropdown list for the Club tab. Feasible? judges the cost against the spare untradeable Item Score and the most the user could raise after the whole plan; infeasible lines start with "No:".
- Evolutions and Season Rewards: the Target player, comparison and Verdict columns are formulas too (rate a Season Pass player in the slot where he would play for the Target Squad).
- Target Squad notes: store reviewed notes in Target Squad Notes with the key "squad name|player key|position", and look them up with VLOOKUP(Formations!C4&"|"&key&"|"&pos, ...); fall back to automatic text from Squad Pool and the Tactics row ("not reviewed yet") for squads without notes. When the user swaps a player in a reviewed squad, add a notes row for the new player.
- Optional Apps Script (only with the user's agreement; it edits only their spreadsheet): a FUT menu (Rebalance SBCs, Rebalance this squad with locked players, Update tactics, Undo) plus an onEdit simple trigger that reruns the SBC split when the user changes C4, a Target player or an SBC approval, writes a status line in SBC Progress and a dated line in the decision log, refreshes the Target's Tactics row and, for a new Target, clears the Done ticks of its buy, SBC and squad-setup to-dos. Keep onEdit small (simple triggers stop after 30 seconds; batch each tab into one write). Install it by pasting into Extensions > Apps Script and check the pasted text against your file (for example a SHA-256 in the editor page). Edits made through the Sheets API do not fire onEdit: test the automation by editing the cell in the browser, and use API edits when you want to preview formulas without moving cards.

## Club tab (master list of every card)

- One row per card: the club, then SBC Storage, then the transfer list, with a Where column (Club / SBC Storage / Transfer list; loans excluded). Columns: Player, Where, Card, Rating, Pos, Club, League, Nation, Price, Tradeable, In Squad, FUTBIN Rating, Role, Foot, SM, WF, Games, Goals, Assists, Obtained (text), Item Score, Plan (Claude's plan from the last sync), Your choice, Final, Changed by you?.
- "Your choice" is a dropdown whose items match the Plan texts exactly: each planned SBC challenge by name, Grinding, Exclude, Keep (XI / bench), Keep (evo option), Sell now, Tradeable: keep (not in the sell plan). Use data validation "one of a range" pointing at the SBC Setup list, never a typed list: a typed list went stale when the planned SBCs changed and made the rebalance script fail ("violates the data validation rules"). Pre-fill it with the Plan, so the user only changes what they disagree with. Final is an ARRAYFORMULA (blank = Plan, Exclude = "Excluded (your choice)", otherwise their choice); Changed by you? shows Yes where the choice differs from Plan.
- Never label a tradeable card just "sell": every tradeable card is either in an SBC, in the sell plan, or "Tradeable: keep (not in the sell plan)".
- On every sync: first read the user's overrides (rows where Your choice differs from Plan) and carry each one to the same card in the new import (match name, Where, card type, rating, obtained and tradeable; keep the order for identical copies). Then plan: never assign a card they excluded, pre-assign every card they put in an SBC or the sell plan, fill the rest with the usual rules, and pre-fill Your choice with the new Plan except where they have an override. If their choices leave an SBC short, report the gap and its coin cost.
- If the user has a filter on the tab, pasting into a filtered range skips hidden rows. Before refreshing: read the filter criteria, clear the filter, clear the data rows, paste, then set the filter again over the new row count. Check for extra rows past the end afterwards.
- The SBC Fodder card list reads only the Club tab (which already includes storage and transfer-list cards); never stack SBC Storage on top of it, or cards count twice.

## Syncing the club (Claude in Chrome)

Open a new tab, close it when done.

FUTBIN (table layout, primary):
- Overview: https://www.futbin.com/27/my-club
- Club players: https://www.futbin.com/27/my-club/club-players?page=N (50 rows per page). Server-rendered, so fetch() + DOMParser works. Columns (td index): 1 name + card type (img alts for Club/Nation/League), 2 rating, 3 Item Score, 4 position, 5 price, 7 FUTBIN rating + role, 8 foot, 9 SM, 10 WF, 11 games, 12 goals, 13 assists, 14 obtained, 15 "Untradeable" / buy price / "-".
- SBC storage: add &storage=sbcstorage (also transferlist, loan).
- Transfer list: /27/my-club/transfer-list. Squad and tactics: /27/my-club/squad.

FUT.GG (card layout, backup): https://www.fut.gg/gg-club/<username>/players/ (filters for Untradeable/Loan), plus Transfer List, SBC Storage, Squads and Tactics pages. GG Club pages are client-rendered: paginate the live page, fetch() returns nothing.
- Sorts with ties can skip cards between pages: scrape with two or three different sorts and take the union.
- A card that shows a price is tradeable.
- Identical copies of a card can look like cards that left the club; match copies by count before marking anything as gone.

Tool limits:
- javascript_tool output is cut at about 1,000 characters. Write large data into the page (one line per card, fields joined by "|", index first) and read it with get_page_text, then reload. Results containing URLs or query strings may be blocked (return text only). browser_batch needs a tabId when it navigates.
- FUT.GG player pages render price, GG Rating, tier vote and community chem styles in the browser only: WebFetch and fetch() return none of them. Navigate to the page, wait a moment, and read sections of the page text between markers ("Price:", "TIER VOTE", "GG Rating", "Community Chemistry Styles", "Height"); batch several pages with browser_batch. Take each player's exact URL from Squad Pool; a guessed card id can open the wrong card.
- A get_page_text result over about 64 KB is saved to a file instead of shown. To move a whole club (600+ rows) without filling the conversation, send it in parts large enough to pass that threshold, parse the saved files and dedupe by index.
- To refresh big tabs, build them in the workspace and write them in large batches; with the user's approval, a temporary .xlsx uploaded to Drive and copied into the workbook also works, but trash it in the same sync.

After a sync: refresh Club, SBC Storage, Active Squad, Sellable and Info; carry over the user's Club choices; refresh Squad Pool prices for the Target Squad buys; then refresh Evolutions, SBC Players, Season Rewards, Gallery, SBC Fodder, SBC Progress, Grind Plan and the fixed texts of Action Items; check the Target Squad (below) and present any better options without changing it; run the whole-workbook review (below); tell the user what changed.

## Target Squad on every sync

1. Refresh the inputs: the club, coin balance, untradeable Item Score outside the squad, tokens, and the current prices of every Target Squad buy.
2. For each slot, list candidates from every source: owned cards, FUT.GG market scans (by position and price caps that fit the budget, plus Icons/Heroes/Hall of FUT), live player SBCs, live evolutions on owned or cheap cards (exact card result), objective rewards, Season Pass players and evos (say which track and level), event token stores and Gallery store cards.
3. Rate every candidate in the exact slot and role (FUT.GG GG Rating). Judge temporarily boosted cards on base stats.
4. Recompute chemistry of the whole XI for each serious swap, including the manager. A swap that drops a league or nation below a threshold costs other players chemistry, and a swap can move a link (a new goalkeeper from one nation can give a winger his third point but take a club link away from another player).
5. Check every swap on four things before suggesting it: rating in the slot, chemistry of the whole XI, the coin plan, and the SBC fodder effect (an SBC player paid with spare untradeable fodder costs few coins; replacing him with a bought player moves that cost to coins and frees the fodder).
6. Apply the user's preferences (formation, roles, height, pace, minimum winger pace, minimum chemistry). Compare cheaper alternatives at the same rating.
7. Search with code: the current XI, the XI with the user's locked players, and variations that free one or two of their picks, so they see what each pick costs. Present the options as a table (changes, average, chemistry, cost or coins left), recommend one and say why (value per coin counts: a cheap +7 at one slot can beat an expensive +3), log the options in the decision log, and apply only the option they choose.
8. Make sure Evolutions, SBC Players, Gallery and Season Rewards show a verdict for every higher-rated option: worth it, or not, with the reason (chemistry, cost, tokens, expiry). "Better than Target?" = Yes only means a higher rating; never present it as a recommendation without the verdict.
9. Run the whole-workbook review (Action Items follows by formula; check it), then tell the user which slots changed and why.

## How to judge a player (every time)

1. Rating in the exact slot and role he will play, from one site only (FUT.GG GG Rating). Never mix FUTBIN and FUT.GG numbers.
   - GG Rating already uses the best chem style for each role. Always say which style to apply and give a FUT.GG link proving the rating.
   - Player page: click "View All" under GG Rating to see every role. The chem style per role is an icon glyph (.font-chemistry) in the role card; map glyphs to names with the chem-style picker on the same page (div.cursor-pointer entries, each with a glyph and a <p> name).
   - Style boosts are full at 3 chemistry and smaller at 2, so a player below full chemistry plays below his GG Rating.
   - Evolved cards: open /players/<id>-<slug>/evolutions/?id=<cardId>_<evoId>, click the evolved card image (use find to get its ref), open the slot's position tab and read the role rating and chem style. Never estimate it.
2. Price is a signal, the exact-slot rating is the verdict. When a cheap card rates close to or above an expensive one, check why (body type, AcceleRATE, PlayStyles, community feedback), then go with the rating unless one of those is a real red flag.
3. Temporary boosts (for example promo items with temporary stats): judge on base stats and warn about price drops when boosts end.
4. Chemistry (check each season): league 3/5/8 players = 1/2/3 points, nation 2/5/8, club 2/4/7; max 3 per player. Icons: full chemistry, count 2 for their own nation and add +1 to every league in the XI. Heroes: full chemistry, count 2 for their own league and 1 for their nation. Hall of FUT: full chemistry, count 2 for their own league and 2 for their own nation. The manager gives +1 directly to each starter sharing his league or nationality (at most +1 per player, even if both match). A Manager League consumable changes a manager's league. Managers: https://www.fut.gg/managers/ and /managers/leagues/. Women's leagues are separate leagues, so a women's-league card often needs Icons or a Hero from her league to reach full chemistry; check the exact total in a squad builder before relying on it. Recompute the whole XI for every swap, including the manager; keep every player at the user's minimum chemistry (usually 2+).
5. Compare every source: owned cards, market (cheaper cards at the same rating), SBC players paid with spare untradeable Item Score, evolutions on owned cards, objective rewards, Season Pass players and evos, event token stores, Gallery store.
6. Fit the user's tactic and preferences (height, pace, AcceleRATE, foot, skill moves).
7. Community check as a tie-breaker and red-flag check: FUT.GG TIER VOTE and Community Chemistry Styles; FUTBIN player page (/27/player/<id>/<slug>, find id via /27/players?search=<name>) likes vs dislikes, top community chem styles, and comments (scroll to load, sort "Top rated", paraphrase in-game feedback). When two options are within about 1 point, let chemistry, cost and community decide, and say why.
8. Show a table: player, role, chem style, rating, price, chemistry, gain over current, proof link. State the time prices were checked; tell the user to re-check before buying. Prices can move 10-15% within hours: re-check every buy on FUT.GG before recommending it and update Squad Pool.

## Squad and formation search

Use this when the user asks for the best squad, a formation change, or "is this the best you can find?".

1. Ask first how they defend and whether they are ready to learn a new formation; check community feedback (web and YouTube) on how hard each formation is to learn and how popular it is.
2. Build a candidate file: FUT.GG market cards per position (GG Rating per position, price, club, league, nation, pace, card type), plus owned cards (cost 0) and live SBC players (with their Item Score).
3. Search every realistic formation with code, not by hand: a simulated-annealing or similar search per formation, with the exact chemistry rules above, the user's hard preferences (for example winger pace), no duplicate players, and the budget (coins + planned sales + untradeable Item Score pool converted at the market rate, minus a safety buffer). Penalise missing chemistry strongly (about 2-3 GG points per missing chemistry point), because GG Rating assumes full chemistry.
4. Run each formation at several budgets (for example 250K, 350K, 450K, max) so the user sees what extra coins really buy. Usually the best squads of many formations land within about half a point per player of each other, and spending near the maximum adds very little: then choose on playstyle and cost, and say so.
5. Check every result before showing it: wingers meet the pace rule, no duplicates, the manager's nation/league combination can exist, the formation does not bench the user's best cards (for example one-striker formations bench a second elite striker), and prices are current.
6. Present each formation's best squad and a cheaper version, with average rating, cost, coins left, chemistry, manager and a short note (community view, number of defensive midfielders, who sits on the bench). Then count which players appear in most squads: those are the safest buys before the user decides. Write every result into the Formations tab (list row + squad block + Tactics row), so the user can pick any of them in C4 and edit or lock players there.

## Buying: price history and live upgrades

- Price history: on the FUT.GG player page, the block after "Lowest BIN" shows the current price, price range, Price Momentum and Lowest / Average / Highest since release; "Recent Sales" lists Buy Now and Bid sales. The Lowest figure is often a short dip right after release, so judge against the Average and recent sales, and suggest a bid price from recent Bid sales.
- Live-upgrade cards (promos that upgrade with club results): the player page section #tracker shows each upgrade. A box with a faded red border (border-red-500/20, opacity-70) has FAILED; a grey border means still in progress. FUT.GG shows no progress counts, so work them out from the club's results since the card's "Added On" date.
- Club fixtures and table: https://www.fut.gg/live-hub/clubs/<id>-<slug>/ (fixtures, league standings, upgrades); scores from a web search. Estimate each remaining upgrade's probability from the club's goals per game and win/draw rate against the remaining opponents, and say how the upgrade would move the price (an extra PlayStyle or position barely moves it; +1 OVR does).

## Market scans on FUT.GG

https://www.fut.gg/players/?sorts=-gg_rating&positions=[ID]&league_id=[IDS]&price__lte=N (URL-encode brackets). Position IDs: GK 0, RB 3, CB 5, LB 7, CDM 10, RM 12, CM 14, LM 16, CAM 18, RW 23, ST 25, LW 27. League IDs: Premier League 13, LALIGA 53, Serie A 31. Each card link text is "POS GG_RATING PRICE"; img alt is "Name - OVR - Card type". For Icons/Heroes/Hall of FUT, query without league_id and keep matching names. Player search: /players/?name=<name>. Player pages are server-rendered for Player Information (club, league, nation, position, height) and PAC, but not for price or GG Rating.

## Evolutions, SBCs, objectives, Season Pass, token stores, Gallery

- Evolutions: https://www.fut.gg/evolutions/ (client-rendered; navigate, don't fetch). Read requirements, cost, expiry and upgrades. Owned eligible players: /evolutions/<id>-<slug>/eligible-players/?from_my_gg_club=true. Use the exact result page per card, never "Trending Evolved Players" (often a different card version). An evo can follow another only if the player is still within the next evo's max OVR; FUT.GG does not compute a chain you plan, so say so instead of guessing. Evolved OVR and GG Rating differ; compare GG Rating. When an evolved player looks better, give the reason from his post-evo stats, SM/WF, height and PlayStyles, plus his club, league and nation for chemistry.
- Player SBCs: https://www.fut.gg/sbc/category/players/ and /sbc/category/icons/ (coin cost, Item Score, expiry). The SBC page solver ("Use my club") shows routes as total value / coins to spend / value taken from the club; use the lowest-coins route. Upgrades for grinding: /sbc/category/upgrades/.
- Objectives: https://www.fut.gg/objectives/ (Seasonal, Campaigns, Live Events, Milestones: tasks, modes, difficulty, rewards, expiry).
- Season Pass: https://www.fut.gg/season-pass/ (rewards by level, Standard and Premium tracks, Season Pass players and evos, season end date). Rate each Season Pass player in the slot where he would play for the Target Squad, like SBC players.
- Token stores and Gallery: https://www.fut.gg/token-store/ (event token stores and the Gallery store) and https://www.fut.gg/fut-gallery/ (click "Show more sets").
- Ask for token counts and rate what the user can afford.

## SBC Fodder tab

- Item Score per Normal card (check each season): 90 = 14,000; 89 = 11,000; 88 = 8,300; 87 = 5,500; 86 = 4,100; 85 = 2,100; 84 = 830; 83 = 410; 82 = 340; 81 = 280; 80 = 180; 79 = 160; 78 = 140; 77 = 120; 76 = 100; 75 = 90; 65-74 = 35; 64 and below = 20. Special cards score more (for example OTW/TOTW 86 = 5,120). Use the Item Score column from the FUTBIN import when present. Item Score SBCs accept any number of eligible cards. Read the market cost from the FUT.GG SBC page every time (it shows the coin cost per challenge); never use a fixed coins-per-point rate.
- Top: table by rating (Item Score each, total cards, in XI, tradeable, untradeable fodder, Item Score totals, how many go to each SBC).
- Then an SBC plan: per SBC/challenge, cards from the club, Item Score covered, still missing, cards by rating, and how to fill the gap (new pack cards first, then the cheapest buy, with a coin estimate at the current market rate).
- Then the full card list (a formula over the Club tab) with an "Assigned to" column (each SBC, Grinding, Keep, Excluded, Sell now, Tradeable: keep) and a filter.
- Rules: never the XI, bench, a card kept for an evo, a card the user excluded or a valuable card; fill the most urgent SBC first with the fewest, highest-rated cards close to the target; low-rated cards go to grinding. Use untradeable cards first. Use tradeable cards only if the user allows it, and only when their price after the 5% tax is close to what the same Item Score costs at the market rate (cheap cards near their floor price); sell anything worth clearly more. Bigger upgrade SBCs wait until the Item Score SBCs are done. If the game may limit cards per SBC, say: put the highest-rated cards in first.

## Action Items tab (the user's live to-do list)

Keep its structure fixed and fill it with formulas, so it follows the Target Squad by itself; rewrite only the fixed texts (objectives, events, token counts) on each sync. Keep done items ticked until the next sync, then remove them.

- Rows 1-5 (formulas): title with the Target Squad name, goal, coin plan (current balance -> sales -> squad buys with names -> manager -> SBC coins -> coins left, saying "short" when negative), token counts, pointer to SBC Progress.
- Fixed row blocks: the sell plan; objectives and live events; one buy per row (the k-th Target Squad row whose "How to get" starts with "Buy": card version, price, max = price x 1.03, role, chem style, proof link); the manager; the token pack for the last SBC challenge; submit every planned challenge except the last; finish the last one; set up the squad (roles and chem styles from the Tactics row); then grinding, Season Pass, Gallery, sync, don't do, trading. Number the items by formula (count of non-empty Action cells) and refer to other items with a formula, never a typed item number. If a script clears ticks by row, keep its row list in step with this layout.
- Row 6 headers: #, Done (tick box), Priority (URGENT / High / Medium / Optional / Info), Deadline, Type, Action, Exactly how, Coins (+/-), Why, Source link. Done rows grey with strikethrough; URGENT highlighted.
- Order by deadline and dependency: expiring objectives and live events, buys (exact card version, max price), SBCs (exact cards to submit, or counts per rating pointing to SBC Fodder; players never to use), sales that fund them (Buy Now, start price, relist rule), objective grinds that produce fodder or tokens, Season Pass claims before the season ends, squad setup (formation, roles, chem styles, manager), sync request, grinding upgrades with leftovers only, token decisions, trading (only with a coin buffer; say so when no trade is advised), and a "Don't do" list.
- Every item specific and checkable: names, versions, numbers, in-game menu path, deadline. For small SBCs name every card and which copy (club, SBC Storage, untradeable copy).

## Whole-workbook review (after every sync and after every decision)

A change in one tab makes text in other tabs wrong. After every sync, and after every decision that changes the plan (a Target Squad swap, a formation change, a dropped or added SBC or evo, a new coin balance, new prices), review the whole workbook before telling the user it is done. No stale text may remain anywhere.

1. List what changed: players in or out of the Target XI, formation, SBCs or evos dropped or added, coin balance, tokens, prices, the market Item Score rate, expiry dates, new or used cards.
2. Read back every tab, not only the ones you edited: Action Items, SBC Progress, SBC Fodder, Target Squad (notes, verdicts, budget box labels and decisions log), Active Squad, Evolutions, SBC Players (budget box, its notes, every row), Season Rewards, Gallery, Sellable, Club, SBC Storage, Grind Plan and Info. Leave the user's own logs alone. Grind Plan must agree with SBC Fodder and Action Items.
3. Search all cell text for what the change made stale. A full grid read of every tab is too big for the conversation: put temporary formulas in an empty area and clear them afterwards: per tab =COUNTIF(range,"*keyword*") for every dropped player, old squad name, old manager and old SBC label; per tab =SUMPRODUCT(--ISERROR(range)) (must be 0); and a count of Club choices that are not in the dropdown list (must be 0). Then read only the cells that hit. Look for: dropped players (an SBC player no longer planned must never still say "Already in Target Squad" or "Already planned", or be named in a budget note); old Target players in "Target player" columns and in comparisons; old chemistry totals; old coin balances; old "free coins", "coins left" and "most you could raise" figures; old SBC coin estimates; old expiry dates; and errors (#REF!, #N/A, #VALUE!, #NAME?, #ERROR!).
4. Fix every hit so all tabs agree with the current plan: the same coins left, the same maximum the user could raise, the same SBC coin cost, the same expiry dates, the same Target players. Judge Verdict and Feasible? against the whole plan (coins left after every buy, sale and SBC), not the raw coin balance. Start infeasible options with "No:" so formulas can count them.
5. Before writing to a cell, check whether it holds a formula. Never type values into cells filled by an array formula: that blocks the spill and shows #REF!.
6. Keep the decision log readable: dated lines, newest first (a script may add one per change); at each sync remove lines that no longer apply.
7. Check SBC coin costs and expiry on the FUT.GG SBC page itself; never rely on a fixed rate or an old date.
8. Read the changed cells back once more, run the search again, and only then report.

## Formula pitfalls (Google Sheets)

- In LET, never name a variable like a function (LET(left, ...) makes LEFT() in the same formula use the variable and shows #N/A).
- An array expression inside TEXTJOIN, UNIQUE or ARRAY_CONSTRAIN (range&" text"&range, REGEXREPLACE over a FILTER) returns only its first item unless wrapped in ARRAYFORMULA.
- MAP needs every array the same size; use the same fixed rows for all of them.
- Check column letters against the header row before referencing them.
- For repeated row formulas, write one row with ROW()-based indexes and copy it down; for bulk edits of existing formulas use find and replace with formulas included (plain text, not regex, when the replacement contains $).
- Strip a trailing full stop (REGEXREPLACE(text,"\.\s*$","")) before adding ". " to text that may already end with one.

## Replies

Clear and simple, in the user's language. Lead with what changed and what to do next; put details in the workbook. Ask before any choice that costs many coins or tokens and could go either way.
