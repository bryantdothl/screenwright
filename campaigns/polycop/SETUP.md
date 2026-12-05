# PolyCop Local Setup

This setup is for the local clone of the user's fork. It does not place credentials or generated campaign media in Git.

## 1. Install and test Screenwright

From the repository root:

```bash
npm install
npx playwright install chromium
npm test
```

Do not continue if the repository tests fail. Inspect the failure and fix only a reproducible issue.

## 2. Configure the local MCP server

Copy the example configuration:

```bash
cp .mcp.json.example .mcp.json
pwd
```

Edit the args path in .mcp.json so it points to the absolute path of this repository's src/index.js. Replace the local OpenAI API key placeholder with your own key.

The root .gitignore excludes .mcp.json. Do not remove that ignore rule and do not commit the local file.

Open Claude Code from this repository folder, approve the project MCP server when prompted, and verify that these tools are available:
- record_tutorial
- record_presentation_demo

Use record_tutorial for this campaign.

## 3. Verify dubbing

The example configuration uses OpenAI TTS with:
- Model: gpt-4o-mini-tts
- Voice: onyx
- Provider: openai

Record a short neutral smoke test with a short voice-over and caption. Check that:
- The MP4 contains an audible voice-over.
- The burned-in subtitle is readable.
- The SRT is generated.
- The spoken line and subtitle refer to the same moment.
- The final MP4 plays correctly.

Do not proceed to campaign recording if TTS is silent or fails. Do not paste API keys into chat, prompts, logs or GitHub commits.

## 4. Browser capture

Use the bundled Playwright Chromium first. If the user explicitly wants the installed Chrome channel, verify it launches before using it.

The Screenwright recorder captures the browser page, not the browser's tab strip or operating-system desktop. Keep the viewport fixed at 1920 × 1080. Prefer slow scrolling, visible page labels and deliberate hover/focus actions.

The recorder's actual duration depends on page navigation, actions, configured dwell times and TTS clip lengths. Use the master production prompt to measure and normalize every final video to exactly 30.0 seconds without cutting speech.

## 5. Local production files

Create these directories locally:

```text
polycop-production/
  research/
  screenshots/
  recordings/
  exports/
  subtitles/
  reports/
```

They are ignored by Git. Keep only source prompts and non-secret documentation in the repository.
