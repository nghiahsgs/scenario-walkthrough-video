---
name: scenario-walkthrough-video
description: Turn recorded browser acceptance-test runs into short, captioned 16:9 walkthrough videos. Use after scenarios pass when a pull request, release note, or team update needs visual proof of behavior.
---

# Scenario walkthrough video

Build a 1920x1080 walkthrough from a browser recording, measured events, verdict rows, Gherkin scenarios, and an optional failing run. The pipeline uses FFmpeg for video processing and Playwright for deterministic frame rendering.

## Output structure

1. Result card with the feature name and scenario result.
2. List card naming the scenarios shown.
3. One scene per scenario, with an optional BEFORE clip followed by the passing NOW clip.
4. Closing card with every scenario result and a note explaining what was recorded and what was drawn.

## Safety and evidence rules

- Use synthetic test data. Never include production personal data, credentials, tokens, or private URLs.
- Derive result counts, measurements, timings, and status from run artifacts. Do not type evidence by hand.
- Show failed scenarios as failed. Do not produce a clean-looking video for a failed run.
- Use the actual acceptance-test recording. Do not create a separate browser script just for the video.
- Use the failing run from the same scenario for BEFORE footage.
- Keep recordings, extracted frames, and rendered videos out of source control.

## Required inputs

1. A Playwright browser recording from the passing run.
2. A JSON measurement file containing event times in recording seconds.
3. Verdict rows in the form `[{ "s": "S1.1", "name": "...", "ok": true, "detail": "..." }]`.
4. A Markdown specification containing a fenced `gherkin` block with scenario IDs.
5. Optionally, the recording, measurements, and verdict from a failing run.

For action-focused playback, instrument the existing test with `overlay.mjs`:

```js
import {
  installOverlay,
  markResult,
  moveAndClick,
  saveActions,
  typeInto,
} from "./scenario-walkthrough-video/overlay.mjs";

await installOverlay(page);
await moveAndClick(page, page.getByRole("button", { name: "Save" }));
await markResult(page, page.getByText("Saved"));
saveActions(page, metaFile);
```

## Workflow

### 1. Create a plan

Write `plan.json`. The schema is documented at the top of `scripts/gen-script.mjs`. Include one entry per scenario and reference source artifacts with paths relative to the plan.

### 2. Generate the render script

```bash
node scripts/gen-script.mjs \
  --plan /path/to/plan.json \
  --out /path/to/work/script.json \
  --before on
```

Use `--before off` for a shorter cut. Focus mode is on by default. Use `--focus off` to preserve normal-speed segments.

### 3. Prepare clips and source frames

```bash
python3 -I scripts/prepare.py \
  --script /path/to/work/script.json \
  --work /path/to/work
```

Every line should report a frame count without `MISMATCH`.

### 4. Render sample frames

Install `playwright-core` or `playwright` in the working directory, then render a few stills:

```bash
node scripts/render.mjs \
  --script /path/to/work/script.json \
  --work /path/to/work \
  --stills 60,200,400
```

Review the PNG files in `work/out/png/` for clipping, unreadable captions, incorrect zoom, timing errors, and sensitive data.

### 5. Render the video

```bash
node scripts/render.mjs \
  --script /path/to/work/script.json \
  --work /path/to/work
```

Set `CHROME_PATH` if Chromium cannot be found automatically. The output is `work/out/<ticket>-scenario-video.mp4`.

### 6. Verify motion and content

```bash
python3 -I scripts/still_check.py \
  /path/to/video.mp4 \
  --script /path/to/work/script.json
```

Also verify the duration, inspect a contact sheet, listen to any audio, and compare every scene with its scenario and verdict.

## Focus mode

Focus mode uses the action log produced by `overlay.mjs`:

- Actions play slowly with a zoom centered on the interacted element.
- Results hold briefly and zoom to the changed area.
- Short waits play quickly.
- Long waits are compressed and labeled.

If a scene has no action log, the generator falls back to its ordinary segments.

## Tests

```bash
node --test scripts/test/*.test.mjs
python3 -I scripts/test/test_still_check.py
```

## Files

- `overlay.mjs`: visible cursor, click rings, and action logging for the recorded test.
- `scripts/gen-script.mjs`: combines the plan, Gherkin, measurements, and verdicts.
- `scripts/prepare.py`: cuts source recordings and extracts frames.
- `scripts/frame.html`: draws each final 1920x1080 frame.
- `scripts/render.mjs`: captures drawn frames and assembles the video.
- `scripts/still_check.py`: rejects long still stretches outside intentional cards.

## Known constraints

- Scenario IDs must begin with `S` and appear in the verdict rows.
- The default video panel has a fixed wide aspect ratio. Use per-scene crops when needed.
- Each scene has one NOW window. Split proof that spans distant moments into multiple scenes.
- The generator expects standard measurement and verdict JSON. Adapt other test outputs before rendering.
