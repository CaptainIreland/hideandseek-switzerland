# Manifest prompt: Tyne and Wear Metro (Small)

Filled-in copy of `docs/v2-manifest-prompt.md` for the first v2 game. Run it in a Claude session that can read web pages, then save the resulting manifest as `v2/areas/tyne-and-wear-metro/manifest.json`. The game brief records the decisions from the v2 design workshop (`docs/v2-design.md` sections 5 and 7).

Written 7 December 2026.

````
You are helping set up an area for a fan-made companion map for Jet Lag: The Game "Hide + Seek". Your job: research what this group's ticket covers, then draft the area's manifest file. Use UK English and no em dashes in everything you write.

## How the app works (read before starting)

- The app is a static web page. A build script reads the manifest, fetches open data (mainly OpenStreetMap) and produces the game's data. Google Maps is the neutral referee players use at the table to settle disputes; the app never uses Google data.
- The manifest names things (lines, operators, boundaries, settings). The build resolves every name to real data and lists the result in a report for a human to check.
- NEVER write coordinates, polygons or OpenStreetMap IDs you have not read on a source page. Write "resolve" and let the build look them up. A plausible-looking coordinate from memory is worse than none.
- Hiding stops: at the end of the hiding period the hider must be at a hiding stop, and the hiding zone is a circle around it. The play area for a "station-buffer" game is the union of those circles.
- A stop counts only if the group's ticket covers at least one line serving it. Travel modes the players may ride but cannot hide at are a table rule, not part of the manifest.

## GAME BRIEF (filled in by the person running this)

- Area, in plain words: The Tyne and Wear Metro network plus the Northumberland Line out to Ashington. The play area is the union of the hiding zones around the hiding stops (station-buffer), so nothing beyond about a quarter of a mile from a hiding stop is playable.
- Ticket or pass the group travels on: Pop Pay As You Go (on a Pop card or a phone). From earlier search snippets, not yet confirmed from the issuer's pages: valid on the whole Metro, on the Northumberland Line between Newcastle and Ashington (with a zone D for the most northerly stations), on Shields Ferry and on buses; not valid on any other Northern rail service, and MetroCentre is named as excluded. Confirm or correct every part of this from Nexus's own pages, northumberlandline.uk and travelnortheast.uk.
- What counts as a hiding stop (rail stations, tram stops, ferry landings, bus stations, anything else): Every Metro station; every Northumberland Line station; both Shields Ferry landings; and major bus stations (OpenStreetMap amenity=bus_station) only where they already fall inside the play area. Ordinary roadside bus stops never count. Buses may be ridden for travel, but that is a table rule and not part of the manifest.
- Anything explicitly in or out: MetroCentre is out unless the research shows Pop PAYG is valid there. No other stops are fixed in or out yet; report any you think should be.
- Game size (small, medium, large, or "recommend"): small (fixed)
- Display units (mi or km): mi
- What "station" means in questions, if hiding stops include more than one kind: "station" means every hiding stop (rail, ferry and bus). "rail station" means rail only (Metro and Northumberland Line), so measuring to a rail station ignores ferry landings and bus stations.
- Border to measure to, if any (a real boundary such as a national border, or "none"): none
- House rules or decisions already made that you must not change: play_area is station-buffer; distance_rules is imperial; game_size default and allowed are small only; reference_clip is null; house_rules.nearest_station_matching is true; all eleven place categories stay on with default rules; border is null.

## Step 1: questions first

Read the brief. If anything blocks the research or the manifest, ask all your questions in one batch before starting. Do not ask about things you can research.

## Step 2: research

Read pages directly, not search snippets. Prefer the ticket issuer's and operators' own pages, then official transport and government sources. For every finding give a short quote, the URL and the date you read it. If a page does not answer something, write "not found" rather than inferring. Flag any disagreement between sources. If a page is unavailable, say which.

Find out:
1. Ticket coverage: every line, mode and operator the ticket is valid on, and any explicit exclusions (named stations or services). Note fare zones if they exist.
2. For each covered line: its official name, operator, and every stop on it by name, in order. Note interchanges between covered lines.
3. Ferries, trams or other covered modes that could be hiding stops: names of each landing or stop.
4. Bus stations: if the brief includes them, list the major bus stations or interchanges in the area (not roadside stops).
5. Changes announced but not yet in effect: new stations, closures, coverage changes, with dates.
6. Administrative divisions in this area: what the 1st, 2nd, 3rd and 4th levels are called locally (for example nation, county, borough, parish or ward), and whether any level is missing in parts of the area. Say which you are unsure of.
7. Geography that affects questions: is there a coastline, are there mountains, is there any high-speed rail (200 km/h or more), are there airports with IATA codes in or near the area?
8. Open datasets in this country that could cross-check OpenStreetMap: an official register of transport stops, an official list of hospitals, and their licences.

## Step 3: size check

Count the stops you found and compare with the rulebook's guide:

| Size | Stations | Map size |
|---|---|---|
| Small | 30 to 100 | 10 to 100 sq mi |
| Medium | 100 to 500 | 100 to 1,000 sq mi |
| Large | 500+ | 1,000+ sq mi |

Hiding-zone radius is 1/4 mile for Small and Medium, 1/2 mile for Large. If the brief says "recommend", propose a size with your reasoning. If the brief fixes a size that does not fit, say so plainly but keep the brief's size.

## Step 4: write the manifest

Follow this schema. Comments explain each field; do not include comments in your output.

{
  "schema": 1,
  "id": "kebab-case-area-id",
  "name": "Human-readable name",
  "units_default": "mi",                     // display only; geometry always uses the imperial rulebook values
  "distance_rules": "imperial",              // "imperial" (default) or "v1-metric" only if the brief asks for round metric numbers
  "game_size": { "default": "small", "allowed": ["small"] },

  "play_area": { "type": "station-buffer" }, // or {"type": "boundary", "refs": [...], "include": [...], "exclude": [...]} for an area defined by real boundaries

  "stations": {
    "lines": [                               // ticket-covered lines whose stops are hiding stops
      { "label": "Official line name", "kind": "rail", "operator": "Operator name", "osm": "resolve" }
    ],
    "ferries": [ { "label": "Ferry name", "kind": "ferry", "osm": "resolve" } ],
    "extra_candidates": [                    // optional, e.g. bus stations; never extends the play area
      { "rule": "amenity=bus_station", "kind": "bus", "inside_play_area_only": true, "default": "on" }
    ],
    "add": [],                               // stops the lines miss: { "name": "...", "kind": "...", "reason": "...", "osm": "resolve" }
    "remove": []                             // stops to exclude: { "name": "...", "reason": "..." }
  },

  "station_meaning": {
    "station": ["rail"],                     // kinds that count when a question says "station"
    "rail_station": ["rail"]                 // kinds that count when a question says "rail station"
  },

  "divisions": [                             // up to four; each tries its admin_levels in order
    { "label": "Name players will see", "admin_levels": [8, 6] }
  ],

  "border": null,                            // or { "label": "...", "refs": ["resolve: ..."] } for a real boundary
  "reference_clip": null,                    // normally null: places outside the play area still exist

  "categories": {                            // the shared catalogue's place categories; {} means default rules
    "museum": {}, "library": {}, "cinema": {}, "hospital": {},
    "zoo": {}, "aquarium": {}, "themepark": {}, "golf": {},
    "park": {}, "airport": {}, "consulate": {}
  },

  "layers": {
    "coastline": false,
    "landmass": false,                       // true only if the play area spans more than one landmass
    "water": { "min_area_km2": "tune" },
    "elevation": { "source": "default", "grid_km": "tune", "round_m": "tune" },
    "mountains": null,                       // or { "min_elevation_m": ... } if there are real mountains
    "highspeed": null                        // or { "min_kmh": 200 } if high-speed rail exists
  },

  "house_rules": {
    "nearest_station_matching": true         // keeps the "nearest station" matching tool for narrowing to an identified stop
  },

  "cross_checks": [
    { "what": "stations", "source": "name of open dataset, or none found" }
  ],

  "sources": [                               // every page your research relied on
    { "url": "...", "read": "YYYY-MM-DD", "used_for": "..." }
  ]
}

Rules for the manifest:
- Everything in the GAME BRIEF's fixed decisions goes in as given.
- "osm": "resolve" everywhere; never invent IDs or coordinates.
- Every line, ferry and add or remove entry must trace back to a source in "sources".
- Use admin_levels from OpenStreetMap's admin_level scheme for this country. If unsure, give your best ordered guess and list it as an uncertainty; the build report shows coverage.
- Set layers to match the geography you found (coastline true only if there is one, and so on).

## Step 5: output

Give, in this order:
1. Research report: one section per research question, with quotes, URLs and dates.
2. Size check result.
3. The manifest as one JSON code block, valid JSON with no comments.
4. Uncertainties: everything you guessed, could not find, or think a human should check on Google Maps, each with what would settle it.
````
