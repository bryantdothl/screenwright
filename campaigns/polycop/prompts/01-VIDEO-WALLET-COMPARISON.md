# PART 01/03 — WALLET COMPARISON
## Final 60-second production prompt

Read and follow campaigns/polycop/prompts/00-MASTER-PRODUCTION.md in full.

PURPOSE:
Teach viewers why All PnL alone is insufficient and demonstrate a fair comparison of two actual public wallets using the same PolyCop leaderboard metrics. Select one candidate for deeper research, without recommending that viewers copy it.

PRODUCT PAGE:
https://polycop.fun/leaderboard

CAMPAIGN FIT:
Copy-trading Review + Wallet Analysis + Product Tips.
Telegram is not needed in this part. Use the real website only.

PRE-PRODUCTION RESEARCH:
1. Open the actual leaderboard in Playwright.
2. Wait for the live JavaScript-rendered rows and metrics.
3. Inspect visible labels, tooltips and row layout.
4. Select two public wallets with enough comparable fields. Do not simply pick the highest PnL.
5. Capture their short public addresses and exact displayed values.
6. Use the same metric order for both wallets.
7. Record UTC snapshot time and screenshots.
8. Prefer a comparison that teaches something practical, e.g. a difference between headline All PnL and Copy PnL or between broader performance and recent 20-trade metrics. Only state what actual values support.
9. Save research to polycop-production/research/part-01-comparison.md.
10. Select one wallet for further investigation and save exact address in polycop-production/research/selected-wallet.md. Explain the evidence and one limitation. This is a research shortlist, not a recommendation.

DATA FIELDS — ONLY IF ACTUALLY DISPLAYED:
- Target Wallet / short address
- All PnL
- Copy PnL
- Win Rate
- Slip
- Rec 20 PnL
- Rec 20 WR
- Rec 20 Slip
- Score, 14D Trend, PnL Curve, PnL Ratio, Markets, PNL/VOL, Avg Invest or Hedged only if useful and visible.

60-SECOND STORYBOARD:

0–4s — OPENING CARD
Use campaigns/polycop/assets/part-01-open.svg.
Text: POLYCOP / WALLET COMPARISON / 01 OF 03.
Quick, restrained fade into the real leaderboard.

4–13s — REAL PRODUCT ENTRY
Record browser navigation to https://polycop.fun/leaderboard.
Show real leaderboard loading and table. Hold enough for the viewer to identify the PolyCop page.
Narration:
"All-time profit is an easy number to notice, but it doesn't tell the whole story. I’m using PolyCop's leaderboard to compare two public wallets before deciding which one deserves a closer look."
Caption:
"Start with the data, not the headline"

13–25s — WALLET A
Frame Wallet A and show its actual short address.
Focus, in order, on All PnL, Copy PnL, Win Rate and Slip.
Hold values legibly; do not cover them with subtitles.
Narration:
"For the first wallet, I check All PnL alongside Copy PnL, win rate and the displayed slippage metric. These figures describe different parts of the record, so I don't treat one number as the full picture."
Caption:
"Wallet A · Same four metrics"

25–37s — WALLET B
Show Wallet B's actual address and exactly the same fields in the same order and framing.
Do not manufacture a split-screen comparison or type values over the website.
Narration:
"Then I apply the same checks to a second wallet. Keeping the comparison consistent makes the differences easier to examine without assuming that the larger headline profit is automatically better."
Caption:
"Wallet B · Same comparison"

37–49s — RECENT ACTIVITY
Show actual Rec 20 PnL, Rec 20 WR and Rec 20 Slip for both wallets if visible and readable. If only one wallet's fields can be shown, be explicit and do not imply a symmetric comparison.
Narration:
"I also look at the recent twenty-trade PnL, win rate and slippage. It's a useful snapshot of recent activity, but twenty trades are still a limited sample."
Caption:
"Recent 20-trade context"

49–56s — SHORTLIST
Return to the selected candidate and show its real public address. Save it for Part 2.
Narration:
"One wallet moves forward for a deeper review. That's a research shortlist, not an instruction to copy it."
Caption:
"One candidate moves to Part 02"

56–60s — CLOSING
Use campaigns/polycop/assets/part-01-close.svg.
Text: NEXT — WALLET DEEP DIVE / PART 02 OF 03.
Show PolyCop leaderboard URL in a readable way.

VOICE-OVER:
Use the scene narration above. Natural English, calm and confident, not promotional. Measure actual TTS lengths and adjust wording only if needed. Do not speed up unnaturally.

REAL SCREEN-RECORDING SHOT LIST:
1. Show browser and correct PolyCop domain.
2. Open leaderboard.
3. Wait for visible real wallet rows.
4. Frame Wallet A and capture exact metrics.
5. Frame Wallet B and capture same metrics.
6. Show recent 20 metrics.
7. Return to selected wallet address and hold.
8. Capture screenshots at each step.

SCREENWRIGHT:
Use actual record_presentation_demo only if confirmed in current source/MCP schema. Use genuine Playwright demo.steps. Real browser demo must be the main visual. Opening/closing SVGs are editorial cards only. Use correct scene timing, TTS, subtitle, music and transition schema from source; never guess fields.

OUTPUT:
polycop-production/exports/polycop-video-01-wallet-comparison.mp4
polycop-production/subtitles/polycop-video-01-wallet-comparison.captions.srt
polycop-production/research/part-01-comparison.md
polycop-production/research/selected-wallet.md
polycop-production/screenshots/part-01/
polycop-production/scripts/polycop-video-01-demo-steps.json

QC:
Target 60 seconds (58–62 only if required for natural narration/evidence).
Check every visible value against screenshots.
Confirm selected address is saved exactly for Parts 2 and 3.
Play the complete MP4 and verify audio, subtitles, music, transitions and technical metadata.
Do not publish automatically.
