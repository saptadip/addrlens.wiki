# AddrLens

**AddrLens** is an open-data address lookup tool for Berlin — *"Moving to Berlin? Know your neighbourhood."* Type in any Berlin address and, in seconds, see what life around it is actually like: schools and kitas, transit connections, street noise and air quality, parks and playgrounds, admin offices, and more — all built from Berlin's open public datasets (Geoportal Berlin, VBB, BVG, OpenStreetMap) rather than guesswork or listings copy.

The app is a FastAPI backend with a vanilla-JS frontend, deployed via Docker Compose behind a Cloudflare Tunnel. It ships two ways of looking at the same underlying data:

- **[Raw View](Raw-View)** — the default view. Every dataset for an address, unfiltered, organized into six tabs (Education, Amenities, Emergency, Environment, Connectivity, Others), each card sourced and attributed.
- **[Life Lenses](Life-Lenses)** — an optional "Life Lens" mode that reinterprets the same raw data into four audience-specific presets (Young Family, Newcomer, Quiet Living, Commuter), each scoring a curated set of cards green/amber/red for that audience's priorities.

## Wiki contents

- [Raw View](Raw-View) — every card in the default tabbed view, what it shows, and where its data comes from
- [Life Lenses](Life-Lenses) — every audience lens, its cards, what they signify, and their data sources
