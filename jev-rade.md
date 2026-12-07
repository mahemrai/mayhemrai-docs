# Jev-rade

> 20 questions, 90 seconds, and an AI that answers in percentages. It's not a band. Probably.

**Live:** https://mayhemr.ai/jev-rade/ (since 6 Dec 2026)

## What it is
20 Questions in reverse. Jev is thinking of an everyday thing, and you get 90 seconds and 20 yes/no questions,
typed in your own words, to work out what it is. Jev doesn't just say yes or no: it tells you how sure it is, and
when it can't decide, it says so. Lose, and it rates how close you got and roasts you for it.

## How it came about
**The hook was the confidence.** Jev is TypeSafe AI's decision model: it answers yes/no questions with a
probability. A few "the AI holds the secret" games already exist, but none we found shows how sure the AI is. That
became the point of the game. The name came from the owner: it's charades, with Jev doing the miming, in
percentages.

**First version (3 Dec).** A list of 88 cheeky things ("a kebab at 2am", "a tambourine nobody asked for"), a
one-minute clock on top of the 20 questions for tension, raised to 90 seconds the same day, and a "Close! Be more
specific" answer for guesses that are the right idea but too general. The owner also suggested that Jev score
your loss and pick a roast to match. Testing caught some odd readings early: "Is it a thing?" came back Yes for a
horse, and "ok a pet?" came back torn for a pug. Both were fixed in the instructions Jev gets.

**"It's kind of hard."** That was the verdict after a few games. The fix was a whole new list (81 everyday things
that are a bit funny in themselves, in nine plain categories like "kitchen" and "the garden") and help in the form
of two hints. A category checkbox on the start screen was planned and then dropped in favour of the hints. Then
came a nice touch: if you work out the category yourself, the game notices, Jev takes it badly, and your remaining
hint becomes the clue.

**Look and launch (6 Dec).** It shares Tic Tac No's light look and orange accent. The "How it works" box was a
peach panel with a thick stripe, which felt harsh, so it became a flat grey tile with four short numbered rules,
picked from a page of mockups. It was the first project on the site with server code, so it needed a proper
launch plan. Bot protection went in before launch rather than after (more on that below).

**After launch (7 Dec).** The owner's friends played it and sent feedback. "toilet?" came back torn for a toilet
plunger, because Jev read it as "is it a toilet?". And a pug apparently wasn't small. That one turned out to be a
question typed into the Guess box: the "Nope" was a wrong guess, not Jev's answer. Both got fixed the same day.

**Parked:** part 2, where Jev guesses *your* thing. Jev can't write questions, so that needs a fixed question bank
and a lot of precomputed answers. It's a weekend job, not an evening one. Asking by voice is also an idea on the
shelf.

## How it works
- **Start the clock.** You get 90 seconds and 20 questions, whichever runs out first. The clock turns orange and
  pulses for the last 10 seconds.
- **Ask anything yes/no**, up to 150 characters, casually if you like ("edible??"). One word on its own
  ("kitchen?", "toilet?") means "is it found in, used with or a kind of that?". Jev answers:

| Jev's yes chance | Shown as |
|---|---|
| 70% and up | **Yes**, with how sure it is |
| 31–69% | **Jev's torn**, with the percentage |
| 30% and below | **No**, with how sure it is |

- **Guess whenever you like.** A wrong guess costs a question. A guess that's the right idea but too broad
  ("dog" for a pug) gets "Close! Be more specific" for free. Synonyms, brands and typos count. If what you
  typed looks like a question, the game checks with you before spending a go on it.
- **Two free hints**, in order: the category, then a hand-written clue ("Anyone can play it. Nobody should.").
  Work out the category yourself and you skip straight to the clue.
- **The log** keeps every question, newest first, with Jev's answer and a bar for how sure it was.
- **Lose**, by running out of questions or time or by giving up, and Jev reads your questions and rates how close
  you got, from "Clueless" to "Nearly had it". It doesn't count anything the hints gave away.

## Under the hood

**The pieces.** Everything runs on Cloudflare except Jev itself. The page never talks to Jev directly.

```mermaid
flowchart LR
    B["Your browser<br/>the game page"] -- "questions" --> F["Server function<br/>on Cloudflare<br/>holds the key"]
    F -- "yes/no questions" --> J["Jev<br/>TypeSafe AI"]
    B -. "proves it's human" .-> T["Cloudflare<br/>Turnstile"]
    F -. "checks the proof" .-> T
```

**A game, step by step.**

```mermaid
sequenceDiagram
    autonumber
    participant P as Page (browser)
    participant T as Cloudflare Turnstile
    participant F as Server function<br/>/api/jev-rade
    participant J as Jev (TypeSafe AI)

    Note over P,T: While you read the instructions
    P->>T: Run the check (usually invisible)
    T-->>P: One-use pass

    Note over P,F: Start the clock
    P->>F: new game + pass
    F->>T: Is this pass real?
    T-->>F: Yes
    F-->>P: Encrypted token (secret, start time, questions used, hints)

    Note over P,J: Each question or guess
    P->>F: question + token
    F->>F: Decrypt token, check the clock and the caps
    F->>J: Yes/no question, with the secret as context
    J-->>F: Yes probability
    F-->>P: Answer + fresh token

    Note over P,J: Game over
    F-->>P: The secret, finally
    P->>F: Rate my loss (once per game)
    F->>J: How close did they get?
    J-->>F: Score
    F-->>P: Verdict + roast
```

- **One HTML page and one small server function.** Everything else on mayhemrai is static files. Jev-rade needs a
  key to talk to Jev, and a key can't live in a web page, so a Cloudflare Pages Function sits in between.
- **No database.** The secret never reaches the page until the game ends. When a game starts, the function picks a
  thing and hands the page an encrypted token holding the secret, the questions used, the start time and the
  hints. The page sends it back with each move and gets a fresh one. The token is encrypted with AES-GCM, built
  into the platform, so the page can carry the game without being able to read it.
- **The clock is checked on the server too.** The start time is in the token, so a move after time's up (plus a
  couple of seconds' grace for slow connections) is refused, and so is a "time's up" sent too early.
- **One call per move.** Each question becomes a yes/no question to Jev, with the secret and its category as
  context. A guess asks two things in the same call: is it a match, and is it the right idea but too general? If a
  question names the category, that's checked in the same call too, so cracking the category costs nothing extra.
- **Plain `fetch`, no SDK.** The function sends the same HTTP request the SDK would, so the site still has no
  npm dependencies beyond the deploy tool.
- **Caps keep it cheap:** at most 25 Jev calls per game, a length limit on questions, and the roast only once per
  game. Hints come straight from the list and cost nothing.
- **Bot protection:** Cloudflare's rate limiting on the API, and a Cloudflare Turnstile check before each new game.
  The check runs quietly while you read the instructions, so most people never see it, and the clock only starts
  once it has passed. The function also refuses to answer anywhere but mayhemr.ai.
- **Phones:** it works upright. After each answer the keyboard stays down, so you can read what Jev said before
  tapping back in.

## Decisions
| Decision | Why | What else was tried |
|---|---|---|
| Show Jev's confidence, including "torn" | It's the hook, and no similar game shows it | Plain yes/no |
| A clock on top of 20 questions | Tension | 60 seconds (raised to 90 the same day) |
| Encrypted token, no database | Nothing to store or look after | n/a |
| Everyday, funny things in plain words | The cheeky list was too hard; the jokes moved into the hints | 88 cheeky things with jokey twists |
| Two free hints: category, then a clue | Easier without a settings screen | A "Tell me the category" checkbox |
| Hand-written hints | Always true, always on-voice, no extra call | Jev picking a fact from a generic bank |
| "Close" guesses are free | "Dog" for a pug shouldn't cost you | Broad guesses winning outright |
| Jev rates your loss | A roast that fits how you actually played | Fixed roasts |
| Turnstile from day one | A script shouldn't be able to start game after game | Adding it only if abuse showed up |
| One word means "found in, used with, or a kind of" | "toilet?" for a toilet plunger should be a yes | Reading it literally ("is it a toilet?"), which came back torn |
| Size words spelled out for Jev | A pug is small, but not tiny or hand-held | Leaving it to Jev, which called a pug tiny |
| Guess double-checks anything that looks like a question | A question sent as a guess just gets "Nope" and costs a go | n/a |
| Flat grey "How it works" tile, four short rules | Easier on the eye, less cluttered | A peach box with a stripe; a white card; a black card |

## Lessons
- **Test the questions people actually type.** "Is it a thing?" and "ok a pet?" read fine to a person and wrong
  to Jev until the instructions said how a 20 Questions player means them.
- **Ask what the player actually tapped.** "Jev says a pug isn't small" looked like a bad answer. It was a
  question typed into Guess, so the fix was on the page, not in Jev's instructions.
- **Fix the rule, not the example.** Adding "toilet?" as an example fixed the toilet but not "phone?" for a
  charger. A general rule helped more, and an honest "torn" for a vague one-word question is fair.
- **Funny and hard aren't the same.** The cheeky list was more fun to write than to play. Plain everyday things
  with the jokes in the hints worked better.
- **Server code changes the launch.** A static page goes live with one command. A page with a key needs secrets,
  caps, bot protection and a way to switch it off quickly, so it got its own launch plan.
- **Check it on a phone.** The game put the cursor back in the box after every answer, which is handy on a laptop.
  On a phone it popped the keyboard over Jev's reply each time. It was only caught after launch.

---
*feat. Claude*: the idea and the name by the owner, the build by Claude, the answers by Jev.
