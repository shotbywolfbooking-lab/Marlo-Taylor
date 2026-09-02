# Major Lanes Dispatching — build brief

Single-page scroll-film site (Lane A: pure GSAP + Lenis, no footage, no accounts).

## Brand
- Major Lanes Dispatching: boutique truck dispatch for owner-operators and small fleets
  running 18-wheelers. Finds and books loads, negotiates rates with brokers, vets brokers,
  handles rate confirmations / BOLs / invoicing setup, keeps the truck loaded so the driver
  never sits on a load board. Paid as a percentage of each load booked.
- Audience: owner-operators, sceptical of middlemen, phone-first. The two questions they
  have: "will you keep my truck loaded?" and "how much do you take?"
- No brand assets existed. Everything here is created from scratch.

## Concept chosen: "The Long Haul" (+ the rate-con finale from sparring)
- One vector: the camera only ever pushes forward down the lane. Night interstate,
  one-point perspective. We follow one trailer the whole way.
- Chapters: EMPTY (trailer ghosted) → BOOKED (overhead LED board announces the load, the
  trailer solidifies; fee and "one dispatcher, your number" stated inside the film) →
  the gantry run (five overhead highway signs, each one a service) → DAWN (sky grades
  night → morning) → RATE CON (the road resolves into a rate confirmation sheet that fills
  in, dispatch fee as a line item, "sign here" becomes the call to action).
- Sparring critique folded in: no invented statistics/counters; the fee and a real person
  are inside the film, not buried below it; truck stays silhouette-only; the load-board
  is never the hero image (it is the thing the customer hates).

## World
- Palette: asphalt #0B0D10 / #15181D, DOT amber #F5B301, highway-sign green #0F6A3B,
  LED amber #FFB347, dawn peach #FF8A5B → #FFD59E, paper #F3F1EA, ink #14161A.
- Type: Big Shoulders Display (display, 700–900), Barlow (body), Barlow Condensed
  (highway-sign labels). Self-hosted in /fonts.
- Logo: inline SVG lockup — two converging lane chevrons forming an M + wordmark.

## Files
- index.html (the whole site), vendor/ (gsap, ScrollTrigger, lenis), fonts/.
- CONFIG block at top of the script in index.html: phone, email, socials, form endpoint.
  Owner fills these in. Phone chip hides itself when empty.

## Do-nots
- Never narrate the mechanic in copy (no "as you scroll", no camera words). copy-gate.js
  must exit 0.
- No fabricated track-record numbers. Rate-con figures are illustrative art only.
- Respect prefers-reduced-motion. Keep ?jump= and window.__ready dev contract.
- Pinned scene ScrollTrigger is created before any ambient triggers.
