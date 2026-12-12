# venue-etl-9grrh — Final Status

**Run:** `venue-etl-9grrh`
**Started:** 2026-12-09 00:27:44 UTC
**Ended:** 2026-12-09 06:03:57 UTC (5h 36m 13s)
**Status:** ❌ FAILED — exit code 1

## Last progress line (2026-12-09T05:55:41Z)
```
800,000/1,966,805 rows  NEW 96,631  UPDATED 687,936
```

## Error (2026-12-09T06:03:52Z)
```
psycopg2.OperationalError: server closed the connection unexpectedly
  File "/app/scripts/load-fsq-venues.py", line 657, in run_etl — cur.execute(...)
  Cloud SQL Auth Proxy: read tcp 169.254.8.1:45386->34.56.29.20:3307: read: connection reset by peer
  (This probably means the server terminated abnormally before or while processing the request.)
```
Not the 6-hour Cloud Run timeout — the Cloud SQL Auth Proxy dropped the DB connection mid-merge at ~800k/1,966,805 rows.

---

## Follow-on runs (auto-resumed)

| Execution | Started | Ended | Result |
|---|---|---|---|
| `venue-etl-g2lhs` | 2026-12-09 11:50Z | 2026-12-09 17:51Z | ❌ Hit 6h Cloud Run timeout |
| `venue-etl-2hdvb` | 2026-12-09 18:20Z | 2026-12-10 05:13Z | ✅ Completed cleanly (10h 52m) |

## venue-etl-2hdvb — Clean final line (2026-12-10T05:04:52Z)
```
NEW: 81,969  UPDATED: 610,624  UNCHANGED: 1,274,212  REOPENED: 0  CLOSED: 66,614
```

## Final DB counts (venue-etl-2hdvb, 2026-12-10T05:04:53Z)
```
after-dark:          115,804
arts-culture:         72,092
comedy:                1,367
experiences:          76,820
family-events:        15,430
hiking-trails:        35,034
hotel-stays:         158,824
live-music-concerts:  21,688
movies:               10,703
restaurants-dining: 1,046,733
sports-active:       153,596
volunteering:         19,111
wellness-spa:        239,603
─────────────────────────────
GRAND TOTAL:       1,966,805
```
NPS hikes: 1,028 of 3,577 things-to-do (hikes/walks with coordinates), all new/changed, 0 closed.

---

## Post-ETL actions
- **Cache:** already busted → `suggestions:v23` (post-Dec-10 ETL, tagged in suggestions.ts:309)
- **Schedule:** paused `venue-etl-weekly` Cloud Scheduler job created (see below)
- **Duplicate runs cancelled:** `venue-etl-b5524` and `venue-etl-4vr4j` (fired accidentally, cancelled before they started work)
