# v2 lock-and-key map: The Endless Summer (draft)

Status: design draft for review. **Not source of truth.** Nothing here overrides `LORE.md` until it's folded in as section 10. Lines marked **LORE** are existing copy reused word for word. Lines marked **DRAFT** only show intent; final copy is still to be written.

Scope: Act 2 for The Endless Summer only. Build it as a greybox behind a hidden route (e.g. `#arrive`) so v1.1 stays shippable.

## 1. The loop in one paragraph

You step off at the jetty. For a minute or so everything is lovely. Then the telly in Room 17 shows your own kitchen at home, with a light on that you didn't leave on. At Platform 1, the ticket window won't issue your return: *our records show the passenger is already home.* To get a seat on the train home you need **100 points of identification** (the old Australian 100-point check). You collect it around town, and the clues you picked up at the agency are the shortcuts. All the while the town keeps greeting you as the other you, the one from the road you didn't take. Going along with it is easy and warm, and every time you do, your stay is extended by one night and your stand-in settles further into your home. Nothing ever fails. The train home always runs.

> Irony worth keeping: T&C 5 (**LORE**) says "Identification will be checked against the traveller you were." Your stand-in matches the traveller you *were* ("of identical height", T&C 11). You have to prove who you *are*.

## 2. Win condition: 100 points

| Document | Points | How you get it | Emotional beat |
| --- | --- | --- | --- |
| Boarding pass stub | 25 | You already have it. Hand it over at the window on your first visit. | Teaches the system straight away. Pays off "Keep this stub. You'll want it on the way back." (**LORE**) |
| Keepsake document | 35 | Depends on your carry-on (section 5). | You finally do the unfinished thing. |
| Statutory declaration from Guest no. 0017 | 40 | Find the other you and answer one question truthfully (section 6). | The heart of the game: admitting the road you didn't take. |
| *Referee statement* (Premium only) | 25 | Payphone at the kiosk (section 4, lock L6). | Someone who'd notice you were gone. |

**Base path:** 25 + 35 + 40 = 100.

### Act 1 choices that change Act 2

This is the fix for "choices only change copy".

| Act 1 choice | Effect in Act 2 |
| --- | --- |
| **Premium insurance** (step 2, pre-selected) | Your stand-in is already in when you arrive: the Home Cam starts at stage 1 and nights start at 1. The stub is worth **0** ("Already presented. At home. By the passenger." DRAFT), so you need the referee statement. |
| **Basic or Comprehensive** | Home Cam starts at stage 0. The stub is worth 25. |
| **Extend box left ticked** (step 4) | Your return is OPEN (EXTENDED). Before the window will count any points, you have to cancel the extension by quoting the paying account (lock L5). |
| **Extend box unticked** | No extension lock. |
| **Emergency contact typed** (step 3) | The payphone rings that name. With the box blank, the kiosk bloke is your referee instead. Both routes work. *Needs a rule change: see decision D3.* |
| **Q9 D, `anchor=1`** | The stub carries HOME HELD FOR YOU (**LORE**, pass stamp) and is worth **60**. Stub plus stat dec makes 100, so the keepsake becomes optional. With Premium too, the stub is worth 25 instead of 0, so the referee is optional. |
| **Q7 D, `self=1`** | Guest no. 0017 comes and finds you on the jetty at arrival, so there's no searching. |
| **Q5 keepsake** | Picks one of four keepsake routes (section 5). |
| **Q8 road** | Sets where Guest no. 0017 is, how the town greets you, and the question you're asked (section 6). |

## 3. Screens (7)

Every screen is one photo with a short 1999-style list of actions underneath (Look · Talk · Use · exits). Hotspots on the photo can wait until after the greybox (decision D5). Navigation is a small town map drawn in the street-directory SVG style. Its edge label "TO THE JETTY" pays off the v1.1 bleed-through.

| # | Screen | Image | What's here | Lock or key here |
| --- | --- | --- | --- | --- |
| S1 | The jetty (arrival) | `home-hero.jpg` | Arrival point (pass GATE: THE JETTY, **LORE**). | First trap greeting. Guest no. 0017 if `road=overseas`, or `self=1`. |
| S2 | The Esplanade (beach) | `beachcam-a.jpg`, `beachcam-b.jpg` | Your towel is already on the sand. A coin telescope shows the midnight frame (`beachcam-b`). | `keepsake=none` gift trap (section 5). Guest no. 0017 if `road=band`. |
| S3 | The kiosk (milk bar) | `esm-header.jpg` | The bloke who said "Not yet." (**LORE**, Testimonial 1). CD jukebox with slot 17 empty. Payphone. | L3 (discman). L6 (referee). Guest no. 0017 if `road=person` ("We meet at the kiosk at four", **LORE**). |
| S4 | The motel (pool and office) | `esm-pool.jpg` | Reception, pigeonholes, Room 17 key, a paper guest book, a Lost Property shelf. The office is "Back in 5 minutes" and has been since 1998 (DRAFT). | L4 (key). Lost Property hand-in (`keepsake=none`). Fallback clues for L5 and Guest no. 0017. Guest no. 0017 if `road=hometown` ("the last day of the school holidays, every day", **LORE**). |
| S5 | Room 17 | **NEW** `room17.jpg` | Your room, and the telly running Home Cam. | Where the problem is revealed (section 7). Where nights are counted. |
| S6 | The newsagent | `ending-postcards.jpg` | Postcard rack with one slot empty. Stamps. The postbox outside. | L3 (letter). Guest no. 0017 if `road=none`, buying a postcard addressed to you. |
| S7 | Platform 1 | `stn-header.jpg` | The ticket window, and the split-flap departure board reused from the Last Station. | L1, L2, L5. The ending. |

From the jetty, every screen is three moves or fewer away.

## 4. The map: locks and keys

"Learned in Act 1" is the shortcut. "In-game fallback" is there so nobody gets stuck. Noticing things at the agency saves you nights; it's never required.

| Lock | What's locked | Key | Learned in Act 1 | In-game fallback | Trap |
| --- | --- | --- | --- | --- | --- |
| **L1** The problem | Your return ticket | Discovering it: the Room 17 telly plus a note under the door telling you to see the ticket window (DRAFT) | Pass RETURN line. Fine print: "Return transfers depart daily. Most guests take one eventually." (**LORE**) | — | — |
| **L2** The window | A seat on the train home | 100 points (section 2) | T&C 5. FAQ: "What's your most popular destination? Home." (**LORE**) | A sign on the window lists the points table. The departure board shows progress. | — |
| **L3** Keepsake document | 35 points | Depends on keepsake (section 5) | Q5 answer. ESM highlight 3 (**LORE**). Lost Property COLLECTED stamp. | The kiosk bloke or newsagent hints at it once you've had 2 nights | Accepting an alt-life version of the item (section 5) |
| **L4** Stat dec | 40 points | Find Guest no. 0017 and give the true answer | Testimonial 2 says where they spend their days. "Met myself at the kiosk." (**LORE**, guestbook) | The motel guest book has an entry from Room 17 saying where they are (DRAFT) | Claiming their life as yours (section 6) |
| **L5** Extension (box left ticked only) | The window won't count points | Quote the paying account: `0017`, `017` or `17` (the same as `#staff`) | Step 4 "Paid by ACCOUNT 0017". Licence no. 2TA 0017. Guest no. 0017. `#staff`. | Motel register: "Room 17 · billed to ACCOUNT 0017" (DRAFT) | None. Wrong codes are free: "That account isn't on file." (DRAFT) |
| **L6** Referee (Premium only) | 25 points | Payphone at the kiosk: ring the emergency contact, or, if the box was blank, the kiosk bloke vouches | Step 3: "someone who'd notice you were gone" (**LORE**) | The window says a referee is needed "from someone who'd notice" (DRAFT) | — |

**Dependency order:** L1 unlocks L2. L5, if it applies, has to be cleared before L2 counts anything. L3, L4 and L6 can be done in any order.

### Reached, not locked: the extension

When you quote the account at L5, the clerk echoes the booking flow, "Are you sure? Your stand-in has been so looking forward to it." (**LORE**, step 4), and you confirm. Saying no costs a night and you can ask again.

## 5. Keepsake routes (L3)

Each carry-on sends you somewhere different. Every route ends in a 35-point document.

| Keepsake | Where | What you do | Trap | Document (DRAFT name) |
| --- | --- | --- | --- | --- |
| `discman` | Kiosk jukebox, empty slot 17 | Put in your CD. Asked where the disc came from, you give the true answer: you burned it. ("Nobody remembers burning it." is from Lost Property, **LORE**.) | The alt-life origin, e.g. "Our demo" for `road=band`, "A mate in London" for `overseas` | Proof of ownership (one disc) |
| `key` | Motel office screen door ("Every screen door in town will open for it.", **LORE**) | Let yourself in and find the Room 17 file in the pigeonholes | A second key in your pigeonhole, the other you's spare. Taking it is a trap. | Proof of residence |
| `letter` | Newsagent, then the postbox ("still takes 45c stamps", **LORE**) | Buy a stamp and finally post it | The newsagent offers to "hold it for you, like last time" | Proof of posting |
| `none` | Window at Platform 1, "Anything to declare?" | Arrive with nothing. The town keeps giving you things on the house (a lolly bag, a postcard, a CD) as things you "left last time". | Each gift you accept costs a night. Hand them in at the motel's Lost Property shelf to be empty-handed again. | Declaration: travelling light. Echoes "Travelling light? Smart. Luggage on this line gets heavy." (**LORE**, Last Station) |

Money is flavour only (decision D4), so there's no purse and no way to soft-lock yourself.

## 6. The trap: the town greets you as the other you (L4)

On S1 to S4, one person per screen greets you as the version of you from your Q8 road. Agreeing is the warm, easy option and costs **1 night**. Correcting them is free, slightly less flattering, and true. At most four of these per run.

At the end of the chain is Guest no. 0017 (signed "Guest, Room 17", **LORE**). They're kind and curious, they'll sign a stat dec that you're "the other one", and they ask one question first.

| Road | Where Guest no. 0017 is (from their Testimonial 2) | Town greeting (intent) | Their question (intent) | Trap answer | True answer |
| --- | --- | --- | --- | --- | --- |
| `overseas` | S1 the jetty ("every January I still come back here for the jetty", **LORE**) | Welcome back from London | Did you ever get on the plane? | "I went." | "I never got on the plane." |
| `band` | S2 the Esplanade ("I play the pub on the Esplanade every Friday", **LORE**) | Big gig Friday? | Did you put the guitar down? | "I play every Friday." | "I put it down." |
| `person` | S3 the kiosk ("We meet at the kiosk at four", **LORE**) | Meeting them at four, then? | Did you ring back? | "I rang." | "I never rang back." |
| `hometown` | S4 motel pool ("the last day of the school holidays", **LORE**) | Never left town, did you? | Did you leave? | "I stayed." | "I left town." |
| `none` | S6 newsagent, writing you a postcard ("I hear they're doing fine", **LORE**) | Go on, there must be one road you regret | Did you need a holiday? | Claiming a regret you don't have | "Not really. I'm happy where I am." |

The true answer is always the `opener_end` sentence (**LORE**, shared swaps) said in the first person. It's the sentence the player has already seen twice. That's the "answers from your real life" mechanic, and it needs no personal data.

A wrong answer costs a night. Guest no. 0017 says something kind and lets you ask again. Getting it right unlocks a short follow-up ("Then tell me about it. What did you do instead?", DRAFT) before they sign.

**Honest note:** this is temptation, not deduction. The player always knows the true answer. The deduction lives in L3, L5 and in finding Guest no. 0017. Section 11 lists this as a risk to test.

## 7. Nights and the Home Cam

The sun never moves ("The sun does not set, so please don't ask staff when it will.", **LORE**). Only home changes. The Room 17 telly runs **Home Cam**, the Beach Cam frame reused: "LIVE from home · updated every 60 seconds" (DRAFT), with a timestamp overlay.

**What costs a night:** accepting a trap greeting, a wrong answer to Guest no. 0017, accepting a gift (`keepsake=none`), saying no at L5. Walking around is free in the greybox (decision D6).

| Nights | Home Cam (new edits of `nbh-window.jpg`) | Feel |
| --- | --- | --- |
| 0 | `homecam-0`: the kitchen window dark, just as you left it | Held |
| 1 | `nbh-window.jpg` (existing): a silhouette at your sink, a plate set out | Someone's in |
| 2–3 | `homecam-2`: the ferns on the sill watered (Trev's guestbook line, **LORE**), a second mug | Settling |
| 4+ | `homecam-4`: porch light on, a coat on your hook | Settled in. This is the cap. |
| End | `homecam-home`: lights on, nobody at the sink, a small suitcase on the step | They're going |

After 2 nights, people around town start giving hints. Time spent is also the hint timer. The motel keeps a running tally, "Night N of your complimentary extension" (DRAFT).

**Guard rails** (from v1.1, unchanged): the scariest thing shown is someone settling into your home. Nothing ever happens to you. There's no fail state, and the cap means it can't get worse.

## 8. The ending (Platform 1)

1. At 100 points, the departure board flips row 1 from HOME · 1 · HELD to HOME · 1 · BOARDING. The board is reused from the Last Station: **LORE** gives HOME, platform 1 for the end state.
2. The incoming train brings your stand-in, the buyer, from a harder line, and sad rather than evil. They hand back your key, or the equivalent for your keepsake, and step aside. One short line, then they board on the other platform. Copy TODO: it has to match Margaret's memo and the Outcome row in `#staff` (**LORE**). Their face is never shown, like `team-b`.
3. Lost Property gains its row 017-G, "One life, held as left." (**LORE**), now stamped CLAIMED (DRAFT).
4. "The train home leaves from Platform 1 and has never once been late." (**LORE**)
5. The existing release sequence plays: "Welcome home. You're luckier than you think." (**LORE**). With `anchor=1`: "You asked to come home afterwards. You're already here."
6. A line that varies by nights (DRAFT): 0–1 nights, home was held exactly as you left it; 2–3, someone watered the ferns; 4+, someone moved your mug and they'll put it back. All three are kind.
7. Share boarding pass ▸ appears here, now stamped RETURNED (decision D1). Sets `home=1`, so the `#staff` Outcome row and the withdrawn vacancy work as already built.

## 9. Clue audit: which Act 1 clues now unlock something

| Act 1 clue (LORE) | Does it unlock anything in Act 2? |
| --- | --- |
| Visitor counter 000001 | No (flavour) |
| Review teaser and date, Testimonial 2 | **Yes:** where Guest no. 0017 is (L4) |
| "They know exactly where you're coming from" | No |
| Q4 travel year | No. Could set the Home Cam timestamp year. |
| Q5 keepsake, highlight 3 | **Yes:** keepsake route (L3) |
| Q6 souvenir | No. Possible later: the jukebox song for `souvenir=song`. |
| Q7 D "Myself, if that's allowed" | **Yes:** Guest no. 0017 finds you |
| Q8 road | **Yes:** the trap greetings and the true answer (L4) |
| Beach Cam midnight | Partly: the telescope on the Esplanade |
| Street directory | Partly: the town map and "TO THE JETTY" |
| Departure board | **Yes:** progress display (L2) |
| Fine print: "meeting themselves on the foreshore", "Return transfers depart daily" | Signposting only |
| SEAT 17A, the stub | **Yes:** 25 or 60 points (L2) |
| Lost Property COLLECTED | **Yes:** the `none` hand-in, 017-G at the end |
| Insurance tier | **Yes:** starting state, referee lock |
| Emergency contact | **Yes:** the referee (L6), if D3 is approved |
| ACCOUNT 0017, licence no., `#staff` | **Yes:** the extension lock (L5) |
| Extend box | **Yes:** the extension lock (L5) |
| Guestbook | **Yes:** fallback location clue (as a guest book at the motel) |
| T&C 5, 11, 13 | Signposting (the window sign, the ending) |

## 10. New state and images

**State** (localStorage, cleared by "Cancel my booking"): `act2` (screen id), `points`, `docs[]`, `nights`, `extCancelled`, `gifts[]`, `trapsSeen[]`, `guestFound`. Act 1 needs `contact` saved, pending D3.

**New images**, made as edits so framing matches, like the bedroom variants:

| File | Prompt (draft, plus the standard suffix) |
| --- | --- |
| `room17.jpg` | 1990s seaside motel room, two single beds with chenille spreads, small CRT television on a laminex dresser, venetian blinds lit gold, room key on a plastic fob, nobody there |
| `homecam-0.jpg` | Edit of `nbh-window`: the kitchen window dark, no silhouette, no plate |
| `homecam-2.jpg` | Edit of `nbh-window`: as the original, plus ferns on the sill and a second mug |
| `homecam-4.jpg` | Edit of `nbh-window`: porch light on, a coat on a hook by the door |
| `homecam-home.jpg` | Edit of `nbh-window`: window lit, nobody at the sink, a small suitcase on the front step |

## 11. Risks to test in the greybox

- **Fetch-quest feel.** 100 points is a bureaucratic frame. Each document has to carry a beat, or it's errands.
- **Traps too obvious.** If agreeing doesn't feel warmer than correcting, nobody takes the bait and nights never accumulate. The alt-life greeting has to be flattering.
- **Too short for `anchor=1` with Basic and the box unticked.** That's stub, then stat dec: about 3 minutes. That may be fine as a reward.
- **Too long for Premium with the box ticked.** About 11 actions plus walking, roughly 7 minutes. Added to Act 1, that's at the top of the 5–10 minute brief.
- **Payoff for the stand-in.** It has to land as pathos, not a jump scare.

## 12. Decisions needed

- **D1. Confirmation screen.** Either "Depart ▸" goes into Act 2 and Share moves to the end, or both stay as they are and Act 2 is opt-in. "Or stay home this time ▸" stays either way, as the short ending. *Recommend:* Depart ▸ plus stay home; Share moves to the end.
- **D2. Players routed to the other two destinations.** *Recommend:* they get the v1.1 ending for now. The greybox runs at `#arrive` with a debug panel to set Act 1 variables.
- **D3. Save the emergency contact name.** v1.1 says nothing typed in the booking flow is saved. *Recommend:* allow it, localStorage only. Otherwise drop the typed-name route and always use the kiosk bloke.
- **D4. Money as flavour only.** *Recommend:* yes. No purse, no soft-locks.
- **D5. Action lists before photo hotspots.** *Recommend:* yes for the greybox.
- **D6. Does walking cost nights?** *Recommend:* no, only choices do. Test "every 12 moves = 1 night" later if it feels slack.
- **D7. Single-file rule.** `index.html` is already about 97 KB. *Recommend:* allow a second file (`summer.html`) for Act 2 that shares localStorage, and update CLAUDE.md to say so.
- **D8. Rule changes for `LORE.md`.** Tone rule 5 becomes "the way home is always open, but you have to take it." The CLAUDE.md bans on new features and on inventing copy are lifted for section 10 only.
