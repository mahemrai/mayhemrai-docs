# Hold My Beer

> One pint, one tipsy walk home. Apologise to the lampposts.

**Live:** https://mayhemr.ai/hold-my-beer/ (since 8 Nov 2026)

## What it is
A bloke leaves The Feedback Arms with a full pint and tries to walk home without spilling it. He sways on his own,
and you keep him on the pavement. When he reaches his door you find out how much pint survived. If it's empty, you
get a spill line instead, usually with a music nod or a joke.

## How it came about
**Take one, with Grok.** Hold My Beer started as a Grok game: carry two pints across a pub to your mate's table.
Any graze or bump spilled both pints and ended the run. It wasn't turning out well, so it came to Claude for a
brainstorm.

**Take two, the pub.** We kept the idea and went bigger: simple RPG-style graphics, a relatable bloke in a beanie
and flannel, a start at the bar, and a pub room generated randomly every round. The plan was to build it in
stages. It turned out to be more than a small site needs, and the build kept stalling. In the end the verdict was
"I think this project is too big". The old version was deleted, and a rule came out of it: if a project seems too
big, say so up front.

**Take three, the walk home.** Back to basics: "maybe just a pint of beer that you have to take home without
spilling too much". From there it came together quickly, one question at a time:
- Pixel art, and just a tipsy bloke walking home with a pint in his hand.
- Make it night time.
- Add people, plus cats and dogs as background characters for some vibe on the night.
- Scenery only, nothing to collide with.
- The wobble doesn't have to be accurate or realistic, as long as it looks funny.

That version was planned, built in one go, and got the review "this absolutely golden, claude".

## How it works
- **Controls:** up/down or W/S. With a mouse or finger, hold the pointer above or below him and he steers towards it.
- **The wobble:** a lazy sway (two sine waves) plus random lurches. Both get stronger the closer he gets to home.
- **Spilling:** lurching about too fast sloshes beer out. Hitting a lamppost, bin, cone, wall or kerb spills a
  bigger splash, with a heckle from whatever he hit ("lamppost remains champ", "kerb your enthusiasm").
- **Ending:** reach the door with beer left and you get your score as a percentage. The best score is saved.
  Run out of beer first and you get the spill screen.
- **Scenery:** cats in windows, a dog at a bin, a couple on a doorstep and someone at a bus stop. You can't bump into
  any of them, but they comment on him as he passes.

## Under the hood
- **One HTML file, one canvas, no libraries.** Everything is drawn at 240×150 on an offscreen canvas, then scaled
  up with smoothing off so the pixels stay crisp.
- **Sprites are strings.** Each sprite is an array of text rows, where each character is a palette key
  (`'.3333.'` is the top of a bin). A small `spr()` function paints them. That kept the art editable in the code
  and meant no image files.
- **The world is made fresh every run.** `genWorld()` lays a row of houses between the pub and home, then spaces
  out lampposts, bins and cones (cones only after the first quarter), and drops in the scenery and their jokes.
  Every walk home is slightly different.
- **The loop:** `requestAnimationFrame` calls `update(dt)` then `draw()`, with `dt` capped at 50 ms so a
  background tab doesn't teleport him.
- **Physics, sort of:** each frame adds the sway plus your steering (×170) to his vertical speed, then damps it
  (`exp(-2.8·dt)`). Above a speed of 28, beer drains in proportion to how fast he's going.
- **Beer goggles:** your inputs go into a short queue, and he acts on the input from 0.15 s ago (0.1 s for
  fingers). A dead zone means he only steers when the pointer is well off him.
- **Phones:** a "turn your phone sideways" screen pauses the game when the phone is upright. On Android, a tap goes
  fullscreen and locks landscape (iPhones can't). Desktop scales by whole numbers, while phones use every pixel of
  height.
- **Storage:** the best score lives in `localStorage` under `hold-my-beer-best`.

## Decisions
| Decision | Why | What else was tried |
|---|---|---|
| One street, one pint | It has to be buildable in one go | Grok's pub version; then a randomly generated pub room in RPG style, built in stages, dropped as too big |
| Cartoon wobble, not realistic | It only has to look funny | n/a |
| Reaction lag ("beer goggles") on every control | Mouse players could park the cursor and walk home perfectly | First just a bigger dead zone for the mouse, then lag for the mouse only, then for all controls |
| Gentler lag and dead zone for fingers | Too hard when tried on a real phone | Same values as the mouse |
| People and animals are scenery only | More jokes without more collision rules | Collisions with everything (out of scope) |
| Sprites as text in the code | One file, easy to tweak, no assets to load | n/a |
| Pixel art at night (navy, amber streetlights) | The owner's call: a night-time walk home, with cats and dogs for vibe | Simple RPG-style graphics (the pub version) |

## Lessons
- **Smaller is better.** The pub version stalled. The walk home was built in one go. If it can't be described
  in a sentence, it's probably too big for this site.
- **Tuning is the game.** The wobble went from too hard, to too easy, to "slightly harder" twice before landing on
  "absolutely golden". The final numbers are frozen in the plan so nobody "improves" them.
- **Players find the shortcut.** Parking the mouse beat the wobble completely. The fix was making him react late,
  not making the wobble stronger.
- **Try it on a phone early.** Thumbs are clumsier than cursors, and that only showed up on a real device on launch
  day.
- **Small stage bugs show.** The pub sign ran off the edge of the screen until the last pass before release.
- **"Not meant to be perfect"** is a fine place to stop.

---
*feat. Grok & Claude*: Grok on the first take, Claude on the walk home.
