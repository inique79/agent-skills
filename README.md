# Agent skills for video and music work

Small, tested skills for **Claude Code** and **OpenAI Codex CLI**. Each one is an instruction file plus a local Python script that runs on your own machine. You can also run the scripts directly, without an agent.

Sold as one-time digital downloads through Polar, which acts as merchant of record and handles VAT and sales tax. No subscription, no hosted service, no account with us.

| Product | What it does | Price | Buy |
|---|---|---|---|
| **Vertical Video Preflight** v0.1.2 | Local QC check for 9:16 short-form videos before delivery or upload | $9 (launch) | [Checkout](https://buy.polar.sh/polar_cl_23W11otEKAcjcFroNgB7lwedYDL0mdm6m14JE2GTKVl) |
| **Cue Tempo Fit** v0.2.4 | Tempo calculator that fits a steady BPM to the cut points of a film or ad edit | $9 (launch) | [Checkout](https://buy.polar.sh/polar_cl_RryRuVP3NdTY6xfkh8EcteOGLCgmlOJnJBMDK0RCqrC) |

Prices are in USD. Taxes are calculated at checkout.

---

## Vertical Video Preflight

Point it at a folder before you deliver or upload, and get a pass/warn/fail report: aspect ratio, length, loudness, true peak, silence, black or frozen frames, caption readability, and a safe-zone contact sheet. For Shorts, Reels and TikTok.

**For:** freelance editors and small agencies delivering batches of vertical videos, and solo creators who cut long videos into many shorts.

- Batch checker for one file or a whole folder, with an HTML/CSV/JSON report
- `--fix` writes corrected *copies* (loudness, true peak, faststart, pixel format). Originals are never modified
- Editable presets for `shorts`, `reels`, `tiktok` and `all`
- Self-test included: 23 of 23 checks passed on v0.1.2 (macOS, Apple Silicon)

**Needs:** Python 3.9+ and ffmpeg (install it yourself, not bundled). Tested on macOS only.
**Does not:** read text burned into the picture, reframe or trim video, predict reach or views, or connect to any platform or account. Safe-zone margins, length limits and the -14 LUFS target are approximate defaults, not official platform figures.

[Buy Vertical Video Preflight — $9](https://buy.polar.sh/polar_cl_23W11otEKAcjcFroNgB7lwedYDL0mdm6m14JE2GTKVl)

**Try it free first:** [Vertical Video Preflight Lite v0.1.0](https://github.com/inique79/agent-skills/releases/tag/vertical-video-preflight-lite-v0.1.0) (MIT) checks aspect ratio, resolution, frame rate, length, codec, pixel format, faststart, loudness and true peak, and prints PASS/WARN/FAIL in the terminal. It does not detect silence, black or frozen frames, check captions or safe zones, write reports, or make fixed copies.

### See it run

These are real runs on the sample videos that come with each package. Times are from one Apple Silicon Mac and will differ on your machine.

**Free Lite version:** one command, terminal only (0.54 s for 3 short files):

```text
$ python3 vertical-video-preflight-lite/scripts/quick_check.py lite_samples
[FAIL] hot_444.mp4
    FAIL: true peak +6.1 dBTP is above -1 dBTP (may distort after upload)
    WARN: pixel format yuv444p (yuv420p avoids odd colors after upload)
    WARN: no faststart (moov atom at the end); re-export with 'fast start' / 'web optimized'
    WARN: loudness -4.5 LUFS (target -14 ±2)
[PASS] ok.mp4
[FAIL] wide_long.mp4
    FAIL: aspect 1280x720 is not 9:16 (re-frame in your editor)
    FAIL: length 190.0 s is over 180 s for preset 'all'
    WARN: loudness -35.8 LUFS (target -14 ±2)

3 file(s): 2 FAIL, 0 WARN, 1 PASS  (preset: all)
```

**Paid version:** the same idea, plus captions, silence, black and frozen frames, and fixed copies (16.2 s wall time for 4 files with `--fix`):

```text
$ python3 vertical-video-preflight/scripts/preflight.py preflight_samples --fix
[1/4] frozen_middle.mp4 ...
    → WARN
      [WARN] frozen frames at 4.0–8.0s (4.0s)
[2/4] good_vertical.mp4 ...
    → FAIL
      [WARN] captions too fast to read (>17cps) 1: #2 (2.4s) 108cps
      [WARN] caption lines too long 2: #2 (2.4s) 78/42 chars; #3 (5.0s) 35/18 chars
      [FAIL] caption times overlap 1: #2 (2.4s)
      [WARN] captions run past the end of the video 1: #4 (19.0s)
[4/4] loud_blackstart.mp4 ...
    → FAIL
      [WARN] pixel format yuv444p (yuv420p recommended, colors may shift)
      [WARN] moov atom is at the end of the file (no faststart)
      [WARN] loudness -0.1 LUFS (target -14.0±2.0)
      [FAIL] true peak 0.1 dBTP > -1.0 (distortion risk after platform encoding)
      [WARN] 1.50s of silence at the start (the hook comes in late)
      [WARN] black frames at the start (1.50s)
      fixed copy: loud_blackstart.mp4.fixed.mp4 (video h264/yuv444p -> h264/yuv420p, loudness -0.1 LUFS -> -14.0 LUFS, true peak -13.8 dBTP (linear loudnorm), faststart)

report: preflight_samples/preflight_report/report.html  (FAIL 3 / total 4)
```

(Excerpt: `horizontal_long.mp4` and the other fixed-copy lines are left out.)

Re-checking the fixed copies shows what `--fix` can and cannot repair. Loudness and format problems are gone. The black frames and silence at the start remain, because they need an edit:

```text
$ python3 vertical-video-preflight/scripts/preflight.py preflight_samples/preflight_report
[4/4] loud_blackstart.mp4.fixed.mp4 ...
    → WARN
      [WARN] 1.50s of silence at the start (the hook comes in late)
      [WARN] black frames at the start (1.50s)
```

The bundled self-test passed 23 of 23 checks on this machine (`examples/run_regression.py`, 23.1 s).

---

## Cue Tempo Fit

Give it the cut points of your edit (a timecode list or a CMX3600 EDL). It finds the steady BPM that best fits your hits to the beat grid, with must-hit moments weighted higher. You get a MIDI tempo map with a marker for every hit, a click track WAV and a cue sheet.

**For:** freelance composers, sound designers and music editors who score ads, brand films and online videos and re-time the music every time the edit changes.

- Exact search at 0.001 BPM steps, checked against an independent brute-force scan (128/128 cases)
- Timecode CSV, SRT-style times and CMX3600 EDL input; drop-frame at 29.97/59.94
- Outputs: `tempo_map.mid`, `click.wav`, `cue_sheet.csv`, `report.md`
- Self-test included: 62/62 regression checks passed on v0.2.4 (macOS)

**Needs:** Python 3.8+, nothing else. Tested on macOS only.
**Does not:** generate music, create tempo ramps or meter changes (it suggests them in the report), or read other EDL variants. It finds one steady tempo.

[Buy Cue Tempo Fit — $9](https://buy.polar.sh/polar_cl_RryRuVP3NdTY6xfkh8EcteOGLCgmlOJnJBMDK0RCqrC)

---

## Install (both skills)

Unzip the download, then copy the folder to your agent's skills directory:

```bash
# Claude Code
mkdir -p ~/.claude/skills && cp -R <skill-folder> ~/.claude/skills/

# OpenAI Codex CLI
mkdir -p ~/.codex/skills && cp -R <skill-folder> ~/.codex/skills/
```

Restart the agent and check that the skill is listed. Each download includes a README with the full test log.

## Privacy

The scripts make no network calls and use no API keys. They read only the files you point them at and write only to the output folder you choose. If you run them through an AI agent, the agent sees the report and terminal output under your own account with that provider. To keep everything local, run the script yourself.

## License (summary)

Single user (one person or one business), personal and commercial use. No redistribution or resale of the skill files. What you make with them (reports, fixed videos, tempo maps, click tracks, cue sheets) is yours. Provided as-is. The full license is included in each download.

## Refunds

If a skill doesn't work as described, contact us within 7 days of purchase for a full refund.

## Contact

Open an issue in this repository: https://github.com/inique79/agent-skills/issues
For order or refund questions, you can also reply to your Polar order email.

## Notes

- AI-assisted: these skills were built with the help of AI tools and tested by hand. Test results are in each README.
- Works with Claude Code and OpenAI Codex CLI, and with videos made for YouTube Shorts, Instagram Reels and TikTok. **Not affiliated with or endorsed by Anthropic, OpenAI, Google/YouTube, Meta/Instagram, TikTok, Adobe, Blackmagic Design or Apple.** Product names describe compatibility only and belong to their owners.
- This repository contains only this page. The paid skill files are delivered through Polar after purchase.
