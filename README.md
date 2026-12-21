![Mouse Path](media/01-banner.gif)

# Mouse Path — Live Demo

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
| Styles | Slow, Careful, Normal, Fast, Gamer |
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
| Seeds & batch variety | Same seed repeats identically; different seeds spread naturally |
| 5-tab live tester & API | Test paths, scoring, typing, scrolling, and full sessions live |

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

Pick a style: **Slow**, **Careful**, **Normal**, **Fast** or **Gamer**.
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

## Seeds

A seed is a number that controls the result.
The **same seed** with the same settings always gives the **exact same path**.
**Different seeds** give different, natural paths.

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

## What you can test

The file [index.html](index.html) is the interactive web demo. It has five live tabs:

**1. Generate Path**
1. Tap or click a start point, then an end point. Or just press **Generate Path**.
2. Watch the path play with a moving pointer. The high-contrast trail color shows speed.
3. Change **Action** (move, click, double click, right click, drag, hover), **Style** (slow, careful, normal, fast, gamer), **Persona** (1 to 8) and **Seed**.
4. Press **Replay** to watch again, or **New Seed** for a new path.

**2. Draw & Score**
1. Switch to **Draw & Score**.
2. Draw a path with your mouse or finger in one stroke.
3. Press **Score Path** to see your live score and label.

**3. Typing**
1. Switch to **Typing** and enter any text up to 120 characters.
2. Pick speed (slow, normal, fast), typos (on or off), and a seed.
3. Watch character-by-character typing with key-gap rhythm bars and live typo fixes.

**4. Scrolling**
1. Switch to **Scrolling** and pick direction (down or up), amount per burst, number of bursts, and reading pause length.
2. Watch the preview article scroll in bursts with a live reading-pause countdown.

**5. Full Session**
1. Switch to **Full Session**, pick text, style, persona, and seed.
2. Watch a complete 6-step workflow play live: move to input, click, type, move to preview, scroll & read, and click submit.

**Raw JSON** works on all five tabs and shows the real request and the real answer from the demo service next to every visual.

### Demo API

Only these calls are open:

| Call | What it does |
|---|---|
| `GET api/health` | says if the service is up |
| `GET` or `POST api/generate` | makes a path; actions: `move`, `click`, `double`, `right_click`, `drag`, `hover` |
| `POST api/score` | scores a path |
| `POST api/type` | generates realistic typing timing for text up to 120 characters |
| `POST api/scroll` | generates multi-burst wheel scrolling with reading pauses |
| `POST api/session` | generates a complete 6-step form session (move, click, type, scroll, submit) |

Make a path:

```sh
curl -X POST api/generate -H "Content-Type: application/json" -d '{"action": "move", "sx": 100, "sy": 100, "ex": 700, "ey": 400, "seed": 37}'
```

Score a path:

```sh
curl -X POST api/score -H "Content-Type: application/json" -d '{"points": [[100, 100], [250, 190], [420, 260], [560, 330], [700, 400]], "times": [0, 120, 260, 410, 600]}'
```

Generate typing timing:

```sh
curl -X POST api/type -H "Content-Type: application/json" -d '{"text": "Hello world", "wpm": 68, "typos": true, "seed": 37}'
```

Limits: each visitor can make about 30 calls per minute. More gets "too many requests".
A request can be at most 64 KB. Any other address answers "not found".

The live demo is for testing by a few people. It may be restarted from time to time.
