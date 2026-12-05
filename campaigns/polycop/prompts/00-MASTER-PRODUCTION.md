# MASTER PROMPT — POLYCOP THREE-PART VIDEO PRODUCTION

You are the local video-production engineer working inside the user's fork of Screenwright.

Create three connected, educational PolyCop videos from the REAL PolyCop website. Each final video must be 35–40 seconds, with natural English dubbing, short synchronized subtitles, tasteful transitions, and quiet original background music.

Repository: bryantdothl/screenwright
Target product: https://polycop.fun/
Leaderboard: https://polycop.fun/leaderboard
Copy Backtest: https://polycop.fun/copy-backtest
Campaign folder: campaigns/polycop/

## 1. REQUIRED ENGINE — REAL WEB RECORDING + DUBBING + MUSIC

Read the current source before production:
- README.md
- package.json and lockfile
- src/index.js
- src/presentation.js
- src/recorder.js
- src/tts.js
- src/edit.js
- LICENSE
- campaigns/polycop/README.md
- campaigns/polycop/CAPTIONS.md

For final videos use Screenwright's `record_presentation_demo` MCP tool, because the repository implementation supports:
- Playwright-operated recording of a real website through `demo.steps`.
- A full-screen 16:9 presentation layout with the actual browser recording as its main stage.
- Scene transitions and motion.
- Narration through OpenAI TTS or ElevenLabs.
- Subtitle generation and SRT sidecars.
- Background music mixing and ducking under narration.
- MP4 output via FFmpeg.

Do not use slide-only output. Every video must have `demo.steps` that open and operate the real PolyCop website. Do not use the mock-app stage for product evidence. The only non-website visuals permitted are the supplied editorial title and closing cards in campaigns/polycop/assets/.

If the MCP tool is unavailable, stop and fix/verify the Screenwright connection. Do not substitute fabricated product screenshots or a recreated dashboard.

## 2. VIDEO SPECS

For each of the three videos:
- Duration: 35–40 seconds. Aim for approximately 38–39 seconds.
- Resolution: 1920 × 1080.
- Aspect ratio: 16:9.
- Frame rate: 30 FPS.
- Container: MP4.
- Video codec: H.264, yuv420p.
- Audio: AAC.
- Voice: natural English dubbing, calm research/documentary delivery.
- Subtitles: short English captions, visible and synchronized with the matching narration.
- Music: subtle, original ambient instrumental bed, low volume and ducked under speech.
- Transitions: built-in Screenwright scene transitions, restrained fades and gentle movement. Avoid flashy wipes, aggressive zooms and excessive effects.
- Main footage: actual PolyCop website operated by Playwright.

Use the supplied title and closing SVGs:
- Part 1: campaigns/polycop/assets/part-01-open.svg and part-01-close.svg
- Part 2: campaigns/polycop/assets/part-02-open.svg and part-02-close.svg
- Part 3: campaigns/polycop/assets/part-03-open.svg and part-03-close.svg

These are editorial cards only, not product evidence. Actual PolyCop footage must occupy the central majority of each video.

## 3. SCREENWRIGHT PRESENTATION SETTINGS

Use the exact current MCP schema read from src/index.js. Recommended configuration:

```json
{
  "size": { "width": 1920, "height": 1080 },
  "layout": {
    "mode": "demo-fullscreen",
    "overlay": "caption-only",
    "demoCoverage": 1,
    "demoFit": "contain",
    "syncToDemo": true,
    "demoLoop": false,
    "protectDemo": true,
    "pauseDemoDuringNonDemo": true,
    "technicalFullscreen": true,
    "safeArea": { "top": 64, "bottom": 118 },
    "defaultSceneDurationMs": 4200
  },
  "brand": {
    "name": "PolyCop",
    "mark": "P",
    "tag": "Wallet Research",
    "colors": {
      "primary": "#102033",
      "accent": "#70F7C0",
      "ink": "#F5FAF8",
      "muted": "#AFC2BE",
      "paper": "#0A1523",
      "background": "#07121F",
      "dark": "#060B14",
      "captionBg": "rgba(2,8,20,.90)",
      "captionColor": "#FFFFFF"
    }
  },
  "tts": {
    "provider": "openai",
    "model": "gpt-4o-mini-tts",
    "voice": "onyx",
    "speed": 1.03,
    "tailPadMs": 180
  },
  "music": {
    "volumeDb": -26,
    "duck": true
  }
}
```

The brand palette is an editorial production palette, not a claim that these are PolyCop's official brand specifications. Use the actual PolyCop product interface unaltered in the browser recording.

Music configuration without a supplied file or generation prompt uses Screenwright's built-in synthesized ambient bed. Keep it subtle. Do not fetch or use copyrighted commercial music.

OpenAI TTS requires the local environment key. Use the .mcp.json already ignored by Git. Never print, expose or commit the key. Before running, check only whether the key exists; do not display the value. If TTS is not configured, stop and report the requirement rather than exporting silent videos.

## 4. TIMELINE DESIGN — 38–39 SECOND TARGET

Build each video using five scenes:
1. Opening card: 4.2 seconds, supplied SVG, no long narration.
2. Actual PolyCop demo scene A: approximately 20–21 seconds, stage.kind = "demo".
3. Actual PolyCop demo scene B: approximately 5 seconds, stage.kind = "demo".
4. Actual PolyCop demo scene C: approximately 5 seconds, stage.kind = "demo".
5. Closing card: 4.2 seconds, supplied SVG.

The first demo scene is stretched to the actual recorded browser-demo duration by Screenwright's presentation timeline logic. The later demo scenes continue the same persistent real browser recording while changing the spoken line and subtitle. This is how the video maintains several synchronized narration/caption sections without switching to a mock interface.

Aim for:
- opening 4.2s
- continuous actual website demo 20–21s
- two short continuation scenes of approximately 4.2–5.0s each
- closing 4.2s

Total target: approximately 37–40 seconds. Inspect actual returned durationMs. If any narration clip extends the timeline, tighten wording or adjust scene durations; never cut speech to force a duration.

Each demo scene must have:
- `stage: { "kind": "demo" }`
- a short `caption`
- a separate full `narration`
- an appropriate `durationMs`

Use short subtitles, not a verbatim full paragraph. Keep each caption to one concise line where possible.

## 5. VOICE-OVER STYLE

Use a natural, measured, confident English voice. It should sound like a creator explaining research to another trader, not a commercial voice-over.

Avoid:
- exaggerated emphasis
- generic "game changer" or "revolutionary" language
- empty product praise
- fast speech
- robotic list reading

Preferred OpenAI voice: onyx. Keep speed around 1.00–1.03. Listen to the smoke test and adjust if the voice sounds too artificial. TTS is generated from each scene's `narration`; on-screen subtitles are taken from `caption`.

## 6. LIVE PRODUCT INSPECTION — MUST PRECEDE RECORDING

Open the website in Playwright and wait for the JavaScript application to render.

PolyCop may return a JavaScript-required shell to non-browser readers. Do not rely on web search snippets for live wallet values.

For every page:
1. Inspect the live DOM, visible labels, rows, inputs, buttons and tooltips.
2. Capture a screenshot for evidence.
3. Determine the actual CSS/text selectors from the live DOM.
4. Wait for the specific row or result element, not a blind fixed sleep.
5. Use `networkIdle:false` where persistent connections prevent network idle.
6. Do not guess selectors or infer missing metrics.
7. Record the UTC timestamp of each data snapshot.

If the page cannot render or automation is blocked, stop. Do not bypass anti-bot, access restrictions or authentication. Use a user-controlled manual recording route and document the blocker.

## 7. THREE-PART CONTINUITY — SAME WALLET

The three videos form one research sequence:

- Part 1: compare two public wallets and choose one candidate for deeper research based on visible evidence.
- Part 2: use the exact same candidate wallet from Part 1 and inspect its recent activity, market characteristics, strengths and risks.
- Part 3: use that exact wallet address in Copy Backtest and show the real assumptions and actual returned simulation result.

Create a continuity file after Part 1:
`polycop-production/research/selected-wallet.md`

It must contain the exact public wallet address, short label, UTC data timestamp and reason it was selected for further research. Parts 2 and 3 must read this file. If the address is missing, stop rather than select another wallet.

## 8. DATA ACCURACY

For Part 1, collect actual visible values for both wallets where available:
- wallet short address
- All PnL
- Copy PnL
- Win Rate
- Slip
- Rec 20 PnL
- Rec 20 WR
- Rec 20 Slip
- additional metrics only if needed and visible

For Part 2, inspect the same wallet:
- Rec 20 PnL, Rec 20 WR, Rec 20 Slip
- Markets
- PNL/VOL
- Avg Invest
- Hedged
- any actual trade or PnL curve view that the website exposes

For Part 3, capture:
- exact target address
- Initial Capital
- Copy Percentage
- Slippage Loss
- price and transaction limits used
- exposure limits used
- allowed categories and blacklist/whitelist filters if changed
- Recent N Transactions setting if used
- exact output fields and result returned by PolyCop

Never fabricate any wallet value, market, transaction, setting, PnL, backtest result or risk observation. Do not describe a metric beyond what the label, tooltip or product documentation supports. If a field is unavailable, omit it from the video and report.

## 9. SAFETY — RESEARCH ONLY

- Use public wallet addresses only.
- Do not connect a personal wallet.
- Do not enter private keys or seed phrases.
- Do not sign transactions.
- Do not place live orders or execute trades.
- Do not deposit, withdraw or transfer funds.
- Do not click any live-trading control.
- On Part 3, click only the actual `Run Simulated Copy` action after verifying it is the historical simulator.

For backtest demonstration, use a conservative, clearly labelled illustrative setup only if the live UI accepts it and its meaning is understood. Example values in earlier planning documents are illustrative, not recommendations. Never force a value into the form if units or percentage format are unclear. Record all assumptions visibly.

If the backtest takes longer than the timeline allows, wait for the actual result and use an actual screenshot of that same returned result as a later scene. Do not fake, pre-write or replace the result with a mock graphic.

## 10. POST-PRODUCTION REVIEW

For each rendered MP4:
- verify duration between 35 and 40 seconds
- verify 1920 × 1080, 16:9, 30 FPS, H.264, AAC
- play the complete video from start to end
- confirm the real PolyCop page is visible and readable
- check every metric and result against the evidence screenshots
- ensure narration is clear and not clipped
- ensure subtitles match the corresponding spoken line
- ensure music remains below narration and is ducked
- confirm transitions do not cover important product values
- confirm opening and closing cards are not counted as product evidence
- verify the SRT is generated and its final cue ends within video duration

If an output fails, fix and render again. Do not describe an unverified render as final.

## 11. OUTPUT FILES

Save in the local ignored production directory:

```text
polycop-production/
  research/
    part-01-comparison.md
    selected-wallet.md
    part-02-wallet-analysis.md
    part-03-backtest.md
  screenshots/
    part-01/
    part-02/
    part-03/
  exports/
    polycop-video-01-wallet-comparison.mp4
    polycop-video-02-wallet-analysis.mp4
    polycop-video-03-copy-backtest.mp4
  subtitles/
    polycop-video-01-wallet-comparison.captions.srt
    polycop-video-02-wallet-analysis.captions.srt
    polycop-video-03-copy-backtest.captions.srt
  reports/
    final-quality-control.md
```

Keep all generated media, screenshots with private information, API keys, browser storage and cookies out of Git.

## 12. PUBLICATION

Read the final caption from campaigns/polycop/CAPTIONS.md. Check it matches the finished footage. The caption must include a PolyCop product or referral link and a natural statement that the post is part of the PolyCop rewards campaign.

Do not publish automatically. After the user publishes, each individual content URL must be submitted by replying to the official campaign post.

## 13. FINAL REPORT

Report each video's exact duration, codecs, resolution, FPS, audio, TTS provider, background music settings, SRT path, actual page actions, evidence screenshots, data timestamp, selected wallet continuity and any caveats.

Do not claim that the campaign is guaranteed to win. Do not claim a video is finished unless the MP4 exists and has passed the complete review.


## 14. CAMPAIGN BRIEF — SOURCE-OF-TRUTH CHECK

The supplied campaign poster and written brief describe the same Community Insights Campaign:
- Public prize pool: $1,000.
- Special Contribution Awards: $1,000–$5,000, discretionary and not guaranteed.
- Eligible content themes: copy-trading reviews, wallet analysis and product tips.
- Judging focus: genuine post reach, attracting real users and practical value.
- Users may use PolyCop Web, the PolyCop Telegram bot, or both.
- Actual screenshots or recordings of real product use are required.
- No new trades are required to enter.
- Publish original public content, include a PolyCop product/referral link, state campaign participation naturally, then reply to the official campaign post with the content URL.
- Identical content cross-posted to multiple platforms counts as one entry.
- Artificial views and fake engagement do not count.
- Deadline shown in supplied brief/poster: 15 December 2026, 23:59 UTC.

Do not promise or imply a prize. Special awards are discretionary and may remain unallocated.

## 15. VERIFIED PRODUCT SURFACE MAP

Use these exact campaign product endpoints:
- PolyCop Web home / leaderboard: https://polycop.fun/
- Leaderboard: https://polycop.fun/leaderboard
- Copy Backtest: https://polycop.fun/copy-backtest
- Telegram bot: https://t.me/PolyCop_BOT

Research-time leaderboard labels exposed in the public page extraction:
Target Wallet, Score, 14D Trend, All PnL, PnL Curve, Copy PnL, Win Rate, Slip, PnL Ratio, days, Rec 20 PnL, Rec 20 WR, Rec 20 Slip, Markets, PNL/VOL, Avg Invest and Hedged.

Research-time Copy Backtest labels exposed:
Target Wallet Address, Initial Capital, Copy Percentage (%), Slippage Loss (%), Max Price, Min Price, Max Tx Amount ($), Min Tx Amount ($), Max per Yes/No (Market Token), Global Max Active Capital ($), Allowed Categories (Crypto, Sports, Weather, Politics, Finance, Other), Blacklist, Whitelist, Recent N Transactions and Run Simulated Copy.

Important: public text extraction does not guarantee that all rows, tooltips, definitions or values are accessible. Re-inspect the live JavaScript UI using a real browser before recording. Treat field names as labels only; do not infer formulas or definitions without the product's own tooltip/help text.

## 16. TELEGRAM BOT — OPTIONAL, NOT REQUIRED FOR EVERY VIDEO

The campaign explicitly allows Web, Telegram, or both. Do not force Telegram footage into all three videos. Use Telegram only when it adds a practical product tip and can be recorded safely.

The public campaign bot link is https://t.me/PolyCop_BOT and the public bot handle is @PolyCop_BOT. Its public Telegram landing page describes Polymarket copy trading, limit-order copying and AFK auto-trade features. This public description is not proof of the exact current in-bot menus or configuration flow.

Safe Telegram recording procedure:
1. Open the exact campaign bot link and verify the handle is @PolyCop_BOT before interacting. Beware of similarly named bots.
2. If safe, show the public landing page and the bot's actual welcome or /start menu in a dedicated Telegram Desktop/browser window.
3. Record only visible, non-sensitive product navigation and help text. If there is a public command/help screen, show it and explain only what is actually displayed.
4. Do not connect a wallet, export or reveal a private key/seed phrase, deposit/withdraw funds, sign messages, authorize a session, create an active copy strategy, or place a trade.
5. Do not click any Buy, Sell, Copy, Start Auto Trade, Confirm, Deposit or Withdraw control during this educational campaign recording.
6. If the bot requires account authentication or wallet connection to proceed, stop at the public landing/welcome screen and continue the video using PolyCop Web.
7. Hide Telegram usernames, IDs, balances, wallet addresses or chat content belonging to other users.
8. Do not invent bot commands or claim a menu exists until the current bot UI visibly confirms it.

Recommended placement:
- Part 1: Web leaderboard only. Telegram is not necessary.
- Part 2: Optional 2–3 second Telegram public menu/help insert only if it demonstrates a genuine additional product tip and fits without making the video rushed.
- Part 3: Web Copy Backtest only. Do not switch to live Telegram copy-trading execution; the topic is historical simulation.

If adding Telegram footage, include a brief on-screen label "PolyCop Telegram Bot" and the verified handle @PolyCop_BOT. Do not suggest that a backtest is performed inside Telegram unless the actual bot UI proves that.

## 17. SCREEN RECORDING COVERAGE MATRIX

For each video, record the complete navigation path, not just a static page:
- browser/app identity and correct PolyCop domain/handle
- entry page or bot welcome screen
- exact controls used
- actual displayed metrics/settings/results
- one close-up hold long enough for a viewer to read the evidence
- transition to the next logical step

Do not use cursor circles, zooms, blur or subtitle overlays that obscure metric labels or values. Use cuts or gentle crops only when they preserve context. Show enough browser chrome or URL context to establish that footage comes from the real PolyCop product.

## 18. ACCURACY AND CLAIMS AUDIT

Before rendering, map every spoken factual statement to a visible screen or official PolyCop help page. If no evidence exists, rewrite or remove it.

Specifically:
- Do not interpret "Slip" as a particular slippage formula unless the tooltip explains it.
- Do not equate Copy PnL with the return an individual follower would receive.
- Do not call 20 trades statistically representative.
- Do not infer a wallet's strategy, risk, hedging intent or market concentration beyond displayed evidence.
- Do not describe "PNL/VOL" as a specific ratio formula unless documented.
- Do not call the Copy Backtest output a live return, forecast or guarantee.
- Do not say Telegram features are active/available for the user's account unless the bot UI confirms them.
- Do not state that the video attracts users or guarantees campaign reward outcomes.
