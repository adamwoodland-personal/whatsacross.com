# What's Across

**Live: <https://whatsacross.com/>** (formerly nearest.land)

Click any coastline on a 3D globe and see which country lies across the water in every
direction. Every compass bearing (sampled each 0.25°, or 0.1° in high detail - 1,440 or
3,600 directions) is followed along a great circle to its first landfall.
Free, runs entirely in your browser, no account, no adverts.

## What it does

- Pick a point on any coast (click, tap, a preset, or your device location). The point snaps to
  the water's edge.
- You get a north-up polar chart of fine wedges coloured by the country you'd reach in
  that direction, blank where land is in view. Below it, one row per sector clockwise from
  north with the bearing range and the nearest distance.
- The great-circle paths are drawn on the globe; hover a wedge, a row or a path and the three
  highlight together, with a tooltip giving country, bearing and distance.
- Paths continue past the antipode until they hit land. The antipode itself is marked and
  named.
- Country names on the globe, decluttered by zoom; crisp vector coastlines at any zoom.
- **Share this view** — every pick puts `#at=lat,lon` in the address bar: a fragment, which
  browsers never send to the server, so a place you looked up stays out of its logs (older
  `?at=lat,lon` links still open). The Share button uses the native share sheet where available,
  otherwise copies the link. The exception is a pick from your device location (Anywhere / Over
  land): it is never written to the address bar, and **Share this area** sends only the area,
  rounded to 0.1° (about 11 km). "Weather here" opens weathermodels.app, a separate site, with the
  point (or, from your device location, the rounded area), also after a `#`.
- **Three modes** — *Coast* (default) snaps to the water's edge and follows each direction across
  the sea; *Anywhere* starts from the exact point, on land or at sea, and follows each direction
  to the first land that isn't the country you're in (from Berlin, east is Poland at 80 km);
  *Over land* is the same but never crosses water.
- **Daily puzzle** - one mystery shore per UTC day, the same for everyone: guess where it is
  from its view alone, six tries, Worldle-style emoji share.
- **Show Me** (phones with a compass) — stand by the sea, tap it, and as you turn the phone the
  panel names the country across the water in the direction you face.

Why great circles: "straight out to sea" on a sphere is not a line of latitude. That is why
parts of the US east coast face Australia and Land's End faces Brazil.

## How it works

All client-side, no backend:

1. Natural Earth 1:10m country polygons (via [world-atlas](https://github.com/topojson/world-atlas),
   public domain, 3.7 MB TopoJSON) are decoded with topojson-client and rasterised onto a
   4096×2048 equirectangular canvas in id-encoded colours, giving a country index at ~10 km
   cells. Canvas anti-aliasing is handled with a checksum channel; antimeridian-crossing
   polygons are unwrapped and drawn at three offsets; the polar cap south of 83.5°S is painted
   as Antarctica because the dataset stops there. Islands smaller than a cell (Tristan da Cunha,
   Bermuda, Easter Island, atolls) are stamped in directly so they are never lost.
2. The clicked point snaps to the nearest water cell touching land.
3. Each bearing is walked along its great circle (3 km steps near the shore, 8 km beyond) until
   the first land cell — a full circle if needed. Land within 20 km counts as "land in view".
   Bearings are sampled every 0.25° (1,440 of them). On a sphere neighbouring bearings are
   R·sin(d/R)·0.25° apart at distance d - about 20 km at 5,000 km, at most 28 km a quarter of
   the way round, about 20 km again at 15,000 km and closing to nothing at the antipode - so a
   distant island narrower than that can fall between two bearings. At 0.1° the gap is at most
   ~11 km, about one raster cell, so the ~10 km grid is then the limit rather than the sampling.
4. The globe is [three.js](https://threejs.org/) (vendored in `lib/`): an 8192-wide texture where
   the GPU allows, coastlines and borders as line geometry, HTML labels projected per frame.

The whole analysis takes ~30 ms per pick. Results are inherently approximate — see the
[coastline paradox](https://en.wikipedia.org/wiki/Coastline_paradox), which the page explains.

Installable PWA (`manifest.json`, `sw.js`): the dataset and code are precached, so it works
offline once loaded. Hosted as static files on S3 behind CloudFront with a strict
Content-Security-Policy (`script-src 'self'`).

The guide at `across/index.html` ("What's directly across the ocean", 53 coastlines grouped by region) is generated from the real engine by the scripts in the author's working folder; it and `404.html` share `guide.css`, and `img/` holds real screenshots of the globe.

## Licence

MIT for this project's own code — see [LICENSE](LICENSE). Bundled: three.js (MIT),
topojson-client (ISC), Natural Earth data via world-atlas (public domain / ISC).

Built by Adam Woodland with the assistance of AI (Anthropic Claude).
