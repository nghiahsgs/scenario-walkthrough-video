# Scenario Walkthrough Video

Create short, evidence-based walkthrough videos from recorded Playwright acceptance tests.

The renderer combines real browser footage with deterministic cards, captions, scenario results, measured timings, optional BEFORE footage, and action-focused zooms. It uses FFmpeg and Playwright instead of a paid video-rendering framework.

## What it produces

- A 1920x1080 MP4
- A result-first narrative
- One scene per Gherkin scenario
- Optional BEFORE and NOW comparison
- Captions and measurements derived from test artifacts
- A final scenario summary

## Requirements

- Node.js
- Python 3
- FFmpeg
- `playwright-core` or `playwright`
- Chromium or Google Chrome

## Quick start

1. Record the existing passing Playwright test and save its measurements and verdict JSON.
2. Create a `plan.json` using the schema documented in `scripts/gen-script.mjs`.
3. Generate `script.json`.
4. Prepare clips and frames.
5. Render sample stills, review them, then render the MP4.
6. Run the still-frame check and compare the video with the acceptance scenarios.

```bash
node scripts/gen-script.mjs --plan plan.json --out work/script.json --before on
python3 -I scripts/prepare.py --script work/script.json --work work
node scripts/render.mjs --script work/script.json --work work --stills 60,200,400
node scripts/render.mjs --script work/script.json --work work
python3 -I scripts/still_check.py work/out/FEATURE-scenario-video.mp4 --script work/script.json
```

See [`SKILL.md`](SKILL.md) for the complete workflow, input contract, safety rules, focus-mode instrumentation, and verification checklist.

## Tests

```bash
node --test scripts/test/*.test.mjs
python3 -I scripts/test/test_still_check.py
```

## Privacy

Use synthetic test data only. Do not commit source recordings, extracted frames, rendered videos, credentials, private URLs, or production personal data.

## License

MIT. See [`LICENSE`](LICENSE).
