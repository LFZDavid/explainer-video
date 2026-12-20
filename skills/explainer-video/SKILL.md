---
name: explainer-video
description: >-
  Replicate the visual styles of 100+ iconic YouTube 3D & animation channels including Vox, Kurzgesagt, Fern, 3Blue1Brown, Johnny Harris, LEMMiNO, Branch Education, OverSimplified, TED-Ed, Hoog and MetaBallStudios in pure Three.js and Canvas code at $0 AI generation cost.
  Choose from 132 deterministic templates across 8 categories, including 32 developer 3D launch styles, CLI demos and Shorts.
  Use for youtube-animation, 3d-explainer videos, faceless documentaries, motion graphics, maps, SaaS product launches and open-source project reels.
  Render 1080p MP4 in 16:9 or 9:16 with neural TTS, captions, Foley, -14 LUFS mastering and automated dual-aspect readcheck QA.
---

# Explainer Video Studio (`explainer-video`)

Turn any topic, article, codebase, or voiceover into a broadcast-grade **1080p H.264 MP4 explainer video** drawn 100% in deterministic code (`HTML5 + HiDPI Canvas + SVG + Three.js`) with **$0 image/video generation API cost**.

## 5-Step Custom Production Workflow

### Step 1 · Resolve Engine Root, Pick Style & Aspect Ratio
1. Resolve `$EXPLAINER_ROOT` (the engine directory containing `core/runtime/stage.js`, `styles/`, and `node_modules/three`):
   - Check `../../` relative to this `SKILL.md` first (full repository clone), then check `$HOME/.cache/LFZDavid/explainer-video`.
   - If neither directory contains `core/runtime/stage.js` and `node_modules/three` (for example, when installed standalone via `npx skills add LFZDavid/explainer-video`), bootstrap the local 3D engine once:

```bash
mkdir -p "$HOME/.cache/LFZDavid"
if [ ! -d "$HOME/.cache/LFZDavid/explainer-video/.git" ]; then
  git clone --depth 1 https://github.com/LFZDavid/explainer-video.git "$HOME/.cache/LFZDavid/explainer-video"
fi
npm --prefix "$HOME/.cache/LFZDavid/explainer-video" install
```

     Then set `EXPLAINER_ROOT="$HOME/.cache/LFZDavid/explainer-video"`.
2. Read [references/style-catalog.md](references/style-catalog.md) or `$EXPLAINER_ROOT/styles/INDEX.md` (or call `open_explainer_studio` / `list_explainer_styles` in Google Antigravity to open the interactive **Explainer Studio** side pane).
3. Use the requested style or match the topic to one of **132 templates across 8 categories**. Choose from **100+ YouTube 3D & animation styles** and **32 developer launch, CLI and Shorts templates**. Read `$EXPLAINER_ROOT/styles/<style-id>/STYLE.md` and inspect `$EXPLAINER_ROOT/styles/<style-id>/demo/index.html` as your visual quality bar.
4. Confirm target aspect ratio:
   - **`16:9`** (`1920×1080`, default for YouTube explainers, product launches, lectures).
   - **`9:16`** (`1080×1920`, for YouTube Shorts, Reels, TikTok).
   - Author every scene using `st.isPortrait` and `st.safe` so both aspects work natively!

### Step 2 · Write Retention-First Narration & Shot Plan
Read [references/retention-hooks.md](references/retention-hooks.md) and [references/director-playbook.md](references/director-playbook.md):
- **0–3.5s Hook**: Start directly on a visual paradox, stark number, or counterintuitive contrast — never a generic "Welcome" slide.
- **Beat Pacing**: Change visual focal state or camera framing every **3.5–5.0 seconds**.
- **Voiceover Timing**:
  - **Free zero-key default**: Run `core/audio/tts_align.py` *first* (`edge-tts` + offline fallback) so exact `duration` and word-aligned `captions` cues drive your scene timestamps (`sceneWindow(t, start, end)`).

```bash
# Default free neural TTS ($0, zero API key):
python3 "$EXPLAINER_ROOT/core/audio/tts_align.py" \
  --script-file narration.txt \
  --lang en \
  --out-wav out/voice.wav \
  --out-json out/captions.json \
  --out-srt out/captions.srt
```

> **Linux note:** if `edge-tts` is not installed, `tts_align.py` falls back to a timed **silent** voiceover track — captions and timing cues (`.srt` + JSON) are still generated, but the audio is silent. Install `edge-tts` (`pip install edge-tts`) for neural speech.

### Step 3 · Author Deterministic Scene HTML
Create `<project>/index.html` importing from `/core/runtime/stage.js`, `/core/runtime/motion.js`, `/core/runtime/physical-world.js` (`createPhysicalWorld`, `PhysicalMaterials`, `drawMonumentType`, `drawPhysicalCaption`, `drawBoringCorporateSlide`, `drawPaperTearOverlay` — Three.js `ACESFilmicToneMapping` + `PCFSoftShadowMap` real cast shadows!), `/core/runtime/cinema.js`, `/core/runtime/cinema-fx.js`, `/core/runtime/primitives.js`, `/core/runtime/sketch-fx.js`, `/core/runtime/shaders.js`, and `/core/runtime/three-helpers.js`:
- **Physical World Over Dashboards**: Follow `director-playbook.md` §0 — turn abstract ideas into lit 3D/spatial physical consequences (towers piercing clouds, draining glass tanks, desert monoliths, sunlit levers) rather than dark SaaS boxes of glowing rectangles. Alternate bright daylight/gallery worlds with dramatic dark scenes, and enforce a strict Type Budget (1 monumental phrase/number per beat, zero tiny badge clutter).
- **Multi-Act Cinema Structure**: Structure every film into 4–6 distinct camera acts with `resolveScene(t, SCENES)`, bespoke medium-matched captions (`drawStyledCaptions` — never a generic template box!), and filmic cuts (`drawCutTransition`).
- **Pure Function of `t`**: Never call `Math.random()` or `Date.now()`. Use `createRng(seed)` and `noise2D(x, y, seed)` from `motion.js`.
- **Anti-Slideshow Camera**: Wrap beats in `st.useCamera({ zoom, x, y, shake, t }, () => { ... })` so the frame breathes continuously.
- **Registered Typography**: Draw all primary headlines, numbers, labels, and chips via `st.drawText(...)`, `st.drawParagraph(...)`, and `st.drawChip(...)` so they are automatically projected and checked by `readcheck`.
- **Sound Events**: Populate `events: [{ t, sfx, gain }]` using the 14 built-in procedural Foley cues (`paper_flip`, `marker`, `whoosh`, `pop`, `click`, `keystroke`, `riser`, `sub_drop`, `chime`, `radar_ping`, `data_tick`, `glitch`, `shutter`, `stamp`).

### Step 4 · Mandatory Dual-Aspect Readcheck QA Gate
Before rendering MP4, ALWAYS run automated visual QA (`[dual-aspect-qa.md](references/dual-aspect-qa.md)`):

```bash
node "$EXPLAINER_ROOT/core/render/readcheck.mjs" <project-html-or-style> --aspect both
```

- If `passed: false` (any text clipped near frame edges or overlapping another label >32%, or blank/frozen frames), fix layout coordinates in `index.html` and re-run until `"passed": true`! (Bound auto-repair loops to at most 3 passes.)

### Step 5 · Mix `-14 LUFS` Audio & Render Final 1080p MP4
Use the one-command film builder (or run `mix_master.py` + `render-video.mjs` directly, see [references/audio-tts-guide.md](references/audio-tts-guide.md)):

```bash
node "$EXPLAINER_ROOT/core/build-film.mjs" <project-html-or-style> \
  --aspect 16:9 \
  --fps 30 \
  --out out/explainer-16x9.mp4 \
  --poster out/poster.webp
```

Finally, extract 2–3 representative PNG frames with `ffmpeg` and inspect them visually to confirm visual polish before delivering the MP4 path to the user.

## Hermes Agent (local-ai stack)

**When to use this section.** When Hermes runs inside the Docker container `local-ai-hermes` on the `local-ai` stack, do **not** clone the fork, install Node dependencies, or run the CLI locally in the container. Instead, call the internal on-demand `explainer` HTTP service through the `svcctl` controller. Everything below is self-contained: do not rely on `references/` or `scripts/` from the fork.

**Environment variables** (already injected in the Hermes container when configured):

| Variable | Meaning |
| --- | --- |
| `SVCCTL_URL` | `svcctl` controller base URL (host-gateway address, no trailing slash) |
| `SVCCTL_TOKEN` | Bearer token for `svcctl` (never print, never put in argv) |
| `EXPLAINER_API_URL` | Internal explainer service base URL, default `http://explainer:8790` |

The explainer HTTP API has no auth and is reachable only on the internal `local-ai-net` network (not from mobile or the public internet). **Never present file URLs as public browser/mobile links** — they only work inside that Docker network. Return the file names and the host paths under `outputs/explainer/` instead.

**Failure behavior.** If `SVCCTL_URL` or `SVCCTL_TOKEN` is missing, or the controller/service is unreachable, fail clearly: report that remote explainer rendering is unavailable. Do **not** attempt a local render inside the Hermes container, and do **not** retry in a tight loop on `409`, `503`, or `403`.

### Procedure

Set fail-safe cleanup so the service is always released, including on error:

```bash
API="${EXPLAINER_API_URL:-http://explainer:8790}"
release() {
  curl -sS -X POST "$SVCCTL_URL/release" \
    -H "Authorization: Bearer $SVCCTL_TOKEN" \
    -H "Content-Type: application/json" \
    -d '{"service":"explainer"}' >/dev/null || true
}
trap release EXIT
```

1. **Acquire** the GPU service (TTL 1800s, refreshable as heartbeat):

```bash
curl -sS -X POST "$SVCCTL_URL/acquire" \
  -H "Authorization: Bearer $SVCCTL_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"service":"explainer","ttl":1800}'
```

   Success: `{"status":"running","service":"explainer","handle":"...","refcount":...}`.
   `409` (`gpu_busy`), `503` (`start_failed`), `403` (unknown service / auth): report the error and stop — do **not** loop. Calling `/acquire` again for the same service refreshes the TTL without a new handle; use this if a long render approaches the TTL.

2. **Health check and optional style list** (132 styles):

```bash
curl -sS "$API/health"          # expect {"ok":true}
curl -sS "$API/styles"          # {"styles":["vox-halftone", ...]}
```

3. **Submit a render job** (`POST /render`, returns `202 {"job_id":"...","status":"queued"}`; `400/404/413` return JSON errors):

```bash
curl -sS -X POST "$API/render" \
  -H "Content-Type: application/json" \
  -d '{"style":"vox-halftone","aspect":"both","mode":"film"}'
```

   - `style` (required): slug from `/styles`, e.g. `vox-halftone`.
   - `aspect`: `"16:9"` (default) | `"9:16"` | `"both"`.
   - `mode`: `"render"` (default; fast **silent** render, no narration/QA) | `"film"` (full `build-film`, narration via edge-tts by default, plus QA).
   - `voice`: optional bool, relevant in `film` mode (narration ON by default; `false` -> `--no-voice`).
   - `duration`: optional integer seconds, **render mode only**, bounded roughly `1..600`.

4. **Poll the job** about every 2 seconds until status is `done` or `error`:

```bash
curl -sS "$API/jobs/<job_id>"
```

   Returns `{id,status:"queued"|"running"|"done"|"error",style,aspect,mode,files:["....mp4"],error?,created_at,finished_at}`. If `error`, report it. If the job runs long enough to approach the TTL, call `/acquire` again for the same service as a heartbeat.

5. **Retrieve results.** When `done`, `files` lists the MP4 file names. Fetch a file internally with `GET $API/files/<fichier>` if bytes are needed, but report to the user the file names and the host paths in `outputs/explainer/` (volume; Git-ignored). Do not claim a public URL.

6. **Release** the service in every case (with `trap` above, or explicitly after the job finishes, whether success or failure):

```bash
curl -sS -X POST "$SVCCTL_URL/release" \
  -H "Authorization: Bearer $SVCCTL_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"service":"explainer"}'
```

**Notes.** edge-tts runs inside the container and needs outbound network; if unavailable, the fork falls back to a silent narration track as documented in Step 2. For the full OpenCode CLI workflow (Steps 1–5 above), continue using the local engine; the Hermes section is an additional remote-service path.
