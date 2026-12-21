![Mouse Path](media/01-banner.gif)

# Mouse Path — Live Demo

Mouse Path makes pointer moves that look like a real person made them.

- The path is **curved**, not a straight line.
- The speed **changes**: slow at the start, faster in the middle, slow again near the end.
- Near the end there can be a **small correction**, like a real hand.
- It can also **click, drag, scroll and type** with natural timing.
- It can **score** any path and say how close it is to a real person's move.

Every picture below is real output from Mouse Path.

## All features

| Feature | What it does |
|---|---|
| Pointer curves | Curved paths between two points, with a natural shape |
| Speed profiles | Speed goes up and down like a real hand, shown by color (blue = slow, red = fast) |
| Actions | Move, click, double-click, right-click, drag & drop, hover |
| Styles | Slow, Careful, Normal, Fast, Gamer |
| Personas | 8 personas; each one moves in its own steady way |
| Overshoot & micro-corrections | Goes a little past a small target, then corrects onto it |
| Distance scaling | Short, medium and long moves each get a natural time |
| Scrolling | Wheel bursts of different lengths, with reading pauses |
| Typing rhythm | Key timing changes, with pauses between words |
| Multi-step sessions | Move, click, type, scroll and click again as one steady person |
| Realism scoring | A score from 0 to 100% and a label: human-like, unclear or machine-like |
| Seeds | The same seed always gives the same path |
| Live tester & API | Try paths and scores in the web demo, or call the demo API |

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

## What you can test

The file [index.html](index.html) is the interactive web demo. It has three parts.

**Generate Path**
1. Tap or click a start point, then an end point. Or just press **Generate Path**.
2. Watch the path play with a moving pointer. The trail color shows speed.
3. Change **Action** (move, click, double click, drag), **Style** (slow, careful, normal, fast, gamer), **Persona** (1 to 8) and **Seed**.
4. Press **Replay** to watch again, or **New Seed** for a new path.

**Draw & Score**
1. Switch to **Draw & Score**.
2. Draw a path with your mouse or finger in one stroke.
3. Press **Score Path** to see your score.

**Raw JSON** shows the real request and the real answer from the demo service, next to the picture.

The stats show the number of points, the time in ms, the distance in px, the realism score and a label.

### Demo API

Only these calls are open:

| Call | What it does |
|---|---|
| `GET api/health` | says if the service is up |
| `GET` or `POST api/generate` | makes a path; options: `action`, `sx`, `sy`, `ex`, `ey`, `seed`, `style`, `persona` |
| `POST api/score` | scores a path |

Make a path:

```sh
curl -X POST api/generate -H "Content-Type: application/json"   -d '{"action": "move", "sx": 100, "sy": 100, "ex": 700, "ey": 400, "seed": 37}'
```

The answer is a list of events. Each event has a time `t` in ms and a position `x`, `y`:

```json
{"events": [{"t": 0, "type": "move", "x": 100, "y": 100}, {"t": 8, "type": "move", "x": 103, "y": 101}], "info": {"action": "move", "n_moves": 52, "duration_ms": 630}}
```

Score a path:

```sh
curl -X POST api/score -H "Content-Type: application/json"   -d '{"points": [[100, 100], [250, 190], [420, 260], [560, 330], [700, 400]], "times": [0, 120, 260, 410, 600]}'
```

The answer has a `score` from 0 to 1 and a `label`.

Limits: each visitor can make about 30 calls per minute. More gets "too many requests".
A request can be at most 64 KB. Any other address answers "not found".

The live demo is for testing by a few people. It may be restarted from time to time.
