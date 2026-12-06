# About Lockhart 2026

**What this is:** Studio Tourist for Lockhart Open Studios, Sat Dec 5 and Sun Dec 6, 2026, noon to 5 pm. It's a copy of the Austin Studio Tour app (`/ast-2026/`) with Lockhart's studios.

**Live at:** https://danceauthority.github.io/lockhart-2026/

## What's here
- `index.html`: the app. Same code as `/ast-2026/index.html` as of Dec 5, 2026, with the Lockhart changes below.
- `data.js`: the 12 studios and 24 artists. Copied by hand from the tour's site (https://lockhartopenstudio.wixsite.com/home) and its Google My Map "LOS 2026" on Dec 5, 2026. The map pins are the organisers' own.
- `config.js`: the same Firebase project as Austin (`ast-mc`).
- Icons and `manifest.json`: the home-screen name is "Lockhart Tour".

## How it differs from the Austin app
- Its phone storage keys start with `los26-` instead of `ast26-`, so the two apps don't share crews or routes on a phone.
- Crews it lists in the public directory are tagged `tour: los26`, and "Other crews out today" shows only crews with that tag. Study records carry the same tag. The database rules didn't need changing.
- The map opens on downtown Lockhart.
- Removed the East side, Family, Drinks/food, Music and Demos filters (Lockhart has no data for them) and the demo crew (its sample data is Austin studios).
- Artist cards link to the tour site, since there are no per-artist pages.
- **Getting around:** Bike, Walk or Drive, chosen on the Route tab or in the ☰ menu. The choice changes the route line on the map, travel times (each mode keeps its own pace), and the travel mode passed to Apple and Google Maps.
- **Usage study and ride path are on by default.** A one-time "Quick heads-up" (Ryan's wording) says who made the app, what it records (taps and, while sharing location, the path; no names) and that ☰ turns it off. It has OK and Turn off buttons. A line in the location-sharing prompt repeats it.

## Notes
- Studios #11 (225 Clendenen Ln, Dale) and #12 are about 7 to 8 miles north of downtown. That's a long ride out and back.
- Only #1, #10 and #11 have street addresses on the tour site. For the others, Apple Maps navigates to the map pin.

## Log
- 2026-12-05: Built and published on the morning of day 1.
- 2026-12-05: Added Bike/Walk/Drive. Usage study and ride path now on by default, without the consent pop-up.
- 2026-12-05: Heads-up pop-up back with Ryan's copy (OK / Turn off); ride path stays on by default.
- 2026-12-05: Blue "you are here" dot now appears by itself on opening when the phone already allows location, or the rider turned it on before. Turning the location switch off stops this.
- 2026-12-06: After day 1 (Ryan solo): ◎ now just shows you (no sharing pop-up); Studios list puts unvisited studios nearest first with a Go button, visited at the bottom, and a Show me card when location is off; tapping a studio fits you and it on the map with a dashed line and distance. New 'you' marker (Google-style blue dot; your initial in blue when in a crew) is in preview: add ?me2 to the link (?me2=0 turns it off on that phone).
