# Tic Tac No

> Tic-tac-toe against a computer that cheats and gloats. You will not win.

**Live:** https://mayhemr.ai/tic-tac-no/ (since 16 Nov 2026)

## What it is
Noughts and crosses against a computer that cheats openly and trash-talks you the whole time. You can't win, and
the title screen tells you so up front. The only score is how many insults you can take before it gets bored of
you.

## How it came about
**The brief came first.** The owner and Grok wrote it together: an AI that cheats in ever more obvious ways, insults
tied to each cheat, a player who can call out the cheating and get gaslit, little "almost" moments that get stolen
straight away, and a high score for "how many insults you absorbed before the AI got bored". It arrived as a pasted
brief, which made it the most finished idea on the site before any code existed.

**Feasibility, then looks.** The first question was how much work it would be. The answer was one file in one go,
with the writing about half the job. Then came the style. The brief said "pixel or simple", and the owner asked
for something minimalist, flat and modern instead. Claude mocked up options, and the owner picked B (flat tiles,
no grid lines) but with the text and the button from A.

**Plan, review, build.** The plan was pushed for a quick review before anything was built. When it was built, the
verdict was "hahahahahaha that is amazing". It sat committed for a week and went live on 16 Nov. On 4 Dec its own
orange and lighter background were swapped for the site's grey and red so it matches the rest of the tracklist.

## How it works
- **You're X and always go first.** You place marks as normal. The computer answers with a fair move or a cheat.
- **You never get three in a row.** If your move would finish a line, it steals that square with an "almost" line
  ("You almost had something there. *Almost.*").
- **The cheats escalate.** In games 1-2 it claims the square you just took, sneaks in an extra move, or plays two
  marks at once. From game 3 it can overwrite one of your marks or spin the whole board a quarter turn. From game 6
  it invents rules it already meets ("Corners count now") or fills the board and calls it a draw that it wins.
- **"That's cheating!"** is a button that always gets a gaslighting reply ("That's not cheating. *That's tempo.*").
- **It gets bored.** After about 10 games it ends the session with a final dig. Calling it out makes it bored
  sooner.
- **Score:** insults absorbed. Your best is saved in the browser.

## Under the hood
- **One HTML file, plain DOM, no libraries.** The board is nine buttons. Each tile flips colour with a CSS
  animation, so every cheat is visible.
- **The "AI" is a script, not an AI.** A real chatbot would need a server, an API key and running costs. Instead
  it plays roughly normal tic-tac-toe (win if it can, block half the time, otherwise prefer corners) and rolls for
  a cheat each turn.
- **The cheat chance climbs:** `min(0.85, 0.2 + 0.12·(game−1) + 0.07·turns)`. That's 20% on its first move of game
  1, and close to certain by the late games. Which cheats are on the menu also grows with the game number.
- **Turns are `async` functions with short waits**, so a cheat plays out in steps (place, pause, steal) rather
  than all at once. People who prefer reduced motion get half-length waits.
- **Insults come in banks**, one per situation (claim, sneak, rotate, gaslight, bored and so on), about 70 lines
  in all. Each bank is shuffled so a line rarely repeats in a session. Words between asterisks show up in the
  accent colour.
- **Boredom is a hidden patience meter.** It starts at 100. Every finished game costs 10 and every "That's
  cheating!" costs 3. At zero, the session ends.
- **Storage:** the best score lives in `localStorage` under `tic-tac-no-best`.
- **Phones:** it works upright, with no "turn sideways" prompt, and the tiles are big enough to tap.

## Decisions
| Decision | Why | What else was tried |
|---|---|---|
| Scripted cheats, no real AI | No server, no key, no running costs; the jokes land better when written | A real chatbot (ruled out early) |
| Score is insults absorbed | The AI always quits around game 10, so a losing streak would be the same for everyone | "Losses in a row" (first draft) |
| Boredom also drops when you call it out | So spamming the button doesn't farm points | n/a |
| Every cheat is animated | You have to see it cheat for the joke to work | n/a |
| Flat tiles, no grid lines (option B, with A's text and button) | Minimalist, flat and modern | Pixel art (from the brief); mockup option A |
| Site grey and red instead of its own orange | Match the rest of the tracklist | The original lighter background and orange (until 4 Dec) |
| Upright on phones | A 3×3 board fits a portrait screen | n/a |

## Lessons
- **A good brief saves a lot of time.** The cheats, the tone and the ending were settled before the first line of
  code, so it was built in one go.
- **The writing is the game.** The logic is small. Most of the effort went into about 70 lines of smug,
  music-flavoured insults ("Flipped the record. *Side B.*").
- **Check whether a score is actually a score.** "Losses in a row" sounded fine until it turned out everyone would
  get the same number.
- **Give each game its own look, then bring it into line.** Orange worked on its own, but next to the other games
  it stood out, so it was matched to the site later.

---
*feat. Grok & Claude*: the brief by the owner and Grok, the build by Claude.
