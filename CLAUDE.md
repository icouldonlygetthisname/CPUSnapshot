# CPU Snapshot

The user's own profiling addon, for retail (120100, 120105) and WoW Forever (16001). README.md lists the commands. Work happens on the `cpu-profiling-tools` branch, which is pushed to `origin`.

## What profiling taught us (Forever bag-hover lag, 2026-11-08 to 11-10)

These lessons are why the commands work the way they do:

- **`C_AddOnProfiler` blames whichever addon started a code path, not the one doing the work.** Shared libraries make this worse. Turning off the top suspect just moved the blame to the next addon that loads the same libraries. In one case it moved from !WilduTools to CooldownManagerCentered, which share LibEQOL, TaintLess and Ace. AceEvent handlers get charged to the first Ace addon loaded. That's why `/cpuace` times AceEvent handlers per addon itself.
- **Percentage shares avoid a units problem.** The profiler's raw units are unclear: ShortestPathForever prints them as ms, while this addon divides by ticks per ms.
- **Measure stutters, not averages.** The profiler's 60-frame RecentAverage hides short stutters. `/cpuwatch` therefore also prints real FPS (average and lowest) and the number of frames over 25 ms. The always-on hitch recorder (`/cpurec`, stored in `CPUSnapshotDB.hitches`, frames of 50 ms or more, up to 500 entries) catches lag that only happens now and then. Read it from SavedVariables after the user has played.
- **A/B test in one quiet spot.** FPS differences between places were bigger than the effect being measured.
- **The two real causes:**
  - SkillUpForever rebuilt `TrackedNeeds` on every item-data event. Fixed upstream in 1.3.x.
  - Routes on Forever ran its Classic `MINIMAP_UPDATE_ZOOM` handler every frame. Fixed in the Routes fork; see Routes/CLAUDE.md.

## Checking

`luac -p CPUSnapshot.lua`, then lua-language-server as in the workspace CLAUDE.md. Deploy to both `_retail_` and `_forever_`.
