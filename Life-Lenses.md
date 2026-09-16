# Life Lenses

AddrLens scores every Berlin address against 20+ open datasets, then re-packages that raw data into four **Life Lenses** — curated presets that surface only the cards relevant to a specific kind of resident, in that audience's own framing. A "Raw view" also exists showing every dataset unfiltered, and a separate "Others" tab (not a lens) carries public-admin office directories (Bürgeramt, Finanzamt, Standesamt, LEA, Arbeitsagentur).

Each lens returns a fixed, ordered list of **cards** (tiles). Most cards carry a traffic-light **tier**:

- **Green** — meets the best-case threshold for that audience.
- **Amber** — meets a looser, still-acceptable threshold.
- **Red** — misses both thresholds.
- **Numeric only** (e.g. Nightlife density in Newcomer) — no green/amber/red verdict is rendered; the count itself is the fact, framed as neutral context rather than good/bad.
- **Unknown** — the underlying data source failed or returned nothing for this address (e.g. a WFS outage, a stale OSM snapshot). Unknown tiles never cite a source, since nothing was actually read.

Every card also carries a `sources` list resolved from `app/cities/berlin.py`'s attribution table — this page documents exactly which one(s) back each card, taken directly from `app/core/scoring/provenance.py`.

---

## 1. Young Family (0–6)

*"For a family with kids under 6."* Ten cards focused on daycare, health, safety and environment for a household with small children. (Card order as actually assembled: kita, playground, pediatrician, transit, supermarket, neighbourhood profile, noise, heat, air, refuge.)

| Card | What it signifies | Data source(s) |
|---|---|---|
| Kita reachability | Counts daycares within walking distance. Green if ≥3 kitas within 400 m; amber if ≥1 within 800 m; red otherwise. | Geoportal Berlin — Kindertagesstätten (dl-de/by-2.0) |
| Playground within stroller walk | Nearest playground. Green ≤400 m; amber ≤800 m; red beyond. | Geoportal Berlin — Grünanlagen (Spielplätze + Grünanlagen), dl-de/by-2.0; OpenStreetMap contributors (ODbL) |
| Pediatrician within walk | Nearest OSM-tagged paediatric doctor. Green ≤800 m; amber ≤1500 m. Community-tagged, so inner-district coverage is stronger than outer districts. | OpenStreetMap contributors (ODbL) |
| Transit stop within walk | Shortest walk to any of S-Bahn / U-Bahn / Tram / bus. Green ≤5 min; amber ≤10 min. | VBB S-Bahn & U-Bahn coordinates (CC-BY-4.0); Geoportal Berlin Tram stops (dl-de/by-2.0); OpenStreetMap bus stops (ODbL) |
| Supermarket within walk | Nearest supermarket. Green ≤5 min walk; amber ≤10 min. | OpenStreetMap contributors (ODbL) via Geofabrik |
| Neighbourhood profile (GESIx) | Shape-only, no tier — the Senate's composite health/social/employment index for the surrounding Planungsraum, shown as a quintile (1=best, 5=worst) among ~447 Berlin zones. | Senatsverwaltung — Gesundheits- und Sozialstrukturatlas, GESIx 2022 (dl-de/zero-2.0) |
| Façade noise | Road/rail/air noise at the façade (L_DEN). Green ≤55 dB (WHO guideline); amber ≤60 dB; red above. | Geoportal Berlin — Strategische Lärmkarten 2022 (dl-de/by-2.0) |
| Summer heat | Umweltatlas bioclimate class at 14:00 on a hot day. Green = "keine/geringe Belastung"; amber = "mäßige/starke Belastung"; red = severe/extreme. | Geoportal Berlin — Umweltatlas Klimabewertungskarten 2022 (dl-de/zero-2.0) |
| Air quality (NO₂) | Annual-mean NO₂ on the nearest street segment. Green ≤20 µg/m³; amber ≤40 µg/m³; red above. | Geoportal Berlin — Umweltatlas Luftreinhalteplan 2018–2025 (dl-de/zero-2.0) |
| Quiet / green refuge nearby | Composite OR: distance to a designated quiet zone, OR street-tree crown coverage %. Green if quiet zone ≤400 m OR canopy ≥10%; amber if ≤1000 m OR canopy ≥5%; red if neither. | Geoportal Berlin — Ruhige Gebiete 2018 (dl-de/by-2.0); Baumbestand Straßenbäume (dl-de/zero-2.0) |

---

## 2. Newcomer

*"First 90 days in Berlin — registration, transit, English-friendly services."* Fifteen cards for an English-speaking expat setting up a new life. (Order: Bürgeramt, rail, tram, bus, international food, coworking, English clinic, German classes, library, parcel pickup, resident parking, market, Christmas market, nightlife density, neighbourhood profile.)

| Card | What it signifies | Data source(s) |
|---|---|---|
| Bürgeramt reach | Distance to the nearest citizen-registration office (needed for Anmeldung). Green ≤1500 m; amber ≤3000 m. | Berlin ServicePortal — Bürgerämter-Standorte (service.berlin.de) |
| Rail Transit | Heavy rail only. Green if S-Bahn ≤800 m OR U-Bahn ≤500 m; amber if any rail ≤1200 m; red otherwise. | VBB S-Bahn & U-Bahn coordinates (CC-BY-4.0) |
| Tram Transit | Distance to nearest tram stop. Green ≤500 m; amber ≤1000 m. | Geoportal Berlin — BVG Ungestörtes ÖPNV-Netz, Tram stops (dl-de/by-2.0) |
| Bus Transit | Distance to nearest bus stop. Green ≤300 m; amber ≤600 m. | OpenStreetMap contributors (ODbL) via Geofabrik |
| International food | Count of international grocers + non-German restaurants within 1000 m. Green ≥6; amber ≥2. | OpenStreetMap contributors (ODbL) via Geofabrik |
| Coworking + Wi-Fi cafés | Count of coworking spaces + Wi-Fi cafés within 1000 m. Green ≥3; amber ≥1. | OpenStreetMap contributors (ODbL) via Geofabrik |
| English-speaking clinic | Distance to nearest OSM-tagged `language:en=yes` medical practice. Green ≤1000 m; amber ≤3000 m. | OpenStreetMap contributors (ODbL) via Geofabrik |
| German classes | Distance to nearest VHS branch or private Sprachschule. Green ≤1500 m; amber ≤3500 m. | OpenStreetMap contributors (ODbL) via Geofabrik |
| Public library | Distance to nearest library (VÖBB or university). Green ≤1000 m; amber ≤2500 m. | OpenStreetMap contributors (ODbL) via Geofabrik |
| Parcel pickup | Distance to nearest DHL Packstation or Deutsche Post branch. Green ≤400 m; amber ≤1000 m. | OpenStreetMap contributors (ODbL) via Geofabrik |
| Resident parking | Green if the address is inside a paid parking zone (permit priority) OR ≥400 m from any zone edge (real free parking); amber if just outside a zone edge, where visitor overflow floods the street with no permit priority for you. No red case. | Geoportal Berlin — Parkraumbewirtschaftung / Parkzonen (dl-de/by-2.0) |
| Open market | Distance to nearest permitted weekly market (Wochenmarkt). Green ≤800 m; amber ≤2000 m. | OpenStreetMap contributors (ODbL) via Geofabrik |
| Christmas Market | Count of registered Weihnachtsmärkte within 3000 m. Green ≥2; amber = exactly 1. Seasonal — the feed is populated Nov–Dec and empty the rest of the year (fetched once at server boot). | Berlin Senate — Weihnachtsmärkte-Verzeichnis, live GeoJSON (berlin.de) |
| Nightlife density | Numeric only — count of bars/clubs/pubs within 1 km. No verdict: dense nightlife reads as positive for some newcomers, negative for others. | OpenStreetMap contributors (ODbL) via Geofabrik |
| Neighbourhood profile (GESIx) | Shape-only, same Senate composite index as the Young Family card. | Senatsverwaltung — GESIx 2022 (dl-de/zero-2.0) |

---

## 3. Quiet Living

*"For someone who wants a calm, low-noise home."* Nine cards; noise and air are shared with Young Family, and the composite "refuge" card is split back into its two component signals (quiet zone, street trees) so each stands on its own.

| Card | What it signifies | Data source(s) |
|---|---|---|
| Façade noise | Same L_DEN reading and 55/60 dB thresholds as Young Family. | Geoportal Berlin — Strategische Lärmkarten 2022 (dl-de/by-2.0) |
| Air quality (NO₂) | Same reading and 20/40 µg/m³ thresholds as Young Family. | Geoportal Berlin — Umweltatlas Luftreinhalteplan 2018–2025 (dl-de/zero-2.0) |
| Nearest quiet zone | Distance to a designated "Ruhige Gebiete" (§47d BImSchG) zone, standalone (not OR'd with trees). Green ≤400 m; amber ≤1000 m. Note: state forests like Grunewald are NOT on this list, so an address next to one can still read red. | Geoportal Berlin — Ruhige Gebiete 2018 (dl-de/by-2.0) |
| Street tree canopy | Crown-coverage % of registered street trees around the address. Green ≥10%; amber ≥5%; red below. (Street trees only — not park or private-garden trees.) | Geoportal Berlin — Baumbestand Straßenbäume (dl-de/zero-2.0) |
| Speed limit at your street | Nearest posted speed-limit exception. Green ≤30 km/h; amber = default 50 km/h (no exception nearby, reported honestly rather than "unknown"); red >50 km/h. | Geoportal Berlin — Tempolimits (dl-de/zero-2.0) |
| Distance to arterial road | Distance to the nearest arterial/supra-local road, a proxy for traffic noise & dust exposure. Green ≥150 m; amber ≥50 m; red closer. | Geoportal Berlin — Übergeordnetes Straßennetz (dl-de/zero-2.0) |
| Rail-track proximity | Distance to nearest S-Bahn/U-Bahn station as a track-noise proxy. U-Bahn is always green (mostly underground); S-Bahn: green ≥400 m, amber ≥200 m, red closer. | VBB S-Bahn & U-Bahn coordinates (CC-BY-4.0) |
| Nightlife within 300 m | Inverse framing of the Newcomer nightlife card — fewer venues is greener here. Green ≤3 venues; amber ≤8; red above. | OpenStreetMap contributors (ODbL) via Geofabrik |
| Neighbourhood profile (GESIx) | Shape-only, same Senate composite index. | Senatsverwaltung — GESIx 2022 (dl-de/zero-2.0) |

---

## 4. Commuter

*"For someone who needs a fast, reliable daily commute."* Ten cards, reusing the transit/parking data feeds from the other lenses but with tighter, commute-tuned thresholds, plus new mobility signals (cycling, car-sharing, EV charging, airport reach).

| Card | What it signifies | Data source(s) |
|---|---|---|
| S+U-Bahn reach | Heavy rail, tighter than Newcomer's version (a 12-min walk twice daily adds up). Green if S-Bahn or U-Bahn ≤500 m; amber if any rail ≤900 m. | VBB S-Bahn & U-Bahn coordinates (CC-BY-4.0) |
| Tram reach | Distance to nearest tram stop. Green ≤400 m; amber ≤800 m. | Geoportal Berlin — Tram stops (dl-de/by-2.0) |
| Bus reach | Distance to nearest bus stop. Green ≤250 m; amber ≤500 m. | OpenStreetMap contributors (ODbL) via Geofabrik |
| Regional rail reach | Distance to the nearest curated RE/RB regional-rail platform (which platform your commuter train actually stops at, not just any S-Bahn stop it passes through). Green ≤1200 m; amber ≤2500 m. | VBB station coordinates (curated RE/RB list, CC-BY-4.0) |
| Cycling network reach | Distance to nearest dedicated cycleway (OSM `highway=cycleway` only — painted lanes on shared roads don't count). Green ≤100 m; amber ≤300 m. Reports "unknown" rather than red if the weekly OSM snapshot predates this data bucket. | OpenStreetMap contributors (ODbL) via Geofabrik |
| Resident parking | Same Parkraumbewirtschaftung logic as Newcomer's card, framed for a car-owning commuter. | Geoportal Berlin — Parkraumbewirtschaftung / Parkzonen (dl-de/by-2.0) |
| Car-sharing reach | Count of fixed SHARE NOW / Miles / WeShare pickup points within 500 m. Green ≥3; amber ≥1. Free-floating zones are not modelled — only station-based pickups. | OpenStreetMap contributors (ODbL) via Geofabrik |
| EV charger reach | Count of public EV chargers within 500 m. Green ≥2; amber ≥1. | OpenStreetMap contributors (ODbL) via Geofabrik |
| Airport reach (BER) | Straight-line distance to Berlin Brandenburg Airport — a rough exposure signal, not a routed travel time. Green ≤20 km; amber ≤35 km. | Curated coordinate — Berlin Brandenburg Airport (BER), public landmark |
| Neighbourhood profile (GESIx) | Shape-only, same Senate composite index. | Senatsverwaltung — GESIx 2022 (dl-de/zero-2.0) |

---

## Cross-lens reuse

A handful of underlying signals feed more than one lens, just re-framed or re-thresholded per audience:

- **Neighbourhood profile (GESIx)** appears in all four lenses (`gesix`, `gesix_newcomer`, `gesix_quiet`, `gesix_commuter`) — same Senate dataset every time, shape-only (no tier).
- **Noise** and **Air quality** are identical readings and thresholds in Young Family and Quiet Living.
- **Refuge** (Young Family) is the OR-composite of the two signals that Quiet Living reports separately as **Nearest quiet zone** and **Street tree canopy**.
- **Transit** (rail/tram/bus) appears with different thresholds in Young Family, Newcomer, and Commuter — same VBB/OSM feeds, different green/amber cutoffs and framing ("first 90 days reach" vs. "daily commute").
- **Nightlife** is the same OSM count in Newcomer (numeric-only) and Quiet Living (inverted — fewer is greener).
- **Resident parking** (Parkraumbewirtschaftung) appears in both Newcomer and Commuter with the same two-tier (no-red) logic.

## Not a lens: the Others tab

Bürgeramt, Finanzamt, Standesamt, LEA and Arbeitsagentur are surfaced as plain directory cards on the raw-view "Others" tab, not gated behind a Life Lens. Only Bürgeramt is also reachable via WFS/BOD data; the other four are small, stable curated directories maintained by hand in `app/cities/berlin.py` (annual manual refresh).

### References

Source files for this page: `v0.1/app/cities/berlin.py` (card labels + thresholds + attribution table), `v0.1/app/core/lenses/*.py` (tile assembly order per lens), `v0.1/app/core/scoring/tiers.py` (tier boundary logic), `v0.1/app/core/scoring/provenance.py` (card → data-source mapping).
