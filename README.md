![Mouse Path](media/01-banner.gif)

# Mouse Path — Live Demo

Open the live demo: [https://desibavo.github.io/mouse-path-demo/](https://desibavo.github.io/mouse-path-demo/)

> **Please note: this repository is only the public live demo.** It is a small part of Mouse Path that you can try in the browser.
>
> **The full Mouse Path repository is private** and has many more features:
> - native libraries in **4 languages: Python, JavaScript/TypeScript, Rust and Go**
> - a **command line (CLI)**, an **HTTP API server** and **Docker** images
> - the full set of features made from real recordings: **laptop trackpad** (`style="trackpad"`), **125 / 500 / 1000 Hz mouse polling clocks** (`poll_hz`), **phone touch** (`tap`, `long_press`, `swipe`, `flick_scroll`), **tablet pen with pressure and tilt**, **accessibility and tremor profiles**, **Playwright helpers** (`humanize(page)` including `page.locator(...).click()`, and `wait_and_wander(..., until=...)`), **continuous multi-point cursor chaining (`journey`) with compact `index,code,timestamp_ms,x,y;` stream export (`format_event_stream`)**, **2-step drag**, **persona files**, and **the same seeds giving the same result in every language**
>
> The pictures in the section "More in the full Mouse Path" below come from the full private Mouse Path. The live demo page and its API here offer the features listed under "What you can test".

Mouse Path makes pointer moves that look like a real person made them.

- The path is **curved**, not a straight line.
- The speed **changes**: slow at the start, faster in the middle, slow again near the end.
- Near the end there can be a **small correction**, like a real hand.
- It can also **click, drag, hover, scroll and type** with natural timing.
- It can **score** any path and say how close it is to a real person's move.

Every picture below is real output from Mouse Path.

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
| 6-tab live tester & API | Test paths, scoring, typing, scrolling, full sessions, and multi-point journeys with the 60 Hz event stream |
| Full Mouse Path only (private) | Laptop trackpad, 125 / 500 / 1000 Hz polling, phone touch, tablet pen, accessibility and tremor profiles, 2-step drag, persona files, libraries in Python, JS, Rust and Go, CLI, HTTP API server, Docker |

## Straight line vs Mouse Path

A straight line moves at one even speed. A real hand does not.
Mouse Path makes a curved path that speeds up and then slows down.

![Straight line compared with Mouse Path](media/02-compare.gif)

## Pointer actions

Mouse Path can do the common pointer actions:
**Move**, **Click**, **Double-Click**, **Right-Click**, **Drag & Drop** and **Hover**.
Each action has its own natural timing, like the gap between two clicks.

![Pointer actions](media/03-actions.gif)

## Speed styles

Pick a style: **Slow**, **Careful**, **Normal**, **Fast** or **Gamer**. The full Mouse Path also has **Trackpad**.
Slow and Careful take more time. Fast and Gamer are quicker.
Every style still keeps a natural speed pattern.

![Speed styles](media/04-styles.gif)

## Personas

A persona is one steady "person".
Give the same persona number and the moves keep that person's own speed, curve and timing.
Here six personas go from the same start to the same target, each in its own way.

![Personas](media/05-personas.gif)

## Overshoot and micro-correction

When people aim at a small button, they often go a little past it.
Then they make a small correction back onto the button.
Mouse Path does the same.

![Overshoot and micro-correction](media/06-overshoot.gif)

## Distance scaling

A short move is quick. A long move across the screen takes more time.
Mouse Path changes the time and the shape with the distance, like real people do.

![Distance scaling](media/07-distances.gif)

## Scrolling

People scroll in bursts, then stop to read.
Mouse Path makes wheel steps in bursts of different lengths, with reading pauses in between.

![Natural scrolling](media/08-scrolling.gif)

## Typing rhythm

People do not press keys at a fixed speed.
The time between keys changes, and there are longer pauses between words.
Sometimes a typo is made and fixed.

![Typing rhythm](media/09-typing.gif)

## Full session

A session joins many steps into one flow, done by one steady person:
move to the input, click it, type, scroll, move to Submit, and click Submit.

![Full session](media/10-session.gif)

## Realism scoring

Any path can be scored.
The score goes from 0 to 100%: higher means more like a real person.
A Mouse Path scores about **100% (human-like)**.
A straight line or a jittery line scores close to **0% (machine-like)**.

![Realism scoring](media/11-scoring.gif)

## Real human vs Mouse Path (3,000 cases)

Mouse Path was compared with real human moves and with a plain straight line.
Each case used the same start and end for all three: a real human move, a Mouse Path move, and a straight line.
The score goes from 0.00 (machine-like) to 1.00 (human-like). 1,000 cases for each source:

![Real human vs Mouse Path vs Straight line](media/19-real-vs-mouse-path.gif)

| Source (1,000 cases each) | Real human | Mouse Path | Straight line | Gap (real minus Mouse Path) | Closeness, real vs Mouse Path (ROC-AUC) |
|---|---:|---:|---:|---:|---:|
| Desktop | 0.875 | 0.865 | 0.202 | +0.010 | 0.511 |
| Web pages | 0.919 | 0.928 | 0.168 | -0.009 | 0.508 |
| Search pages | 0.870 | 0.938 | 0.192 | -0.068 | 0.418 |

- The numbers are mean scores. Mouse Path scores almost the same as real human moves, and far above the straight line.
- A closeness (ROC-AUC) of 0.50 means real human moves and Mouse Path can barely be told apart. Real vs straight line: 0.976 (desktop) and 0.997 (web pages), so a straight line is easily spotted.
- Gap by distance (desktop): +0.010 (20-99 px), +0.017 (100-299 px), +0.009 (300-699 px), -0.020 (700-1500 px).

## Seeds

A seed is a number that controls the result.
The **same seed** with the same settings always gives the **exact same path**.
**Different seeds** give different, natural paths.

On the demo page, every run picks a **fresh random seed** by default, so you see a new path each time.
Tick **Lock Seed** to repeat the exact same seed.

![Seeds](media/12-seeds.gif)

## Hover drift and micro-tremor

A real hand resting on a button never freezes to a single pixel.
Mouse Path creates subtle organic drift inside the target area while hovering.

![Hover drift and micro-tremor](media/13-hover-drift.gif)

## Drag and drop selection

A drag is more than a line: it starts with a press-and-hold dwell, follows a curved arc, slows near the drop zone, and releases cleanly.

![Drag and drop selection](media/14-drag-select.gif)

## Multi-target sequence

Moving across several buttons on a screen creates varied arc heights, distances, and natural pauses between each click.

![Multi-target sequence](media/15-multi-target.gif)

## Speed and acceleration heatmap

Real pointer motion forms a smooth bell-shaped speed curve — slow start, high peak in the middle, slow landing — instead of a flat robotic line.

![Speed and acceleration heatmap](media/16-speed-curve.gif)

## Click timing anatomy

Single-click, double-click, and right-click each have their own real millisecond timing across approach, press-hold dwell, and inter-click gap.

![Click timing anatomy](media/17-dwell-clicks.gif)

## Batch variety (20 unique runs)

Twenty real runs between the same start and target points fan out with natural organic spread — never repeating the exact same path twice.

![Batch variety across 20 runs](media/18-batch-variety.gif)

## More in the full Mouse Path

These pictures are real output of the full private Mouse Path, with fixed seeds.
The live demo page and API in this repository do not offer these options; they are shown here so you can see them.

### Laptop trackpad

`style="trackpad"` makes moves like a finger on a laptop trackpad: a little slower and straighter than the default mouse, with less overshoot.

![Default mouse vs laptop trackpad](media/20-trackpad.gif)

### Mouse polling rates: 125 Hz, 500 Hz and 1000 Hz

`poll_hz` reads the same move the way a mouse reports it: about every 8 ms at 125 Hz, every 2 ms at 500 Hz and every 1 ms at 1000 Hz.

![Polling rates 125 Hz, 500 Hz and 1000 Hz](media/21-polling.gif)

### Phone touch and tablet pen

Phone touch makes `swipe`, `tap` and `flick_scroll` gestures with timing from real phone recordings.
The tablet pen adds real pen pressure (shown by the stroke width) and tilt (shown by the dial).

![Phone touch and tablet pen](media/22-touch-pen.gif)

### Accessibility and tremor profiles

`accessibility` shows how a motor impairment can change pointing, for accessibility testing: mild tremor, strong tremor, slow pointer, and many corrections near the target.

![Accessibility and tremor profiles](media/23-accessibility.gif)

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
