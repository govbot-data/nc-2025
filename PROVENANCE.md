# Provenance: North Carolina 2025-2026 Session

The live data repo for one session, still being updated. This file records where the data came from, so that a
reader can trace any bill, action or date back to the scrape that produced it.

    country:us/state:nc/sessions/2025/

| | |
|---|---|
| Bills (2027-01-01 scrape) | 2,343: HB 1,224 · SB 1,061 · SR 19 · SJR 14 · HR 14 · HJR 11 |
| Bills with roll-call votes | 493 (783 roll calls in the 2027-01-01 scrape) |
| Bill scraper | OpenStates' North Carolina scraper with two fixes: the 2027-2028 Session is in its session list (without it, every NC scrape stops at OpenStates' session check since ncleg.gov lists that session), and it reads the members listed as "Unaffiliated" on each roll-call vote page, who were left out of the voter list. Neither is at OpenStates yet. Since 2027-01-01 from image `ghcr.io/govbot-openstates-scrapers/openstates-scrapers@sha256:3f3b376c0c64…` (tag `nc-2027-build-ced407336`): OpenStates' published image `openstates/scrapers@sha256:af966b4fc096…` (Docker Hub, built from [`372608d7b`](https://github.com/openstates/openstates-scrapers/commit/372608d7b02bdf13cf650fd69353f4773ae62afd)) with `scrapers/nc` from [`ced407336`](https://github.com/tamara-builds/openstates-scrapers/commit/ced4073369c5a64061de0c44e5f7dfda7318c90e) |
| Raw scrapes | [`govbot-openstates-scrapers/nc-2025-scraper`](https://github.com/govbot-openstates-scrapers/nc-2025-scraper) |

## Where the data came from, in order

1. **Before 2026-11-28:** OpenStates' scraper (`openstates/scrapers:latest`), formatted daily into
   [`govbot-history/nc-legislation-data`](https://github.com/govbot-history/nc-legislation-data).
2. **Seeded, 2026-11-28:** this session's folder (2,338 bills) was copied unchanged from that repo at
   [`c5d8d9e9`](https://github.com/govbot-history/nc-legislation-data/tree/c5d8d9e9e94bec84cc9950f5762c767769b6f54a), so the
   bills and their action and vote logs, with their `first_seen` dates, carry on here (SEED.md).
3. **2026-11-28 to 2026-12-31:** OpenStates' scraper, daily.
4. **2027-01-01:** no new data. ncleg.gov had started listing the 2027-2028 Session, so OpenStates' session check
   stopped the scrape, and the run kept the previous day's data (run 53142273486).
5. **From 2027-01-02** (the first scrape after the switch on 2027-01-01): the same scraper with the two fixes (table above). Tested first
   on 2027-01-01 against the live data: with the session fix alone, the same 2,343 bills and 783 roll calls,
   identical on every field but the scrape's own ids and timestamps. With the voters fix too, only `votes` changes,
   on 124 House roll calls that gain the two members listed as Unaffiliated.

## Things to know (2027-01-01)

- **`first_seen` is the day a bill or action reached this repo** (or the old repo, before the seed), not the day
  it was filed or happened. The action's own date is in `action.occurred_at`.
- **Some 2026 House roll calls were missing two members** listed as "Unaffiliated" (Cunningham and Majeed) before
  the fix, from 2026-04-28 on, so their voter lists didn't add up to the official counts. From 2027-01-02, each
  scrape lists them.
- **587 roll calls from 2026-11-28 appear twice**, under an old and a new vote key (ncleg.gov changed its vote IDs
  and clock). A one-time fix is ready for 582 of them; 5 are being checked. Not yet applied.
- **Known gap: 6 House roll calls stay 2 voters short** (H/677, 746, 748, 757, 758, 784: Cunningham and Majeed
  missing). Vote logs only grow, and the current scrape no longer lists those roll calls, so the fix can't fill them.
- **Not examined yet:** 102 roll calls here (87 from 2025, 15 from 2026) aren't in the 2027-01-01 scrape: either NC
  took them down or the scraper stopped reading them. 3 roll calls from 2025 are 1 voter short (S/415, H/529, H/530).
- **The 2025-2026 Session has ended** (2026-07-01 in OpenStates' session list). This repo keeps being updated while
  its bills still change. The 2027-2028 Session (from 2027-01-13) will be a session of its own, with its own repo.

Data license: CC BY 4.0 (credit Govbot, Chi Hack Night). Made by
[chihacknight/govbot](https://github.com/chihacknight/govbot).
