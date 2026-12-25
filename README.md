<!-- Mouse Path public showcase -->
<p align="center">
  <img src="media/01-banner.gif" alt="Mouse Path — Natural Pointer Motion" width="100%">
</p>

<h1 align="center">Mouse Path</h1>

<p align="center">
  <strong>Pointer, touch, pen, typing and scroll motion, calibrated on real recorded human movement.</strong><br>
  Curved paths, natural speed changes, small end corrections, real click timing, typing rhythm and reading pauses — generated, played back and scored.
</p>

<p align="center">
  <a href="https://desibavo.github.io/mouse-path-demo/"><img src="https://img.shields.io/badge/Open%20the%20Live%20Demo-Try%20it%20in%20your%20browser-22d3ee?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Open the live interactive demo"></a>
  <a href="https://desibavo.github.io/mouse-path-demo/#journey"><img src="https://img.shields.io/badge/All%206%20Tabs-Work%20on%20GitHub%20Pages-a78bfa?style=for-the-badge" alt="Open the Journey / 60 Hz Stream tab"></a>
</p>

<p align="center">
  <a href="https://desibavo.github.io/mouse-path-demo/"><strong>▶ https://desibavo.github.io/mouse-path-demo/</strong></a>
</p>

> **About this repository:** this is the **public showcase / demo** for Mouse Path — a small part you can open and try in your browser.
> **The full multi-language Mouse Path engine lives in the private repository.** It adds native libraries for Python, JavaScript/TypeScript, Rust and Go, a CLI, an HTTP API server and Docker images, plus the extra input devices and profiles shown further down.

**What Mouse Path does**

- Moves the pointer on a **curve**, not a straight line.
- Changes **speed** like a hand: slow start, faster middle, slow landing.
- Adds a **small correction** near the end when aiming at a small target, like a real hand.
- **Clicks, drags, hovers, scrolls and types** with natural timing.
- **Scores** any path from 0 to 100% and labels it human-like, unclear or machine-like.

Every picture on this page is real output from Mouse Path.


## How Mouse Path works

```mermaid
flowchart LR
    A["Inputs<br/>Start, Target, Persona,<br/>Style, Seed"] --> B["Path Generator<br/>Curved shape<br/>Bell-shaped speed<br/>Small end correction"]
    B --> C["Actions and Timing<br/>Click, Drag, Hover,<br/>Scroll, Type,<br/>Reading pause"]
    C --> D["Realism Scorer<br/>0-100% score<br/>+ label"]
    C --> E["Outputs<br/>Python, JS/TS, Rust, Go,<br/>CLI, HTTP API"]
```

Read it left to right: you give a start, a target and a few options. Mouse Path builds a curved path with hand-like speed. Then it adds actions and timing. At the end you get a realism score and the path data.


## Why Mouse Path?

Simple synthetic motion is easy to spot: a straight line at one even speed. Real people move differently. Mouse Path is built to follow real recorded human motion instead.

| | Plain synthetic curve (straight line) | Mouse Path (calibrated on real human motion) |
|---|---|---|
| Shape | Straight line from start to end | Curved path, with a different curve on every seed |
| Speed | One even speed the whole way | Speeds up, then slows down (bell-shaped speed curve) |
| Landing | Stops exactly, with no correction | Can go a little past a small target, then corrects onto it |
| Resting on a button | Frozen on one pixel | Subtle hover drift inside the target |
| Timing | Fixed gaps | Natural click holds, typing rhythm and reading pauses |
| Realism score (scoring GIF) | 0.308% — machine-like | 100.0% — human-like |

**Checked against real human moves (3,000 cases).** Each case used the same start and end for a real human move, a Mouse Path move and a straight line. Mean human-likeness score, from 0.00 (machine-like) to 1.00 (human-like), 1,000 cases per source:

| Source (1,000 cases each) | Real human | Mouse Path | Straight line |
|---|---:|---:|---:|
| Desktop | 0.875 | 0.865 | 0.202 |
| Web pages | 0.919 | 0.928 | 0.168 |
| Search pages | 0.870 | 0.938 | 0.192 |

Mouse Path scores almost the same as real human moves, and far above the straight line. A closeness score (ROC-AUC) near 0.50 means two sources can barely be told apart: real human vs Mouse Path is 0.511 (desktop) and 0.508 (web pages), while real human vs straight line is 0.976 (desktop) and 0.997 (web pages).


![Benchmark chart: real human vs Mouse Path vs straight line over 3,000 cases](media/graph-benchmark-3000.png)

*Left: mean human-likeness score. Mouse Path is close to real human moves and far above the straight line. Right: closeness score (ROC-AUC). Mouse Path stays near 0.50, so it is hard to tell apart from real human moves.*

![Real human vs Mouse Path vs straight line](media/19-real-vs-mouse-path.gif)

## See it in action

### Side-by-side: straight line vs Mouse Path

Same start, same end, same time. The straight line keeps one flat speed; Mouse Path curves and changes speed like a hand.

![Straight line compared with Mouse Path, side by side](media/02-compare.gif)


### Speed and score, from real engine data

One real Mouse Path move (seed 37) next to a straight line with the same start, target and time. The path curves, the speed rises and falls like a bell, and the realism score is 100.0% for Mouse Path vs 0.098% for the straight line.

![Speed profile: Mouse Path vs straight line](media/graph-speed-profile.png)

### Raw data vs visual motion

The same real click shown two ways: the raw JSON events on the left, and the drawn path on the right. You can match each row to a place on the path: start, fastest part, going past the small target, landing correction, and the click hold.

![Raw JSON events next to the visual path](media/graph-raw-vs-visual.png)

### Pointer actions

Move, click, double-click, right-click, drag & drop and hover — each with its own natural timing.

![Move, click, double-click, right-click, drag and drop, and hover](media/03-actions.gif)

### Personas and speed styles

Six personas move from the same start to the same target, each in its own steady way. Speed styles range from Slow and Careful to Fast and Gamer; the full Mouse Path also has a Trackpad style.

| Personas | Speed styles |
|---|---|
| ![Six personas, each with its own curve](media/05-personas.gif) | ![Slow, Careful, Trackpad, Normal, Fast and Gamer styles](media/04-styles.gif) |

### Realism score

Each path gets a score from 0 to 100%. The Mouse Path scores 100.0% (human-like); the straight line and the jittery line score close to 0% (machine-like).

![Realism scoring: Mouse Path vs straight line vs jittery line](media/11-scoring.gif)

### Speed curve, distance and corrections

| Bell-shaped speed curve | Short, medium and long moves |
|---|---|
| ![Speed and acceleration heatmap](media/16-speed-curve.gif) | ![Distance scaling](media/07-distances.gif) |

| Overshoot and micro-correction | Hover drift and micro-tremor |
|---|---|
| ![Overshoot and micro-correction on a small button](media/06-overshoot.gif) | ![Hover drift while resting on a button](media/13-hover-drift.gif) |

### Clicks, drags and multi-target moves

| Click timing: single, double and right click | Drag & drop / selection |
|---|---|
| ![Click timing anatomy](media/17-dwell-clicks.gif) | ![Drag and drop with press, curved drag and release](media/14-drag-select.gif) |

| Multi-target sequence | Seeds and batch variety |
|---|---|
| ![Continuous moves across six targets](media/15-multi-target.gif) | ![Twenty unique runs between the same two points](media/18-batch-variety.gif) |

The same seed always gives the exact same path; different seeds give different, natural paths.

![Same seed vs different seeds](media/12-seeds.gif)


### Live re-aim when the target moves

The pointer starts toward the first target. Mid-move the target slides away. The pointer turns and follows a new real Mouse Path move, then lands and clicks on the new spot.

![Live re-aim to a moving target](media/24-live-reaim.gif)

### Typing, scrolling and full sessions

| Typing rhythm | Scrolling with reading pauses |
|---|---|
| ![Natural typing rhythm with word pauses](media/09-typing.gif) | ![Wheel bursts with reading pauses](media/08-scrolling.gif) |

A full session joins move, click, type, scroll and click Submit into one flow by one steady person.

![Full session: move, click, type, scroll, click Submit](media/10-session.gif)


### 60 Hz Journey stream

One continuous journey on a mini page: move, hover, click, scroll, reading pause, move, then type. The strip at the bottom is the live timeline with pointer speed, sampled at 60 Hz.

![60 Hz Journey stream on a mini web page](media/25-journey-stream.gif)

### More input devices in the full Mouse Path

These pictures are real output of the full private Mouse Path, with fixed seeds. The live demo page and API in this repository do not offer these options; they are shown here so you can see them.

**Laptop trackpad.** `style="trackpad"` makes moves like a finger on a laptop trackpad: a little slower and straighter than the default mouse, with less overshoot.

![Default mouse vs laptop trackpad](media/20-trackpad.gif)

**Mouse polling rates: 125 Hz, 500 Hz and 1000 Hz.** `poll_hz` reads the same move the way a mouse reports it: about every 8 ms at 125 Hz, every 2 ms at 500 Hz and every 1 ms at 1000 Hz.

![Polling rates 125 Hz, 500 Hz and 1000 Hz](media/21-polling.gif)

**Phone touch and tablet pen.** Phone touch makes `swipe`, `tap` and `flick_scroll` gestures with timing from real phone recordings. The tablet pen adds real pen pressure (shown by the stroke width) and tilt (shown by the dial).

![Phone touch and tablet pen](media/22-touch-pen.gif)


**Display pixel ratio (DPR).** DPR keeps smaller parts of a pixel on high-DPI screens: whole pixels at DPR 1, half pixels at DPR 2, and third pixels at DPR 3. The zoom shows the same early part of one move (seed 37) on each grid.

![Same move at DPR 1, 1.5, 2 and 3](media/26-dpr-scaling.gif)

**Accessibility and tremor profiles.** `accessibility` shows how a motor impairment can change pointing, for accessibility testing: mild tremor, strong tremor, slow pointer, and many corrections near the target.

![Accessibility and tremor profiles](media/23-accessibility.gif)


## New: MCP for AI agents, Min score, and typed-field check

- **MCP server for AI agents.** Mouse Path speaks the Model Context Protocol (MCP, JSON-RPC 2.0). The Rust program offers it over stdio (`mouse-path mcp`, for Claude Desktop or Cursor) and every HTTP server offers `POST /mcp`: **Rust, Go, Python and JavaScript**, and both **Docker** images. Six tools: `generate_path`, `score_path`, `generate_journey`, `generate_type`, `generate_scroll` and `generate_session`.
- **Min score quality floor (`min_score`).** Available in all 4 languages, on the command line (`--min-score`), on `/api/generate` and in MCP `generate_path`. When a seed scores below the floor, Mouse Path picks a higher-scoring path. Off by default, so existing seeds stay exactly the same. On the demo page, open **Generate Path**, press **Test seed=10** (about 70%), then set **Min score** to **0.90** (above 99%).
- **Typed-field verification (`verify`).** In Python (`human_type`, `human_type_async`, `humanize`) and JavaScript (`typeText`, `humanize`): after typing, the field is read back and cleared and typed once more if the text does not match.
- **Other languages (C#, Java, PHP, Ruby, etc.):** Available on request — plus any language works today over the HTTP API or Docker container.

**Try MCP on the demo page:** open the **MCP (AI Agents)** tab on [the live demo](https://desibavo.github.io/mouse-path-demo/), pick a method or tool, edit the JSON arguments, and press **Run MCP Call**. The request and the response are shown side by side, with a copy-ready `curl` command and a Claude Desktop / Cursor config.

Test the live API from a terminal:

```bash
# Min score: seed 10 scores about 70% without it, and above 99% with min_score 0.9
curl -s -X POST https://mouse-path-api.onrender.com/api/generate \
  -H "Content-Type: application/json" \
  -d '{"sx":100,"sy":200,"ex":700,"ey":450,"seed":10,"style":"normal","min_score":0.9}'

# MCP: list the six tools
curl -s -X POST https://mouse-path-api.onrender.com/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'

# MCP: call generate_path with min_score
curl -s -X POST https://mouse-path-api.onrender.com/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"generate_path","arguments":{"sx":100,"sy":200,"ex":700,"ey":450,"seed":10,"min_score":0.9}}}'
```

Claude Desktop / Cursor config (stdio, local Rust program):

```json
{
  "mcpServers": {
    "mouse-path": {
      "command": "mouse-path",
      "args": ["mcp"]
    }
  }
}
```

## What the Full Engine Includes

The full multi-language engine is in the **private** Mouse Path repository. This public demo shows a part of it.

| Area | In the full engine (private) | In this public demo |
|---|---|---|
| Languages & delivery | Same results in **Python, JavaScript/TypeScript, Rust and Go**; a **CLI**, an **HTTP API** server and **Docker** images; the same seed gives the same result in every language | Browser demo page and a small demo API |
| Journeys & streams | Continuous **multi-point cursor journeys** (`journey`) and compact **60 Hz event streams** (`format_event_stream`, `index,code,timestamp_ms,x,y;`) | **Journey / 60 Hz Stream** tab plays real saved journeys and streams |
| Precision & browser automation | High-DPI (`dpr`) sub-pixel precision, snappy **1–8 px** micro-nudges, click spread inside the button, and live **Playwright** helpers (`humanize(page)`) with click and drag-and-drop re-aiming when a target or drop zone moves | Move, click, double-click, right-click, drag and hover paths |
| Input devices | Laptop **trackpad**, **125 / 500 / 1000 Hz** mouse polling, phone **touch**, stylus **pen** with pressure and tilt, keyboard **typing**, **scroll** physics, and **accessibility** and tremor profiles | Mouse styles (slow, careful, normal, fast, gamer), typing and scrolling tabs |
| Calibration | Built from real recorded human motion: real calibration from human-motion datasets, with no synthetic upsampling | Same motion model, through the demo API |
| Personas & seeds | 8 personas, persona files, repeatable seeds | 8 personas on the demo page, fresh seed per run or Lock Seed |

## About This Demo

- **This repository is the public showcase / demo.** The full multi-language engine lives in the private repository.
- **Live page:** [https://desibavo.github.io/mouse-path-demo/](https://desibavo.github.io/mouse-path-demo/)
- **What works on GitHub Pages (static):** **all 6 interactive tabs** work live on GitHub Pages: Generate Path, Draw & Score, Typing, Scrolling, Full Session, and Journey / 60 Hz Stream. They play real precomputed Mouse Path engine runs saved in `static-demo-data.js` and `journey-data.js`, so every tab works without any server. You can press Generate, Replay, Score, Run Typing, Run Scroll and Run Session, and switch styles, personas, presets and seeds. Open it directly: [Mouse Path Live Demo](https://desibavo.github.io/mouse-path-demo/).
- **What the live demo server adds:** when the page is served by the live demo server, the tabs call the demo API (`/api/...`) and the live API unlocks custom arbitrary parameters, such as any start and target point, any seed, and any text.
- The demo API is for testing by a few people and may be restarted from time to time.


### Static demo vs Live server

| | Static demo on GitHub Pages | Live API server |
|---|---|---|
| Needs a server? | No. Works right away in your browser. | Yes. The page must be served by the Mouse Path demo server. |
| What works | All 6 interactive tabs: Generate Path, Draw & Score, Typing, Scrolling, Full Session, and Journey / 60 Hz Stream. | The same 6 tabs, but each run is made live by the API. |
| Where results come from | Saved real Mouse Path runs. | Fresh engine calls for the values you choose. |
| Seeds | Only the saved seeds. **New Seed** moves to the next saved run. | Any seed you type. |
| Start and target points | The saved runs for each tab. | Any start and target point. |
| Custom text and timing | Saved typing and session runs. | Any text, with its own live timing. |
| Draw & Score | Scores your drawing by matching it to saved real scored runs. | Scores your brand-new drawing live. |

In short: on GitHub Pages you can try every tab and see real Mouse Path output. A live server is only needed when you want any seed, any text, or live scoring of a new drawing.

**Live API from GitHub Pages.** The page can also call a separate Mouse Path API server (for example the free Go server described by `render.yaml` in the full repository). Set `LIVE_API_BASE` near the end of `index.html` to the server address, or open the page with `?api=https://your-server` to try one. The small badge at the top shows which mode is active: **Live server** or **Saved demo data**. The first call can take up to a minute when a free server is waking up; the badge then says **Waking free server…**. If the live server is asleep, too slow, busy or returns an error, the page automatically uses the saved demo data, so all 6 tabs keep working.

## All features

| Feature | What it does |
|---|---|
| Pointer curves | Curved paths between two points, with a natural shape |
| Speed profiles & heatmap | Speed goes up and down like a real hand, shown in high-contrast color (blue = slow, red = fast) |
| Actions | Move, click, double-click, right-click, drag & drop, hover |
| Styles | Slow, Careful, Normal, Fast, Gamer in this demo; the full Mouse Path also has Trackpad |
| Personas | 8 personas; each one moves in its own steady way |
| Overshoot & micro-corrections | Goes a little past a small target, then corrects onto it |
| Distance scaling | Short, medium and long moves each get a natural time |
| Hover drift & micro-tremor | Subtle resting-hand motion while hovering on a button |
| Drag & drop / selection | Press-and-hold dwell, curved drag path, and clean release |
| Multi-target sequences | Continuous moves across multiple targets with natural pauses |
| Click timing anatomy | Distinct approach, press-hold dwell, and double-click gap timing |
| Scrolling & reading pauses | Wheel bursts of different lengths, with reading pauses |
| Typing rhythm | Key timing changes, with pauses between words and typo fixes |
| Multi-step sessions | Move, click, type, scroll and click again as one steady person |
| Realism scoring | A score from 0 to 100% and a label: human-like, unclear or machine-like |
| Real human vs Mouse Path | Mean scores over 3,000 cases: real human, Mouse Path and straight line side by side |
| Seeds & batch variety | Same seed repeats identically; different seeds spread naturally |
| MCP for AI agents | MCP JSON-RPC 2.0 over stdio and POST /mcp (Rust, Go, Python, JavaScript, Docker); try it in the **MCP (AI Agents)** tab |
| Min score quality floor | min_score picks a higher-scoring path when a seed scores below the floor; **Min score** selector and **Test seed=10** on Generate Path |
| Typed-field check | verify reads the field after typing and re-types once if the text does not match (Python and JavaScript) |
| 6-tab live tester & API | Test paths, scoring, typing, scrolling, full sessions, and multi-point journeys with the 60 Hz event stream |
| Full Mouse Path only (private) | Laptop trackpad, 125 / 500 / 1000 Hz polling, phone touch, tablet pen, accessibility and tremor profiles, 2-step drag, persona files, libraries in Python, JS, Rust and Go, CLI, HTTP API server, Docker |

## What you can test

The file [index.html](index.html) is the interactive web demo. It has six live tabs.

**Seeds on the demo page:** by default, every run picks a **fresh random seed**, so you see a new path (or new typing, scrolling or session) each time. Tick **Lock Seed** next to the Seed box to repeat the exact same seed. **New Seed** also gives a new path.

**1. Generate Path**
1. Tap or click a start point, then an end point. Or just press **Generate Path**.
2. Watch the path play with a moving pointer. The high-contrast trail color shows speed.
3. Change **Action** (move, click, double click, right click, drag, hover), **Style** (slow, careful, normal, fast, gamer), **Persona** (1 to 8) and **Seed**.
4. Press **Replay** to watch again, or **New Seed** for a new path.
5. Every new run uses a fresh seed, unless **Lock Seed** is ticked.

**2. Draw & Score**
1. Switch to **Draw & Score**.
2. Draw a path with your mouse or finger in one stroke.
3. Press **Score Path** to see your live score and label.

**3. Typing**
1. Switch to **Typing** and enter any text up to 120 characters.
2. Pick speed (slow ~42 WPM, normal ~68 WPM, fast ~105 WPM), typos (on or off), and a seed.
3. Watch character-by-character typing with key-gap rhythm bars and live typo fixes.
4. Every run uses a fresh seed, unless **Lock Seed** is ticked.

**4. Scrolling**
1. Switch to **Scrolling** and pick direction (down or up), amount per burst (light 4, medium 8, deep 14 ticks), number of bursts (1 to 4), and reading pause length (short, normal, long).
2. Watch the preview article scroll in bursts with a live reading-pause countdown.
3. Every run uses a fresh seed, unless **Lock Seed** is ticked.

**5. Full Session**
1. Switch to **Full Session**, pick text, style, persona, and seed.
2. Watch a complete 6-step workflow play live: move to input, click, type, move to preview, scroll & read, and click submit.
3. Before each run, the page clears the old session (input text, scroll, "Submitted!" badge and checklist).
4. Every run uses a fresh seed, unless **Lock Seed** is ticked. Each seed also starts the pointer at its own spot in the lower-left of the form, so a new seed changes both the timing and the starting position.
5. Opening the **Full Session** tab starts a fresh run (unless **Lock Seed** is ticked; then it replays the same session).

**Raw JSON** works on all six tabs and shows the real request and the real answer next to every visual.

**6. Journey / 60 Hz Stream**
1. Switch to **Journey / 60 Hz Stream**.
2. Pick a journey preset: **3-point navigation**, **4-point form click flow**, or **Long reading + click flow**.
3. Choose the **Polling rate** (default clock, 60 Hz, 125 Hz, 500 Hz or 1000 Hz), turn **Pause + idle drift** on or off, and turn **Click at waypoints** on or off.
4. Watch the continuous multi-point cursor path play on the canvas. Waypoints, pause / idle drift markers and click pulses are drawn on the path, and a small display shows the running clock in ms, the event count and the polling rate.
5. Below, the **event stream** box shows the compact `index,code,timestamp_ms,x_px,y_px;` output (`1` = move, `2` = down, `3` = up). The first event after each pause at a waypoint is highlighted, so you can see how the clock and the position carry over from one leg to the next. Press **Copy stream** to copy the stream text.
6. These journeys are real output of `journey(...)` + `format_event_stream(...)` from the full Mouse Path, saved ahead of time for a few seeds per preset. **New Seed** moves to the next saved seed, and **Lock Seed** keeps the same one.

### Demo API

The demo page calls these addresses on the same demo service. Only these calls are open. Send `POST` bodies as JSON (`Content-Type: application/json`).

The examples below use paths like `api/generate`. Run them against the live demo address.

| Call | What it does | Options |
|---|---|---|
| `GET api/health` | says if the service is up | none |
| `GET api/generate` | makes a path; options go in the address, for example `api/generate?action=move&seed=37` | same as `POST` |
| `POST api/generate` | makes a path | `action`, `sx`, `sy`, `ex`, `ey`, `style`, `persona`, `seed` (plus `button`, `idle_ms` for hover time) |
| `POST api/score` | scores a path | `points` + `times`, or `events` |
| `POST api/type` | makes typing timing for text up to 120 characters | `text`, `wpm`, `typos`, `style`, `persona`, `seed` |
| `POST api/scroll` | makes wheel scrolling in bursts with reading pauses | `ticks`, `down`, `bursts`, `read_pause`, `seed` |
| `POST api/session` | makes a complete 6-step form session | `text`, `style`, `persona`, `seed` |

Every answer has a list of `events`. Each event has a time `t` in milliseconds from the start. Most answers also have an `info` summary.

#### 1. Health: `GET api/health`

```sh
curl api/health
```

Real answer:

```json
{"status": "ok", "service": "mouse-path demo"}
```

If the demo service is down, the answer is `502` with `{"status": "down"}`.

#### 2. Generate a path: `GET` or `POST api/generate`

| Option | Values | Default |
|---|---|---|
| `action` | `move`, `click`, `double`, `right_click`, `drag`, `hover` (also accepts `wheel`, `scroll`, `type`, `idle`) | `move` |
| `sx`, `sy` | start point, numbers from -10000 to 10000 | `200`, `200` |
| `ex`, `ey` | end point, numbers from -10000 to 10000 | `900`, `500` |
| `style` | `slow`, `careful`, `normal`, `fast`, `gamer` | normal speed |
| `persona` | a number; the demo page offers 1 to 8 | none |
| `seed` | whole number from 0 to 2147483647; same seed = same path | fixed default |
| `button` | `left` or `right` | `left` |
| `idle_ms` | hover drift time, 50 to 5000 ms (only for `hover`) | `900` |

With `GET`:

```sh
curl "api/generate?action=move&sx=100&sy=100&ex=700&ey=400&seed=37"
```

With `POST`:

```sh
curl -X POST api/generate -H "Content-Type: application/json" -d '{"action": "move", "sx": 100, "sy": 100, "ex": 700, "ey": 400, "seed": 37}'
```

Both give the same real answer (shortened: first 2 of 52 events shown):

```json
{
  "events": [
    {"t": 0, "type": "move", "x": 100, "y": 100},
    {"t": 8, "type": "move", "x": 103, "y": 101}
  ],
  "info": {"action": "move", "protect": "normal", "overshoot": false, "final_correction": false, "n_moves": 52, "duration_ms": 630}
}
```

The last event is `{"t": 630, "type": "move", "x": 700, "y": 400}`, so the path ends on the target after 630 ms.

Other actions add button events:
- `click`: a `down` and an `up` event at the end, for example `{"t": 778, "type": "down", "x": 700, "y": 400, "button": "left"}`.
- `double`: two `down` / `up` pairs.
- `right_click`: like `click`, but with `"button": "right"`.
- `drag`: starts with `down` at the start point and ends with `up` at the end point.
- `hover`: moves to the target, then small drift moves marked `"phase": "hover"`. Its `info` has `move_ms`, `idle_ms`, `duration_ms`.

With a style or persona, for example `{"action": "move", "sx": 100, "sy": 100, "ex": 700, "ey": 400, "seed": 37, "style": "careful"}`, the real `info` was:

```json
{"action": "move", "protect": "normal", "style": "careful", "n_moves": 130, "duration_ms": 1931}
```

#### 3. Score a path: `POST api/score`

Send one of:
- `points`: a list of `[x, y]` points, together with `times`: a list of times in ms, same length as `points`.
- `events`: a list of events like the ones `api/generate` returns.

No other fields are allowed.

```sh
curl -X POST api/score -H "Content-Type: application/json" -d '{"points": [[100, 100], [250, 190], [420, 260], [560, 330], [700, 400]], "times": [0, 120, 260, 410, 600]}'
```

Real answer (a straight line at even speed):

```json
{"score": 0.00574317210863683, "label": "machine-like", "moves": 1, "events": 5, "per_move": [{"start": 0, "end": 600, "events": 5, "score": 0.00574317210863683}]}
```

Scoring the Mouse Path from the example above (its 52 events sent as `events`) gives the real answer:

```json
{"score": 0.999999999997844, "label": "human-like", "moves": 1, "events": 52, "per_move": [{"start": 0, "end": 630, "events": 52, "score": 0.999999999997844}]}
```

`score` goes from 0 to 1 (0% to 100%). `label` is `human-like`, `unclear` or `machine-like`.

#### 4. Typing: `POST api/type`

| Option | Values | Default |
|---|---|---|
| `text` | text, 1 to 120 characters | `Hello! Testing natural typing rhythm.` |
| `wpm` | typing speed, 20 to 140 | normal speed |
| `typos` | `true` = typos that get fixed, `false` = clean | off |
| `style` | `slow`, `careful`, `normal`, `fast`, `gamer` | none |
| `persona` | a number | none |
| `seed` | whole number from 0 to 2147483647 | `37` |

```sh
curl -X POST api/type -H "Content-Type: application/json" -d '{"text": "Hello world", "wpm": 68, "typos": true, "seed": 37}'
```

Real answer (shortened: first 6 of 24 key events shown):

```json
{
  "events": [
    {"t": 0, "type": "down", "key": "Shift"},
    {"t": 452, "type": "down", "key": "H"},
    {"t": 510, "type": "up", "key": "H"},
    {"t": 563, "type": "up", "key": "Shift"},
    {"t": 567, "type": "down", "key": "e"},
    {"t": 661, "type": "up", "key": "e"}
  ],
  "info": {"action": "type", "n_keys": 12, "backspaces": 0, "duration_ms": 2079}
}
```

Each key has a `down` and an `up` event. `backspaces` counts typo fixes.

#### 5. Scrolling: `POST api/scroll`

| Option | Values | Default |
|---|---|---|
| `ticks` | wheel steps per burst, 1 to 20 | `6` |
| `down` | `true` = scroll down, `false` = scroll up | `true` |
| `bursts` | number of bursts, 1 to 4 | `3` |
| `read_pause` | `short` (~600 ms), `normal` (~1100 ms), `long` (~1800 ms) | `normal` |
| `seed` | whole number from 0 to 2147483647 | `37` |

```sh
curl -X POST api/scroll -H "Content-Type: application/json" -d '{"ticks": 6, "down": true, "bursts": 3, "read_pause": "normal", "seed": 37}'
```

Real answer (shortened: first 2 wheel events and the 4 pause events shown, out of 22 events):

```json
{
  "events": [
    {"t": 0.0, "type": "wheel", "x": 450, "y": 260, "delta": -120, "burst": 1},
    {"t": 38.0, "type": "wheel", "x": 450, "y": 260, "delta": -120, "burst": 1},
    {"t": 124.0, "type": "pause_start", "duration_ms": 1197.0, "burst": 1},
    {"t": 1321.0, "type": "pause_end", "burst": 1},
    {"t": 1756.0, "type": "pause_start", "duration_ms": 974.0, "burst": 2},
    {"t": 2730.0, "type": "pause_end", "burst": 2}
  ],
  "bursts": [
    {"burst": 1, "ticks": 6, "start_ms": 0.0, "scroll_ms": 124.0, "read_ms": 1197.0},
    {"burst": 2, "ticks": 6, "start_ms": 1321.0, "scroll_ms": 435.0, "read_ms": 974.0},
    {"burst": 3, "ticks": 6, "start_ms": 2730.0, "scroll_ms": 1371.0, "read_ms": 0.0}
  ],
  "info": {"action": "scroll", "direction": "down", "bursts": 3, "ticks_per_burst": 6, "total_ticks": 18, "reading_ms": 2171.0, "duration_ms": 4101.0}
}
```

`delta` is `-120` for down and `120` for up. `burst` says which burst an event belongs to.

#### 6. Full session: `POST api/session`

| Option | Values | Default |
|---|---|---|
| `text` | text to type, 1 to 60 characters | `Mouse Path Demo` |
| `style` | `slow`, `careful`, `normal`, `fast`, `gamer` | normal speed |
| `persona` | a number | none |
| `seed` | whole number from 0 to 2147483647; also picks the starting pointer spot | `37` |

The session always has 6 steps: move to input, click input, type text, move to preview, scroll & read, move & click submit. The starting pointer spot depends on the seed (same seed = same start). For seed 37 it is (210, 441); for seed 1 it is (181, 453).

```sh
curl -X POST api/session -H "Content-Type: application/json" -d '{"text": "Mouse Path Demo", "seed": 37}'
```

Real answer (shortened: first 2 of 570 events shown; all 6 steps shown):

```json
{
  "steps": [
    {"id": "move_input", "label": "Move to input", "start_ms": 0.0, "end_ms": 1140.0, "duration_ms": 1140.0, "n_events": 114},
    {"id": "click_input", "label": "Click input", "start_ms": 1360.0, "end_ms": 1602.0, "duration_ms": 242.0, "n_events": 9},
    {"id": "type_text", "label": "Type text", "start_ms": 1822.0, "end_ms": 5540.0, "duration_ms": 3718.0, "n_events": 36},
    {"id": "move_card", "label": "Move to preview", "start_ms": 5760.0, "end_ms": 10758.0, "duration_ms": 4998.0, "n_events": 306},
    {"id": "scroll_read", "label": "Scroll & read", "start_ms": 10978.0, "end_ms": 11415.0, "duration_ms": 437.0, "n_events": 6},
    {"id": "submit", "label": "Move & click submit", "start_ms": 11835.0, "end_ms": 13246.0, "duration_ms": 1411.0, "n_events": 99}
  ],
  "events": [
    {"t": 0.0, "type": "move", "x": 210, "y": 441, "step": "move_input"},
    {"t": 8.0, "type": "move", "x": 216, "y": 437, "step": "move_input"}
  ],
  "info": {"action": "session", "n_steps": 6, "n_events": 570, "backspaces": 0, "duration_ms": 13246.0, "seed": 37, "start_x": 210, "start_y": 441}
}
```

Each event has a `step` name that matches a step `id`.

#### Answers and limits

| Code | Meaning | Example answer |
|---|---|---|
| `200` | OK | the JSON answers above |
| `400` | bad option or bad JSON | `{"error": "unknown option: foo"}`, `{"error": "style must be one of slow, careful, normal, fast, gamer"}`, `{"error": "text can be at most 120 characters"}` |
| `404` | address is not open | `{"error": "not found"}` |
| `405` | wrong method for this address (for example `GET api/score`) | `{"error": "method not allowed"}` |
| `413` | request body bigger than 64 KB | `{"error": "request body too large (limit 64 KB)"}` |
| `429` | too many calls from one visitor | `{"error": "too many requests, please slow down", "retry_after_s": 1}` |

Limits:
- Each visitor can make up to **120 calls per minute**, with short bursts of up to **60 calls** at once. More gets `429` "too many requests".
- A request body can be at most **64 KB**.
- Text can be at most **120 characters** for `api/type` and **60 characters** for `api/session`.
- Scrolling: **1 to 20** ticks per burst, **1 to 4** bursts.
- Any other address answers "not found".

The live demo is for testing by a few people. It may be restarted from time to time.


## Touch, pen, accessibility API & idle drift

The live demo server also exposes calibrated touch, stylus pen, accessibility profile, and gentle idle-drift controls over HTTP and MCP:

- `POST /api/touch` and `POST /api/pen` (`tap`, `long_press`, `swipe`, `pinch`, `flick_scroll`) with contact size, pressure, and stylus tilt curves.
- `POST /api/accessibility` (`mild_tremor`, `strong_tremor`, `slow_pointer`, `high_correction`, `keyboard_only`) and the optional `accessibility` parameter on `POST /api/generate`.
- Opt-in `idle_drift: true` on `POST /api/journey` (and MCP `generate_journey` / `generate_session`) for smooth resting cursor drift during pauses between actions.
- `POST /mcp` now includes `generate_touch`, `generate_pen`, and `generate_accessibility` tools alongside the core pointer, typing, scroll, journey, and session tools.
- Browser helpers across Python, JavaScript, Rust, and Go include `scroll_page`, inner-button `pick_box_point`, live element & drag `reaim`, auto DPR (`dpr="auto"`), typed-field `verify`, and `humanize`.

```bash
curl -s -X POST https://mouse-path-api.onrender.com/api/pen \
  -H "Content-Type: application/json" \
  -d '{"gesture":"swipe","start":[140,360],"end":[740,180],"seed":12}'

curl -s -X POST https://mouse-path-api.onrender.com/api/accessibility \
  -H "Content-Type: application/json" \
  -d '{"profile":"mild_tremor","start":[120,260],"end":[760,260],"seed":7}'
```

## License

Copyright (c) 2026 Desi Bavo. **All Rights Reserved — Commercial / Proprietary License** (see [LICENSE](LICENSE)). This public repository and live demo are for evaluation only; commercial or production use requires a written license from Desi Bavo (`desibavo@gmail.com`).
