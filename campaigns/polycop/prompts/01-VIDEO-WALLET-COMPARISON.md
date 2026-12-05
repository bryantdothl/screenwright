# PART 01/03 — WALLET COMPARISON
## 38–39 second real PolyCop screen-recorded research video

Read campaigns/polycop/prompts/00-MASTER-PRODUCTION.md first. Follow it exactly.

### Editorial purpose

Open the series with the core copy-trading question: does a large All PnL figure tell the whole story? Demonstrate how to compare two public wallets using the same PolyCop leaderboard metrics. Carry one candidate into Part 2 without presenting it as a recommendation.

### Campaign relevance

This video directly covers the campaign's Wallet Analysis and Copy-trading Review themes. The poster values practical insights, genuine reach and attracting real users. Teach a repeatable comparison method rather than making a wallet recommendation. Web leaderboard footage is sufficient; Telegram is not needed in Part 1.

### Live product page

https://polycop.fun/leaderboard

### Research and evidence before filming

Use Playwright in the local browser to inspect the live JavaScript-rendered leaderboard. Wait until the wallet rows and actual metrics are visible.

Select two public wallets that have enough comparable data. Do not choose them only because they have the largest PnL. Prefer a comparison where All PnL, Copy PnL, Win Rate, Slip or recent 20-trade data illustrate a meaningful difference.

Capture only fields that the product actually displays:
- short public wallet address
- All PnL
- Copy PnL
- Win Rate
- Slip
- Rec 20 PnL
- Rec 20 WR
- Rec 20 Slip
- optional Score, 14D Trend or PnL Ratio only if useful and visible

Save the exact values, UTC timestamp and screenshot references in:
polycop-production/research/part-01-comparison.md

Choose one candidate for deeper review and save its exact public address in:
polycop-production/research/selected-wallet.md

Explain the selection with evidence and note at least one limitation. Do not say it is the best wallet to copy.

### Narration and subtitles

Use three separate narration clips, one per demo scene. Do not read the captions verbatim.

Scene A narration:
"A high All PnL catches attention, but it doesn't show what a follower could capture. On PolyCop's leaderboard, I compare two public wallets across All PnL, Copy PnL, Win Rate and Slip, using the same metrics for both so the differences are directly comparable."

Scene A caption:
"Two public wallets. The same comparison."

Scene B narration:
"Then I check recent twenty-trade PnL, win rate and slippage for context."

Scene B caption:
"Recent activity adds another layer"

Scene C narration:
"One wallet moves forward for a closer review, not an automatic copy."

Scene C caption:
"One candidate moves to Part 02"

TTS must be OpenAI gpt-4o-mini-tts, voice onyx, speed 1.00–1.03. Measure actual audio durations. If one line is longer than its scene, expand the scene only if the whole video remains under 40 seconds; otherwise revise the wording, never accelerate unnaturally.

### Screen recording shot list

Build the real browser demo to approximately 20–21 seconds:
1. Navigate to the actual PolyCop leaderboard. Wait for actual wallet rows and metrics. Do not depend on networkidle if the site uses persistent connections.
2. Frame both selected wallets in the same table view if they fit legibly.
3. Hover or focus Wallet A's actual row and show All PnL, Copy PnL, Win Rate and Slip.
4. Move to Wallet B and show the exact same metrics in the same order.
5. Scroll only if needed to show Rec 20 PnL, Rec 20 WR and Rec 20 Slip. Do not scroll so fast that labels or values blur.
6. Return to the chosen candidate's row/address and hold it long enough to identify the wallet.

Use selectors derived from the actual live DOM. If the page structure differs, adapt the steps to what is actually visible. Do not invent a split screen or overlay data that is not in the product.

### Screenwright production call

Use `record_presentation_demo`, not a slide-only presentation and not a mock app.

Output:
polycop-production/exports/polycop-video-01-wallet-comparison.mp4

SRT:
polycop-production/subtitles/polycop-video-01-wallet-comparison.captions.srt

Scenes:
1. 4.2-second opening card using campaigns/polycop/assets/part-01-open.svg.
2. Real demo scene A, stage.kind="demo", caption/narration Scene A, target 20 seconds.
3. Real demo scene B, stage.kind="demo", caption/narration Scene B, target 5 seconds.
4. Real demo scene C, stage.kind="demo", caption/narration Scene C, target 5 seconds.
5. 4.2-second closing card using campaigns/polycop/assets/part-01-close.svg.

The three demo scenes must use the same persistent recorded browser demo. The browser footage remains the central visual. The opening and closing SVGs are editorial cards only.

Use 1920x1080. Use the master prompt's demo-fullscreen layout, PolyCop editorial palette, OpenAI TTS settings and quiet ducked ambient music. Built-in Screenwright scene transitions should be visible but restrained. Do not add loud music or flashy animation.

### Campaign proof

The actual leaderboard recording must show the real PolyCop domain, two comparable public wallets, the metrics used, and the candidate carried into Part 2. Do not add Telegram just to increase footage; the campaign permits Web alone.

### Final QC

- Target total: 37–40 seconds.
- Confirm actual PolyCop footage is visible throughout the main section.
- Verify both wallet addresses and every displayed value against screenshots.
- Verify selected wallet address is in selected-wallet.md for Part 2.
- Check narration is natural and not clipped.
- Check subtitle timing and music ducking.
- Verify 1920x1080, 30fps, H.264 and AAC using ffprobe.
- Play the entire MP4 before marking it final.

### Output evidence

- research/part-01-comparison.md
- research/selected-wallet.md
- screenshots/part-01/
- scripts/polycop-video-01-demo-steps.json
- exports/polycop-video-01-wallet-comparison.mp4
- subtitles/polycop-video-01-wallet-comparison.captions.srt

### Caption

Use Part 1 from campaigns/polycop/CAPTIONS.md. Verify it describes the actual wallets and recording. Do not publish automatically.
