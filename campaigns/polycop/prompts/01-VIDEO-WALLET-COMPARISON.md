# PART 01/03 — WALLET COMPARISON

Use the MASTER PRODUCTION PROMPT first. Create one 30.0-second educational video using the real PolyCop Leaderboard.

## Editorial role

This is the opening chapter of the series. Establish the central question: does a wallet's own historical profit tell us what a copy-trader could realistically capture?

Do not answer that question with a made-up conclusion. Let the displayed PolyCop metrics provide the evidence.

## Page

https://polycop.fun/leaderboard

## Research before recording

Inspect the real leaderboard. Select two public wallets with enough visible data to compare. Prefer meaningful differences in the displayed metrics, not simply the two highest scores.

Collect the actual values for both wallets where available:
- Short wallet address.
- Score and 14D Trend.
- All PnL and Copy PnL.
- Win Rate and Slip.
- PnL Ratio and days.
- Rec 20 PnL, Rec 20 WR and Rec 20 Slip.

Do not force every column into the video. Select the clearest evidence that fits 30 seconds. Save the full observed values and timestamp to campaigns/polycop local research output. If a field is unavailable, mark it unavailable.

Choose one of the two wallets as the candidate to carry into Part 2. Explain why the data makes it worth closer inspection, without calling it the best wallet or recommending a trade. Save its exact public address in the continuity note.

## Voice-over — four separate spoken clips

Clip 1:
"A wallet's lifetime PnL is easy to notice, but it only tells part of the story."

Clip 2:
"Here I'm comparing two public wallets on PolyCop using All PnL, Copy PnL, win rate and slippage."

Clip 3:
"I'm also checking the recent twenty-trade figures, because an older record can hide a change in activity."

Clip 4:
"The wallet I carry forward is a research shortlist, not a recommendation or a promise of future returns."

Target 48–56 words total. Measure actual TTS duration before final recording.

## Short on-screen captions

1. @PolyCop_Trader | WALLET RESEARCH 01/03
2. All PnL is only part of the picture
3. Compare copy performance and execution
4. Check the recent 20 trades
5. One wallet moves to the next review

Keep subtitles short. Do not put the full voice-over paragraph on screen.

## 30-second screen plan

00:00–00:03 — Show the loaded PolyCop leaderboard. Opening subtitle includes @PolyCop_Trader and 01/03.

00:03–00:08 — Show the actual leaderboard with both selected wallets visible if the viewport allows. Make the wallet addresses distinguishable.

00:08–00:14 — Focus Wallet A. Show All PnL, Copy PnL, Win Rate and Slip.

00:14–00:20 — Focus Wallet B. Show the same metric order and similar framing.

00:20–00:26 — Show the comparison and explain the observed difference using the actual values. Identify the wallet being carried forward to Part 2.

00:26–00:30 — Hold the selected wallet row or its detail view. Closing subtitle: "Next: inspect the wallet behind the numbers" and https://polycop.fun/leaderboard.

If the live UI layout does not fit these shots, adjust the plan to the real page. Do not crop away metric labels or invent a split-screen comparison.

## Recording instructions

Use Screenwright's actual record_tutorial MCP tool after inspecting its schema. Use 1920 × 1080. Prefer the installed Chrome channel only if Playwright can launch it reliably; otherwise use its installed Chromium. Use real Playwright selectors verified against the live DOM. Avoid fixed sleeps when a selector/load-state wait is available.

Set burnIn=true. Use caption for the short subtitle and narration for the spoken line. Enable the configured TTS provider. Save a matching SRT.

Do not submit any live trade or connect a wallet.

## Output

- exports/polycop-video-01-wallet-comparison.mp4
- subtitles/polycop-video-01-wallet-comparison.captions.srt
- research/polycop-video-01-wallet-comparison.md
- screenshots/part-01/
- scripts/polycop-video-01-recording-steps.json

The report must state the exact selected wallet address to carry into Part 2, actual visible values, UTC timestamp and caveats.

## Final X caption

Use the Part 1 caption from campaigns/polycop/CAPTIONS.md. Do not post until the real comparison has been recorded and the caption accurately describes the finished video.
