# PART 03/03 — COPY BACKTEST
## 37–40 second real PolyCop screen-recorded research video

Read the MASTER PRODUCTION PROMPT and both completed research reports:
- polycop-production/research/selected-wallet.md
- polycop-production/research/part-02-wallet-analysis.md

### Continuity — mandatory

Use the exact same public wallet address carried from Part 1 and Part 2. Do not substitute another address.

This is the final step of the series:
1. Part 1 compared two wallets.
2. Part 2 examined the same shortlisted wallet's recent activity and characteristics.
3. Part 3 tests that same wallet against historical activity using PolyCop's Copy Backtest.

### Campaign relevance

This video covers Copy-trading Review and Product Tips by demonstrating the historical Copy Backtest, its assumptions and actual returned output. The campaign permits Web alone; Telegram is not required here. Do not show Telegram live-copy execution because this video is specifically about a historical simulation.

### Live product page

https://polycop.fun/copy-backtest

### Preflight inspection

Open the live page and inspect the form and its help text. Verify actual fields, units, defaults, validation and button labels before recording.

The page has shown controls such as:
- Target Wallet Address
- Initial Capital
- Copy Percentage (%)
- Slippage Loss (%)
- Max Price and Min Price
- Max Tx Amount ($) and Min Tx Amount ($)
- Max per Yes/No (Market Token)
- Global Max Active Capital ($)
- Allowed Categories
- Blacklist and Whitelist
- Recent N Transactions
- Run Simulated Copy

Only demonstrate fields actually present in the live UI.

### Test assumptions

Use a small, clearly disclosed illustrative simulation setup, but treat all values as assumptions, not recommendations or optimized settings.

You may begin by testing an example such as:
- Initial Capital: $1,000
- Copy Percentage: 10%
- Slippage Loss: 1%

Before using those values:
- verify the unit and expected format on the actual form
- confirm the form accepts them
- do not assume percentage entry conventions
- leave advanced controls at their true defaults unless there is a documented reason to change them
- disclose every changed setting and every important default that affects the result

If any field's meaning or format is unclear, do not force an input. Use a simpler valid configuration or stop and document the blocker.

### Actual simulation output

Run the actual `Run Simulated Copy` action only after confirming it is the historical simulator.

Wait for the real result. Save an actual screenshot from the returned PolyCop result screen and record:
- exact target wallet address
- initial capital and currency
- copy percentage
- slippage assumption
- transaction and price limits
- exposure caps
- category filters and blacklist/whitelist settings
- recent transaction window
- exact output labels and values
- data snapshot timestamp in UTC
- any errors or caveats

Do not create a mock PnL card, fabricate an equity curve or invent result values.

If the simulation takes longer than the 20–21-second browser demo budget, pre-run the simulation to understand its real output and save evidence. Then, for the video, record the actual form inputs and the genuine Run Simulated Copy interaction. Show the actual returned screenshot from the same wallet and exact same settings in a later scene. It must be an unaltered screenshot captured from PolyCop after the run, not a recreated graphic.

Save the evidence report to:
polycop-production/research/part-03-backtest.md

### Narration and subtitles

Scene A narration:
"The same wallet now goes into PolyCop's Copy Backtest. I enter its public address and set the initial capital, copy percentage and slippage assumption shown on screen."

Scene A caption:
"Same wallet. Defined assumptions."

Scene B narration:
"I review transaction limits, exposure controls and market filters before running the historical simulation."

Scene B caption:
"Check the limits before running"

Scene C narration:
"The returned result belongs to those assumptions; it is not a live return or forecast."

Scene C caption:
"Historical simulation, not a forecast"

Do not state a specific outcome in narration unless the actual result is shown and verified. If the result itself is especially important, add one factual sentence to the voice-over only after reading the returned value. Re-time the full script to stay within 40 seconds.

### Screenwright production call

Use `record_presentation_demo` with real `demo.steps`. Use actual UI selectors inspected from the current page. Do not use mock-app, synthetic charts or made-up values.

Output:
polycop-production/exports/polycop-video-03-copy-backtest.mp4

SRT:
polycop-production/subtitles/polycop-video-03-copy-backtest.captions.srt

Scenes:
1. 4.2-second opening card: campaigns/polycop/assets/part-03-open.svg.
2. Actual website demo scene A, stage.kind="demo", target 20–21 seconds.
3. Actual result screenshot scene B, stage.kind="image", use the unaltered screenshot captured from the returned PolyCop result. If the result is returned quickly and visibly in the demo, a demo stage may be retained instead.
4. Demo or result screenshot scene C, caption/narration Scene C, keep the evidence visible.
5. 4.2-second closing card: campaigns/polycop/assets/part-03-close.svg.

Use the master settings: 1920x1080, OpenAI TTS onyx, restrained transitions, quiet synthesized ambient music with ducking, subtitles and SRT. Keep the output 35–40 seconds.

### Safety and no-live-trading rule

Never connect a personal wallet, enter a private key, sign a transaction, place a live order, deposit funds or transfer assets. Do not click any live-trading action. Only use the verified historical simulation button.

### Campaign proof

The recording must show the actual PolyCop domain, same public wallet as Parts 1–2, the real form fields, the chosen settings and the actual returned result. If the result is not returned or cannot be read, do not claim the video is complete.

### Final QC

- Target total: 37–40 seconds.
- Same wallet address as Parts 1 and 2.
- Exact input settings verified against the live page.
- Actual returned result visible and supported by an evidence screenshot.
- Narration does not present simulated PnL as live profit.
- Subtitles match the narration.
- Music is quiet and ducked under speech.
- Transitions do not obscure the form or result.
- 1920x1080, 30 FPS, H.264, AAC verified with ffprobe.
- Play the complete video before calling it final.

### Output evidence

- research/part-03-backtest.md
- screenshots/part-03/
- scripts/polycop-video-03-demo-steps.json
- exports/polycop-video-03-copy-backtest.mp4
- subtitles/polycop-video-03-copy-backtest.captions.srt

Use Part 3 caption from campaigns/polycop/CAPTIONS.md. Confirm the video and caption match the actual result. Do not publish automatically.
