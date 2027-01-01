<h1 align="center">Mouse Path</h1>

<p align="center">
  <b>Mouse moves, clicks, typing and touch that look like a real person made them.</b><br>
  Built from real recordings. Python, JavaScript, Rust and Go.
</p>

<p align="center">
  <a href="https://desibavo.github.io/mouse-path-demo/"><b>Open the live demo</b></a> &nbsp;&middot;&nbsp;
  <a href="#test-results">Test results</a> &nbsp;&middot;&nbsp;
  <a href="#try-the-api">Try the API</a>
</p>

<p align="center">
  <img src="media/hero.gif" alt="Five lines of code on the left; on the right a pointer clicks a field, types a name, drags a slider and clicks Send" width="820">
</p>

This is the public demo. The engine itself is in a private repository. Every picture here is real output, played in real
time.

## The mouse

**A plain line, and Mouse Path.** It speeds up, slows down and lands.

![Left a plain line at one speed, right a Mouse Path move that speeds up, slows down and lands](media/compare.gif)

**Next to other tools.** The same start and the same end, four calls each ([the numbers](#next-to-other-tools)):

![Eight ways to move a pointer, four calls each: a jump, ruler lines, formula curves, recorded paths, and Mouse Path](media/tools.gif)

| | |
|:-:|:-:|
| ![From the middle to twenty places, every path another one](media/directions.gif) | ![Eight calls without a seed: eight paths; with a seed: the same path again](media/always-new.gif) |
| **Any direction, any distance** | **No seed: always new. A seed: the same again** |
| ![A move runs past the target and comes back, with a lens on the target](media/overshoot.gif) | ![The same distance to a target of 150, 40 and 10 px](media/target-size.gif) |
| **Past the target, and back** | **A small target takes longer** |
| ![The same move slow, normal, fast, as a gamer and on a trackpad](media/styles.gif) | ![Six people make the same move](media/people.gif) |
| **Slow, fast, gamer, trackpad** | **One steady person, or always another** |
| ![A click, a double click and a right click with their real times](media/clicks.gif) | ![Click, drag and scroll](media/actions.gif) |
| **Click, double click, right click** | **Click, drag, scroll** |
| ![Five stops on one clock with a click on each](media/journey.gif) | ![The pointer wanders over a page](media/reading.gif) |
| **Many stops on one clock** | **A hand that wanders while you read** |
| ![The page scrolls and the pointer still lands on the button](media/page-scroll.gif) | ![One move from a mouse with 60, 125, 500 and 1000 reports a second](media/mouse-rates.gif) |
| **The page scrolls, and it still lands** | **An office mouse or a gaming mouse** |

**It stays on the screen.** Near an edge it takes another recorded move that fits; nothing is bent or cut.

![Without a screen size some moves run past the edge; with a screen size every move stays on it](media/screen.gif)

**Every path is new.** From one path to a million, all between the same two points:

![1, 10, 100 and so on up to 1,000,000 different paths](media/million.gif)

## Keys, fingers and a pen

| | |
|:-:|:-:|
| ![Typing with real key times and a typo that gets fixed](media/typing.gif) | ![A swipe, a tap and a pinch on a phone, and a pen stroke with pressure](media/touch.gif) |
| **Typing, with typos that get fixed** | **Touch and pen** |

**A hand that shakes,** to test your page for everyone:

![A steady hand, a mild tremor and a strong tremor](media/shake.gif)

## Test results

### Next to other tools

Every tool got the same 6,000 starts and ends. A checker sees moves of real people and of the tool, and has to say which
are real: 50 of 100 is a guess, 100 means the tool is found every time.

![How often a trained checker finds each tool: Mouse Path 70 of 100, another real person 71, the other tools 100](media/tools.png)

| Tool | Found by the checker | Ruler lines | Different paths in 1,000 calls |
|---|---:|---:|---:|
| Selenium | 100 of 100 | 100 of 100 | 1 |
| Playwright | 100 of 100 | 100 of 100 | 1 |
| Puppeteer | 100 of 100 | 100 of 100 | 1 |
| PyAutoGUI | 100 of 100 | 100 of 100 | 1 |
| Bezier curve | 100 of 100 | 0 of 100 | 1,000 |
| WindMouse | 100 of 100 | 1 of 100 | 1,000 |
| ghost-cursor | 100 of 100 | 0 of 100 | 1,000 |
| Cursory | 100 of 100 | 0 of 100 | 1,000 |
| **Mouse Path** | **70 of 100** | **0 of 100** | **1,000** |
| *Another real person* | 71 of 100 | 2 of 100 | |

Selenium, Playwright, Puppeteer and PyAutoGUI are made to control a page or a PC, not to look like a person. Mouse Path
works on top of them.

### Next to real people

A trained checker sees moves of real people and ours, and has to say which ones are real. 0.50 means it cannot tell, 1.00 means it is
always right. The goal is the green dot: another real person. Paths from a formula are found every time.

![Scores of Mouse Path, of another real person and of formula paths](media/scores.png)

| | Calls | Different | Off the screen | Lines or curves of a formula |
|---|---:|---:|---:|---:|
| Move in a web page | 4,000,000 | 4,000,000 | 0 | 0 |
| Move anywhere on a desktop screen | 4,000,000 | 4,000,000 | 0 | 0 |
| Finger swipe | 4,000,000 | 4,000,000 | 0 | 0 |
| Pen stroke | 4,000,000 | 4,000,000 | 0 | 0 |
| **All** | **16,000,000** | **16,000,000** | **0** | **0** |

![Speed, time, bow, way and landing of real people and of Mouse Path](media/like-people.png)

The people in the tests are not in the engine. All tools were open ones and ran on one PC; no closed checking service and
no live website was used.

## Try the demo

Open **[the page](https://desibavo.github.io/mouse-path-demo/)** and pick a tab:

| Tab | What you can do |
|---|---|
| Move | press the button for a new path; click two points to choose the start and the target |
| Fill a form | move, click, type, scroll and send, all in one run |
| Many stops | one way through many points, with rests and clicks |
| Type | your own text with real key times |
| Scroll | the wheel, with pauses to read |
| Touch, pen | taps, swipes, pinches and pen strokes |
| Draw yours | draw a line and see how human it looks |
| Developers | call the server by hand |

Every press asks the live server for a new one. Tick **Same one each time** to keep the one you see. The free server sleeps when nobody uses it: the first answer can take a
minute, and until then the page shows saved real runs.

## Try the API

The server is the Rust version in a small Docker image (26.9 MB). It allows 60 requests a minute.

```sh
curl "https://mouse-path-api.onrender.com/api/generate?sx=100&sy=100&ex=800&ey=400&action=click&screen=900x520"
```

```json
{"events": [{"t": 0.0, "type": "move", "x": 100.0, "y": 100.0}, "...", {"t": 980.0, "type": "up", "x": 800.0, "y": 400.0, "button": "left"}]}
```

| Address | What it makes |
|---|---|
| `GET api/generate` | a move, click, double click, drag, hover or scroll |
| `POST api/type` | key times for a text |
| `POST api/session` | a whole form: move, click, type, scroll, send |
| `POST api/journey` | one path through many points |
| `POST api/touch`, `POST api/pen` | a tap, long press, swipe, pinch or flick |
| `POST api/accessibility` | a move with a tremor or a slow hand |
| `POST api/score` | how human a movement looks, from 0 to 1 |
| `POST mcp` | the same tools over MCP |

Leave out `seed` and every answer is new. With a seed you get the same answer again. `t` is the time in ms from the start.

## License

Copyright (c) 2026 Desi Bavo. All rights reserved ([LICENSE](LICENSE)). This page is for looking and trying; commercial
use needs a license: desibavo@gmail.com.
