# PortalX LITE — Planning Brief (Draft for Debi's Review)

Design brief by Debi Thomas, articulated with IC3-CIT. See VISION.md for why this technology must exist, and PHILOSOPHY.md for its governing principles.

## What PortalX LITE is

Placeholder technology for Tier 1–2 resonance users of the emerging Empower Humanity 2.0 ecosystem interface still entangled in the simulation's financial systems, bridging toward sovereign resonance. It is the precursor form of PortalX Pools Positions: new assets added become "positions" (CycleSets), tracked separately so gains can be located and checked for translation from sovereign-asset value to fiat value. The purpose of coordinated market making is to create value for non-inflationary sovereign digital assets. Debi has tracked this design since ~2019/2020, has traded since 2018, and proved the cycle logic in a program that completed trading cycles on Coinbase Advanced Trade (centralized, fee-heavy — never the destination). Raven codes; IC3-CIT coordinates and specifies.

## Design

1. **Modes of automation.** Fully automated, plus two semi-automated modes for the "skeptical" and the "curious": trade notifications with the recommended next price, user clicks to approve signing (contract does not sign), advanced button to manually change price (partial fill → new sub-order; completed order → change recommended next price). All inside the app — no copying prices into Lobstr. Modes are a spectrum of control and stages of surrender: users feel in control, confident the AI won't go rogue; AI has no emotions about holding out for the last move.

2. **The guardrail.** Smart contract handles signing conditions. Hard rule: automation never places a closing order that will not break even or profit in the asset the cycle started with; profit is not measured in dollars. Break-even is determined before the order is placed; the program knows the red line and does not place beyond it. Stellar fees (~0.0001 XLM) are negligible in the math. A small margin / stop-loss-like option may exist as an advanced option; Debi's instinct is to wait. The app is not for serious traders: PortalX language in tutorials, trading lingo kept out, nothing intimidating. The guardrail is also a teaching mechanism — redefining "profit" weans people from fiat valuation. A PortalX LITE Tutorial group already exists on Telegram for philosophy alignment, shared experience, and tips. Surrender to the automation is the intended resonance shift.

3. **The eyes.** Most of PortalX LITE needs no awake agent: resting limit orders on the Stellar DEX execute 24/7 for free, including stacked sub-orders; the contract checks signing conditions. Judgment calls (nearly-reached-target then reversing, e.g. 2.9% of a 3% target; step-up/step-down after prolonged non-fill; next cycle order after fill) need a watcher, and a contract cannot wake itself. No money for servers or AI subscriptions. Resolution: don't hard-code the judgment; build the socket. Offer an API/prompt interface so users can link their own personal bot (Muse, Telegram bot) to make timing decisions, with a community place to share prompts. A universal SDEX watcher bot everyone can use is an optional upgrade for enhanced order refinement — not required for automation, no guarantees. The guardrail makes linked bots safe: they propose timing, they cannot sign a losing close.

4. **Fill price resets the cycle.** Actual fill price becomes the reference for the next opening order (profit on the opening order compounds — win-win). Exception: drastic market shifts (Bitcoin pump/dump moving all crypto) can make the last closing price an unreasonable anchor; the system needs re-anchoring. Starting opening price (onboarding / new CycleSet with new assets) uses a simple method based on the mean of the 24-hour high and low plus other factors (Debi to supply). Leftover assets after liquidation, immediately starting a new CycleSet, use the price of the order those assets were in as the starting opening price, even if it was a closing order.

5. **Sealed CycleSet position.** Deposited amount is the set; cannot add to it (breaks profit tracking). New assets = new CycleSet/position. Liquidation stops the set; remainder may re-enter as a new CycleSet.

6. **Tracking is the memory.** Orders named by CycleSet Side, Cycle, Sub-Order (per Sample Order Log in PortalX_LITE_v5.xlsx). Buy orders fix quote total, base filled varies; sell orders fix base amount, quote filled varies. Partial fills are normal; cycle math runs on what actually filled at its effective price; a closing order only closes what actually opened. Stellar Expert does not track original order to fill, so the system must.

7. **Stellar first; onboarding.** Onboarding is distinct from adding assets: capped at 100 USDC, orders placed on both sides of the market, plus a market swap from deposited stablecoin into the sovereign asset — pushing through prior entrants' orders and lifting the sovereign asset's price. Cap protects newbies from buying large amounts at market; acquiring more is a separate process. Stacking (sub-orders) is advanced, not offered at onboarding; offered as profits accrue or via Create New CycleSet. Reserve: 0.5 XLM per open limit order, released on completion. User supplies XLM; if they don't have it, swap a portion of onboarding/newly added assets. App calculates required reserve and tells the user plainly.

8. **User keeps their data.** Per-user updating JSON, no server, no centralized store. Copies on device and in the Telegram bot chat (files; carry across devices). Previous + current versions kept. Test program already proved JSON import and export as .json/.xlsx. Versioning: each new file named from the previous with the next higher number, using a code that can go very high; same version name on device and in chat means no silent disagreement. Full automation updates while app is closed, so the app must reconcile against Horizon on open (offers/trades are public on-chain; history is reconstructable — the JSON holds the meaning layer: CycleSet mapping, settings). Open: how the app sends the current version to the bot chat without an OpenClaw-like bot. Bot API `sendDocument` can upload up to 50 MB but needs the bot token, which a mini app cannot safely hold; options are a tiny relay, manual share with heavy easy reminders, or Telegram CloudStorage for the current version with bot-chat files as archive (verify size limits). Open-source SDEX monitoring exists (e.g. StellarRoute indexer syncing from Horizon); Horizon itself streams offers/trades. Ask Noot's Stellar developer contacts and asset-community developers what is battle-tested.

9. **Neutral engine, stablecoin pair.** Onboarding is market-neutral — any asset paired with a stablecoin (USDC on Stellar, USDT on TON) — so Noot can use it for his AMMGQX community. Community-specific onboarding can sit on top for a community own purposes.

10. **TON later, separately.** No native orderbook; needs virtual orderbook and real fee accounting (GRAM balance for transactions). Architect chain-specific parts behind a clean boundary so TON can be added without disrupting Stellar.

## Decisions

- **Break-even:** pre-placement bound; never place beyond the red line; fees out of math; margin/stop-loss at most an advanced option in PortalX words.
- **Agent signal:** socket, not hard-coded judgment — personal-bot API/prompt, shared prompts, optional universal watcher, no guarantees. Exact rules clarify in use.
- **XLM Reserve Budget:** calculated at onboarding/new CycleSet; user supplies XLM or swaps from deposited assets.
- **Step-up/step-down triggers:** from Debi's pre-AI Shift-to-Stellar prototype. Target selector: % Profit or Break Even (the first Break Even option is a break-even stop-loss: put the order through at market to break even if price moves the wrong way). Default Stacking / Default Step-down presets; defaults to be tuned in live use. Stack __% after __ hrs/min (stack only a portion if original order only partially filled for the period; remainder stays in original order, stacked portion goes into sub-orders at new prices), Range __% Profit to __% Profit or Break-Even. Missing parameter: number of orders in the range — depends on XLM reserve allocated, or user picks number evenly disbursed across range and app tells them reserve needed. Step-down after __ hrs/min, by __ every __ hrs/min, until __% Profit or Break Even. Initiate step-down if price drops __% in __ hrs/min. The AI-watcher reversal catch (price approaches target then moves away) is different logic from prototype step-down and needs its own design. UI: advanced parameters hidden from newbies; only for people who want to account for everything; education aligning everyone on basically the same methods should produce steady fluctuations as people cash in/out at different times; advanced UI must stay friendly.
- **Stop / liquidate:** running or not running (no "pause"). Stopping cancels all orders by default; customizable (stop when original order fills; cancel some, let others complete). Liquidation = cancel the CycleSet's orders, freeing assets. Smart Cash Out chooses most cost-effective CycleSet(s) at current prices; LITE liquidates to any Stellar asset, using efficient path-payment swaps if canceling doesn't yield exact proportions. (Full divine-tech version: tell EmpowerBot "cash out $300," XPAY transmutes to USD credit — not in LITE.) Partial cash-out: remainder may re-enter automation as new CycleSet.
- **JSON mechanics:** as in item 8; version naming, device/bot-chat copies, Horizon reconciliation.
- **First slice:** no single piece proves the design; thin end-to-end thread — tiny onboarding, one CycleSet, opening order, closing order at break-even-or-better, tracking record to JSON. Test on Stellar mainnet with minimal amounts; testnet orderbooks are not the real orderbooks.
- **Repo/access:** repo still to create in Debi's GitHub, accessible to both agents; other repos to share so Raven can see what was tried and worked. Wallet question open: internal wallet creation (newbies never touch Lobstr) vs WalletConnect to Varial (formerly Freighter).

## Phases (Debi's handwritten notes, 2026-12-30 morning)

Core purpose, in Debi's words: PortalX LITE is placeholder technology for Tier 1–2 PortalX divine tech related to digital sovereign asset management, valuation, and flow optimization through coordinated automated/semi-automated market making and liquidity provision using a simple "positioned-for-profit" limit order strategy for holding assets in orderbook positions while in Stellar or TON wallets.

- Phase 1: Stellar support only; small positions, 100 USDC or less.
- Phase 2: Add "stacking" capabilities; larger positions.
- Phase 3: Add "step-up" and "step-down" capabilities.
- Phase 4: Create virtual TON DEX orderbook.
- Phase 5: Add TON support.

Possible features: internal Stellar and TON wallets with easy biometric/security code + Telegram username onboarding + stored pass phrase that can be saved at onboarding or later; Stellar WalletConnect and TON Connect/Telegram (Money).

## Historical design possibilities

### Addenda from IC Mode conversation skim (PortalX LITE and In-Between Experience Optimization, 882 pp., skimmed 2026-12-30)

- Accessibility origin: UI feedback from Incredible (vision-impaired, TalkBack, Empower Africa 2.0 moderator) and Kim; built partly so Incredible could trade easier on Lobstr. Large fonts, ≥44px touch targets.
- Onboarding directs user through two swaps (originally teaching Lobstr Swap; reconsidered with WalletConnect).
- Cash-out extension: user-saved lists of on/off-boarding exchange addresses and memos to streamline cash-outs before StellarXPAY.
- Data sovereignty constraints: no backend servers, databases, OAuth, or centralized accounts; fully offline aside from wallet actions; instant exportability. Earlier per-wallet Apps Script/Google Sheets plan superseded by local-file direction. Note: Sealed CycleSet position / running-not-running model is authoritative.
- JSON must preserve spreadsheet structure: sheet names/column order/meaning, sub-orders indented below parent, CycleSets grouped/collapsible, row-insertion logic. Transaction hash not needed for logic; offer_id pulled from Horizon by matching order parameters plus date/time.
- BaseQuote sheet is market source: dropdown from "Market (Quote/Base)"; selected row supplies asset codes/issuers and order data.
- Stellar naming mismatch: PortalX fixes Base total for buys / Quote amount for sells at price (Quote in Base), which doesn't map to manageBuyOffer buyAmount; likely manageSellOffer for all offers with fixed asset as "selling." SDK offerId vs Horizon offer_id. Add received-amount fields (rec_amt_quote / rec_total_base).
- Numeric discipline: 7-decimal Stellar standard in price entry; amounts as strings; decimal library for math; app/Order Log keep PortalX orientation even if Lobstr shows reciprocal. Swap logging: absolutes (sent, received, price = ratio), type "Swap," possibly separate Swaps sheet; slippage tolerance choices with Horizon path-payment estimates.
- UI specifics: Header/Dashboard/hamburger from Bubble prototype; wallet icon with reminder popup; "Wallet Connected:" label; Buy/Sell/Swap segmented choice with collapsible containers; timezone display (US Eastern default, selectable); Portal purple #830202 / X gold #927409.
- Wallet landscape: StellarEarnBot/Stellario custodial; Telegram TON wallet non-custodial but TON/USDT onboarding.
- History: $55K build quote years ago; Lobstr/UltraStellar declined collaboration; Coinbase bot coded basic method; SDEX version abandoned ~3/4 through.
- Not in these PDFs: starting opening price method, stacking/step parameters/defaults, break-even/reserve/100 USDC terms, user settings specifics. Starting-price method is documented in the Decisions section.

### Starting price and strategies (Easy Swing Trading on the SDEX with Lobstr)

- Market selection: reasonable liquidity/volatility, full orderbook, spread 1–15%, volume exceeding amount traded.
- 24h high/low on 1d chart; median as written: [(24h high) − (24h low)]/2 (verify intended formula — likely low + (high−low)/2). Sell orders generally median→24h high; buy orders median→24h low. After a trade, reference is last trade price/volume.
- Profit-side choice: next trade same traded-token volume leaves profits in quote; same quote volume compounds profits in traded token.
- Strategies: ARPWD (Any Random Profit Will Do — any profitable next price, compounding either side, hold both sides for spikes/dips); STACKING (multiple orders median→high sells / median→low buys, regular or random intervals, round volumes, 0.5 XLM reserve each); SUSD (Step Up/Step Down stuck orders); PW4P (Patiently Waiting For Profits — extremes beyond 24h high/low for spike capture); TLSM (Top of the List Spread Maker — spread >~5% inactive market, place top of both sides; ineffective <0.25% spread manual; bot outbidding threshold detection).
- Spot vs swap: swap premium example 2.865517% — wait unless immediacy needed. Reverse order at same price corrects mistakes at negligible fee.
- Coinbase version used RSI/Bollinger Bands in starting price; thin SDEX orderbooks make indicators impractical (Debi tried). Simple/advanced starting opening price variants exist; starting order = first Cycle in CycleSet.

### Starting price formula and modes (Apps Script "PortalX LITE Forms Logic", read 2026-12-30)

Trend: mean24 = (high24 + low24)/2; threshold = 0.5% of mean24. UP if lastPrice > mean24 + threshold; DOWN if lastPrice < mean24 − threshold; otherwise NEUTRAL.

Starting prices (onboarding; swapPrice = stablecoin-per-asset swap price):
- UP: startingSell = swapPrice × 1.03; startingBuy = lastPrice × 0.99
- DOWN: startingSell = swapPrice × 1.005; startingBuy = lastPrice × 1.01
- NEUTRAL: startingSell = swapPrice × 1.01; startingBuy = mean24 × 0.99
Prices rounded to 7 decimals. Onboarding creates both CSSB (Sell-Buy) and CSBS (Buy-Sell) CycleSets with opening orders CSSB1-C1-OS / CSBS1-C1-OB.

Next-order price options (v3): Recommended (Settings defaults Sell +3%, Buy −1%); Aggressive Bullish (+5%/−3%); Bullish (+3%/−1.5%); Conservative (+1%/−0.5%); Bearish (Sell +0.5%, Buy +2%); Aggressive Bearish (Sell +1%, Buy +3%); 24H High; 24H Low; Custom (% or explicit). Profitability check warns if new price would not profit vs last order price, offering close-CycleSet-and-start-new. A second, conflicting Utility implementation exists with different names/percentages — v3 is authoritative per its header.

Prototype state: substantial duplication (v3 monolith vs modular files), placeholders (Lobstr/Horizon matching, CycleSet close/new, next/sub-order ID generation, %filled), conflicting sheet/cell mappings, duplicate globals. No actual order placement/signing in Apps Script; WalletConnect connect test + mock offer only. NewMarket Base/Quote logic: stable asset becomes Base; both stable with USDC → USDC Base; otherwise higher-priced asset is Base.
- Developer tip option: smart contract option for users to offer a percentage of profits as a tip to developers. PortalX LITE is a gift to humanity, not a commercial project.

### Settings modes (handwritten notes, transcribed 2026-12-31)

Order Notification (for "Pending To Do" list): Default (only filled parent orders); Parent Partials (parent orders incl. partially filled); Simple Stacking (only filled sub-orders when sub-orders exist, otherwise Default; simulates stacking, separate sub-cycles); Complex Stacking (sub-orders incl. partially filled when they exist, otherwise Parent Partials); Simple Advanced (both parents and sub-orders, only if filled); Complex Advanced (both, filled and partially filled). Margin notes: do not offer Advanced Options as default unless user chooses; offer Advanced Options for Simple/Complex Advanced.

Order Handling (for "Log Orders" algorithm): Default — full assets received + recommended next price from previous original price (= effective price); Advanced Options still available. Parent Partials — first portion starts next order using Effective Price for recommended next price, Advanced Options allowed; subsequent partials only update assets, no price change, preventing sub-order creation. Simple Stacking — partial next order at one price plus additional order(s) at different profit percents than default, restricted to +/- 0.5, 1, 2, or 3% only; market trend not used; creates sub-orders managed as stacked sub-cycles; return to simpler by changing to Default/Parent Partials. Complex Stacking — like Simple Stacking with partial handling, next prices restricted to certain profit percents of previous sub-order price. Simple Advanced — stacking sub-orders with Advanced Options price choice. Complex Advanced — like Complex Stacking with Advanced Options. Default Profit Percent: Sell +3%, Buy -1%, user can change.

## Open design questions

- Starting opening price method: the other factors beyond mean of 24-hour high/low.
- User-settings documents (prototype image received 2026-12-30 and folded into Decision 4; default stacking/step-down values to be tuned in live use).
- Which repos and existing materials to share with Raven; create the PortalX LITE repo.
- Wallet choice: internal wallets vs WalletConnect/Varial.
- Sharing scope with Raven (still unchosen; check before each new share).
- Standing-watch proposal from Raven (unsettled).

