# Space Drift

> Dodge asteroids through a neon-glow starfield. A short set.

**Live:** https://mayhemr.ai/space-drift/ (since 5 Nov 2026)

## What it is
A little ship flies up through an asteroid field that keeps getting faster and busier. You dodge until you don't.
Your score is how far you got, in kilometres. Everything glows, like it's 2012 and bloom has just been discovered.

## How it came about
**The first game on the site.** The site went up on 5 Nov, and the very next ask was "lets make a game as our first
project. i am thinking of something space related."

**A brief in one message.** The owner wrote it as: "a space craft flying through the space dodging asteroids.
controls with arrows to dodge them. high score simply based on distance travelled. i am also thinking of bloom
effect that was popular during 2010s."

**Plan, then cut.** The owner asked for a plan before building. Then the cuts: no sound, no power-ups, no
shooting, no leaderboard. "lets keep it simple." It got its name at the same time. It was built in one go, and
the reaction was "that is sweet... :D".

**Phones, the same evening.** Later that night came "lets make space drift playable on mobile too". Touch
controls went in, and it was deployed with everything else.

## How it works
- **Steering:** arrow keys move the ship in all four directions. On a phone, drag anywhere on the screen and the
  ship follows your finger's movement, so your thumb never covers it.
- **Speed:** starts gentle and ramps up over about half a minute, until the stars stretch into streaks.
- **Asteroids:** lumpy neon outlines in pink, orange, yellow and purple, in random sizes, each falling at a
  slightly different speed. They come thicker and faster the longer you last.
- **One hit and you're out.** The ship explodes in a burst of sparks and the screen shakes.
- **Score:** distance in km. Your best is saved.
- **Pause:** P on a keyboard, a two-finger tap on a phone. It also pauses by itself if you switch tabs.

## Under the hood
- **One HTML file, one canvas, no libraries.** Everything is drawn with the 2D canvas API.
- **Bloom, the hand-rolled way.** After each frame is drawn, it's copied into four smaller canvases, each half the
  size of the last. Scaling them back up blurs them, and adding them on top of the frame in `lighter` mode gives
  the glow. No shaders, no WebGL. The title and score are drawn before the bloom pass, so they glow too.
- **Asteroids are random polygons.** Each one is 8-12 points around a circle, each pushed in or out a bit, so no two
  look the same. Collision is a simple circle check, set slightly smaller than the rock so near misses feel fair.
- **Parallax stars.** Three layers of stars move at different speeds and stretch into lines as speed rises. That
  sells the sense of speed for almost no cost.
- **Difficulty is two numbers that change over time:** the target speed (`280 × (1 + t/35)`, capped at 1150) and
  the gap between asteroids (shrinking from 0.7 s towards 0.16 s). Wider screens get more asteroids, so a phone
  isn't harder than a monitor.
- **The ship drifts.** Keys push it with acceleration and drag, rather than moving it a fixed step, which gives it
  the floaty "drift" in the name. On touch, it eases towards where your drag points (moving 1.4× as far as your
  finger).
- **The loop:** `requestAnimationFrame` with `dt` capped at 50 ms, so it doesn't jump after a hiccup.
- **Storage:** the best distance lives in `localStorage` under `spacedrift.best`.

## Decisions
| Decision | Why | What else was tried |
|---|---|---|
| Dodge only: no shooting, power-ups, sound or leaderboard | Keep it simple and buildable in one go | All four were offered and turned down |
| Score is distance | Simple, and it goes up as long as you're alive | n/a |
| Bloom done with downscaled canvases | Gets the 2010s glow with plain canvas, no WebGL | n/a |
| Relative drag on phones | Your thumb never hides the ship | n/a |
| More asteroids on wider screens | Fair across phones and big monitors | n/a |
| Auto-pause on tab switch | So a run isn't lost to a notification | n/a |

## Lessons
- **Starting small works.** The first game on the site set the pattern for the rest: one sentence of idea, a plan,
  a round of cuts, then a build in one go.
- **A big visual effect doesn't need a big tool.** The bloom is about 20 lines.
- **Think about phones from the start.** Touch controls were added a few hours after launch. It was quick, but it
  also meant reworking the text sizes so they fit narrow screens.

---
*feat. Claude*
