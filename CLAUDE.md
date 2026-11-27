# Otherwhere

A free, 5–10 minute, mobile-first browser experience: a late-1990s Australian travel agency site that quietly sells holidays in the lives you didn't live.

## Source of truth

`LORE.md` holds every line of copy, the quiz, routing, gadgets, tickets, reveal and image list. Use its copy word for word. Don't invent new copy, features or destinations; if something is missing, leave a `TODO` comment and mention it.

## Build rules

- One file: `index.html` with inline CSS and vanilla JS. No frameworks, no build step, no external requests except `/img/`.
- Static hosting (GitHub Pages). No backend, no runtime AI. State lives in localStorage only.
- Never touch camera, mic, location or payment.
- Mobile first (test at 375px wide), still fine on desktop.
- Australian English.

## Look

Late-90s travel portal: serif headings, beige and teal, thin borders, table-ish layouts, small Verdana-style body text, a slightly cramped feel. Earnest, not parody. No modern gradients, rounded cards or emoji.

## Images

All in `/img/`, filenames listed in LORE.md section 8. If a file is missing, show a beige placeholder box with the filename in small grey text. Image swaps are instant (no crossfade).

## Build order

1. Homepage
2. Quiz + routing (tie-break exactly as section 4)
3. Three destination pages with copy swaps
4. Gadgets: beach cam, street directory (SVG), departure board (CSS split-flap)
5. Boarding pass (three ticket styles) and ending
6. Lost Property page
7. Revisit layer and "Cancel my booking" reset

## v1.1 build order (LORE.md section 9)

Section 9 wins wherever it conflicts with earlier sections.

1. Booking flow (4 steps) and the upsell box move to step 4
2. New ending: Share boarding pass (Web Share API + PNG, download fallback, print on desktop) and the stay-home sequence
3. "Travellers like you also viewed"
4. Surreal drift: time drift, users online, bleed-through lines
5. Footer pages: Terms & Conditions, FAQ, Contact Us, Privacy
6. Guestbook
7. Hidden URLs and view-source comments
8. Staff intranet (#staff)

## Safety line

Staying must never read as leaving life or death. No self-harm, suicide or "not waking up" framing. Every ending lands on home.
