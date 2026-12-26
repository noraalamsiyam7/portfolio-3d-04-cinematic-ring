# Portfolio Demo 04 — Cinema / Film Portfolio

Serial **04** of the portfolio demo series. **This redesign completely replaces the previous same-template (Cinematic Ring) version** — new concept, new layout, new interaction model.

## Concept
- **NEW concept name:** Cinema / Film Portfolio
- **Platform / vibe:** Old-school cinema hall — black letterbox bars, gold/red accents, blinking marquee bulbs, movie-poster project cards, showtimes booking, rolling end credits. Serif display type.
- **Demo person:** Farhan Ahmed, photographer-filmmaker, Sylhet — **fictional, clearly labelled DEMO**.

## 3D scene
- Custom canvas 3D projection (no external assets/CDN, works offline): rotating **film-reel cylinder** (segmented metallic side wall with per-segment shading, radial-gradient metallic rim/disc, 5 rotating reel holes, hub, gloss sweep, soft floor shadow) with **sprocket-holed film frames orbiting around it** in depth, under a **spotlight cone + glow**.
- Pointer/touch tilt. **DPR capped at 2** for crisp high-resolution rendering without draining mobile GPUs; fewer orbiting frames on small screens (7 vs 11).
- `prefers-reduced-motion`: single static frame, no animation loop; credits become a still list.
- Hero canvas fills its frame on desktop and phone (`clamp(330px,56vw,520px)` height, 100% width) — no clipping, tiny visual, or empty gap.

## Modules
- Fixed black letterbox bars (top/bottom) with gold microtype
- Hero with marquee-bulb dots + 3D reel scene
- Film-strip gallery: CSS repeating-gradient sprocket holes, horizontally scrollable with scroll-snap
- NOW SHOWING project cards like movie posters + genre filter (Wedding/Brand/Portrait)
- Showtimes/booking module: package chips + JS-generated next-7-days date chips + time chips → live ticket summary
- Ticket/package pricing, About the Director
- Rolling credits (CSS animation, hover/touch pause, still under reduced-motion)
- Box Office contact + sticky mobile Book/WhatsApp CTA bar

## Interaction
Genre filtering, date/time/package selection with live summary, film-strip swipe, credits pause, 3D tilt. WhatsApp CTA is a placeholder: `href="#contact"` labelled "add real number".

## Phone rules
Viewport meta with `viewport-fit=cover`; no horizontal overflow/clipping at 360–390px (film strip scrolls inside its own container only); 16px+ body; 48px+ tap targets (chips 52px, filters 48px, sticky CTA 56px); sticky mobile CTA; `prefers-reduced-motion` support; no external assets/fonts/images — CSS/SVG/canvas only.

## Replace-demo checklist
- [ ] Real name, photo, bio, city, gear list
- [ ] Real films/stills, posters, links, verified credits
- [ ] Real packages, pricing, travel/delivery rules
- [ ] Real availability calendar (replace demo date chips if needed)
- [ ] Real WhatsApp `wa.me` link + email (replace `#contact` placeholders)
- [ ] SEO title/description, OG image, domain, analytics
- [ ] QA at 360/390px + desktop, slow 4G, share preview

## Signature wow moment (masterpiece pass)
Scroll velocity spins the gold film reel and drives projector-light flicker over the scene — flick faster, spin faster. Choosing a package/date/time (or Confirm) tears the red ADMIT ONE stub off the ticket summary. Magnetic buttons + warm projector cursor glow; reduced-motion disables velocity/flicker/tear animation.
