# PortalX LITE — Philosophy and key points

- **Automate the manual method.** PortalX LITE systematizes how its architect manually traded successfully: pick your price, position for profit, wait for the market to come to you.
- **Profit in tokens, not dollars.** A cycle profits in the asset it started with. Fiat valuation is a weaning step, not the goal.
- **Break-even-or-profit floor.** Automation never places a closing order that will not break even or profit in the starting asset, determined before placement. No forced sells at a loss; stopping means canceling orders.
- **Sealed CycleSet positions.** A deposited amount is a set that cannot be added to; new assets start a new CycleSet. Orders are tracked by CycleSet Side / Cycle / Sub-Order, partial fills included, math on actual effective fill price.
- **Resting orders first.** Limit orders on the Stellar DEX execute 24/7 without any awake agent. A watcher/keeper for strategic timing (e.g. taking a still-profitable close when price nearly reaches target then reverses) is an **optional advanced feature**, not core infrastructure.
- **Modes ladder.** Fully automated, plus semi-automated modes for the skeptical and curious: Default, Parent Partials, Simple/Complex Stacking, Simple/Complex Advanced. Advanced options are never the default unless the user chooses. More surrender, more prosper; education redefines "profit."
- **Neutral engine.** Any Stellar asset paired with a stablecoin (USDC; USDT on TON later). Community-specific onboarding can sit on top.
- **User keeps their data.** Per-user updating JSON, copies on device and in Telegram bot chat, no server or centralized store.
- **Running or not running.** No pause. Liquidation cancels a CycleSet's orders; Smart Cash Out chooses the most cost-effective set(s).
- **Accessibility from the start**, including vision-impaired users; plain PortalX language, no intimidating trading lingo. Not for serious traders.
- **Phases:** 1 Stellar only, small positions (onboarding cap 100 USDC); 2 stacking/larger positions; 3 step-up/step-down; 4 virtual TON orderbook; 5 TON support.
- **Testing:** mainnet with minimal amounts; testnet orderbooks do not behave like real ones.
- **No pools.** Users keep assets in their own wallets at all times. Even "PortalX Pools" are not really pools — they are coordinated parallel CycleSet positions in a shared market.
- **More than a placeholder app.** PortalX LITE is the logic PortalX will use to optimize sovereign asset value flow through the divine tech interface; "sealing a CycleSet position" aligns with future PortalX Pools language.
