# PolyCop Campaign Video Series

This folder contains the production plan, voice-over scripts, X captions, and recording prompts for three connected educational videos made with the real PolyCop website.

## Campaign requirements

Each submission must:
- Be original and published on X or another public platform.
- Include a PolyCop product link or the creator's referral link.
- Disclose participation in the PolyCop rewards campaign.
- Include actual screenshots or a recording of PolyCop in use.
- Be submitted by replying to the campaign's official post with the content URL.

The supplied campaign brief says artificial views and fake engagement do not count. The same content cross-posted to multiple platforms counts as one entry. No new trades are required.

## Caption style

Write X captions as natural research notes, not generic product advertisements. Do not start with @PolyCop_Trader or place the tag on a separate line. Integrate the tag naturally within the body. Do not use a separate "Disclosure:" label; state campaign participation in an ordinary sentence. Every post still needs a product or referral link and a clear campaign-participation statement, as required by the brief.

## The three-part editorial sequence

The videos are deliberately connected. Use the same data snapshot and the same shortlisted wallet throughout the sequence.

1. **Part 1 — Compare:** compare two public wallets using the same leaderboard metrics. Select one wallet for further review, based on observable evidence. Do not call it the best wallet or recommend copying it.
2. **Part 2 — Inspect:** carry the exact same shortlisted wallet into a deeper screening walkthrough. Review its recent activity and trading characteristics.
3. **Part 3 — Test:** enter that exact same wallet address into Copy Backtest. Show the assumptions and the actual historical simulation result.

The narrative must not reset between videos. Part 2 starts with the wallet shortlisted in Part 1. Part 3 uses the same wallet from Parts 1 and 2.

## Product pages

- Leaderboard: https://polycop.fun/leaderboard
- Copy Backtest: https://polycop.fun/copy-backtest
- Official Telegram bot: https://t.me/PolyCop_BOT (@PolyCop_BOT)
- Product home: https://polycop.fun/

## Verified interface labels at research time

The leaderboard has shown these labels: Target Wallet, Score, 14D Trend, All PnL, PnL Curve, Copy PnL, Win Rate, Slip, PnL Ratio, days, Rec 20 PnL, Rec 20 WR, Rec 20 Slip, Markets, PNL/VOL, Avg Invest, and Hedged.

The Copy Backtest page has shown: Target Wallet Address, Initial Capital, Copy Percentage (%), Slippage Loss (%), Max Price, Min Price, Max Tx Amount ($), Min Tx Amount ($), Max per Yes/No (Market Token), Global Max Active Capital ($), Allowed Categories, Blacklist, Whitelist, Recent N Transactions, and Run Simulated Copy.

Telegram is optional: use only the exact @PolyCop_BOT public interface when a safe, non-transactional product tip adds value. Do not invent commands or navigate into wallet connection, deposits, live copy setup or trade execution. Always re-inspect the live UI before recording. Labels and availability can change. Never infer unavailable fields or fabricate values.

## Video standard

- 35–40 seconds after final quality control, aiming for approximately 38–39 seconds.
- 1920 × 1080, 16:9, H.264 MP4, 30 FPS.
- Real PolyCop browser content is the main visual.
- Natural English voice-over, separately authored from short on-screen subtitles.
- Burned-in English subtitles plus an SRT sidecar.
- Calm, research-led English dubbing. Add subtle original ambient music, ducked under speech, and restrained scene transitions.
- Opening frame includes @PolyCop_Trader and the relevant part number.
- Closing frame includes the PolyCop URL. Campaign participation is mentioned naturally in each X caption.
- No mock dashboard, stock trading footage, generated statistics, or fake product interactions.

## Voice-over configuration

Screenwright supports OpenAI and ElevenLabs TTS. Preferred initial configuration:

- Provider: OpenAI
- Model: gpt-4o-mini-tts
- Voice: onyx
- Speed: 1.03 (adjust only after listening to the test)

Set the API key in the local shell environment only. Do not commit keys to this repository or place them in campaign files. Do not print secrets in logs.

For Screenwright, the environment variables are:
- SCREENWRIGHT_TTS_PROVIDER=openai
- OPENAI_API_KEY=<local environment secret>
- OPENAI_TTS_VOICE=onyx
- OPENAI_TTS_MODEL=gpt-4o-mini-tts

If no supported TTS key is configured, stop and report the missing requirement rather than silently exporting a silent video as a dubbed deliverable.

## Production order

1. Read the repository's current README and implementation before changing code.
2. Run Screenwright's own test suite and a short smoke test on a neutral public website.
3. Verify TTS, burned-in captions, SRT timing, MP4 playback, and actual 30-second export.
4. Inspect the PolyCop live UI and collect a timestamped data snapshot.
5. Record Part 1, review it, then lock the selected wallet.
6. Record Part 2 using the same selected wallet.
7. Record Part 3 using the same wallet and disclose every backtest assumption.
8. Review all three videos together for continuity, consistency, and factual accuracy.
9. Prepare the matching X captions in CAPTIONS.md.
10. Publish each video with its matching content and submit each public URL to the official campaign post.

## Evidence and privacy

Store data notes and screenshots under a local production folder. Only use public wallet addresses and public product data. Never connect a wallet, reveal credentials, sign transactions, submit live orders, or move funds for this campaign.

Suggested local output structure:

```text
polycop-production/
  research/
  screenshots/
  recordings/
  exports/
  subtitles/
  reports/
```

Do not commit generated MP4s, SRTs, screenshots containing private data, cookies, browser storage, or API keys.
