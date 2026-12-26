# MediaFlow Plus v467 — Personal v587 synchronization

Inherited Personal stable v587, commit 9b9f4d60c588db2bcf1eb3ba2bf7839fad1319c1.

Personal is read-only. Plus Supabase, existing user data, and Plus-exclusive extensions are retained.

## Inherited Personal changes

## MediaFlow v587 Stable

### Every MediaFlow system can count from a date
Settings → MediaFlow System:
- **Current MediaFlow** and **Catch everything up** have a new **Count from** choice: **All time** or **From a date**.
- **Strictly balanced** and the linked systems keep Last 7 days, Last 30 days and All time, and add **From a date**.

Each system keeps its own date. Only what you logged from that date on counts, both for what comes next and for "to catch up" / "to even out". The task's reasons say so, for example "since 1 Dec 2026".

Matches MediaFlow app 12.3.0.587.



## Rollback

backup/before-sync-467-personal-587
