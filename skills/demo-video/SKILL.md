---
name: demo-video
description: Record a clean marketplace demo video for a JoAi plugin or app (OpenAI plugin directory, Claude, Cursor) from real product flows, host it at an accessible HTTPS URL, and wire it into the app distribution metadata.
---

# Demo video recording

Use this skill whenever a marketplace listing needs a demo / walkthrough video (for example `openai.review.demoRecordingUrl` for https://platform.openai.com/plugins).

A good demo is a short, real screen recording that proves the listing's test cases. It is not a marketing sizzle reel.

## Target

- **Length**: 60–120 seconds for a marketplace review walkthrough. Cut every dead wait.
- **Format**: 16:9 MP4, 1280×720 or 1920×1080, H.264 (`yuv420p`), `+faststart`, 30 fps.
- **Depth**: do not ship a video that merely scrolls a landing page. Show the product context (connect/auth/team selection) and then 3–5 real positive test cases from the app's `openai.review.positiveTestCases` (or `install.examplePrompts` when no OpenAI block exists) with the user request and visible result on screen.
- **Structure**: 0–3 s intro; 3–15 s context/setup; 15–90 s one scene per test case (prompt → tool action → visible result, ~8–15 s each); last 3–5 s outcome or wrap-up caption.
- **Overlays**: one short caption per step, max ~80 characters, verb-first. No marketing claims, no pricing, no secrets.
- **Privacy**: dedicated demo account/workspace with sample data only. Never show real customers, personal data, tokens, API keys or internal URLs.

## Workflow

1. **Prepare a clean demo workspace**
   - Use a dedicated demo team/agent and sample data for the app's test cases.
   - Pre-warm login/cookies in the browser session before recording.
   - Remove notifications, unrelated tabs, bookmarks bars, password-manager popups.

2. **Write the scene**
   - Copy `demo-videos/_template.json` to `demo-videos/<slug>.json`.
   - Put the 5 positive test cases in order as steps: `goto` → `type` → `press Enter` → `waitFor` result → `caption`. Show the result long enough to read (~1.5–2 s) before moving on.
   - Add a short context step first (connect prompt, chosen workspace/agent, or the 3–5 relevant business use cases) so reviewers understand what they are watching.
   - Keep paths/selectors explicit and test the scene once with `--headed`.

3. **Record**
   - **Real logged-in session (preferred for ChatGPT/JoAi flows):** open the flow in the paired browser and record the tab with the OpenCode `browse.recording` tool (`start` → run the scripted steps → `stop`). Record to a private temp path, never inside the repo.
   - **Scripted/repeatable UI demo:** `node scripts/record-demo-video.mjs --slug <slug> --scene demo-videos/<slug>.json --out demo-videos/out/<slug>.mp4`
     - Add `--headed` to watch the run; use `--profile <copy-of-chrome-user-data-dir>` for a logged-in session (never commit the profile).
     - The recorder captures a CDP screencast, overlays the brand chip + captions, and encodes H.264 with ffmpeg.
   - If a flow needs manual login, do the login in the `--headed` window before the scripted steps (or record with `browse.recording` instead).

4. **Finish the video**
   - Review it fully with sound off and on. Check: no dead time, captions legible, results visible long enough (~1.5–2 s), no secrets.
   - Re-encode/trim if needed:
     ```bash
     ffmpeg -y -i raw.mp4 -vf "fps=30,format=yuv420p" -c:v libx264 -preset medium -crf 21 -movflags +faststart -an video.mp4
     ```
   - Verify: `ffprobe -v error -show_entries format=duration,size -of default=nw=1 video.mp4`.
   - Never commit generated MP4/WebM/frames/screenshots (`demo-videos/out/` is gitignored).

5. **Host it**
   - Upload to an accessible HTTPS URL that works without login (for example an unlisted YouTube video, JoAi media/asset host, or `JoAiHQ/assets` if appropriate).
   - Verify: `curl -sI <url> | head` returns 200 and a playable video content type.
   - Keep the URL stable for future reviews; don't delete or rename it after submitting.

6. **Wire into the distribution source**
   - In `joai--warps/warps/<slug>/distribution.ts`, set:
     ```ts
     openai: {
       review: {
         demoRecordingUrl: 'https://…',
       },
     }
     ```
   - Regenerate and validate from `joai--plugins`:
     ```bash
     node scripts/generate-app-plugins.mjs --catalog ../joai--warps/catalog/mainnet/distribution.json --version <plugin-version>
     node scripts/validate-openai-plugin.mjs --slug <slug>
     node scripts/pack-openai-plugin.mjs --slug <slug>
     ```
   - Commit on `dev`, merge to `main`; upload the new ZIP / refresh the review details dashboard.

## Authenticated scenes

For logged-in product demos (for example a JoAi Devnet workspace), add an `auth` block to the scene and keep the token in an environment variable:

```json
"auth": {
  "origin": "https://devnet.joai.ai",
  "localStorage": {
    "preferences:api-token:devnet": "{{env:JOAI_DEMO_TOKEN}}",
    "preferences:active-team": "joai-business-demo",
    "preferences:active-agent": "<agent-uuid>"
  }
}
```

Run with `JOAI_DEMO_TOKEN=... node scripts/record-demo-video.mjs --slug joai --scene demo-videos/joai.json`. Never commit tokens, profiles or `*.local.json`; use a dedicated Devnet demo account/workspace and sample data.

## Scene actions

`scripts/record-demo-video.mjs` supports:

- `goto` — `url`, optional `waitUntil`, `waitFor`
- `waitFor` — `selector` or `text` or `ms`
- `wait` — `ms`
- `click` — `selector`
- `type` — `selector`, `text`, optional `clear` (default true), `delay`
- `press` — `key` (e.g. `Enter`, `Meta+A`)
- `scroll` — `y`
- `evaluate` — `script`
- `caption` — `text`, `ms` (static caption hold)

Every step can set `caption` (applied before the step and re-applied after navigation) and `captionAfter`; `holdMs` adds a pause after the step.

## Checklist before submitting

- [ ] Shows each positive test case prompt → visible result
- [ ] ≤ 2 minutes, 720p/1080p, 30 fps, faststart H.264
- [ ] Captions readable, no secrets or real user data
- [ ] Public HTTPS URL verified
- [ ] `demoRecordingUrl` set in `distribution.ts`, plugin regenerated and `validate-openai-plugin.mjs` passes
- [ ] No generated media committed to Git
