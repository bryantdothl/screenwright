# Run the PolyCop Three-Video Production

This is the single local run order for Claude Code. Run from the root of the user's local clone of `bryantdothl/screenwright`.

## Before starting

1. Sync the local clone with the user's fork's `main` branch. Inspect local changes first; never discard uncommitted work.
2. Install dependencies and Chromium only if not already installed.
3. Run the Screenwright test suite.
4. Verify the project-scoped Screenwright MCP is connected.
5. Verify local OpenAI TTS configuration without printing the secret.
6. Produce and listen to a short TTS smoke test.
7. Verify FFmpeg and ffprobe are available.

## Campaign brief and product-surface checks

Read the supplied campaign poster and original written brief. The campaign permits PolyCop Web, Telegram, or both; it does not require Telegram in every video. The Web leaderboard and Copy Backtest are the evidence sources for this three-part series. Optionally show the public @PolyCop_BOT welcome/help menu in Part 2 only if it adds a useful tip and does not require wallet connection. Never perform live trades or expose sensitive Telegram/account data.

## Execute in strict sequence

1. Read `campaigns/polycop/prompts/00-MASTER-PRODUCTION.md` in full.
2. Inspect the live PolyCop leaderboard using real Playwright.
3. Execute `campaigns/polycop/prompts/01-VIDEO-WALLET-COMPARISON.md`.
4. Verify the MP4 and evidence report. Create `polycop-production/research/selected-wallet.md` with the selected public address.
5. Execute `campaigns/polycop/prompts/02-VIDEO-WALLET-SCREENING.md` using the exact same address.
6. Verify the MP4 and evidence report.
7. Execute `campaigns/polycop/prompts/03-VIDEO-COPY-BACKTEST.md` using the same address and exact historical simulation settings.
8. Verify the MP4 and evidence report.
9. Play all three completed videos and review them as a continuous series.
10. Create `polycop-production/reports/final-quality-control.md`.

## Hard requirements

- Use Screenwright `record_presentation_demo` with genuine `demo.steps` so the videos show the actual PolyCop website.
- Do not substitute mock pages, generated dashboard data, stock footage or illustrative result cards.
- Use the supplied SVG assets only for opening/closing title cards.
- Each final video must be between 35 and 40 seconds.
- Every video must have natural English TTS dubbing, short synchronized subtitles, an SRT sidecar, restrained scene transitions and quiet ducked ambient music.
- Use one identical public wallet address across all three videos.
- Never invent wallet metrics or backtest outputs.
- Never connect a personal wallet, sign a transaction or place a live trade.
- Stop if the live site blocks access or the simulation result cannot be verified.
- Do not publish or submit to X. Return final MP4s and evidence for user review.

## Final report

For each video record:
- final file path
- exact duration
- dimensions, frame rate and codecs
- TTS provider and voice
- background music configuration
- subtitle path
- website actions shown
- wallet address and data snapshot timestamp
- settings and actual simulation result, for Part 3
- any limitations or recording issues

Do not claim success until each MP4 has been played fully and checked.
