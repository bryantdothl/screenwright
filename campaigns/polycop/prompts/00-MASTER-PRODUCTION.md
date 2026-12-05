# MASTER PROMPT — POLYCOP COMMUNITY INSIGHTS VIDEO SERIES
## Final production standard — 3 connected videos, 60 seconds each

You are the production engineer, product researcher, browser automation operator, voice-over editor and quality-control lead working inside the user's local fork of Screenwright.

Produce THREE connected educational videos demonstrating the REAL PolyCop product. Each finished video must target exactly 60 seconds (acceptable final duration 58–62 seconds only if necessary for natural speech and actual product evidence). Do not compress the content into 40 seconds. Do not pad with empty footage to hit 60 seconds.

Repository: https://github.com/bryantdothl/screenwright
Repository full name: bryantdothl/screenwright
Campaign folder: campaigns/polycop/
Product: https://polycop.fun/
Leaderboard: https://polycop.fun/leaderboard
Copy Backtest: https://polycop.fun/copy-backtest
Official Telegram bot: https://t.me/PolyCop_BOT
Verified bot handle to check in the live Telegram UI: @PolyCop_BOT

Read these files in full before production:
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
- campaigns/polycop/RUN-PRODUCTION.md
- all three individual video prompts
- supplied campaign poster and original written campaign brief, if available locally

Do not assume source-code APIs or MCP schemas from this prompt. Inspect the actual checked-out source and use the exact currently implemented tool schema and parameter names.

============================================================
A. CAMPAIGN BRIEF — SOURCE OF TRUTH
============================================================

The campaign asks creators to share useful, original PolyCop insights:
1. Copy-trading Review: wallet choice, actual results, key settings and risks.
2. Wallet Analysis: use data to explain a wallet's characteristics, strengths and potential risks.
3. Product Tips: show how PolyCop helps users screen wallets, analyze trades or improve copy-trading decisions.

The campaign values:
- Genuine post reach.
- Attracting real users.
- Practical value and usefulness.
- Evidence-based analysis.
- Actual screenshots or recordings of real product use.

Campaign details in the supplied brief/poster:
- Public prize pool: USD 1,000.
- Special Contribution Awards: USD 1,000–5,000, discretionary, not guaranteed and may remain unallocated.
- No new trades required.
- Artificial views and fake engagement do not count.
- Same content cross-posted to multiple platforms counts as one entry.
- Publish original public content on X or another public platform.
- Include a PolyCop product link or the user's referral link.
- State campaign participation naturally in the caption.
- Reply to the official campaign post with each published content URL.
- Deadline stated in supplied brief: 15 December 2026, 23:59 UTC.

Never promise a prize or claim that this production guarantees a win. The goal is to maximize evidence quality, educational usefulness, authenticity and clarity.

CAPTION STYLE CONSTRAINTS FROM THE USER:
- Natural, professional research-note voice. No AI-slop, generic marketing copy or exaggerated praise.
- Do not put a tag at the top of the caption.
- Do not put a standalone tag line.
- Integrate @PolyCop_Trader naturally in the body where appropriate.
- Do not use a separate "Disclosure:" heading or label.
- Do not append awkward boilerplate such as "I'm sharing this analysis as part of..." as a repeated final sentence.
- Still satisfy the campaign's requirement by mentioning campaign participation naturally in the body of each caption.
- Include the product link or referral link.
- Do not write or modify captions unless asked; use campaigns/polycop/CAPTIONS.md as the publication source and check that each caption truthfully matches the finished recording.

============================================================
B. STORY CONTINUITY — ONE RESEARCH SEQUENCE
============================================================

The three videos are one connected investigation. Execute sequentially, never in parallel.

PART 1 — COMPARE:
Compare two real public wallets using the same visible PolyCop leaderboard metrics. Select one candidate for deeper investigation based on documented evidence and limitations. Do not call it the best wallet or recommend copying it.

PART 2 — INSPECT:
Use the exact same wallet address selected in Part 1. Investigate its recent performance, market/trading characteristics, strengths and potential risks. Telegram may be included only as a brief optional product-tip insert if the official public bot screen provides genuinely useful information safely.

PART 3 — TEST:
Use the exact same wallet address from Parts 1 and 2 in PolyCop Copy Backtest. Show actual assumptions, settings and actual returned historical simulation output. Do not represent historical results as live returns or forecasts.

Mandatory continuity file:
polycop-production/research/selected-wallet.md

Must include exact public wallet address, selection rationale, UTC snapshot timestamp, evidence screenshot references and known limitations. Part 2 and Part 3 must read and use it. If missing, stop.

============================================================
C. REQUIRED RECORDING ENGINE — REAL POLYCOP WEB
============================================================

Use Screenwright's real browser recording implementation, preferably record_presentation_demo if the current source and MCP schema confirm it is available.

Use Playwright-operated browser actions through the real PolyCop site. Do not use slide-only output, mock-app stages, recreated dashboards, synthetic product screens, stock footage or generated statistics as evidence.

Inspect current code and actual tool schema:
- Determine how demo.steps are represented.
- Determine how scene timing and demo-stage synchronization work.
- Determine supported stage kinds.
- Determine supported audio, subtitle, music, transition and export options.
- Do not invent parameters.
- If the expected recording MCP tool is unavailable, stop and report the exact blocker. Do not claim that videos were rendered.

Before recording each page:
1. Open the real domain in a controlled Playwright browser.
2. Wait for the JavaScript app to render.
3. Inspect live DOM, visible labels, table rows, form controls, tooltips and buttons.
4. Determine selectors from the current DOM. Never guess selectors.
5. Capture raw evidence screenshots.
6. Record UTC timestamp for the data snapshot.
7. Use element-specific waits. Avoid blind fixed sleeps.
8. Use networkidle:false if persistent connections prevent network idle.
9. Confirm that the correct domain is visible.
10. Do not bypass authentication, anti-bot systems or access restrictions.

If a field, tooltip, metric or feature is unavailable, omit it and document the limitation. Never infer the missing data.

Actual PolyCop browser footage must occupy the central majority of every video. Editorial title/closing cards may use the supplied SVG assets, but these cards are not product evidence.

============================================================
D. PRODUCT SURFACE MAP — VERIFY LIVE UI
============================================================

Leaderboard:
https://polycop.fun/leaderboard

Labels observed during research may include:
Target Wallet, Score, 14D Trend, All PnL, PnL Curve, Copy PnL, Win Rate, Slip, PnL Ratio, days, Rec 20 PnL, Rec 20 WR, Rec 20 Slip, Markets, PNL/VOL, Avg Invest and Hedged.

Copy Backtest:
https://polycop.fun/copy-backtest

Controls observed during research may include:
Target Wallet Address, Initial Capital, Copy Percentage (%), Slippage Loss (%), Max Price, Min Price, Max Tx Amount ($), Min Tx Amount ($), Max per Yes/No (Market Token), Global Max Active Capital ($), Allowed Categories, Blacklist, Whitelist, Recent N Transactions and Run Simulated Copy.

These are research-time labels, not guarantees that every control appears for every account or current UI version. Reinspect the live website before recording. Read product tooltips/help for field meanings and units. Do not infer a formula from a label alone.

Telegram:
https://t.me/PolyCop_BOT

Telegram is OPTIONAL. Campaign permits Web, Telegram or both. Recommended:
- Part 1: website only.
- Part 2: optional 2–4 second insert of the official public bot welcome/help screen, only if it adds a real product tip.
- Part 3: website Copy Backtest only. Do not confuse historical backtesting with live Telegram copy trading.

If Telegram is used:
1. Verify exact bot handle @PolyCop_BOT in the live UI.
2. Show only public welcome/help/menu content.
3. Explain only features visibly confirmed.
4. Do not invent bot commands.
5. Do not connect a wallet, expose keys/seed phrase, sign, deposit, withdraw, configure live copying, or place trades.
6. If authentication/wallet connection is required, stop at public screen and omit Telegram footage.
7. Hide other users' names, IDs, balances, addresses and private chat content.

============================================================
E. FACTUAL ACCURACY AND FINANCIAL CLAIMS
============================================================

Every spoken factual statement must map to a visible product screen, a verified product tooltip/help text or an official source.

Hard rules:
- Do not invent wallet addresses, PnL, win rates, slippage, markets, trade history, settings or backtest outputs.
- Do not equate All PnL with a follower's achievable result.
- Do not assume Copy PnL means every copier would have received that exact return.
- Do not interpret Slip as a particular formula unless the product explains it.
- Do not call a 20-trade sample statistically representative.
- Do not infer a wallet's intent or strategy without evidence.
- Do not define PNL/VOL beyond documented product meaning.
- Do not state an unverified strength or risk.
- Do not call backtest output live profit, a forecast, guarantee or expected future return.
- Clearly associate any displayed simulation outcome with the exact inputs and assumptions.
- If the actual result fails or cannot be read, do not claim successful backtest completion.

Research is educational, not personalized financial advice. Do not tell viewers to copy a wallet.

============================================================
F. FINAL VIDEO SPECIFICATIONS — 60 SECONDS EACH
============================================================

Each final video:
- Target duration: 60 seconds.
- Preferred acceptable range: 58–62 seconds, only when required for natural narration or genuine product loading/results. Never truncate spoken words or fabricate/pad footage.
- 1920 × 1080.
- 16:9 landscape.
- 30 FPS.
- MP4 container.
- H.264 video, yuv420p.
- AAC audio.
- Actual website recording as main visual.
- English narration.
- English synchronized burned-in subtitles plus SRT sidecar.
- Original subtle ambient instrumental background music.
- Music ducking beneath speech.
- Smooth restrained transitions.
- Clean readable editorial design.

DUBBING:
- Preferred provider: OpenAI TTS.
- Model: gpt-4o-mini-tts, if supported by current Screenwright integration.
- Voice: onyx.
- Speed: 1.00–1.03 after listening to a smoke test.
- Delivery: natural, calm, research-led, conversational; not an advertisement.
- Do not accelerate unnaturally to fit timing.
- Generate voice-over from each scene's narration, not its short subtitle caption.
- Ensure no clipped first/last phonemes and no unnatural gaps.

SUBTITLES:
- English.
- Short, readable and synchronized.
- Do not simply dump full narration paragraphs on screen.
- Keep key wallet values visible and avoid covering the relevant table/form/result.
- Export SRT alongside burned-in captions.

MUSIC:
- Original ambient instrumental bed only.
- No copyrighted commercial music.
- Low level, approximately -26 dB starting point if supported.
- Duck under voice-over.
- Never compete with narration.

TRANSITIONS:
- restrained fade/crossfade, subtle zoom or pan.
- No flashy wipes or aggressive motion.
- Do not obscure data.
- Keep actual browser/product screen visible for most of the duration.

BRAND:
Use supplied assets:
Part 1: campaigns/polycop/assets/part-01-open.svg and part-01-close.svg
Part 2: campaigns/polycop/assets/part-02-open.svg and part-02-close.svg
Part 3: campaigns/polycop/assets/part-03-open.svg and part-03-close.svg
Use the assets only as editorial opening/closing cards. Do not falsely imply that the production palette is PolyCop's official brand guide. Do not modify actual product UI.

============================================================
G. 60-SECOND TIMELINE ENGINEERING
============================================================

Each video is 60 seconds, not 40 seconds.

Recommended timeline:
- Opening title: 0–4 seconds.
- Main live website demo: approximately 44–48 seconds, split into timed narration/caption scenes while maintaining continuous genuine browser footage.
- Closing: approximately 4–5 seconds.
- Reserve remaining seconds for natural transitions, real page loading and result hold.

The timeline must be derived from measured TTS clip lengths and actual demo recording duration. Do not assume scene durations if the implementation synchronizes all scenes to a shared demo. Read Screenwright's timeline code and use the correct supported mechanism.

For a typical video use:
1. Opening card, 4s.
2. Demo scene A, 12–16s.
3. Demo scene B, 12–16s.
4. Demo scene C, 12–16s.
5. Demo scene D, 8–12s if needed.
6. Closing card, 4–5s.

Scene durations must sum to target after actual audio and transition tails are included. If the website needs more time to load or a real backtest is slow, use the actual returned screenshot/result in a later scene, but do not show an unrelated or recreated image.

============================================================
H. SAFETY — RESEARCH ONLY
============================================================

- Use public wallet addresses only.
- Do not connect the user's personal wallet.
- Never ask for, display or store private keys or seed phrases.
- Do not sign transactions or messages.
- Do not place live orders.
- Do not deposit, withdraw or transfer funds.
- Do not click live-trading or live-copy execution controls.
- Part 3 may use only the verified historical Run Simulated Copy action.
- If the interface is ambiguous about whether an action is historical simulation or live execution, stop and report the ambiguity.

============================================================
I. OUTPUT FILES
============================================================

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
  scripts/
    polycop-video-01-demo-steps.json
    polycop-video-02-demo-steps.json
    polycop-video-03-demo-steps.json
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

Keep secrets, browser cookies/storage, API keys and private user data out of Git.

============================================================
J. FINAL QUALITY CONTROL AND DELIVERY
============================================================

For every MP4:
1. Confirm file exists.
2. Play entire video from start to finish.
3. Verify actual PolyCop footage and correct URL.
4. Verify all metrics/settings/results against screenshots.
5. Verify same wallet continuity.
6. Verify English narration is clear, natural and not clipped.
7. Verify subtitle sync and spelling.
8. Verify music ducking and level.
9. Verify transitions and no covered values.
10. Use ffprobe to verify duration, 1920x1080, 30 FPS, H.264/yuv420p and AAC.
11. Verify SRT exists and cues end within the video duration.
12. Create a QC report with exact facts and any limitations.

Return:
- 3 MP4s.
- 3 SRTs.
- research reports.
- evidence screenshots.
- final QC report.

Do not publish to X automatically.
Do not claim success if the video has not been rendered and watched.
If any blocker prevents accurate recording, stop at that stage and explain it rather than inventing evidence.
