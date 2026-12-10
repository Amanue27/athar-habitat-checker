# Athar: Off-Road Habitat Route Checker

**Tatweer Hackathon Edition 2 · Track 1: Environment**

## The problem

Convoy leaders in Al Dhafra plan 4x4 trips across desert that the Environment Agency – Abu Dhabi (EAD) lists as **Critical Habitat**: sand sheets and dunes covered in shrubs, including Ghada (*Haloxylon persicum*), which the UAE National Red List rates as Near Threatened.

When vehicles leave existing tracks, tyres crush the shrubs and pack the soil hard. Fewer plants grow back, and the loosened surface blows away as sand and dust.

EAD has mapped this habitat and publishes the map as open data, but no UAE driving app or official route shows it to drivers.

Full problem brief: [`docs/Tatweer_Problem_Brief_OffRoad_v2.docx`](docs/Tatweer_Problem_Brief_OffRoad_v2.docx)

## What we found

We downloaded EAD's full Critical Habitat layer (13,829 areas, 7,130 km²) and measured three real off-road routes against it:

| Route | Length | Inside Critical Habitat |
|---|---|---|
| Asab to Hameem drive (recorded 2020) | 106.1 km | **7.2 km (6.7%)** |
| Convoy drive north of Liwa (recorded 2026) | 84.8 km | 0.22 km (0.3%) |
| DCT Hameem Loop (official route) | 54.9 km | 0 km |

Off-road routes do cross Critical Habitat, but the crossings are concentrated in specific zones, mainly the vegetated dunes north of Asab.

Results and maps: [`docs/habitat-analysis.md`](docs/habitat-analysis.md) · Script: [`analysis/`](analysis/)

## What we are building

**Athar** (أثر, "trace" or "footprint") is a free web route checker for convoy leaders:

1. Upload a planned route (GPX or KML).
2. See where it crosses EAD Critical Habitat, and for how many km.
3. Get a suggested detour, or a green "checked" result if the route is already low-impact.
4. Share a one-page briefing with the convoy, for example in the club WhatsApp group.

The analysis script in this repository is the engine the prototype will use.

## Plan

| Date | Step |
|---|---|
| 10 Dec | ✅ Habitat download, analysis script and first results |
| 11–12 Dec | Extend the analysis to 20+ recent routes; confirm the Al Dhafra boundary near Asab |
| 11–13 Dec | Build the web prototype; recruit 2–3 off-road club convoy leaders |
| 14 Dec | Leaders check their real weekend routes |
| 15 Dec | Real-user test, then improve |

**Success measures:** share of routes changed, km of Critical Habitat avoided per route, and whether leaders would check every trip.

## Repository

| Path | Contents |
|---|---|
| `docs/habitat-analysis.md` | Results, maps and method |
| `docs/Tatweer_Problem_Brief_OffRoad_v2.docx` | Problem brief |
| `analysis/` | Route habitat check script and setup instructions |

Habitat data and third-party route files are not included; [`analysis/README.md`](analysis/README.md) explains how to download them.

## Team

Japi · Saron · Sifana · Aman
