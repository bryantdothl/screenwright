# PART 03/03 — COPY BACKTEST
## Final 60-second production prompt

Read and follow the MASTER PRODUCTION PROMPT.
Read:
- polycop-production/research/selected-wallet.md
- polycop-production/research/part-02-wallet-analysis.md

MANDATORY CONTINUITY:
Use the exact same public wallet address used in Parts 1 and 2. Do not substitute another wallet.

PURPOSE:
Demonstrate how PolyCop Copy Backtest evaluates historical wallet activity under explicit assumptions. Show the real form, actual settings and actual returned result. This is educational product use, not a live trade or performance promise.

PRODUCT PAGE:
https://polycop.fun/copy-backtest

CAMPAIGN FIT:
Copy-trading Review + Product Tips. Telegram is not needed. Do not show live Telegram copy-trading execution in a historical backtest tutorial.

PRE-FLIGHT:
1. Open the real Copy Backtest page in Playwright.
2. Inspect live form labels, units, defaults, tooltips and validation.
3. Confirm the button is a historical simulation action.
4. Confirm the exact target wallet address matches selected-wallet.md.
5. Capture screenshots of form and actual result.
6. Record UTC timestamp.
7. If the UI requires personal wallet connection, signing or live execution, stop.
8. Do not assume every research-time field is still available.

CONTROLS TO VERIFY, ONLY IF PRESENT:
- Target Wallet Address
- Initial Capital
- Copy Percentage (%)
- Slippage Loss (%)
- Max Price
- Min Price
- Max Tx Amount ($)
- Min Tx Amount ($)
- Max per Yes/No (Market Token)
- Global Max Active Capital ($)
- Allowed Categories
- Blacklist
- Whitelist
- Recent N Transactions
- Run Simulated Copy

TEST ASSUMPTIONS:
An illustrative example may be considered:
- Initial Capital: $1,000
- Copy Percentage: 10%
- Slippage Loss: 1%

These values are not recommendations. Before entering:
- verify units and accepted format in the live UI;
- confirm validation;
- record every changed setting;
- record relevant defaults;
- leave advanced controls unchanged unless their meaning is understood;
- do not force values into fields whose format is unclear.

If the example values are rejected or unclear, use a simpler valid setup or stop and document the blocker. Never alter inputs just to produce an attractive outcome.

ACTUAL RESULT:
Run only the verified historical Run Simulated Copy action. Wait for the real result. Capture unaltered screenshot and record exact result labels/values, all assumptions, filters, limits and UTC snapshot time. Never fabricate a PnL card, chart, result or equity curve.

If the simulation takes too long:
- run it ahead of filming to capture the real result;
- record the actual form setup and actual button interaction;
- show the genuine result screenshot from the same run and same settings in a later scene;
- do not create a recreated dashboard or replace missing result with illustrative output.

Save:
polycop-production/research/part-03-backtest.md

60-SECOND STORYBOARD:

0–4s — OPENING
Use campaigns/polycop/assets/part-03-open.svg.
Text: POLYCOP / COPY BACKTEST / 03 OF 03.

4–12s — OPEN THE TOOL
Navigate to the real https://polycop.fun/copy-backtest page. Show the actual UI and target wallet field.
Narration:
"We compared two wallets, then investigated one in detail. Now I'm testing that same shortlisted wallet in PolyCop's Copy Backtest."
Caption:
"Same wallet. Historical test."

12–24s — CONFIGURATION
Enter the exact wallet address. Show Initial Capital, Copy Percentage and Slippage Loss. State actual values used only after verified.
Narration:
"I enter the same public wallet and define the starting capital, copy percentage and slippage assumption. These are test inputs, not recommended settings."
Caption:
"Define the assumptions"

24–35s — ADVANCED SETTINGS
Show available price limits, transaction limits, exposure controls, category filters and blacklist/whitelist only if visible and understood.
Narration:
"Before running it, I review the available price and transaction limits, exposure controls and market filters. Each setting can change what the simulation includes."
Caption:
"Review limits and filters"

35–49s — ACTUAL SIMULATION RESULT
Click verified historical Run Simulated Copy. Wait for actual result. Show genuine returned output, hold it long enough to read. If the real simulation result was captured in advance, show the unaltered screenshot from that exact run/settings.
Narration:
"Then I run the historical simulation and inspect the result returned by PolyCop. The numbers need to be read alongside the exact assumptions used."
Caption:
"Actual historical simulation"

49–56s — INTERPRETATION
Keep actual result visible. State a specific result only if verified and readable. Otherwise give general limitation.
Narration:
"Changing capital, copy size, slippage or filters can change the outcome. A backtest is not a live return or a forecast."
Caption:
"Historical results are not guarantees"

56–60s — CLOSING
Use campaigns/polycop/assets/part-03-close.svg.
Text: POLYCOP WALLET RESEARCH / SERIES COMPLETE.
Show https://polycop.fun/copy-backtest.

VOICE:
Natural English, calm and precise. No promotional claims. Do not state a numerical outcome in narration unless the actual result is visible and verified.

SAFETY:
Never connect a personal wallet, expose keys, sign, deposit, withdraw, transfer or place a live order. Only use the verified historical simulator. If action is ambiguous, stop.

SCREENWRIGHT:
Use real Playwright demo steps and actual supported Screenwright recording tool/schema. No mock-app evidence. Real website is the main visual. Use the actual title/closing SVGs, natural TTS, synchronized short subtitles, SRT, quiet original ambient music with ducking and restrained transitions.

OUTPUT:
polycop-production/exports/polycop-video-03-copy-backtest.mp4
polycop-production/subtitles/polycop-video-03-copy-backtest.captions.srt
polycop-production/research/part-03-backtest.md
polycop-production/screenshots/part-03/
polycop-production/scripts/polycop-video-03-demo-steps.json

QC:
Target 60 seconds (58–62 only if needed).
Verify same wallet as Parts 1 and 2.
Verify exact settings and actual returned output.
Confirm no simulated result is described as live profit.
Play full video and verify narration, subtitles, music, transitions, resolution, FPS and codecs.
Do not publish automatically.
