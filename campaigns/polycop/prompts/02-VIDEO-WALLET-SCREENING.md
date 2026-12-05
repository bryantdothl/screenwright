# PART 02/03 — DEEPER WALLET ANALYSIS
## 37–40 second real PolyCop screen-recorded research video

Read campaigns/polycop/prompts/00-MASTER-PRODUCTION.md and the completed Part 1 evidence report first.

### Continuity — mandatory

Read:
polycop-production/research/selected-wallet.md

Use the exact same public wallet address selected in Part 1. Do not choose another wallet. If the address or Part 1 report is missing, stop and report the missing dependency.

The narrative starts where Part 1 ended: one wallet was shortlisted for further investigation. This video examines the activity and characteristics behind that wallet.

### Campaign relevance and optional Telegram insert

This video covers Wallet Analysis and Product Tips. The main evidence is the real leaderboard for the exact Part 1 wallet. The campaign permits PolyCop Web, Telegram, or both. Telegram is optional, not a requirement.

If the official @PolyCop_BOT public welcome/help menu is accessible without wallet connection, a 2–3 second insert may demonstrate where a user begins or finds help. Verify the exact handle at https://t.me/PolyCop_BOT. Do not invent commands or menu options. Do not connect a wallet, deposit funds, configure active copying, or press any trade/confirmation control. If the bot requires authentication, omit Telegram and keep the video entirely on Web.

### Live product page

https://polycop.fun/leaderboard

### Research focus

Open the actual wallet row or available detail view using real UI elements. Do not assume a detail page exists; inspect the current live interface.

Review the same wallet's available:
- Rec 20 PnL
- Rec 20 WR
- Rec 20 Slip
- All PnL and Copy PnL for context
- Markets
- PNL/VOL
- Avg Invest
- Hedged
- PnL Curve or recent trade detail only if the live UI actually exposes it

Read visible tooltips/help text before explaining unfamiliar fields. Preserve the product's original labels. If a field is not available for this wallet, omit it instead of inventing a value.

Identify:
- one evidence-supported characteristic or strength
- one evidence-supported risk, inconsistency or limitation
- what the metrics cannot establish

A recent 20-trade sample is limited. Do not claim it establishes a durable win rate or predicts the next trade.

Save exact values, UTC timestamp and screenshot references in:
polycop-production/research/part-02-wallet-analysis.md

### Narration and subtitles

Scene A narration:
"I'm continuing with the exact wallet shortlisted in part one. I check its latest twenty-trade PnL, win rate and slippage, then compare the recent record with the broader leaderboard performance."

Scene A caption:
"The same wallet. A closer review."

Scene B narration:
"Markets, PNL/VOL, Avg Invest and Hedged add trading context where available."

Scene B caption:
"Review its trading characteristics"

Scene C narration:
"Recent metrics can reveal risks, but they cannot predict the next trade."

Scene C caption:
"Context, not a forecast"

Use natural English dubbing, not a commercial read. Short subtitle captions must remain separate from the full narration.

### Screen recording shot list

Use the same wallet address from Part 1 throughout.

Build the real browser demo to approximately 20–21 seconds:
1. Navigate to the actual leaderboard and locate the selected wallet using its exact public address.
2. Show the selected address so viewers know the subject is unchanged.
3. Focus Rec 20 PnL, Rec 20 WR and Rec 20 Slip.
4. Return to All PnL, Copy PnL, Win Rate and Slip briefly to connect with Part 1.
5. Inspect Markets, PNL/VOL, Avg Invest and Hedged where these appear for this wallet.
6. Focus on the evidence-supported characteristic and risk identified in the research note. Do not cover values with graphic overlays.

Do not show fields that are not actually present. Do not switch to a different wallet because a more visually interesting row appears.

### Screenwright production call

Use `record_presentation_demo` with a real PolyCop Playwright demo and the same persistent browser recording across the demo scenes.

Output:
polycop-production/exports/polycop-video-02-wallet-analysis.mp4

SRT:
polycop-production/subtitles/polycop-video-02-wallet-analysis.captions.srt

Scenes:
1. 4.2-second opening card: campaigns/polycop/assets/part-02-open.svg.
2. Demo scene A, stage.kind="demo", caption/narration Scene A, target 20 seconds.
3. Demo scene B, stage.kind="demo", caption/narration Scene B, target 5 seconds.
4. Demo scene C, stage.kind="demo", caption/narration Scene C, target 5 seconds.
5. 4.2-second closing card: campaigns/polycop/assets/part-02-close.svg.

Use master prompt settings: 1920x1080, demo-fullscreen, contain fit, real website visible, OpenAI TTS onyx, subtle original ambient background music at low level with ducking, burned captions and SRT. Use Screenwright's built-in restrained scene transitions.

### Campaign proof

The recording must visibly establish the PolyCop website and exact wallet address, then show the actual fields and one evidence-supported characteristic/risk. If Telegram is included, the visible handle must be @PolyCop_BOT and the shown interaction must be non-transactional.

### Final QC

- Target total: 37–40 seconds.
- Confirm the exact Part 1 wallet address is visible and unchanged.
- Verify all figures and field names against actual screenshots.
- Confirm the identified strength and risk are directly supported by the visible data.
- Confirm the video's final line leads naturally into Part 3: Copy Backtest.
- Verify narration, subtitles, music levels, MP4 technical metadata and full playback.

### Output evidence

- research/part-02-wallet-analysis.md
- screenshots/part-02/
- scripts/polycop-video-02-demo-steps.json
- exports/polycop-video-02-wallet-analysis.mp4
- subtitles/polycop-video-02-wallet-analysis.captions.srt

Use Part 2 caption from campaigns/polycop/CAPTIONS.md only after the wording matches the finished video. Do not publish automatically.
