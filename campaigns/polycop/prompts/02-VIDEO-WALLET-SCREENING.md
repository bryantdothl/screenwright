# PART 02/03 — DEEP WALLET ANALYSIS
## Final 60-second production prompt

Read and follow the MASTER PRODUCTION PROMPT.
Read the completed:
- polycop-production/research/selected-wallet.md
- polycop-production/research/part-01-comparison.md

MANDATORY CONTINUITY:
Use the exact same public wallet address selected in Part 1. Do not change it. If the file or address is missing, stop.

PURPOSE:
Move beyond the comparison and investigate the same wallet's recent activity, market characteristics, strengths and potential risks. Teach viewers how to interpret visible PolyCop information without overstating what it proves.

WEBSITE:
https://polycop.fun/leaderboard

OPTIONAL TELEGRAM:
https://t.me/PolyCop_BOT
Only use Telegram if the actual public @PolyCop_BOT welcome/help screen can be shown safely and it adds a practical tip. Telegram is optional under the campaign brief. Do not invent commands or menus.

RESEARCH BEFORE RECORDING:
1. Open the real leaderboard using Playwright.
2. Locate the exact wallet address from Part 1.
3. Confirm address matches selected-wallet.md.
4. Inspect available recent metrics and any wallet detail view.
5. Review actual tooltips/help text for unfamiliar fields.
6. Record actual values, UTC timestamp and screenshots.
7. Identify one evidence-supported characteristic and one potential risk or limitation. Do not infer intent, strategy or risk beyond the data.
8. Save to polycop-production/research/part-02-wallet-analysis.md.

FIELDS TO INSPECT, ONLY IF PRESENT:
- Rec 20 PnL
- Rec 20 WR
- Rec 20 Slip
- All PnL
- Copy PnL
- Win Rate
- Slip
- Markets
- PNL/VOL
- Avg Invest
- Hedged
- PnL Curve or recent trade details if the live UI exposes them.

Do not claim a 20-trade sample establishes durable performance or predicts the next trade. Do not assign an undocumented meaning to Slip or PNL/VOL.

60-SECOND STORYBOARD:

0–4s — OPENING
Use campaigns/polycop/assets/part-02-open.svg.
Text: POLYCOP / WALLET DEEP DIVE / 02 OF 03.

4–12s — CONTINUITY
Open the actual leaderboard and locate the exact Part 1 wallet. Show its public address.
Narration:
"In part one, I shortlisted a wallet for further research. I'm continuing with that exact same address here, so this review follows the same wallet rather than switching to a new example."
Caption:
"The same wallet from Part 01"

12–25s — RECENT PERFORMANCE
Show Rec 20 PnL, Rec 20 WR and Rec 20 Slip, then compare to broader fields if useful.
Narration:
"First, I review its recent twenty-trade PnL, win rate and slippage, then place that snapshot beside the broader performance figures. Recent activity adds context, but the sample is limited."
Caption:
"Recent activity, in context"

25–39s — TRADING CHARACTERISTICS
Show Markets, PNL/VOL, Avg Invest and Hedged where they genuinely appear. Use real tooltips if available. Hold readable values.
Narration:
"Next, I inspect the markets it trades, PNL to volume, average investment and hedged status where PolyCop provides them. These fields help describe the activity, but their exact meaning should follow the product's own definitions."
Caption:
"Markets · PNL/VOL · Avg Invest · Hedged"

39–47s — OPTIONAL TELEGRAM PRODUCT TIP
Only if verified public bot UI is available without wallet connection. Show the actual @PolyCop_BOT handle and public welcome/help menu for 2–4 seconds. Do not show live copy setup or transaction controls.
Narration, only if the screen supports it:
"PolyCop also has an official Telegram entry point for users who prefer exploring the bot interface."
Caption:
"Official bot · @PolyCop_BOT"
If not safe/useful, omit this scene and use the time to hold the real web evidence.

47–55s — STRENGTH AND RISK
Show the actual evidence supporting one characteristic and one potential limitation.
Narration:
"The useful question is what the evidence supports, and what remains uncertain. Slippage, changing market exposure or a small recent sample can all limit what another account may reproduce."
Caption:
"Strengths need risk context"

55–60s — CLOSING
Use campaigns/polycop/assets/part-02-close.svg.
Text: NEXT — COPY BACKTEST / PART 03 OF 03.
Show https://polycop.fun/copy-backtest.

VOICE:
Natural English documentary/research delivery, no hype. Narration should not read field names like a robotic list. Short subtitles separate from full narration.

TELEGRAM SAFETY:
- Verify exact @PolyCop_BOT handle.
- Public welcome/help only.
- No wallet connection, private keys, signatures, deposits, withdrawals, live copying or trades.
- Hide other users' personal data.
- If login/authentication is required, omit Telegram.

SCREENWRIGHT:
Use real Playwright website recording and supported Screenwright recording MCP. Keep the browser footage as main visual. Use opening/closing SVGs only as editorial cards. TTS, captions, SRT, ambient music ducking and restrained transitions must use the actual source-supported schema.

OUTPUT:
polycop-production/exports/polycop-video-02-wallet-analysis.mp4
polycop-production/subtitles/polycop-video-02-wallet-analysis.captions.srt
polycop-production/research/part-02-wallet-analysis.md
polycop-production/screenshots/part-02/
polycop-production/scripts/polycop-video-02-demo-steps.json

QC:
Target 60 seconds (58–62 only if needed).
Verify same address as Part 1.
Verify all field values and definitions.
Verify any Telegram insert is genuinely @PolyCop_BOT.
Check voice, subtitles, music, transitions, MP4 metadata and full playback.
Do not publish automatically.
