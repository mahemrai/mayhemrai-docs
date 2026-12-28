# Pint of No Return

> Someone drowned your guitar amp. Fifteen questions, three suspects, one J'Accuse!

**Live:** https://mayhemr.ai/pint-of-no-return/ (since 28 Dec 2026)

No spoilers below. Whodunnit is between you and the needle.

## What it is
A small detective game. You're the guitarist, you're on in fifteen minutes, and there's a pint in your amp. Search
the stage for clues, question the drummer, the sound engineer and the support act's singer, then accuse one of them.
You only get one go.

## How it came about
**The idea (24 Dec).** A whodunnit at a gig, using Jev, the decision model behind Jev-rade. Two things were settled
early: it couldn't be just a text game, and the player gets one accusation. The look came from a page of mockups and
mixes two of them, linocut prints and a police case file. The spilled beer went through a few rounds too. A bigger
puddle, an amber outline and sparks were all tried, and the plain version won, in stout brown.

**Testing Jev before building.** The first plan was to let players type any question and have Jev match it to a
written reply. So before there was a game, there was a test: 155 messy questions with slang, typos, emoji and
nonsense. It got 146 of them right. Picking which questions to suggest next went less well (more on that below).

**First version (24 Dec).** Everything on one screen, ten questions, and three ways to ask: tap a suggestion, show a
clue or type your own. The first verdict was "pretty good and quite hard", followed soon after by very hard. Two free
hints went in and came straight back out. Ten questions became fifteen.

**The rework (25 Dec).** The crime scene and the suspects became separate screens, which is more in line with how an
investigation works. Questioning became a conversation you can read back. By then it was too easy, because the
suspects kept pointing at each other. So they stopped helping, and you now get fewer suggestions as you close in. The
typing box went too: after all that testing, tapping turned out to be enough. A sixth clue was added because the case
could be solved too quickly.

**Polish (26 Dec).** The clues lost their number markers, so you have to find them. Jev went back to choosing the
follow-up questions, the suspects were shuffled for each game, and phones got a layout of their own, with each answer
on a slide you swipe through.

**Launch (28 Dec).** The same bot check as Jev-rade went in, and the doors opened.

## How it works
- **Look around the stage.** Tap anything that looks off. There are six clues, plus things that only get you a remark.
  Looking is free, and you can come back whenever you like.
- **Ask away.** Tap a suggested question or show someone a clue. Each costs one of your fifteen, shared between all
  three suspects.
- **Watch the needle.** Steady, Jumpy or Wild. It shows nerves, not guilt.
- **Push too hard and they clam up.** You may need to find something new, or talk to someone else.
- **J'Accuse!** Pick a suspect and say what happened in your own words. There are four endings, and the best one needs
  the right person and the right story. Run out of questions and you have to accuse someone.

## Under the hood

**The pieces.** The page never talks to Jev directly, and never gets the script.

```mermaid
flowchart LR
    B["Your browser<br/>art, clues, notes"] -- "what you tapped" --> F["Server function<br/>on Cloudflare<br/>rules + script"]
    F -- "yes/no questions" --> J["Jev<br/>TypeSafe AI"]
    B -. "proves it's human" .-> T["Cloudflare<br/>Turnstile"]
    F -. "checks the proof" .-> T
```

**A game, step by step.**

```mermaid
sequenceDiagram
    autonumber
    participant P as Page (browser)
    participant F as Server function
    participant J as Jev (TypeSafe AI)

    P->>F: New game + human check
    F-->>P: Greetings, first questions, encrypted token

    Note over P,J: Each question or clue
    P->>F: What was tapped, clues found + token
    F->>F: Look up the written reply, apply the rules
    F->>J: Which questions follow on? Which are already answered?
    J-->>F: A probability for each
    F-->>P: Reply, needle, next questions, fresh token

    Note over P,J: J'Accuse!
    P->>F: Suspect + what happened
    F->>J: Does the story hold up? (only when it matters)
    J-->>F: A probability for each part
    F-->>P: The ending
```

- **Jev judges, it never writes.** There are more than 100 written questions, and every reply is written in advance
  too. After each reply, Jev scores up to ten possible next questions on how well they follow on, and spots any you've
  already had answered. Plain rules decide the rest, such as who has stopped talking.
- **It works without Jev.** If Jev takes longer than 1.2 seconds, the questions stay in their written order. If it
  can't read your accusation, you pick from a few written explanations instead.
- **The secrets stay on the server.** The page only gets the replies you've earned, so there's no peeking at the source.
- **No database.** Your progress travels in an encrypted token that the page carries but can't read, as in Jev-rade.
- **Caps keep it cheap.** At most 20 question checks per game, and Jev stops being called an hour after it starts. You
  can still finish the case.
- **The art is all SVG, drawn in code.** A filter roughens the edges so it looks hand-printed. The suspects share the
  same face parts, so expressions change by moving brows and pupils and swapping mouths.
- **Phones:** the stage swipes sideways, the suspects screen fits the display exactly, and J'Accuse! stays pinned to
  the bottom.
- **Tests:** 49 of them play the server's side of the game with a stand-in for Jev, so they're free and take seconds.

## Decisions
| Decision | Why | What else was tried |
|---|---|---|
| Every reply is written, none generated | The case has to add up every time | n/a |
| Jev chooses the follow-ups | A fixed list felt disjointed | A fixed order of questions |
| Two screens | Look first, then question, like a real case | Everything on one screen |
| Tap to ask | Typing wasn't adding anything | Typed questions matched by Jev |
| Type the accusation | The ending can reflect how much you worked out | n/a |
| Wording never overturns a correct accusation | Clumsy phrasing shouldn't lose you the case | n/a |
| Fifteen questions | Ten was too few | Ten |
| Find the clues yourself | More like detective work | Numbered markers |
| Show a clue to anyone until it's served its purpose | A wasted clue shouldn't block the case | One use each |
| No hints | The owner tried them and wanted them gone | Two free hints per game |
| Fewer suggestions as you get closer | The answer shouldn't be handed to you | Always three |
| Suspects in a random order | Otherwise everyone questions them in the same order | The same line-up every time |
| A VU meter for nerves | It belongs at a gig | A polygraph line |

## Lessons
- **Jev needs good options to choose from.** In a blind test on day one, its choice of questions lost 5 to 3 to a fixed
  order, with two ties. The questions were too general. Once proper follow-ups existed, it got the job back.
- **A good test doesn't make a good feature.** Typed questions did well in testing and were still cut a day later,
  because the game was better without them.
- **Difficulty lives in the dialogue.** What the suspects gave away mattered as much as how many questions you got.
- **Simulate it, then play it.** Thousands of random games showed how often luck solves the case (about 2% of the time
  by the end). Only playing it showed where someone gets stuck.
- **Check every route.** All 64 combinations of found clues were played through, so nobody brings up something you
  haven't found and the case can't quietly become unsolvable.

---
*feat. Claude*: the idea by the owner, the build by Claude, the judging by Jev.
