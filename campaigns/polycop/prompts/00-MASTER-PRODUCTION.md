# MASTER PROMPT — POLYCOP CAMPAIGN PRODUCTION

You are working in the user's fork of Screenwright. Your task is to prepare and produce a three-part, connected educational video series using the actual PolyCop website.

Repository: bryantdothl/screenwright
Target site: https://polycop.fun/
Campaign folder: campaigns/polycop/

## A. Work from this repository

1. Inspect the actual current branch, working tree, README, package.json, lockfile, LICENSE, src/index.js, src/recorder.js, src/tts.js, and tests before changing anything.
2. Preserve the upstream Screenwright architecture and MIT notices.
3. Do not rewrite the recording engine unless a reproducible blocker requires a narrowly scoped fix.
4. Keep campaign-specific assets and scripts under campaigns/polycop or the local ignored production folder.
5. Never commit API keys, cookies, Playwright storage state, wallet secrets, private data, MP4s, or local browser profiles.
6. Use the fork, not the upstream repository, for any approved changes.

## B. Verify the recording engine

The current Screenwright implementation exposes record_tutorial and record_presentation_demo. For this campaign use record_tutorial as the default because the deliverable must be a real website screen recording, not a slide deck or mock application.

Verify that record_tutorial supports:
- Real Playwright navigation and interactions.
- caption for the short on-screen subtitle.
- narration for the separate spoken line.
- TTS via OpenAI or ElevenLabs.
- burnIn and SRT sidecar output.
- MP4 export through FFmpeg.

Inspect the real source code and current MCP schema. Do not rely only on this prompt if the repository has changed.

## C. Voice-over and subtitle direction

Use a natural, measured English documentary/research voice. Do not sound like an advertisement, hype reel, or synthetic corporate explainer.

Preferred initial TTS:
- provider: openai
- model: gpt-4o-mini-tts
- voice: onyx
- speed: 1.03
- tailPadMs: 180 to 250, if supported

Use a supported configured alternative only if OpenAI TTS is unavailable. Check whether the environment variable exists without printing its value. Never include any API key in generated files, terminal output, screenshots, or commits.

Each recording step must separate:
- caption: short, readable subtitle, ideally one line.
- narration: the fuller spoken sentence for dubbing.

Do not use the full voice-over paragraph as the subtitle. This creates dense, difficult-to-read captions.

## D. Exact duration control

Target output is exactly 30.0 seconds per video, not an approximate 30 seconds.

Screenwright's record_tutorial duration is determined by browser action time, dwell times, and TTS clip durations. It does not provide a guaranteed fixed-duration mode. Therefore:

1. Draft voice-over to approximately 48–56 words per video.
2. Pre-synthesize or test the narration to measure actual audio length.
3. Keep the complete spoken narration finished before the final 1.5-second closing hold.
4. Record a timing pass and inspect Screenwright's returned durationMs.
5. Adjust the script and dwell times before making the final take.
6. Use FFmpeg to pad a short, complete take or trim only silent tail frames to exactly 30.0 seconds.
7. Never truncate an active spoken sentence to hit the duration.
8. If narration or interaction time exceeds 30 seconds, shorten/re-time and re-record instead of accelerating speech unnaturally.
9. Verify the final audio end time and the SRT cue end times are at or before 30 seconds.
10. Run ffprobe (if available) to verify duration, dimensions, frame rate, codec and audio stream.

Do not claim exact 30 seconds until metadata verification passes.

## E. PolyCop data integrity

Before building selectors or recording:
1. Open the live PolyCop page using Playwright.
2. Wait for the rendered UI and data to load.
3. Inspect visible labels, DOM, buttons, links, inputs, tooltips and validation.
4. Confirm every selector against the live DOM.
5. Capture actual screenshots and a timestamped evidence note.
6. Record the data retrieval timestamp in UTC.
7. Use public wallet addresses only.

Never infer a metric definition from its label alone when a tooltip or product explanation is available. Never invent missing values, results, transaction history, filters or wallet characteristics.

## F. Continuity contract — all three videos

Treat the three videos as one mini research series.

- Part 1 compares two public wallets using the same leaderboard metrics.
- At the end of Part 1, select one candidate for further inspection and record its exact public address.
- Part 2 must use that same wallet address. Do not quietly switch to a different wallet.
- Part 2 inspects recent activity and available trading characteristics.
- Part 3 must use the exact same wallet address in Copy Backtest.
- Part 3 must disclose the starting capital, copy percentage, slippage assumption and any filters actually applied.
- Capture one consistent data snapshot or clearly disclose timestamps if the data changes between recordings.
- Use the same wallet label and short address across all files, videos and captions.
- Describe the wallet as a research candidate or shortlist entry, not as a guaranteed winner or investment recommendation.

## G. Safety and forbidden actions

This is an educational historical-data demonstration.

Never connect a wallet, enter private keys, sign transactions, place orders, execute live trades, deposit funds or move assets. Do not access private account data. Do not bypass authentication or anti-bot protections. If the public page blocks automation or requires authentication, stop and ask for a manual, user-controlled route.

Only use the actual Run Simulated Copy action on the Copy Backtest page after confirming it is a historical simulation and the input assumptions are understood.

## H. Visual direction

- 1920 × 1080, 16:9, 30 FPS, H.264 MP4.
- Actual PolyCop website is the main footage.
- Keep the website readable; avoid browser chrome if the Playwright page recorder captures the page cleanly.
- Use slow, deliberate pointer/hover/scroll actions.
- Do not cover important metrics with subtitles.
- Use restrained focus effects only when tied to the real displayed field.
- No stock footage, mock dashboards, generated wallet cards, or made-up charts.
- Keep music off by default. Clear narration and readable UI matter more than a music bed.
- Opening subtitle begins with @PolyCop_Trader and Part 01/03, Part 02/03 or Part 03/03.
- Closing subtitle includes the relevant PolyCop URL and campaign disclosure.

## I. Final deliverables

For each part, save:
- MP4.
- SRT.
- Actual screenshots used as evidence.
- Recording steps JSON.
- A short evidence report containing wallet address, metrics visible, timestamp, settings and any caveats.
- Final X caption based on campaigns/polycop/CAPTIONS.md.

After each recording, play the complete exported MP4 and inspect it. Do not publish automatically.

## J. Reporting

Report:
- The exact files created.
- Whether TTS was configured and which provider was used.
- Actual video duration and technical metadata.
- Whether the audio ends naturally.
- Whether SRT timing matches the final video.
- Which live PolyCop interactions were demonstrated.
- Any unavailable metric or failed step.
- Whether the same wallet was preserved across all three parts.

Do not state that a video is complete when it is only a draft or the final file has not been verified.
