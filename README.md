# scenario-walkthrough-video

A Claude Code skill that turns a passing Playwright run (plus its red run on the old build) into a short captioned
1920x1080 walkthrough video: result card, scenario list, then for each scenario an optional BEFORE clip (red, with the
measured failure) followed by NOW (the real recording, green). Every number on screen comes from your run's measurement
and verdict JSON files, never from typing.

Features: focus mode (slow and zoom on each click, hold each result, fast-forward loading), a still-frame check,
on/off signal and timer overlays, optional audio, two cuts (short team cut, full PR cut).

## Requirements

- Node.js 18+ and `playwright-core` (installed in your work directory)
- Playwright recordings (`recordVideo`) of your own e2e run, plus Chrome/Chromium
- ffmpeg and ffprobe on the PATH
- Python 3

## Install

Copy the `scenario-walkthrough-video/` folder into `~/.claude/skills/` (all projects) or `<project>/.claude/skills/`
(one project). Claude Code then offers it as the `scenario-walkthrough-video` skill. `SKILL.md` has the full method.

## Quick start (with the fabricated example)

The example in `scenario-walkthrough-video/example/` is a fake feature (`DEMO-1`). It has no recordings: put your own
at `example/recordings/now.webm` and `example/recordings/before.webm`, or adapt `plan.json`.

```bash
cd scenario-walkthrough-video
mkdir -p /tmp/work
node scripts/gen-script.mjs --plan example/plan.json --out /tmp/work/script.json --before on
python3 -I scripts/prepare.py --script /tmp/work/script.json --work /tmp/work
cd /tmp/work && npm i playwright-core && cd -
node scripts/render.mjs --script /tmp/work/script.json --work /tmp/work
python3 -I scripts/still_check.py /tmp/work/out/DEMO-1-scenario-video.mp4 --script /tmp/work/script.json
```

To record your own run, copy `overlay.mjs` next to your tests and call `installOverlay(page)`, `moveAndClick`,
`markResult` and `saveActions(page, metaFile)`.

## Tests

```bash
node --test scripts/test/*.test.mjs
python3 -I scripts/test/test_still_check.py
```

(from inside `scenario-walkthrough-video/`)

## License

MIT, see `LICENSE`.
