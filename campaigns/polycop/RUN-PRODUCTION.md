# RUN THE FINAL POLYCOP 60-SECOND VIDEO SERIES

Run this from the root of the user's local clone of bryantdothl/screenwright.

## 0. Read first
Read the full:
- campaigns/polycop/prompts/00-MASTER-PRODUCTION.md
- campaigns/polycop/prompts/01-VIDEO-WALLET-COMPARISON.md
- campaigns/polycop/prompts/02-VIDEO-WALLET-SCREENING.md
- campaigns/polycop/prompts/03-VIDEO-COPY-BACKTEST.md
- campaigns/polycop/CAPTIONS.md
- campaigns/polycop/README.md

## 1. Preflight
1. Inspect local git status; preserve uncommitted user work.
2. Fetch/pull latest main only after reviewing local changes.
3. Inspect Screenwright source and exact MCP schema.
4. Install dependencies only if needed.
5. Verify Playwright and Chromium.
6. Verify project-scoped Screenwright MCP connection.
7. Verify OpenAI TTS key exists without printing its value.
8. Generate and listen to a TTS smoke test.
9. Verify FFmpeg and ffprobe.
10. Confirm the PolyCop pages load in real browser.

## 2. Sequential production
Do not run videos in parallel.

1. Run Part 1 prompt.
2. Verify actual evidence report and MP4.
3. Verify selected-wallet.md contains exact address and UTC snapshot.
4. Run Part 2 with exact same address.
5. Verify Part 2 MP4 and evidence.
6. Run Part 3 with exact same address.
7. Verify actual historical simulation settings/result and MP4.
8. Review all three videos consecutively for narrative continuity.

## 3. Campaign and Telegram
The campaign allows PolyCop Web, Telegram or both. Telegram is optional.
- Part 1: Web leaderboard only.
- Part 2: optional safe public @PolyCop_BOT help/welcome insert, only if useful.
- Part 3: Web Copy Backtest only.
Never connect a wallet, sign, deposit, withdraw, execute live copy trading or place orders.
Do not invent Telegram commands or capabilities.

## 4. Non-negotiable production rules
- Actual PolyCop browser recording is the primary visual.
- Use Screenwright's real recording tool and current source-supported schema.
- No mock dashboard, fabricated metrics, stock footage or fake backtest output.
- Each final video target 60 seconds; acceptable 58–62 seconds only if necessary for natural narration/real evidence.
- English OpenAI TTS Onyx, if supported/configured.
- Short synchronized English subtitles, burned in and SRT sidecar.
- Original subtle ambient music with ducking.
- Restrained transitions.
- Same public wallet address across all three parts.
- No automatic publishing.

## 5. Final delivery report
For each video report:
- exact output path and duration;
- resolution, FPS, video/audio codec;
- TTS provider/model/voice;
- music and ducking settings;
- SRT path;
- website pages/actions recorded;
- wallet address and UTC snapshot timestamp;
- actual data evidence;
- Part 3 settings and actual result;
- any blockers or unavailable fields.

Play each MP4 fully before marking it complete. If the environment cannot access PolyCop or the recording MCP, stop and report the blocker. Never claim a video exists unless it was rendered and verified.
