# Major Lanes Dispatching — website

A single-page scroll-film site for Major Lanes Dispatching: truck dispatch for
owner-operators and small fleets running 18-wheelers.

The whole opening is one continuous shot down a night interstate that plays as the
visitor scrolls: an empty trailer ahead, an overhead board announcing the booked load,
a run of highway signs (one per service), sunrise, and the road resolving into a rate
confirmation that becomes the call to action. Below that: services, how it works,
pricing, FAQ, and a "get dispatched" form.

## Files

| Path | What it is |
|---|---|
| `index.html` | The entire site: markup, styles, and the scroll engine |
| `vendor/` | GSAP 3.12.5, ScrollTrigger, Lenis 1.1.18 (self-hosted, no CDN needed) |
| `fonts/` | Big Shoulders Display, Barlow, Barlow Condensed (self-hosted woff2) |
| `BRIEF.md` | Design brief: concept, palette, type, do-nots |

No build step. Open `index.html` in a browser or serve the folder with any static host
(GitHub Pages, Netlify, Vercel, cPanel).

## Before going live — fill in the owner settings

Open `index.html` and find the `CONFIG` block at the top of the script (search for
`Owner settings`):

```js
const CONFIG = {
  phone: '',          // e.g. '+1 555 010 0100'  → shows a call/text button
  email: '',          // e.g. 'dispatch@majorlanes.com' → the form emails here
  formEndpoint: '',   // optional: Formspree / Basin / Getform URL for real form delivery
  social: { instagram: '', facebook: '', linkedin: '' }   // empty ones are hidden
};
```

- With only `email` set, the form opens the visitor's mail app with the details filled in.
- With `formEndpoint` set, the form posts there directly (recommended for real leads).
- Empty phone / social entries are hidden automatically, so nothing shows as blank.

## Copy to verify with the business owner

The site states the standard dispatcher model in plain terms. Confirm these match how
Major Lanes actually operates, and edit the copy in `index.html` if not:

- Fee is a single flat percentage of the line haul, quoted on day one, no setup or monthly fee.
- Brokers pay the carrier (or their factor) directly; Major Lanes never handles freight payments.
- No long-term contract.
- Equipment dispatched: dry van, reefer, flatbed, step deck, hotshot, power only.
- The sample rate confirmation (Chicago → Dallas, $2,870) is illustrative art, not a real load.

## Accessibility and motion

`prefers-reduced-motion` disables smooth scrolling, the grain layer and the entrance
animations; the scroll-driven scenes still respond directly to scroll position.
