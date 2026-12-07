# Hide + Seek v2: design brief

Status: design agreed with Mark in a workshop session (5 to 7 December 2026). No code has been written. This document is the brief for a later build session, and it should be enough on its own to build from. Where a decision changed during the workshop, only the final version is recorded here, with the earlier version noted under "Superseded".

The v1 context lives in `CLAUDE.md` (house rules, question semantics, performance traps). Read it first: v2 keeps the v1 deduction engine and its semantics unless this document says otherwise. `work-brief.md`, mentioned in the original workshop prompt, does not exist in the repository or its git history.

## 1. Goal

v1 is a companion map for Jet Lag: The Game "Hide + Seek" built only for Switzerland. v2 builds a game for any area someone defines, caches each built area so every player loads the same data, and makes game size (Small, Medium, Large) a per-game setting.

First real use: a Small game on the Tyne and Wear Metro and the lines the Pop card covers (see section 5).

Build only for Mark's group. Section 15 records what public use would need, without building it.

## 2. Summary of decisions

| # | Topic | Decision |
|---|---|---|
| 1 | Data source | Open data (OpenStreetMap (OSM) plus official open datasets) is the source of record. No Google Maps Platform API calls at all. Google Maps is the neutral referee at the table, via plain links. |
| 2 | Area input | One JSON area manifest per area. A Claude chat may write the manifest, but never boundary coordinates. |
| 3 | Play area | For the Metro game: the union of hiding zones around the counted stations (X = hiding-zone radius). |
| 4 | Station set | Named ticket-covered lines in the manifest, resolved from OSM route relations, plus explicit add and remove lists. |
| 5 | Extra candidates | OSM `amenity=bus_station`, inside the play area only (never extends it). |
| 6 | Setup tailoring | Players toggle build candidates (stations and places) during setup. Shared, keyed by OSM ID, locked at Start game. |
| 7 | Admin divisions | Each game division maps to an ordered fallback list of OSM `admin_level` values plus a player-facing label. Build reports coverage. |
| 8 | Border question | Measures to a real boundary the manifest names, never the play-area edge. None named: greyed out. |
| 9 | Other layers | Coastline implemented; water as v1; transit lines from OSM routes; elevation from a global open model by default; mountains and high-speed rail as manifest thresholds. |
| 10 | Reference world | The real world, nothing clipped, unless the manifest names a clip boundary. |
| 11 | Place categories | Shared catalogue of OSM tag rules plus an optional per-category quality signal, leaning towards inclusion. |
| 12 | OSM gap check | Cross-check against a second open dataset where one exists, human review, manifest add list. |
| 13 | Mid-game misses | Hidden amendment flow, typed agreement, affected clues switched off for re-answer, permanent banner. |
| 14 | Game size | Per game, manifest gives default and allowed sizes, chosen in setup, locked at Start game. |
| 15 | Practice | Explicit Start game button. Before it, clues are practice and nothing is locked. |
| 16 | Cache and hosting | Immutable builds committed under `areas/`, served by GitHub Pages, built by GitHub Actions through a reviewed pull request. |
| 17 | Cost | No running data cost. v1's Google cost does not recur. |
| 18 | v1 | Frozen as a legacy copy at its current address. |

## 3. Google Maps Platform terms: why Google data was dropped

Checked on 5 December 2026 against the Google Maps Platform Service Specific Terms (last modified 24 November 2026) and Terms of Service (last modified 26 August 2026):

- Place IDs may be cached indefinitely.
- Places latitude and longitude may be cached for at most 30 consecutive calendar days, then deleted (Places section 15.3).
- Nothing else may be cached: "Customer will not cache Google Maps Content except as expressly permitted". The Terms also forbid "copy and save business names, addresses, or user reviews" and "pre-fetch, index, store, reshare, or rehost Google Maps Content".
- "Customer must not use Google Maps Content from the Places API in conjunction with a non-Google map" (section 15.2). v1 draws on Leaflet with OSM tiles.
- Using "latitude/longitude values from the Places API as an input for point-in-polygon analysis" is listed as forbidden content creation. The whole deduction engine does this.

v1 breaches all four. Switching to a Google basemap would not fix the storage and analysis clauses. Using Google Places as an audit to find OSM gaps was also rejected: adding places because Google listed them is creating content from Google content, and storing their names is caching.

Plain Google Maps links (`https://www.google.com/maps/search/<name>/@<lat>,<lng>,17z`, as `gmapsLink()` in v1 builds) are not API calls, need no key and cost nothing. They stay.

Pricing found by search only (developers.google.com was unreachable, so unconfirmed): Nearby Search Pro, 5,000 free calls a month then $32 per 1,000; Enterprise, 1,000 free then $35 per 1,000. v1's Swiss build took about 5,200 requests, and Mark paid for it with credits on a new account. Recorded as history only.

## 4. Area manifest

One JSON file per area, at `v2/areas/<area-id>/manifest.json`. A Claude chat is good at writing this file (references, line names, settings) and bad at boundary coordinates, so geometry always comes from authoritative sources resolved by the build, never from coordinates typed into the manifest. A raw GeoJSON file is allowed as an escape hatch for a hand-drawn area.

Illustrative schema. The build session finalises field names. Values marked "resolve" are looked up by the build and confirmed in the report, not trusted from the manifest author.

```json
{
  "schema": 1,
  "id": "tyne-and-wear-metro",
  "name": "Tyne and Wear Metro",
  "units_default": "mi",
  "distance_rules": "imperial",
  "game_size": { "default": "small", "allowed": ["small"] },

  "play_area": { "type": "station-buffer" },

  "stations": {
    "lines": [
      { "label": "Tyne and Wear Metro", "kind": "rail", "osm": "resolve" },
      { "label": "Northumberland Line", "kind": "rail", "osm": "resolve" }
    ],
    "ferries": [ { "label": "Shields Ferry", "kind": "ferry", "osm": "resolve" } ],
    "extra_candidates": [
      { "rule": "amenity=bus_station", "kind": "bus", "inside_play_area_only": true, "default": "on" }
    ],
    "add": [],
    "remove": []
  },

  "station_meaning": {
    "station": ["rail", "ferry", "bus"],
    "rail_station": ["rail"]
  },

  "divisions": [
    { "pad": 1, "label": "Nation", "admin_levels": [4] },
    { "pad": 2, "label": "County", "admin_levels": [6] },
    { "pad": 3, "label": "Council area", "admin_levels": [8, 6] }
  ],

  "border": null,
  "reference_clip": null,

  "categories": {
    "museum": {}, "library": {}, "cinema": {}, "hospital": {},
    "zoo": {}, "aquarium": {}, "themepark": {}, "golf": {},
    "park": {}, "airport": {}, "consulate": {}
  },

  "layers": {
    "coastline": true,
    "landmass": false,
    "water": { "min_area_km2": "tune" },
    "elevation": { "source": "default", "grid_km": "tune", "round_m": "tune" },
    "mountains": null,
    "highspeed": null
  },

  "house_rules": { "nearest_station_matching": true },

  "cross_checks": [
    { "what": "stations", "source": "resolve (UK: NaPTAN, assumption)" },
    { "what": "hospital", "source": "resolve (UK: NHS list, assumption)" }
  ],

  "sources": [ { "url": "...", "read": "YYYY-MM-DD", "used_for": "..." } ]
}
```

Manifests are drafted with the prompt template in `docs/v2-manifest-prompt.md`, which researches ticket coverage first and records its sources in `sources`. Each area keeps the prompt that made it beside its manifest (`v2/areas/<area-id>/manifest-prompt.md`). The Metro game's filled-in prompt is already there. Keep the template's schema in step with this one.

`play_area.type` options:

- `station-buffer`: the union of hiding zones around the counted stations. Used by the Metro game.
- `boundary`: one or more OSM relation IDs or official area codes, with include and exclude lists.
- `geojson`: a committed GeoJSON file, for a hand-drawn area.

Rejected: a raw chat-generated polygon (a chat produces plausible but inaccurate vertices, which is what house rule 3 exists to prevent); admin references alone (the Metro game crosses the Tyne and Wear county line to reach Ashington); a pure station-network definition without a manifest (no home for game size and other settings).

## 5. Stations and the play area

### Which stations count

A station counts if at least one ticket-covered line in the manifest serves it. This is v1's house rule 5 in general form. The build resolves the named lines to stations from OSM route relations, so stations come from line membership, not geography, which avoids the circularity of using stations to build an area that also filters stations.

**Hiding spots and travel are separate.** The station set defines where the hider can hide and therefore the play area. Which modes players may ride while moving is a table rule the app does not model.

### Metro game

The group travels on Pop Pay As You Go (PAYG). First found by search, then confirmed on 7 December 2026 by a Cowork run of the manifest prompt, which read Nexus, Travel North East and Northumberland Line pages directly (sources listed in the manifest's `sources`):

- Pop PAYG covers the whole Metro network.
- It covers the Northumberland Line, Newcastle to Ashington, every station (Seaton Delaval, Newsham, Blyth Bebside, Bedlington, Ashington), with a new zone D for the most northerly stations. Interchange with the Metro is at Newcastle and Northumberland Park.
- It does **not** cover any other Northern service. MetroCentre is named as not covered, so it is out. Some Sunday Northumberland Line trains run through to MetroCentre, so an OSM route relation may include it: the manifest removes it explicitly.
- It covers Shields Ferry and buses.

Metro game hiding stations: Metro, Northumberland Line, the two Shields Ferry landings, and bus stations tagged `amenity=bus_station` that fall inside the play area. The Metro has 60 stations on two lines (Green and Yellow), which the manifest lists separately so transit-line matching can tell them apart. The Northumberland Line adds six new stations, with fare zones A to D. Expect roughly 66 rail stops plus two ferry landings plus the bus stations, inside Small's 30 to 100 range.

Announced but not in effect, and not in the manifest: a new North Shields ferry landing at the Fish Quay, and a proposed Metro extension to Washington. If either opens before a game, update the manifest and rebuild.

Rejected: Metro only (drops wanted stations); every station of any type in the area (circular, and pulls in lines the ticket does not cover); every Pop bus stop (thousands of stops, the play area explodes, and OSM bus stop data is hard to check on Google Maps); bus terminals extending the area (would need an outer search boundary, and Pop buses run well beyond Tyne and Wear).

### Play area

`station-buffer` area = union of circles of the hiding-zone radius around every station that is switched on after tailoring. The app recomputes it client-side when size or tailoring changes during setup, which is cheap. Because the play area depends on the radius, the radius cannot be a free setting mid-game as `z` is in v1: it is fixed by the chosen game size and locked at Start game.

## 6. Setup, tailoring, practice and Start game

### States

1. **Setup and practice** (before Start game):
   - game size and tailoring are editable;
   - clues may be added to strategise and are labelled as practice;
   - share links from this state carry a practice flag.
2. **Live game** (after Start game):
   - size and tailoring are locked;
   - Start game generates the live share link;
   - practice clues are kept in a separate saved slot, not mixed into the game, so players can return to them.

Superseded: an earlier decision locked setup at the first clue entered. Mark replaced it with Start game so players can strategise with clues before the game without locking anything. Rejected alternative: lock at first clue and unlock when all clues are cleared (locks by accident, and clearing loses strategy work).

### Tailoring

- The build keeps every candidate it found (stations, bus stations, places), each with a manifest default of on or off.
- In setup, players toggle candidates only. Adding something the build never found means editing the manifest and rebuilding.
- Removing a station can shrink the play area. The app shows the area change before confirming.
- Tailoring is shared state: it goes into the share link and the fingerprint. Private per-player tailoring was rejected, because maps would disagree on answers.
- Stations and places are keyed by OSM ID (type plus number, such as `node/123`), not by nearest coordinate as in v1.
- Place tailoring works exactly like station tailoring. Mark chose this over the alternative of manifest-only place changes. Toggling a place changes every "nearest" answer in that category, which is why it locks at Start game.

Tailoring is game setup and is distinct from v1's `station-block` clue, which is a mid-game deduction and keeps its v1 semantics.

## 7. Question catalogue

General principle: the app no longer hard-codes a question list. Each question type declares the data it needs, the manifest enables it, the build produces the data, and any question without its data stays greyed out (as v1 already does for districts).

### Administrative divisions (replacing canton, district and municipality)

- Each game division names the **investigation book number** it answers (`pad`: 1 to 4, because the pad asks "1st admin division" and so on by number) and maps to an **ordered fallback list** of OSM `admin_level` values plus a label shown to players. A pad number with no entry is a valid null answer, as the rulebook allows ("some places have no fourth administrative division").
- A division that is the same everywhere in the play area (for example the nation in a Metro game) is still offered, and the app says its answer is always "same" here rather than hiding it. For example, `{"label": "Council area", "admin_levels": [8, 6]}` means a district where one exists, otherwise a unitary authority.
- For a point, the division is the first level in the list with a polygon containing it. Matching compares polygon identity, so mixed levels are fine.
- The build report shows, per division, the share of the play area covered and where the gaps are, so a gap is found before the game, not during it.
- The 1st and 2nd divisions also supply "measure to division border" questions, replacing v1's canton border and district border. The investigation book lists border measuring for the 1st and 2nd divisions only, so the 3rd and 4th get matching but not border measuring.
- The catalogue supports up to **four** divisions. The rulebook defines 1st to 4th, notes that "some places have no fourth administrative division", and leaves seekers to clarify ambiguity. v1 only had three. A point with no polygon at any level in its list is a valid null answer, as v1 already treats abolished Swiss districts.

Why a fallback list: a test on a UK-wide game showed one level per division fails. Per search results (the OSM wiki was blocked, so unchecked): the four nations are level 4; English regions now carry `boundary=statistical`, so level 5 may be empty; unitary authorities have no separate level 8 district; English parishes (level 10) are absent across most cities. Rejected: one level per division, auto-picking levels (meaningless labels to players), hard-coded UK levels (breaks "any area").

### Border

The border question measures to a real boundary named in the manifest's `border` field, for example national borders in a UK-wide game. With none named it stays greyed out. It never measures to the play-area edge: in a corridor-shaped area every point lies within about one radius of the edge, so the answer carries almost no information. The Metro manifest names no border (Mark, 7 December 2026: "not sure it needs to"), so the question is greyed out for that game. Adding one later is a manifest edit and rebuild.

### Other layers

- **Coastline**: implemented from OSM `natural=coastline`. It was null in v1 only because Switzerland is landlocked. Landmass is a manifest flag, off by default, since it only means anything where the play area spans more than one landmass.
- **Water**: as v1, from OSM, with a manifest minimum size.
- **Transit line matching**: built from the same OSM route relations that define the stations, replacing v1's Swiss GTFS (General Transit Feed Specification) feed.
- **Elevation**: a global open digital elevation model by default, so any area works; the manifest may name a national one. Dataset and licence are to be chosen at build time. Grid spacing and rounding become manifest settings, because v1's 1 km grid and 50 m rounding suit the Alps but are likely too coarse for low-lying areas.
- **Mountains and high-speed rail**: manifest thresholds, greyed out where nothing qualifies. Expected to be off for the Metro game.

### What "station" means in each question

Hiding stops now come in kinds: `rail` (Metro, Northumberland Line), `ferry` (Shields Ferry landings) and `bus` (bus stations). The manifest's `station_meaning` field maps each wording on the pad to the kinds it covers. Decided by Mark for the Metro game:

- **"Station"**, wherever the pad says station without "rail", means **every hiding stop**. That covers station name length, transit line and the station tools below.
- **"Rail station"** (measuring) means **rail only**, so ferry landings and bus stations are not measured to.

Transit line matching uses every hiding stop, including the bus stations already in the game (the `amenity=bus_station` terminals inside the play area). Rail and ferry lines come from the OSM route relations that define them. For each included bus station, the build fetches the OSM bus routes that stop there. A bus line's matching region is the hiding zones of the *hiding stops* on that route only: ordinary roadside bus stops are never stations and are skipped. Mark decided this on 7 December 2026 ("skip bus stations apart from the significant ones we've already included"). The report lists any hiding stop with no line found, which gives a null answer for an asker whose nearest stop it is.

### Station tools that are not on the pad

v1's "nearest train station" matching is not in the investigation book, but it stays. Mark's reason: it lets seekers narrow the map to a specific hiding stop they have identified by other means, such as a photo, when the map rendering alone would not show it. It uses "station" as defined above, so in the Metro game it covers every hiding stop. Station identified and station ruled out also stay (section "Unchanged from v1").

### Street or path matching

On the pad for all sizes and never in v1. Mark decided it is **implemented in the first build**. It is the riskiest new geometry, so prototype it on the Metro area before anything depends on it.

- **Question:** "Is your nearest street or path the same as my nearest street or path?"
- **Data:** OSM `highway=*` ways for roads and paths, fetched for the play area plus a margin wide enough that every point's nearest way is inside the fetch (the same provably-enough check as section 9). Exclude non-routes such as `highway=proposed`, `construction` and `platform`. The catalogue leans towards inclusion, consistent with "visible on the mapping app" elsewhere in the rulebook.
- **Identity:** two ways are the same street if they share a `name`. An unnamed way's identity is its own connected chain of unnamed ways. The report lists how much of the play area falls nearest to an unnamed chain, since those answers are the likeliest to be disputed.
- **Geometry:** sample every way into points at a fixed spacing (tens of metres), label each point with its identity, build a Voronoi diagram of the points, and union the cells with the asker's identity, clipped to the play area. This avoids exact line Voronoi.
- **Scale:** fine for a Metro-sized area. At Large scale the point count explodes, so the build should cap it, or the catalogue should disable the question above a play-area size the prototype finds workable. Do not reintroduce line buffering at scale (see the v1 performance traps in `CLAUDE.md`).
- **Open for the build session:** sample spacing, the margin, and how streets that cross the play-area edge are handled. Settle them with the prototype and record them in the report.

### Reference world

Two worlds are distinct:

- the **play area**, where the hider can be;
- the **reference world**, the places, water and coastline used for "nearest", "within range" and "measure to".

By default the reference world is the real world, nothing clipped. The build fetches enough around the play area that every answer is provably correct (section 9). A manifest may name a `reference_clip` boundary; a Switzerland rebuild would name the Swiss border to keep v1's behaviour.

Rejected: reference world = play area (a museum 100 m outside a zone would not exist, contradicting what players see on Google Maps); play area plus a fixed margin (arbitrary edge nobody can check); every admin division touching the play area (large rural councils drag in distant places).

### Places

- One shared catalogue (not per manifest) defines each category by an OSM tag rule plus an optional quality signal. A manifest may tighten or loosen a rule and add or remove places. The build report lists every match.
- **Lean towards inclusion**, so the app matches what players see on Google Maps. Exclude only where the category definition clearly rules something out. The rulebook backs this: it defines each tentacle category as "anything correctly categorised as [X] by your mapping app".
- v1's review-count filter and the in-app minimum-reviews slider are removed (OSM has no reviews).

Rules settled against the disputes that came up in v1:

| v1 dispute | v2 rule |
|---|---|
| A museum on Google Maps was missing from the app (v1 review threshold) | Museums are tag-only. No notability filter. |
| A dentist counted as a hospital | Hospital = `amenity=hospital` only. Clinics, dentists and doctors are excluded. (Reading of OSM tagging, verify in the build report.) |
| Not enough airports (v1 needed Google Flights to show a flight, leaving 5 in Switzerland) | Airport = anything with an IATA (International Air Transport Association) code. Replaces the manual Google Flights audit. |

Quality signals for other categories (for example a minimum area for parks and golf courses) are tuned on real data during the build, re-runnable for free, as `filter_places.py` is today. Rejected: tags only with no signals at all; hand curation per area (does not scale).

### Unchanged from v1

Radar, thermometer, matching by Voronoi cell, measuring, tentacles, station identified and station ruled out keep their v1 semantics and their frozen-geometry behaviour (see `CLAUDE.md`), with these exceptions: stations resolve by OSM ID, the distance tables come from the size's question pad, and the reference set is the reference world above.

## 8. Mid-game amendment

For when a seeker finds something on Google Maps that the locked dataset lacks, and both teams agree it should count.

1. Hidden in a menu, behind a typed confirmation stating that both teams agree.
2. The app lists every clue the new place affects (any matching, measuring or tentacle clue in that category) and shows the possible area before and after.
3. Affected clues are **switched off and marked "needs re-answer"** using v1's existing effect toggle. They are never silently recomputed, because the original yes or no may itself now be wrong. The hider re-answers; seekers re-enable or edit each clue.
4. The amendment goes into the share link and fingerprint. Every device shows a permanent banner such as "Dataset amended mid-game: +1 museum (name), after clue 4". A team without the amended link gets the mismatch warning.
5. The amendment is logged as a candidate for the manifest's add list for the next build.

The app cannot verify agreement between teams on separate phones. The typed confirmation and permanent banner are as far as software goes.

## 9. Build pipeline

One build script, runnable locally and in GitHub Actions. Python, standard library where possible, following v1's script style (recovery snapshots, written reports, refusal to write on implausible results).

Steps:

1. Validate the manifest against the schema.
2. Resolve lines to stations from OSM route relations; collect ferries and extra candidates; apply add and remove lists.
3. Build the play area for the largest allowed size.
4. Fetch reference data far enough out to be provably correct:
   - for tentacles, everything within the largest tentacle radius of any play-area point;
   - for "nearest" questions, expand the fetch until, for a grid of sample points over the play area, each point's nearest feature is closer than the edge of the fetched region.
   The report states that the check passed.
5. Fetch admin divisions per the fallback lists and compute coverage.
6. Fetch coastline, water, elevation and any enabled thresholds.
7. Run the cross-checks against the second open sources named in the manifest and list every disagreement.
8. Write the immutable build folder and the report.

Raw OSM responses are kept between runs (outside the published folder) so a failed run resumes without re-querying, and so a rate limit from the OSM query servers does not lose work. If those servers refuse requests from Actions (unconfirmed), the local run is the fallback.

### Build output

`areas/<area-id>/<build-id>/`, immutable once published:

- `manifest.json`: the manifest as resolved;
- `build.json`: build ID, OSM data timestamp, sources and licences, sizes allowed;
- `stations.json`: every candidate with OSM ID, name, coordinates, lines, kind and default on or off;
- `places.json`, `divisions.json`, `lines.json` and one file per layer;
- `report.txt`: the human-readable build report.

The build ID is a short content hash of the output. A rebuild creates a new folder and never overwrites an old one, so a game in progress can never drift onto new data. Old builds need a retention policy eventually (section 15).

### Publishing

The Action runs when a manifest changes, or manually. It opens a pull request with the build report as its description; merging publishes. Rejected: committing straight to the live branch (an unreviewed build would be loadable for new games). Rejected earlier: browser-side live builds (players fetching at different times can get different data) and external storage (accounts and keys for no gain).

## 10. App changes

v2 is a separate app from v1 (section 14), served from `/v2/` with its builds under `/v2/areas/`, while v1 keeps the site root. It keeps v1's no-build-step, no-framework structure and vendored Leaflet and Turf.js.

- **Area loading**: URL names area and build; data comes only from the build folder. No baked country literals.
- **Question catalogue**: question types enabled per area data, greyed out with an explanation when data is missing.
- **Setup screen**: game size, hiding radius from the size's pad, station and place tailoring with area preview, Start game.
- **Practice slot** and live game slot saved separately in local storage.
- **Amendment flow** (section 8).
- **Divisions**: generic matching and border measuring over the fallback lists.
- **Coastline measuring**, transit lines from OSM routes, generic elevation.
- **Escape all data text.** v1 inserts names straight into popup HTML (`targetPopup()` and `stationPopup()` in `app.js`). With OSM names and possibly third-party manifests that is an injection risk.
- **Attribution**: one global statement that data is from OpenStreetMap and that disputes are settled on Google Maps, replacing v1's per-layer "not Google-verified" labels; plus the attribution each source licence requires.
- Every marker keeps its Google Maps link.

### Share format v6

v1's format is v5. v6 adds area, build, setup and amendments, roughly:

`#v=6&a=<area-id>&b=<build-id>&s=<size>&t=<tailoring>&m=<amendments>&p=<practice flag>&c=<clues>`

- `t` encodes only the candidates toggled away from their manifest defaults, by OSM ID.
- The build ID plus a hash of tailoring and amendments replaces v1's count-based fingerprint.
- Clues resolve stations and places by OSM ID.
- A link to a build the recipient cannot load, or to an unknown format, shows a clear banner, as v1 does.

## 11. Game size

- The manifest gives a default size and the list of allowed sizes. Size is chosen per game during setup, shared and locked at Start game.
- Each size has its own question pad table (radar, thermometer, tentacle radii, hiding-zone radius, and any question types not available), extending v1's `UNIT_TABLE` with a size dimension.

**Units: the imperial pad is the rule set; kilometres are a display.** Mark has only the imperial investigation book, and a search found no official metric pad (a fan-maintained rules site lists the miles with converted kilometres, and a February 2025 Reddit thread describes players making their own metric version). v1's `CLAUDE.md` describes its metric values (15 km radar, 75 km thermometer and so on) as an official parallel set; that claim could not be verified and is probably a house conversion. So in v2:

- Every distance's geometry uses the exact imperial value (1/4 mi = 0.402336 km).
- The units toggle only changes how distances are shown, rounded sensibly for reading (for example "1/4 mi (0.4 km)", "10 mi (16 km)"). Two teams on different display units are therefore always playing the same questions.
- v1's rounded metric set (radar 0.5, 1, 2, 5, 10, 15, 40, 80, 160 km; thermometer 1, 5, 15, 75 km; tentacles 2 and 25 km; hiding zones 0.5 and 1 km) survives only as an opt-in manifest setting, `"distance_rules": "v1-metric"`, for a group that wants round metric numbers. It changes geometry, so it is part of the build's fingerprint.
- The radar pad also has a "choose" option for any distance (per the fan rules site; the photo cuts off below 100 mi). v1's typed distance field already covers it.

Rejected: keeping v1's parallel metric rule set as the default (unverified as official, and lets two teams ask different questions).
- Mark's framing was "per-area setting". It became per game, with a per-area default, because the same area can sensibly be played at more than one size. Rejected: size fixed in the manifest (two builds of the same data to play two sizes).

### What the rulebook says by size

From photos of the rulebook Mark supplied on 7 December 2026 (pages 2, 4, 31, 33, 35, the tentacle pages and the game-size table). Imperial values are printed in the book and are the rule. Metric values in brackets are v1's rounded set, which v2 uses only with the opt-in `v1-metric` setting described above; by default kilometres are an exact conversion shown for reading.

| Rule | Small | Medium | Large |
|---|---|---|---|
| Typical area | single town, small city or part of a large city | major city, metro area or region | large region, country or several small countries |
| Stations / map size | 30 to 100 stations; 10 to 100 sq mi | 100 to 500; 100 to 1,000 sq mi | 500+; 1,000+ sq mi |
| Hiding-zone radius | 1/4 mi (0.5 km) | 1/4 mi (0.5 km) | 1/2 mi (1 km) |
| Hiding period | 30 min | 60 min | 180 min |
| Thermometer | 1/2 mi, 3 mi (1, 5 km) | adds 10 mi (15 km) | adds 50 mi (75 km) |
| Tentacles | **none** | museums, libraries, movie theatres, hospitals within 1 mi (2 km) | adds metro lines, zoos, aquariums, amusement parks within 15 mi (25 km) |
| Photo answer time | 10 min | 10 min | 20 min |
| Radar | 1/4, 1/2, 1, 3, 5, 10, 25, 50, 100 mi, all sizes (the photo cuts off below 100 mi) | same | same |
| Matching | every item on the pad, all sizes (no size badges) | same | same |
| Measuring | every item on the pad, all sizes (no size badges) | same | same |

Investigation book pages for radar, thermometer, matching, measuring, tentacles and photos were supplied on 7 December 2026. Radar values match v1's `UNIT_TABLE` exactly. Because matching and measuring carry no size restrictions, **a Small game such as the Metro game needs the full places catalogue**, not just stations.

### Investigation book compared with v1

| Pad item | v1 | v2 |
|---|---|---|
| Matching: commercial airport, transit line, station name length, 1st to 3rd division, mountain, park, places of interest, hospital, library, foreign consulate | yes | carry over |
| Matching: 4th admin division | no | add (section 7) |
| Matching: landmass | null (Switzerland is one piece) | manifest flag, off by default; only meaningful where the play area spans islands |
| Matching: street or path | no | implement in the first build (section 7) |
| Matching: nearest train station | v1 offers it, not on the pad | keep, as a tool for narrowing to an identified stop (section 7) |
| Measuring: commercial airport, high-speed line, rail station, international border, sea level, water, mountain, park, places of interest, hospital, library, foreign consulate | yes | carry over |
| Measuring: 1st and 2nd admin division border | yes (canton, district) | carry over; **only 1st and 2nd**, not 3rd or 4th |
| Measuring: coastline | null | implement (section 7) |
| Tentacles: metro lines (Large) | no | add |
| Photos | not modelled | out of scope |

Consequences for the build:

- Small and Medium share the 1/4 mi hiding zone, so a Metro game switched between them keeps the same play area.
- **Small games have no tentacle questions**, so the tentacle form is hidden for Small.
- **"Metro lines within 15 miles" is a Large tentacle that v1 never implemented.** v2 can, from the OSM route relations already fetched for transit matching.
- Every tentacle category is defined as "anything correctly categorised as [X] by your mapping app", which supports the inclusion principle in section 7.
- The build report compares the station count and play-area size against the size table and warns when an area falls outside it. Expected for the Metro game: about 70 stations (inside Small's range), and a play area of roughly 10 sq mi or a little less, because 70 circles of 1/4 mi cover at most about 13.7 sq mi before overlap. That is at the bottom of Small's range. The rulebook's figure probably describes the transit system's footprint rather than the union of hiding zones, so treat this as a sanity check, not a rule.
- Hiding period and photo answer time are not modelled by v1. A setup screen could display them, or a timer could use them later; neither is needed for the first build.
- Photo questions (tallest structure, the sky, train platform, streets traced and so on) are answered with photographs, not geometry, and stay out of scope as in v1.

With the investigation book supplied, Small and Medium are no longer blocked. Only the metric values (open question 1a) remain unconfirmed.

## 12. Cost

| Item | First build | Replay |
|---|---|---|
| Google Maps Platform | none (no API calls) | none |
| OSM data | free, rate-limited | not re-fetched |
| GitHub Pages | free | free |
| GitHub Actions | free for a public repository (assumption, unverified) | not re-run |

The repository is public (checked). The real cost is time spent reviewing build reports. v1's Google spend (paid with new-account credits) does not recur unless Google is brought back.

## 13. House rules in v2

| v1 rule | v2 |
|---|---|
| 1. Google Maps is the arbiter | Google Maps is the neutral referee at the table. All data is open data; every marker links to Google Maps; misses go through the amendment flow. Mark: "neutral referee is the point". |
| 2. Large games only | Size per game, chosen in setup, locked at Start game. |
| 3. Nothing outside the area exists; Google's address decides | Hiding spots come from the station list, with no geometry test. Reference features are the real world unless the manifest names a clip boundary, where membership is the OSM polygon and Google Maps settles disputes by eye. |
| 4. UK English, no em dashes | Unchanged, and applies to manifests, build reports and the app. |
| 5. Excursion-only railways do not count | A station counts if a ticket-covered line in the manifest serves it. The Swiss exclusion list belongs in a Swiss manifest if Switzerland is ever rebuilt. |

## 14. v1

v1 stays frozen as a legacy copy at its current address, untouched by the v2 build. Mark chose this knowing that v1's committed Google data (`data/places-raw.json`, `data/stations-google.json`, `data/places.json`, `data/stations.json` and the baked `TARGETS` and `STATIONS_GOOGLE` literals) remains publicly hosted in breach of the terms in section 3. The rejected alternative was to rebuild Switzerland as a v2 area on open data and delete the Google files (the files would remain in git history unless history were rewritten).

## 15. Public use (recorded, not built)

- **Who pays**: nobody, for data. If Google were ever reintroduced, a static site cannot hide an API key, so a server would be needed and someone would pay.
- **Quotas**: OSM's query servers expect fair use; many public builds would need queueing or a self-hosted mirror. GitHub Actions minutes for a public repository are assumed free.
- **API key security**: no keys exist in v2, which removes the risk entirely.
- **Submissions**: outsiders would send manifests by pull request, reviewed through the same report. The repository grows with every build, so old builds need a retention policy.
- **Injection**: all data and manifest text must be escaped (section 10).
- **Licensing**: OSM data is under the Open Database Licence. Publishing derived data likely needs attribution and the same licence (understanding, unchecked). Each other source (elevation, cross-check datasets) needs its licence recorded in `build.json`.

## 16. Open questions

| # | Question | What settles it |
|---|---|---|
| 1 | ~~Small and Medium radar, matching and measuring lists~~ Closed 7 December 2026: investigation book supplied (section 11). | - |
| 1a | ~~Metric values~~ Decided: imperial is the rule, kilometres are an exact display conversion, v1's rounded metric set is opt-in (section 11). | - |
| 2 | ~~Exact Pop PAYG coverage~~ Confirmed 7 December 2026 by the manifest prompt's research (section 5). | - |
| 3 | ~~Where v2 lives~~ Decided: `/v2/`, with `areas/` beneath it; v1 keeps the site root. | - |
| 4 | ~~Metro border~~ Decided: none named; border question greyed out for the Metro game. | - |
| 5 | OSM tagging of Metro, Northumberland Line and Shields Ferry routes | First build report |
| 6 | UK admin levels and coverage for the Metro area | First build report |
| 7 | Elevation dataset, licence, grid and rounding for the Metro area | Research at build time, tune on real data |
| 8 | Cross-check sources (NaPTAN for stops, NHS for hospitals are assumptions) and their licences | Research at build time |
| 9 | Hospital tagging assumption (`amenity=hospital` separates clinics and dentists) | First build report |
| 10 | Whether OSM query servers accept requests from GitHub Actions | First Action run; local fallback exists |
| 11 | Actions free for public repositories | GitHub's pricing page |
| 12 | Open Database Licence obligations for published builds | Read the licence and the OSM attribution guidelines |
| 13 | Which account used the credits (assumed Google Cloud for v1 sweeps) | Mark confirms; only affects the history in section 3 |
| 14 | Quality-signal thresholds for parks, golf courses and other categories | Tune on the first build |
| 15 | Retention policy for old builds | Only needed if builds pile up |
| 16 | ~~Street or path matching~~ Decided: implement in the first build. Sample spacing, margin and edge handling remain for the prototype (section 7). | Prototype on the Metro area |
| 17 | ~~Meaning of "station"~~ Decided: manifest `station_meaning`; "station" = every hiding stop, "rail station" = rail only; transit line includes the game's bus stations via their OSM bus routes, ordinary bus stops skipped. | - |
| 18 | ~~Nearest train station matching~~ Decided: keep. | - |

## 17. Suggested build order

1. Manifest schema and validator.
2. Build script: stations from OSM routes, play area, report (no places yet). Check the Metro station list against the Nexus map.
3. Build folder output, build ID, and the GitHub Action with pull request.
4. App: load an area and build, setup screen, play area, Start game, share format v6, with Large rules.
5. Places catalogue, reference-world fetch with the correctness check, cross-checks.
6. Divisions, border, coastline, water, transit lines, elevation.
7. Tailoring, practice slot, amendment flow.
8. Small and Medium tables (section 11), the Large metro-line tentacle and whatever open questions 16 to 18 settle, then the first Metro game.
