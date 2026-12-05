# Hello World

> Throw horns, get roasted. It only gets more br00tal.

**Live:** https://mayhemr.ai/hello-world/ (since 5 Nov 2026)

## What it is
One button. Every press throws the horns 🤘 and earns you a roast. The roasts get harsher, the page shakes harder,
and the button loses patience with you. Keep going long enough and it stops saying hello.

## How it came about
**It started as a test page.** When the site was set up on 5 Nov, it came with a "Hello, Claude 👋" demo: an
orange button and a click counter, there to prove the deploy worked.

**Then it got some character.** The same evening, while the homepage was being redesigned, the owner asked to
turn it into "hello world" where "the more user clicks on it the funnier the insult becomes". Then: "add a bit of
sass to the roasts". The old `/hello-claude/` address redirects to the new page.

**Then it got loud.** Next came a hardcore twist: rename "click me" to "throw horns", and count clicks as horns.
Then "can we make it more br00tal?" Then a bug report: "it is showing the same roasts after 20+ clicks", so it
needed far more lines. Then a course correction: "the roasts are too niche to metal music. it needs to appeal to the
masses too… like its a weird child of something that appeals to the mass with an edge." All of that happened in
one evening.

**Credit:** feat. Claude & Grok. Grok helped write the roasts.

## How it works
- **The set:** the first 49 roasts come in a fixed order, building from "Weak horns. My nan throws harder ones.
  At bingo." to "That's it. You've been cancelled. By a button."
- **The encore:** after that, it deals from a shuffled pile of 162 more, with no repeats until the pile runs out.
  The heading switches to "Goodbye, world".
- **The button loses patience.** Its label changes as you go: Throw horns, Harder, Soft, LOUDER, That all you
  got?, Get off my stage, SECURITY!, Go home, Venue's shut, and at 150 horns, "Respect. Now leave."
- **The page fights back.** Every horn shakes the page a little harder. At 10 horns the heading turns red and
  every press flashes the background.
- **Count:** a horn counter under the button. No saved score.

## Under the hood
- **One HTML file, plain DOM, a few dozen lines of logic.** There's no canvas or libraries. It's a heading, a
  paragraph, a button and a counter.
- **The roasts are the bulk of the file.** There's an ordered list for the set, then the encore pile is built when
  the page loads from three sources: hand-written lines, plus two mix-and-match lists. People ("Your nan", "Your
  landlord"…) get paired with things only people do, and machines ("Your Wi-Fi", "Your inbox"…) with things only
  machines do. The code comments set the rule: every line must work for every name in its group ("No tell-all
  books, no moving to Norway" for machines). Duplicates are dropped.
- **Shuffle with no back-to-back repeats.** It uses a Fisher-Yates shuffle. If the first line of a new pile
  matches the last one shown, it gets moved.
- **The shake is a CSS variable.** Each press sets `--shake` to the horn count in pixels (capped at 14) and
  restarts a CSS animation, so the escalation needs about two lines of JavaScript.
- **Reduced motion:** turns off all the shaking and flashing.
- **Accessibility:** the roast line is an `aria-live` region, so screen readers announce each roast.

## Decisions
| Decision | Why | What else was tried |
|---|---|---|
| Turn the test page into a toy | A bare click counter had no character | "Hello, Claude" with a click counter |
| Horns instead of clicks | Fits the site's grunge/hardcore streak | "Click me" |
| A fixed set, then a shuffled encore | The set controls the build-up; the encore keeps it from repeating | A short list that looped after about 20 clicks |
| Everyday jokes with a hardcore edge | Metal-only roasts were too niche | All-metal roasts |
| Scene words anyone knows (stage, pit, security, encore, poser) | You shouldn't need to go to gigs to get the joke | n/a |
| Name + action pairings, grouped | Lots of extra lines from little writing, without nonsense like your Wi-Fi writing a memoir | n/a |
| No saved score | It's a toy, not a game | n/a |

## Lessons
- **Even a test page can become a project.** A one-button demo became one of the site's first tracks.
- **People will click more than you think.** Twenty-odd roasts ran out almost at once, so it needed over 200.
- **Edgy has to be readable.** The best roasts are everyday jokes heckled like a hardcore show, not in-jokes for
  metalheads.
- **Generated lines need rules.** Mixing names and actions only works if every pair makes sense, so the groups
  are kept strict.

---
*feat. Claude & Grok*: roasts written with help from Grok, the build by Claude.
