# Agent Notes for battlefront-eternal

## Repo
- Fork: origin = Wookiee-/battlefront-eternal; upstream = centrevilletech/battlefront-eternal
- Current branch: test (main also exists)
- Clean working tree at last scan.

## Project
- Rust workspace under rust/ (client, server, shell, battle UI, sim, etc.)
- Python tools under tools/
- Tests under tests/

## Feature in progress: end-of-round map chooser / vote
- Scope: multiplayer client and dedicated server rotation; leave singleplayer alone.
- Source: prepared maps only.
- Chooser UI (when enabled): compact 3 choices:
  1. Random 2004 Map
  2. Play Again / Rematch
  3. Random 2005 Map
- Player vote UI (when chooser disabled): 4x5 landscape thumbnail grid of prepared maps; each map shows its thumbnail; players vote; server tallies; winner becomes next map.
- Voting result may be added to chooser options.
- Both the map chooser and map voting can be enabled/disabled with true/false settings, so stock behavior can be preserved.
- The map vote UI should also be reachable in-game, e.g. from the pause/options menu.
- Rotation boot issue: server needs at least one starter map; chooser/vote overrides later rounds.

## Notes
- Do not copy exact external UI; adapt to this project's look.
- Keep changes consistent with existing Rust/Python codebase.