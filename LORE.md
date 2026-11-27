# Otherwhere — Lore Sheet

Source of truth for v1. Exported from the lore sheet doc, 28 Nov 2026.

## Assumptions

Four calls I made so I didn't have to ask. Change any of them and the rest still holds.

- **In-fiction brand:** Otherwhere Travel Co., est. 1987, site "last updated March 1999". Australian, but never says which city.
- **The number 17** is the quiet signature of your other selves: Room 17, No. 17, Seat 17A, licence no. 0017. Never explained. Fixed for every player.
- **Your name** is only asked on the boarding pass screen (defaults to TRAVELLER). The quiz asks nothing personal.
- **Alt-self reviews** use no pronouns or gender, so they fit any player.

Notation: `{{var}}` = personalised text. ★ = a line that changes with quiz answers.

## 1. Tone guide

Otherwhere is a 1999 brochure that means every word, and is being kind to you the whole time.

1. **Earnest, not ironic.** Write like a small agency proud of its new website. Warm, a bit daggy. Exclamation marks only on the homepage.
2. **Concrete beats cosmic.** Wonder lives in specifics: a 20c lolly bag, a screen door, a desk lamp already warm. Never use "timeline", "multiverse" or "parallel" to explain anything. One deadpan throwaway is allowed, in the Last Station fine print.
3. **Never explain.** The strangeness is stated as policy, in fine print, captions and asides. The agency thinks all of it is normal.
4. **Kind before strange, until checkout.** Every odd line should also be generous to the player. The booking flow (section 9) may be uncomfortable. The ending is always kind. The buyer is never confirmed on the main path; the staff intranet is the only place it becomes explicit.
5. **A return is always available.** Guests may stay as long as they like, and some do, but nobody is ever kept. Every ending lands on home.

**The voice in three sentences:**

- "Your towel is already on the sand. Someone has saved you a spot."
- "Please don't correct the neighbours if they use a nickname you haven't heard in years; it upsets them."
- "The train home leaves from Platform 1 and has never once been late."

## 2. Homepage copy

The homepage is completely straight. Its clues (marked ○) only land in hindsight.

**Logo strapline:** OTHERWHERE TRAVEL CO. · Est. 1987 · *Further than you'd think.*

**Hero headline:** The holiday you've been meaning to take.

**Hero subhead:** Hand-picked escapes for the discerning Australian traveller. Now you can book online in minutes — no need to visit our office!

**Button:** Find your perfect destination ▸

### Why book with Otherwhere?

- Friendly, personal service since 1987
- Secure online booking with 128-bit encryption
- Every itinerary tailored to you. And we do mean *you*.
- No hidden fees. Ever.

### This month's specials

- **The Endless Summer** — Coastal getaway. Long days, short queues. From $299 pp twin share.
- **The Neighbourhood** — Suburban charm with a homely touch. Perfect for families. From $189 pp.
- **The Last Station** — A heritage rail experience for the reflective traveller. From $349 pp.

### Guest reviews

★★★★★ "Sometimes I think about the version of me who…" *Read full review ▸*

— Guest no. 0017 · Reviewed 14 January 1999

The teaser never changes. Before the quiz, "Read full review" opens the quiz with the note: "Full reviews are matched to your destination. Please complete our Destination Finder first." After the quiz, the full review appears as Testimonial 2 with the same guest number and date.

### Meet our team

Every one of our consultants has travelled with us personally, so they know exactly where you're coming from. ○

*Photo caption:* Our head office team, Christmas 1998. (Margaret is the one waving.)

### Footer

© 1999 Otherwhere Travel Co. Pty Ltd · Licensed Travel Agent No. 2TA 0017 · Privacy · Terms & Conditions · Contact Us · Lost Property

Best viewed in Netscape Navigator 4 at 800×600. Last updated 14 March 1999.

*Otherwhere Travel Co. is a work of fiction. No real bookings, no payments, and nothing leaves your device.*

You are visitor **000001** ○ *(it always says 000001; reads as a broken counter)*

## 3. Quiz: Find your perfect destination

Q1–3 are a normal travel quiz. Q4 is the first wrongness, and each question after it is a little stranger and a little more beautiful.

Tags: `SUM` Endless Summer, `NBH` Neighbourhood, `STN` Last Station (points). Everything else is a copy variable.

**Q1. Who's travelling?**

| | Answer | Sets |
| --- | --- | --- |
| A | Just me | `STN+1` `party=solo` |
| B | Me and my partner | `SUM+1` `party=partner` |
| C | The whole family | `NBH+1` `party=family` |
| D | Me and a mate | `SUM+1` `party=friend` |

**Q2. Your ideal holiday pace?**

| | Answer | Sets |
| --- | --- | --- |
| A | Lie on a beach and do nothing | `SUM+1` |
| B | Wander about and get a bit lost | `STN+1` |
| C | Catch up with people, eat well | `NBH+1` |
| D | Anything with a good train trip | `STN+1` |

**Q3. Budget?**

| | Answer | Sets |
| --- | --- | --- |
| A | Whatever's cheapest | `fare=ECONOMY` |
| B | Mid-range, nothing fancy | `fare=ECONOMY` |
| C | I've been saving for this | `fare=FIRST` |
| D | I'll know it's worth it when I see it | `fare=STANDBY` |

**Q4. Preferred travel year?** *Helper: Most travellers choose a year they remember fondly.*

| | Answer | Sets |
| --- | --- | --- |
| A | The summer I was seventeen | `SUM+2` `era=seventeen` |
| B | Before the house was sold | `NBH+2` `era=house` |
| C | The year everything changed | `STN+2` `era=changed` |
| D | This year is fine, thanks | `era=now` `sceptic=1` |

**Q5. Choose one carry-on item.** *Helper: Luggage allowance is strictly one item of sentimental value.*

| | Answer | Sets |
| --- | --- | --- |
| A | A Discman and one CD | `SUM+1` `keepsake=discman` |
| B | A spare key I never gave back | `NBH+1` `keepsake=key` |
| C | A letter I never posted | `STN+1` `keepsake=letter` |
| D | Nothing. I'd like to travel light. | `keepsake=none` |

**Q6. Which would make the best souvenir?**

| | Answer | Sets |
| --- | --- | --- |
| A | A song I can't quite remember | `SUM+1` `souvenir=song` |
| B | A recipe in someone's handwriting | `NBH+1` `souvenir=recipe` |
| C | A ticket for a journey I never took | `STN+1` `souvenir=ticket` |
| D | A photograph of tomorrow | `SUM+1` `souvenir=photo` |

**Q7. Who would you like to run into?**

| | Answer | Sets |
| --- | --- | --- |
| A | Old friends, exactly as they were | `SUM+2` |
| B | Neighbours who still know my name | `NBH+2` |
| C | Someone I almost knew | `STN+2` |
| D | Myself, if that's allowed | `NBH+1` `self=1` |

**Q8. Which road didn't you take?** *Helper: This helps us find your nearest departure point.*

| | Answer | Sets |
| --- | --- | --- |
| A | The move overseas | `STN+2` `road=overseas` |
| B | The band (or the art, or the thing I was good at) | `SUM+2` `road=band` |
| C | The person I didn't call back | `STN+1` `SUM+1` `road=person` |
| D | Staying in my hometown | `NBH+2` `road=hometown` |
| E | None, really. I'm happy where I am. | `NBH+1` `road=none` |

Q8 is the only question with five answers. E is the neutral option, and its copy is the warmest version everywhere.

**Q9. How long will you be staying?**

| | Answer | Sets |
| --- | --- | --- |
| A | A long weekend | `SUM+1` `stay=weekend` |
| B | A week, maybe two | `NBH+1` `stay=fortnight` |
| C | Until I've seen what I came to see | `STN+1` `stay=open` |
| D | I'd like to come home afterwards, please | `NBH+1` `stay=home` `anchor=1` |

Every Q9 answer implies a return. There is no "forever" option, by design.

## 4. Routing table

Highest points wins. Checked across all 327,680 answer combinations at equal odds: Endless Summer 33%, Neighbourhood 35%, Last Station 31%.

**Tie-break (only among the tied destinations):** Q8's destination if it's one of them, otherwise Q4's if it's one of them, otherwise Neighbourhood, then Endless Summer, then Last Station. This always resolves. (Q8 C counts as STN for the tie-break; Q8 E and Q4 D have no destination.)

| Destination | Answers that score it |
| --- | --- |
| Endless Summer (SUM) | Q1 B/D · Q2 A · Q4 A (+2) · Q5 A · Q6 A/D · Q7 A (+2) · Q8 B (+2), C (+1) · Q9 A |
| The Neighbourhood (NBH) | Q1 C · Q2 C · Q4 B (+2) · Q5 B · Q6 B · Q7 B (+2), D (+1) · Q8 D (+2), E (+1) · Q9 B/D |
| The Last Station (STN) | Q1 A · Q2 B/D · Q4 C (+2) · Q5 C · Q6 C · Q7 C (+2) · Q8 A (+2), C (+1) · Q9 C |

**Which answers change which lines:**

| Variable | From | Changes |
| --- | --- | --- |
| `party` | Q1 | Fine-print companion line (all 3 pages) · pass PARTY |
| `fare` | Q3 | Pass CLASS |
| `era` | Q4 | Endless Summer intro line · pass DATE |
| `sceptic` | Q4 D | Results header line (all 3 pages) |
| `keepsake` | Q5 | Highlight 3 (all 3) · Neighbourhood bedroom image · pass CARRY-ON · Lost Property stamp |
| `souvenir` | Q6 | Neighbourhood intro line |
| `self` | Q7 D | Testimonial 2 signature (all 3) · pass ALSO TRAVELLING |
| `road` | Q8 | Testimonial 2 (all 3) · Last Station intro line · departure board |
| `stay` | Q9 | Last Station fine print · pass RETURN |
| `anchor` | Q9 D | Pass stamp · final ending line |
| `visited` | localStorage | Hidden layer (revisit) |

**Browsing without the quiz:** destination pages opened from the homepage specials use default copy (`party=solo`, `keepsake=none`, `souvenir=photo`, `road=none`, `stay=home`). Book Now on a destination starts the quiz.

**Results header** (above every destination): "We've found your perfect destination." ★ If `sceptic=1`, add: "You said this year is fine. We believe you. We've found somewhere close by anyway."

## 5. Destination pages

Order on every page: headline, intro, highlights, gadget, testimonials, fine print, Book button. Testimonial 2 is the full version of the homepage review and sits directly above the fine print, so the realisation lands just before booking.

### The Endless Summer

**Headline:** The Endless Summer

**Subhead:** The sun sets eventually. Just not today.

**Intro:** A small coastal town where the milk bar still does a mixed lolly bag for twenty cents and the afternoons last as long as you need them to. ★ `{{era_line}}` Your towel is already on the sand. Someone has saved you a spot.

★ `era_line`:

- seventeen: Return to the summer you were seventeen, at 1998 prices.
- house: Spend the holidays the way you did before the house was sold.
- changed: Enjoy one last summer before everything changed.
- now: Finally take this summer, the one you've been too busy to have.

**Highlights:**

1. **Golden hour, all day.** Our sun reaches the horizon at about 7:40pm, then thinks better of it.
2. **1998 prices, guaranteed.** Chips $2. Bus fare 80c. Petrol: please don't ask.
3. ★ `keepsake`: discman → Bring your Discman. The batteries last the whole trip and the CD never skips. · key → Bring your key. Every screen door in town will open for it. · letter → Bring your letter. The postbox outside the newsagent still takes 45c stamps. · none → Travel light. Thongs and towel provided.

**Gadget: Beach Cam.** "LIVE from the Esplanade · updated every 60 seconds." A 640×480 webcam frame with a timestamp overlay and five buttons: 6AM · NOON · 6PM · 9PM · MIDNIGHT. Each press flickers "Loading…" and updates the timestamp, but the sun never moves. 6AM to 9PM show `beachcam-a`, captioned "Conditions: sunny." MIDNIGHT swaps to `beachcam-b`: same sun, same shadows, but the sea reflects a starry night sky and the people on the sand are different. Caption: "Conditions: sunny. Visibility: excellent." Once seen, B stays for the session.

**Testimonial 1:** "Lovely spot. The bloke at the kiosk looked so familiar I asked if we'd met. He said, 'Not yet.'" — Kerry, Toowoomba

**Testimonial 2** ★ (the full homepage review): header "★★★★★ Guest no. 0017 · Reviewed 14 January 1999", opens "Sometimes I think about the version of me who `{{opener_end}}`", then by `road`, signed "— Guest, Room 17":

- overseas: "I went, and every January I still come back here for the jetty and the chips. I'd love to know what the one who stayed did with all that time at home."
- band: "I didn't. I play the pub on the Esplanade every Friday, and Mum still comes. I wonder what the sensible one built instead. Something good, I reckon."
- person: "I rang. We meet at the kiosk at four, every day. I hope the other one found someone who saves them a spot."
- hometown: "I stayed, and here it's the last day of the school holidays, every day. I wonder what the city taught them. Probably how to park."
- none: "Lucky thing. I hear they're doing fine. Better than fine, actually."

**Fine print:** Prices quoted in 1998 Australian dollars. Sunscreen recommended; ageing not included. Guests may experience mild déjà vu, particularly near jukeboxes. The sun does not set, so please don't ask staff when it will. ★ `{{party_line}}` Otherwhere accepts no responsibility for guests meeting themselves on the foreshore. Please be kind; you were doing your best. Return transfers depart daily. Most guests take one eventually. Fares may be settled by a third party on the traveller's behalf.

**Upsell box** (shown at booking step 4, pre-ticked): ☑ Yes, extend my stay (complimentary). The sun's in no hurry, and neither are we.

### The Neighbourhood

**Headline:** The Neighbourhood

**Subhead:** Familiar streets. Friendly faces. Your room is ready.

**Intro:** Some trips are about seeing something new. This one is about being seen. Stroll leafy streets where the neighbours wave from their driveways, the sprinklers tick over at five, and ★ `{{souvenir_line}}`. Everyone here remembers you. Some of them remember you better than you do.

★ `souvenir_line`:

- song: someone two doors down is humming a song you can't quite place
- recipe: something's in the oven that you'd know anywhere
- ticket: the bus driver says your name like he's said it a thousand times
- photo: the street looks exactly like a photo you haven't taken yet

**Highlights:**

1. **Your room, prepared.** Bed made, window open, the desk lamp already warm.
2. **Nothing has moved.** Not the corner shop, not the bloke at number 9, not the tree you fell out of.
3. ★ `keepsake`: key → Your key still works. It always did. · discman → Your Discman is on the bedside table, where you left it. · letter → A reply to your letter is waiting on the hall table. · none → Come as you are. Everything you need is still in the cupboard.

**Gadget: Street Directory.** A 1990s street-directory page drawn in SVG (beige paper, red main roads, grid refs, No. 17 marked). "Plan your day. Where would you like to go?" Buttons: The shops · The school · The station · The beach. Each press animates a dotted route, and every route ends at No. 17. The first looks like a wrong turn. By the third, the "You are here" marker has moved to No. 17. The beach isn't on the map: its route runs off one edge and comes back in the other, to No. 17. Caption after all four: "All roads lead home. Please drive carefully."

**Image swap: the bedroom.** Highlight 1 shows `room-a` (prepared, empty). Once it scrolls out of view and back, it becomes the `room-b` variant for the player's `keepsake`: the CD player on the pillow, the key under the lamp, the letter propped against the lamp, or (none) a folded towel and a cup of tea, still steaming.

**Testimonial 1:** "Mrs Adeyemi next door had a casserole on the bench before I'd put my bag down. I've never met her. She's known me since I was four." — Graham, Ipswich

**Testimonial 2** ★ same header and opening as above, then by `road`, signed "— Resident, No. 17":

- overseas: "I went, came back years later, and bought a place two streets from Mum. I'd love to see what the one who never left has done with the old place."
- band: "Mine's in the soundproofed garage; we rehearse Thursdays. I hope the other one still sings in the car."
- person: "We got the house on the corner in the end. The porch light's always on. I hope theirs is too."
- hometown: "I stayed. Same street, same school run, different decade. I'd give a lot to hear what their life sounds like."
- none: "Honestly? Same. Tell them I said hello."

**Fine print:** Accommodation is a single-storey brick-and-tile residence, approx. 1.2km from the shops. Guests may find their height marked on the laundry doorframe. Please don't correct the neighbours if they use a nickname you haven't heard in years; it upsets them. ★ `{{party_line}}` Your room has been prepared as you left it, not as you remember it. Some guests find this confronting. Otherwhere cannot guarantee which year the kitchen calendar will show. Dinner is at six. Fares may be settled by a third party on the traveller's behalf.

**Upsell box** (shown at booking step 4, pre-ticked): ☑ Yes, extend my stay (complimentary). Your room is yours as long as you like. Dinner's at six, breakfast's at seven.

### The Last Station

**Headline:** The Last Station

**Subhead:** For travellers who feel they got off at the wrong stop.

**Intro:** Not every journey goes to plan. Somewhere back there was a junction, and you took the line you took. The Last Station is a quiet heritage terminus where every line meets, with comfortable waiting rooms, a decent tea trolley, and onward connections to ★ `{{road_dest}}`.

★ `road_dest`:

- overseas: the city you nearly moved to
- band: the stage you talked yourself out of
- person: the person you didn't call back
- hometown: the town you never left
- none: anywhere you fancy, no obligation

**Highlights:**

1. **Every departure, every platform.** Our board lists services to anywhere you might have been.
2. **Unhurried connections.** Trains leave when you're ready. Missed services are rescheduled at no charge.
3. ★ `keepsake`: letter → Our postbox delivers to any address, in any year. Your letter will arrive. · key → Lockers available. Your key fits number 17. · discman → Quiet carriage. Bring your Discman; the scenery has a soundtrack. · none → Travelling light? Smart. Luggage on this line gets heavy.

**Gadget: Departure Board.** A CSS split-flap board, four rows (time · destination · platform · status), with a "Refresh departures" button. Each refresh flips one row:

1. Start: 07:40 BRISBANE (1, ON TIME) · 08:15 TOOWOOMBA (2, ON TIME) · 09:30 ROMA (3, DELAYED) · 10:45 SYDNEY (4, ON TIME)
2. Refresh 1: row 4 becomes ★ `{{board_road}}`, status BOARDING
3. Refresh 2: row 3 becomes YOUR OLD STREET (ON TIME); row 2 becomes SOMEWHERE YOU NEARLY WENT
4. Refresh 3: row 1 becomes HOME, platform 1, ON TIME. A small line appears: "Some destinations have recently changed." The board then stays put.

★ `board_road`: overseas → LONDON, 1998 · band → ESPLANADE HOTEL (SOUNDCHECK) · person → THE PHONE BOX, 7PM · hometown → STAYING ON (ALL STOPS) · none → NOWHERE IN PARTICULAR

**Testimonial 1:** "The stationmaster told me he used to be a traveller himself. Missed his connection in 1994 and liked the place too much to leave. Lovely fellow." — Sunita, Logan

**Testimonial 2** ★ same header and opening as above, then by `road`, signed "— Passenger, Seat 17A":

- overseas: "I took the London train. Flat in Islington, rain on the windows, a job I love. I write to them sometimes. They never write back, which is fair; they're busy living it."
- band: "I took the gig. Six years in a van that smelled of hot chips. Wouldn't trade it. I suspect they wouldn't trade theirs either."
- person: "I rang. Twenty-odd years, and we still argue about whose turn it is to call. I hope they're loved. I think they are."
- hometown: "I got off one stop early and never got back on. Small town, big sky. I hear the city's been good to them."
- none: "I envy them a bit, if I'm honest. Not everyone needs another line."

**Fine print:** Onward connections are subject to availability and to who you were at the time. Otherwhere does not guarantee the line you didn't take was better, only that it was there. Platform announcements may use your childhood name. Timeline changes may incur a small administration fee. ★ `{{stay_line}}` The train home leaves from Platform 1 and has never once been late. Some guests choose to stay on at the other end. They send postcards, and they seem happy. They always ask after you. Fares may be settled by a third party on the traveller's behalf.

**Upsell box** (shown at booking step 4, pre-ticked): ☑ Yes, keep my ticket open (complimentary). Trains home run daily, whenever you're ready.

★ `stay_line`: weekend → Long-weekend fares include a return seat, already booked. · fortnight → Weekly passes may be extended at the ticket window. · open → Open tickets stay valid until you've seen what you came to see. · home → Your return ticket has been printed first, as requested.

### Shared swaps (all three pages)

★ `party_line` (fine print): solo → Solo travellers: someone will still be up when you get in. · partner → Your partner will be introduced around as if they've always been here. · family → Family bookings sleep everyone you've ever counted as family. · friend → Your mate's bike is already on the lawn.

★ `opener_end` (Testimonial 2's first sentence, same on every page): overseas → never got on the plane. · band → put the guitar down. · person → never rang back. · hometown → left town. · none → didn't need a holiday.

★ `self=1`: every Testimonial 2 signature becomes "— You'd recognise me. Room / No. / Seat 17".

## 6. Boarding pass

Each destination gets its own ticket style (airline, suburban bus, country rail), sharing one set of fields. To someone who hasn't played, it reads as charming and slightly odd. Nothing on it gives the twist away.

**Fixed fields**

| Field | Value |
| --- | --- |
| Header | OTHERWHERE TRAVEL CO. |
| PASSENGER | `{{name}}` (typed here; default TRAVELLER) |
| FROM | HERE |
| SERVICE | By destination (below) |
| SEAT | 17A, worded by destination (below) |
| BOARDING | WHEN YOU'RE READY |
| FARE | PREPAID (THIRD PARTY) |
| Stub | Keep this stub. You'll want it on the way back. |

**Personalised by answers**

| Field | Values |
| --- | --- |
| CLASS (Q3) | ECONOMY · ECONOMY · FIRST · STANDBY |
| PARTY (Q1) | 1 ADULT · 2 ADULTS · FAMILY · 2 ADULTS |
| DATE (Q4) | THE SUMMER YOU WERE 17 · SCHOOL HOLIDAYS · THE YEAR BEFORE · THIS YEAR (AS REQUESTED) |
| CARRY-ON (Q5) | 1× DISCMAN · 1× SPARE KEY · 1× LETTER (UNPOSTED) · NIL |
| RETURN (Q9) | MONDAY · OPEN, 14 DAYS · OPEN · CONFIRMED ✓ (if the upsell box was left ticked: OPEN (EXTENDED)) |
| ALSO TRAVELLING (Q7 D only) | 1 (KNOWN TO PASSENGER) |
| Stamp (Q9 D only) | HOME HELD FOR YOU |

**Personalised by destination**

| Field | Endless Summer | Neighbourhood | Last Station |
| --- | --- | --- | --- |
| Ticket style | Airline boarding pass | Suburban bus ticket | Country rail ticket |
| SERVICE | FLIGHT OW 017 | ROUTE 17 | SERVICE 0017 |
| SEAT | 17A (WINDOW) | 17A (BACK LEFT, WHERE YOU ALWAYS SAT) | CARRIAGE C, SEAT 17A |
| TO (code) | THE ENDLESS SUMMER (ESM) | THE NEIGHBOURHOOD (NBH) | THE LAST STATION (LST) |
| GATE / STOP / PLATFORM | GATE: THE JETTY | STOP: THE SIDE GATE (IT STICKS) | PLATFORM: THE OTHER ONE |
| Footer note | Sunscreen recommended. Sunset not included. | Dinner is at six. | Mind the gap between who you were and who you are. |

## 7. The reveal

### What's true

Otherwhere sells holidays in lives, not places. Each destination is a life you could have lived, built from your answers. The Room 17 / No. 17 / Seat 17A reviewers are you, in those lives, and they're as curious about your life as you are about theirs. The staff are travellers who liked it enough to stay on. A return is always available, and the site never says any of this out loud.

### The buyer (hidden, never confirmed)

Underneath the wonder, the agency has a client. A version of you from a harder life has paid for your holiday, hoping you'll extend your stay so they can step into your life while you're gone. The agency isn't evil, just very good at sales. You win by going home, and the ending tells you you're luckier than you think.

First-time players should feel only wonder. The buyer shows up in these places only:

| Where | Plant |
| --- | --- |
| Boarding pass | FARE: PREPAID (THIRD PARTY) |
| Upsell box, booking step 4 | A pre-ticked "extend my stay (complimentary)" box. Left ticked, the pass RETURN reads OPEN (EXTENDED). |
| Book Now, box still ticked | One soft extra line: "Many guests extend. There's no rush to return." |
| Fine print, all 3 | "Fares may be settled by a third party on the traveller's behalf." |
| Ending | After "Or stay home this time": "Of course. We'll let them know." |
| Revisit | The seventh consultant is named as no. 0017 · Lost Property 017-G, "One life, held as left" |

**Guard rails**

- The push is only ever holiday upselling. Never "nothing to go back to", never about leaving people behind.
- The Last Station's upsell is the gentlest, because that destination attracts players who feel stuck. Its payoff should land hardest: yours is the life someone wanted.
- Unticking the box or choosing home is always easy, and always rewarded.

### Clue trail

| # | Where | Clue | First read → in hindsight |
| --- | --- | --- | --- |
| 1 | Homepage footer | Visitor counter stuck on 000001 | Broken counter → you're the only one who ever comes |
| 2 | Homepage, Guest reviews | "Sometimes I think about the version of me who…", dated 1999 | Generic teaser → it was written before you arrived |
| 3 | Homepage, Meet our team | "They know exactly where you're coming from" | Sales line → they were you, once |
| 4 | Quiz Q4 | "Preferred travel year?" | Odd question → first open wrongness |
| 5 | Quiz Q5 | "A spare key I never gave back" / "A letter I never posted" | Sentimental → these are unfinished things |
| 6 | Quiz Q6 | "A ticket for a journey I never took" / "A photograph of tomorrow" | Whimsy → souvenirs from lives, not places |
| 7 | Quiz Q7 | "Myself, if that's allowed" | Whimsy → it's allowed |
| 8 | Quiz Q8 | "Nearest departure point" helper | Bad UX copy → you leave from your regret |
| 9 | Destination gadget | Stars in the sea · every road ends at No. 17 · the board turns into lives | Quirky widget → the place itself bends around you |
| 10 | Testimonial 2 | Same guest no., same date, now finishing the sentence with your road | Personalisation → they wrote this before you answered |
| 11 | Fine print | Meeting yourself, height on the doorframe, "they always ask after you" | Quirky T&Cs → the rules of visiting a life |
| 12 | Boarding pass | SEAT 17A | Random seat → matches every 17 |
| 13 | Lost Property (optional) | Your keepsake marked COLLECTED | Admin → you've already been |

### The moment

It lands on Testimonial 2. The player recognises the review from the homepage: same guest number, same date in 1999, same opening words. Now it finishes the sentence with the exact road they picked in Q8, and the reviewer wonders about the player's life. Two lines later the fine print confirms it gently, then the pass says Seat 17A.

### The ending

After Book Now, three short beats:

1. **Booking confirmed.** Thank you for travelling with Otherwhere.
2. **A note from your consultant:** You've booked a short stay in a life you didn't choose. Every Otherwhere journey is a return journey, and the way home is always open. While you're away, your own life will be held for you exactly as you left it: the washing on the line, the people who'd notice. Most travellers tell us it looks different when they get back. Better lit.
3. **Two buttons:** "Share boarding pass ▸" and, smaller underneath, "Or stay home this time ▸". The full stay-home sequence is in section 9, The new ending.

★ If `anchor=1`, the last line becomes: "You asked to come home afterwards. You're already here."

### Hidden layer: the revisit

On a return visit (localStorage remembers name, destination, keepsake and first-visit date), things change quietly. Taken together they hint that while you were away, something has been keeping your place. Nobody states it.

- **Hero:** "Welcome back, `{{name}}`. Room 17 has been kept as you left it." (No name: "Welcome back, traveller.")
- **Visitor counter:** 000002.
- **Team photo** swaps to `team-b`: a seventh consultant at the end of the row, face turned away. Caption adds: "Welcome to our newest consultant, no. 0017, who starts soon."
- **Lost Property** gains a new top row: 017-G · One life, held as left. Owner currently travelling. Please do not disturb.
- **Your destination** gains a postcard above the testimonials, signed with your initials and dated the day after your first visit (the one real-world date on the site): "Went. Loved it. Came home. Funny thing — home was the bit I couldn't stop telling people about." — `{{initials}}`, Seat 17A
- **Footer** gains "Cancel my booking". It clears localStorage and shows: "Booking cancelled. Your room will be released."

### Lost Property page

Linked quietly from the footer. A plain register table, 1999 intranet style.

**Header:** Lost Property Register. The following items were left behind on recent journeys. If something belongs to you, please contact our office during business hours.

| Ref | Item |
| --- | --- |
| 017-A | One portable CD player. Disc still inside. Nobody remembers burning it. |
| 017-B | One brass key. Fits a back door that was painted shut in 2003. |
| 017-C | One letter, sealed. Addressed in handwriting the recipient would know anywhere. |
| 017-D | One school jumper. Name tag unpicked, but carefully. |
| 017-E | One Sunday afternoon, mostly intact. Smells of cut grass. |
| 017-F | One umbrella. It never rained. |

**Footer line:** Unclaimed items are held indefinitely. Most owners never notice anything is missing.

★ After booking, the row matching your `keepsake` (A, B or C) gets a red stamp: COLLECTED.

### Rules of the fiction

- The site believes it is 1999. The only real-world date is on the revisit postcard, as a deliberate anomaly.
- Name is optional and stays in localStorage. "Cancel my booking" resets everything.
- No camera, mic, location or payment, ever. The footer and the ending both say it's a work of fiction.

## 8. Image assets for v1

v1 needs 20 images: 14 base scenes plus 6 edits (1 revisit team photo, 1 midnight beach cam, 4 bedroom variants). Put them in `/img/` with the exact filenames below. If a file is missing, show a beige placeholder box with the filename in small grey text.

**Specs**

- 4:3, 1200×900, unless noted. JPEG quality 55–65: the compression is part of the look.
- Prompt suffix used for every image: *… 1997 Kodak travel brochure photo, 35mm film, warm faded colour, soft grain, beige and teal tones, no readable text, no logos.*
- Pairs and variants were made by editing the A image, so framing matches exactly. Swaps should be instant (no crossfade) so they feel like you might have imagined it.
- Built in code, no image needed: the departure board, the street directory map, the tickets, the webcam timestamp overlay.

**Homepage**

| File | Used for | Prompt |
| --- | --- | --- |
| `home-hero.jpg` | Hero | Quiet Australian coastal town at golden hour, timber jetty, low sun on calm water, a few holidaymakers in the distance |
| `home-office.jpg` | Why book with us | Small 1990s travel agency office, beige CRT computer, brochure rack, ceiling fan, potted palm, sunlight through venetian blinds |
| `team-a.jpg` | Meet our team (first visit) | Group photo of six friendly travel consultants in teal uniforms and name badges, posed in front of a world map, one waving |
| `team-b.jpg` | Revisit only (edit of team-a) | Identical photo plus a seventh consultant at the end of the row, face turned away from camera, blank name badge |

**The Endless Summer**

| File | Used for | Prompt |
| --- | --- | --- |
| `esm-header.jpg` | Header | Seaside milk bar kiosk with ice-cream signs and a bike rack, kids' bikes leaning, long golden shadows, wall clock reading twenty to ten |
| `beachcam-a.jpg` (640×480) | Beach Cam, 6AM–9PM | High wide shot from a pole-mounted camera over a beach, low sun, long shadows, lifeguard flags, a few people on the sand, slightly soft like a 1990s webcam |
| `beachcam-b.jpg` (640×480) | Beach Cam, MIDNIGHT (edit of A) | Identical frame, same sun and same shadows, but the sea reflects a starry night sky and the people on the sand are different |
| `esm-pool.jpg` | Highlights | Empty motel pool at sunset, inflatable ring drifting, striped towels on banana lounges, nobody in frame |

**The Neighbourhood**

| File | Used for | Prompt |
| --- | --- | --- |
| `nbh-header.jpg` | Header | Leafy Australian suburban street in late afternoon, brick-and-tile houses, sprinkler on a lawn, letterboxes, a neighbour waving from a driveway |
| `room-a.jpg` | Highlight 1, before swap | Tidy teenage bedroom, single bed freshly made, window open with the curtain lifting, desk lamp switched on, nobody there, nothing on the bed |
| `room-b-discman.jpg` | Swap, keepsake=discman (edit of A) | Same room, a portable CD player with headphones resting on the pillow |
| `room-b-key.jpg` | Swap, keepsake=key (edit of A) | Same room, a brass key on the desk under the lamp |
| `room-b-letter.jpg` | Swap, keepsake=letter (edit of A) | Same room, a sealed cream envelope propped against the lamp |
| `room-b-none.jpg` | Swap, keepsake=none (edit of A) | Same room, a folded towel on the bed and a cup of tea on the desk, still steaming |
| `nbh-window.jpg` | Fine print | Kitchen window glowing at dusk seen from the footpath, a silhouette at the sink, a plate set out on the table |

**The Last Station**

| File | Used for | Prompt |
| --- | --- | --- |
| `stn-header.jpg` | Header | Heritage country railway platform at dusk, warm lamps, one timber bench, an old departure board with blank slats |
| `stn-waiting.jpg` | Highlights | Timber waiting room with a tea trolley, a single suitcase by the bench, a wall clock with no hands |

**Shared**

| File | Used for | Prompt |
| --- | --- | --- |
| `pass-flatlay.jpg` (1200×800) | Boarding pass screen background | Flat lay on a laminex table: ticket wallet, sunglasses, a portable CD player with headphones, a brass key, a sealed envelope |
| `ending-postcards.jpg` | Ending screen | Postcard spinner rack outside a newsagent, sun-faded postcards of beaches and suburbs, one slot empty |
| `lostproperty.jpg` | Lost Property header | Shelves in a small lost property office: umbrellas, a folded school jumper, a cassette, a brass key, a sealed envelope, luggage tags with blank labels |

## 9. v1.1: the hybrid expansion

v1.1 stretches a 2-minute path to about 6–8 minutes and adds a deep end for diggers. It follows the Spirited Away shape: charm, then something's off, then real unease, then a warm release. Where this section conflicts with earlier sections, this section wins.

### The four beats

| Beat | Where | Feeling |
| --- | --- | --- |
| 1. Shopfront | Homepage, Q1–5, destination page | Wonder and nostalgia, played straight |
| 2. Something's off | Q6–9, gadgets, Testimonial 2, surreal drift, also-viewed | Recognition |
| 3. Pressure | Booking flow | Genuine discomfort: someone wants this booking to go through |
| 4. Release | Stay home ending | You refuse, go home, warmth |
| Deep end | Footer pages, guestbook, hidden URLs, staff intranet, revisit | Real unease for diggers, then pathos |

The threat is always being replaced while you're away, never anything happening to you. Every return is honoured, and the deep end says so outright.

### Changes to existing sections

- **Tone rule 4** becomes: Kind before strange, until checkout. The booking flow may be uncomfortable. The ending is always kind.
- **Upsell box** moves from the destination pages to booking step 4. Each destination keeps its own upsell wording (section 5). The third-party fine print line stays on the destination pages.
- **Print boarding pass** becomes **Share boarding pass ▸**: the phone's share sheet with a PNG of the ticket, falling back to an image download, and print on desktop.
- **"Or stay home this time ▸"** becomes a proper secondary button, smaller than Share but clearly a choice.
- **Section 4:** the total is 327,680 combinations (Q8 has five answers). Percentages are unchanged.
- **New state:** `viewed[]`, `insurance`, `extend`, `home`, `guestbook`, `driftYear`, `staffUnlocked`.

**Playtime target:** main path 6–8 minutes; diggers 15+.

### The booking flow (beat 3)

Four screens between Book Now and the confirmation. A 1999 progress bar reads "Step N of 4"; on step 4 it flickers to "Step 5 of 4" for half a second. Each screen has Continue ▸ and a small ◂ Back. Nothing typed here is saved or sent.

**Step 1: Choose your seat.** "Please select your preferred seat. Window seats are popular on this route." A seat map, 6 across by 20 rows. Every seat is shaded Occupied except 17A, which glows teal and is already selected. Tapping an occupied seat shows: "Occupied (you)." After five taps: "All other seats are held by previous bookings."

**Step 2: Travel insurance.** "Protect your journey. Choose a level of cover."

- ○ **Basic.** Lost luggage and delays. Free.
- ○ **Comprehensive.** Lost luggage, delays and second thoughts. Free.
- ● **Premium** (pre-selected). All of the above, plus a qualified stand-in to look after things at home while you're away. Free.

Small print: "Stand-ins are fully briefed and know where everything is." Choosing Basic shows: "Are you sure? Most travellers choose Premium." Continue works either way.

**Step 3: Your details.** All optional.

- **Dietary requirements** — placeholder: "e.g. Mum's spag bol, if available"
- **Emergency contact: someone who'd notice you were gone** — placeholder: "Name". Once typed: "Thank you. We'll make sure they're looked after." Left blank: "That's all right. Someone will notice."
- **Special requests** — placeholder: "Anything you'd like waiting for you"

Small print: "Your details stay on this computer. We already have a copy."

**Step 4: Payment.** "Payment received with thanks."

| | |
| --- | --- |
| Fare | $0.00 |
| Paid by | ACCOUNT 0017 (THIRD PARTY) |
| Balance | NIL |

"Your fare was settled in advance by someone who'd very much like you to enjoy your stay." Then the destination's upsell box (section 5), pre-ticked. Unticking shows one line, and the untick sticks: "Are you sure? Your stand-in has been so looking forward to it." Button: **Confirm booking ▸**. "Many guests extend. There's no rush to return." shows on the confirmation screen if the box was left ticked.

### The new ending (beat 4)

The confirmation screen stays as built, with **Share boarding pass ▸** and **Or stay home this time ▸**. Staying home plays one line at a time over the postcards image, with the screen dimming slightly:

1. "Of course. We'll let them know."
2. ★ Only if Premium was chosen or the box was left ticked: "Your stand-in will be disappointed. They'll manage."
3. "Good choice. Between you and us, it's our most popular destination."
4. "Welcome home. You're luckier than you think." (`anchor=1`: "You asked to come home afterwards. You're already here.")

Then the homepage returns, a shade warmer (the sepia lifts), and the visitor counter reads 000001. Sets `home=1`.

### Travellers like you also viewed (beat 2)

Below the Book button on the results page: "Travellers like you also viewed:" with two cards for the other destinations, fully personalised. Viewing them doesn't change routing. Every page's Testimonial 2 carries the same "Guest no. 0017", which is its own clue for anyone who visits all three.

### Surreal drift (beat 2, never mentioned)

- **Time drift.** After the quiz, each page view ticks the footer copyright and "Last updated" forward a year, from 1999 up to 2004. After four ticks, the buttons quietly gain a 2003-style gloss. Staying home resets it.
- **Users online.** Footer line: "Users online: 1". After Q4 it reads 2. On Q7–9, half a second after the player taps, one answer they didn't pick briefly highlights, as if tapped by someone else. On desktop, a faint second cursor drifts over it instead.
- **Bleed-through** (text only, no new images). The beach cam's MIDNIGHT caption adds: "Next train: 17 minutes." The street directory has a tiny label at its edge: "TO THE JETTY". The departure board's row 2 on refresh 2 reads THE NEIGHBOURHOOD, platform 17, instead of SOMEWHERE YOU NEARLY WENT.

### Footer pages (deep end, level 1)

**Terms & Conditions.** A long numbered list that starts dull and drifts.

1. These terms apply to all bookings made through Otherwhere Travel Co. Pty Ltd ("the Agency").
2. Prices are in Australian dollars and include GST where applicable.
3. A booking is confirmed when the traveller receives a boarding pass.
4. The Agency acts as agent only for accommodation and transport providers.
5. Travellers must carry valid identification. Identification will be checked against the traveller you were.
6. Luggage is limited to one item of sentimental value.
7. The Agency is not liable for weather, delays or déjà vu.
8. Travellers may meet people they know, and people they were. Please be polite to both.
9. Return travel is guaranteed. The Agency cannot guarantee the traveller will want to use it.
10. While a traveller is away, their life at home may be maintained by an approved stand-in.
11. Stand-ins are vetted, briefed, and of identical height.
12. Stand-ins may not alter the traveller's relationships, finances or haircut without written consent.
13. Stand-ins must vacate the traveller's life on the traveller's return. Most do so cheerfully.
14. Bookings may be paid for by a third party. The traveller is not entitled to know who.
15. Extended stays are complimentary. The Agency is under no obligation to remind travellers they have one.
16. These terms were last updated in 1999 and will be updated again later.
17. If you have read this far, you are the kind of traveller who comes home. Thank you.

**FAQ.**

- **Can I visit more than one destination?** Yes, though most travellers find one is plenty.
- **Will I remember my holiday?** Most travellers remember the feeling. Some remember a song.
- **Can I bring my family?** Your family will be there. They may be slightly different. Everyone is lovely.
- **What happens to my life while I'm away?** It's held exactly as you left it. Premium cover includes a stand-in.
- **Who are the stand-ins?** Former travellers, mostly. They're very good with names.
- **Why is the visitor counter broken?** It isn't.
- **How do I contact my consultant?** You already know them.
- **What's your most popular destination?** Home. It always has been.

**Contact Us.** Name and message fields, Send ▸. On send: "Thank you. A consultant will be in touch." A second later, an auto-reply line: "We received your message yesterday." Office hours: 9–5, Monday to Friday, 1999.

**Privacy.** "We collect nothing. Everything we know about you, you told us, or we already knew."

### Guestbook

Footer link: "Sign our Guestbook!" Six entries, newest first:

- "Can whoever's living at my place please water the ferns." — Trev, Townsville, 1/3/99
- "Came home. House smelled different. Better, I think." — K., 28/2/99
- "Great site!! Booked the Summer one. Back next week. Probably." — Shazza, Hervey Bay, 3/2/99
- "The rail one made me ring my brother. First time in years. Thanks Otherwhere." — Lyn, Bundaberg, 22/1/99
- "Does anyone know if Room 17 is available for long stays? Asking for a friend." — (no name), 17/1/99
- "Met myself at the kiosk. We get on really well." — Dave R., Mackay, 9/12/98

The player can sign with a name and message. Their entry goes on top, dated today's day and month in 1999. On a revisit, a reply sits under it: "Thanks for coming. We kept your seat warm. — 0017"

### Hidden URLs and source comments (deep end, level 2)

Hash routes, since it's one file.

**View-source comments** in the `<head>`:

- `<!-- TODO (Margaret): fix the visitor counter. Ignore that, it's working. -->`
- `<!-- staff login moved to #staff. pw is the account number. don't write it down -->`
- `<!-- note to web guy: please stop adding a seventh person to the team photo -->`

**`#room17`:** `room-a` and one line: "Your room is ready whenever you are." On a revisit: "Your room was used while you were away. It's been cleaned."

### The staff intranet (deep end, level 3)

**`#staff`:** a grey 1999 intranet in Times New Roman. "OTHERWHERE STAFF ONLY · Authorised personnel." One field: Account number. It accepts 0017, 017 or 17. Wrong answer: "Access denied. If you are a traveller, please return to the homepage." The clues to find it: licence no. 2TA 0017, Guest no. 0017, Paid by ACCOUNT 0017, and the source comment. Four tabs:

**Noticeboard**

- "Morning tea Friday. Margaret's bringing lamingtons. Please stop asking which Margaret."
- "Reminder: never tell a traveller who paid. It upsets them, and it upsets the client more."
- "December stand-in roster is up. Several of you are standing in for yourselves. Please don't swap shifts."
- "Lost Property is full again. Unclaimed afternoons go on the back shelf."

**Memos**

- **From Sales, re: extended stays.** "Uptake on the pre-ticked box is up 40% since we moved it to checkout. Please don't call it a trap in front of travellers. It's a courtesy."
- **From Margaret, re: the 0017 account.** "The client rang again, asking whether the traveller has booked yet. I told them what I tell all of them: the traveller decides. They cried a bit. I gave them a biscuit."
- **From Management, re: returns.** "Every return journey is honoured, no exceptions. If a traveller wants to come home, the stand-in goes back to their own life. We are a travel agency, not a removalist."

**Account 0017**

CLIENT FILE · ACCOUNT 0017 · Status: WAITING

| | |
| --- | --- |
| Client | [REDACTED] ★ (shows the player's initials if a name was given) |
| Handwriting sample | "Please. I just want to see what it's like." (same handwriting font as the revisit postcard) |
| Requested | Their Tuesdays. Their kitchen. The people who'd notice. |
| Paid | In full, in advance. |
| Consultant notes | Client is from a harder line. Not a bad person, just had a rougher run. Keeps asking whether the traveller knows how lucky they are. I said probably not. Most don't. |
| Outcome | ★ Pending. If `home=1`: "Traveller declined. Client informed. Client said, 'Good. Someone should get to keep it.' Refund issued." |

**Staff**

| No. | Name | Why they stayed |
| --- | --- | --- |
| 0003 | Margaret | Came for a weekend in 1987. Liked the filing. |
| 0009 | Des | Missed my train on purpose. Still catch it most Christmases. |
| 0011 | Priya | I'm the one who came back, then came back again. |
| 0012 | Col | Stand-in coordinator. Good with names. Better with faces. |
| 0014 | Bev | Lost Property. I find things people didn't know they'd lost. |
| 0015 | Lenny | Started out as a client. Now I'm the one who explains the box. |
| 0017 | — | Vacancy. ★ On a revisit: "Starts soon." If `home=1`: "Position withdrawn." |

### Guard rails for v1.1

- The scariest thing the site ever says is that someone wanted your life. It never says anything happens to you.
- The buyer is sad, not evil. The deep end ends in pathos, and choosing home is rewarded everywhere it can be (the Outcome row, the withdrawn vacancy, the warmer homepage).
- No form here ever sends anything. Nothing typed in the booking flow is saved, except the guestbook entry, in localStorage.

## Parked for v2

- **Optional dial-up sound** on first load, muted by default.
- **A printable fax-style booking confirmation** as a second share asset.
- **More image swaps**, e.g. a Last Station platform reflection showing a different season.
- **Seasonal fourth destination** (e.g. The Snow Day), if v1 lands.
