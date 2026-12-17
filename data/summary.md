# SF housing tracker - digest (2026-12-17)

- Under construction: **3,497 homes** in 424 projects (no change) (3 from DBI site-work permits)
- Permitted (not yet started): **2,186 homes** in 124 projects (+4 since last update) (16 from recent DBI permits)
- Completed in 2026 so far: **500 homes** (283 BMR) in 285 projects (-86 since last update)
  - net of losses: 734 completed - 234 lost to demolition/merger (189 of the completed are from certificates Housing Production hasn't backfilled)
  - 2025 full year: 3,137 (city backfills completions for months, so 2026 runs low)
- BMR (below-market-rate) share where known: 64.3%
- Project images on file: 59/548 (11%)

## Biggest active projects
- 425 homes - 300 De Haro St (under construction, Mission Bay) - replaces ground-floor retail
- 303 homes - 1101-1123 Sutter St (under construction, Nob Hill) - replaces ground-floor retail
- 233 homes - 505 Mission Rock St (permitted, Mission Bay) - replaces a vacant or low-use lot
- 217 homes - 960 And 952 Howard St (under construction, South of Market) - replaces ground-floor retail
- 203 homes - 400 Divisadero St (permitted, Hayes Valley) - replaces a vacant or low-use lot
- 187 homes - 1939 Market St (permitted, Mission) - replaces a vacant or low-use lot
- 173 homes - 758 & 772 Pacific Avenue (permitted, Chinatown) - replaces a 2-unit building and ground-floor retail
- 168 homes - 1515 South Van Ness Ave (under construction, Mission) - replaces light industrial (pdr)

## Changed since 2026-11-22
**Started construction** (0)
- none
**Newly permitted** (2)
- 3 homes - 2740 Mcallister St (Lone Mountain - USF)
- 1 homes - 273 Dolores St (Mission)
**Completed** (28)
- -4 homes - 43 Wills St (Bayview Hunters Point, 2026-12-01)
- -4 homes - 210 West Point Rd (Bayview Hunters Point, 2026-12-01)
- -2 homes - 220 West Point Rd (Bayview Hunters Point, 2026-12-01)
- -9 homes - 224 West Point Rd (Bayview Hunters Point, 2026-12-01)
- -8 homes - 221 West Point Rd (Bayview Hunters Point, 2026-12-01)
- -8 homes - 237 West Point Rd (Bayview Hunters Point, 2026-12-01)
- -2 homes - 57 Hare St (Bayview Hunters Point, 2026-12-01)
- -4 homes - 31 Middle Point Rd (Bayview Hunters Point, 2026-12-01)
- -8 homes - 41 Middle Point Rd (Bayview Hunters Point, 2026-12-01)
- -8 homes - 67 Middle Point Rd (Bayview Hunters Point, 2026-12-01)
- -4 homes - 93 Middle Point Rd (Bayview Hunters Point, 2026-12-01)
- -8 homes - 73 Middle Point Rd (Bayview Hunters Point, 2026-12-01)
- +16 more - see data/changes.jsonl

## Data checks
- Completions top-up: 1,907 certificate rows pulled; 189 of 734 gross completed homes are certificate-only (26%; was 25% on 2026-10-02).
- Collapsed pipeline re-entries this build: **17** (-24 double-counted homes removed). 1359 12th Avenue, 603 San Bruno Ave, 1187 Palou Ave, 355 Capp St, 1438 Van Dyke Avenue, 379 Naples St
- Still sharing a block/lot after that (kept as distinct buildings - eyeball): 3 groups, ~304 homes past the largest row on each. 505 Mission Rock St, 11 Frida Kahlo Wy, 969 Oakdale Av
- DBI permits dropped as pipeline duplicates: handled in build_permit_projects; residual address collisions here should be 0 -> got 0.
- Possibly stale net_pipeline_units (description names a much smaller count): **0**. none
- Small 'Adds' tail (<=4 homes, nothing demolished): 343 projects = 410 homes (7.2% of active). Decide if these belong in the headline or a separate line.
