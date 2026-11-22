# SF housing tracker - digest (2026-11-22)

- Under construction: **3,497 homes** in 424 projects (+169 since last update) (3 from DBI site-work permits)
- Permitted (not yet started): **2,182 homes** in 122 projects (+388 since last update) (14 from recent DBI permits)
- Completed in 2026 so far: **586 homes** (283 BMR) in 248 projects (+51 since last update)
  - net of losses: 715 completed - 129 lost to demolition/merger (187 of the completed are from certificates Housing Production hasn't backfilled)
  - 2025 full year: 3,137 (city backfills completions for months, so 2026 runs low)
- BMR (below-market-rate) share where known: 64.3%
- Project images on file: 59/546 (11%)

## Biggest active projects
- 425 homes - 300 De Haro St (under construction, Mission Bay) - replaces ground-floor retail
- 303 homes - 1101-1123 Sutter St (under construction, Nob Hill) - replaces ground-floor retail
- 233 homes - 505 Mission Rock St (permitted, Mission Bay) - replaces a vacant or low-use lot
- 217 homes - 960 And 952 Howard St (under construction, South of Market) - replaces ground-floor retail
- 203 homes - 400 Divisadero St (permitted, Hayes Valley) - replaces a vacant or low-use lot
- 187 homes - 1939 Market St (permitted, Mission) - replaces a vacant or low-use lot
- 173 homes - 758 & 772 Pacific Avenue (permitted, Chinatown) - replaces a 2-unit building and ground-floor retail
- 168 homes - 1515 South Van Ness Ave (under construction, Mission) - replaces light industrial (pdr)

## Changed since 2026-10-03
**Started construction** (43)
- 217 homes - 960 And 952 Howard St (South of Market)
- 4 homes - 2471-2473 and 2475-2477 WASHINGTON STREET (Pacific Heights)
- 2 homes - 249 Texas Street (Potrero Hill)
- 2 homes - 1871 47th Avenue (Sunset/Parkside)
- 2 homes - 800 Chestnut St (Russian Hill)
- 1 homes - 880 Pacheco Street (Inner Sunset)
- 1 homes - 3660 Folsom St (Bernal Heights)
- 1 homes - 1454 Cortland Ave (Bernal Heights)
- 1 homes - 406 Campbell Avenue (Visitacion Valley)
- 1 homes - 1532 Diamond St (Noe Valley)
- 1 homes - 577 39th Avenue (Outer Richmond)
- 1 homes - 1519 28th Ave (Sunset/Parkside)
- +31 more - see data/changes.jsonl
**Newly permitted** (9)
- 168 homes - 321 Florida St (Mission)
- 36 homes - 618-630 Octavia ST (Hayes Valley)
- 3 homes - 1204 Egbert Ave (Bayview Hunters Point)
- 2 homes - 1 Castenada Ave (West of Twin Peaks)
- 1 homes - 1359 12th Avenue (Inner Sunset)
- 1 homes - 2601 Lawton St (Sunset/Parkside)
- 1 homes - 67 Prentiss St (Bernal Heights)
- 1 homes - 135 27th Av (Seacliff)
- 1 homes - 162 Chilton Av (West of Twin Peaks)
**Completed** (18)
- 3 homes - 379 Naples St (Excelsior, 2026-11-10)
- 2 homes - 740 Washington St (Chinatown, 2026-10-30)
- 1 homes - 1140 Ingerson Av (Bayview Hunters Point, 2026-10-22)
- 1 homes - 551 Alvarado St (Noe Valley, 2026-10-22)
- 1 homes - 792 Bay St (Russian Hill, 2026-10-19)
- 1 homes - 1948 Great Hy (Sunset/Parkside, 2026-10-16)
- 3 homes - 2571 Mission St (Mission, 2026-10-15)
- 1 homes - 3675 Clay St (Presidio Heights, 2026-10-15)
- 1 homes - 851 Alvarado St (Noe Valley, 2026-10-08)
- 1 homes - 714 Naples St (Excelsior, 2026-10-08)
- 1 homes - 20 Wayne Pl (Chinatown, 2026-10-06)
- 2 homes - 51 Beaumont Av (Lone Mountain/USF, 2026-09-30)
- +6 more - see data/changes.jsonl

## Data checks
- Completions top-up: 1,902 certificate rows pulled; 187 of 715 gross completed homes are certificate-only (26%; was 25% on 2026-10-02).
- Collapsed pipeline re-entries this build: **17** (-24 double-counted homes removed). 1359 12th Avenue, 603 San Bruno Ave, 1187 Palou Ave, 355 Capp St, 1438 Van Dyke Avenue, 379 Naples St
- Still sharing a block/lot after that (kept as distinct buildings - eyeball): 3 groups, ~304 homes past the largest row on each. 505 Mission Rock St, 11 Frida Kahlo Wy, 969 Oakdale Av
- DBI permits dropped as pipeline duplicates: handled in build_permit_projects; residual address collisions here should be 0 -> got 0.
- Possibly stale net_pipeline_units (description names a much smaller count): **0**. none
- Small 'Adds' tail (<=4 homes, nothing demolished): 342 projects = 409 homes (7.2% of active). Decide if these belong in the headline or a separate line.
