# MediaFlow Plus v464 — Personal v583 synchronization

Inherited Personal stable v583, commit 3c2303c71b306f18d8d674e9ee8b6e0948dfc099.

Personal is read-only. Plus Supabase, existing user data, and Plus-exclusive extensions are retained.

## Inherited Personal changes

## MediaFlow v583 Stable

### The MediaFlow system's own goal
Next to a task's minimum and maximum, the MediaFlow system now has its own amount:
- **Catch everything up:** **to catch up**, which is what this category (or its group) needs to reach the one you've consumed the most.
- **Strictly balanced and the linked systems:** **to even out**, which is what it needs to reach the average of everything over the balance window.
- **Current system:** no extra amount.

It shows in the task's reasons and on the task progress card ("GOAL 3–5 · CATCH UP 19"). Floating Controls → **Task progress finishes at** now has a third choice, **MediaFlow system**, which reaches 100% at that amount.

### A live system bar while you log
The task progress card shows how far the system has to go, for example "Catching up Films · 34 h left". The bar moves as you add titles in Logging, before you save: "(−3 h in this log)".

Matches MediaFlow app 12.2.0.583.



## Rollback

backup/before-sync-464-personal-583
