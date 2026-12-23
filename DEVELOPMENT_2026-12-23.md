# Brain 6 — native growth update, December 23, 2026

This document follows the original Bottom-Up simulation lineage, not the separate experimental fixed-role scaffold. The goal is a growing body and brain whose behavior depends on its local physical substrate, not manually granted abilities or scripted emotion labels.

## Verified latest native checkpoint

- Tick 335: 6,721 living simulated cells, capacity 16,384; 17 funded births in the latest tick, no deaths, no unmet maintenance.
- All 6,704 preceding living cells independently paid their maintenance; newly assembled cells are not counted merely because capacity is available.
- Explicit finite environmental demand delivery moved 31.84375 nutrient units in 256 transfers, all absorbed in the same tick. Native total uptake including existing stock was 36.5509468 units.
- Native conservation residuals (matter, energy, charge): 0, -2.91e-11, -3.33e-16 respectively.
- The full checkpoint and its exact history are preserved privately. This repository is for public source review, not private saved bodies, raw history or telemetry.

## Engineering changes since M14

1. Native successor checkpoints: preserve lineage, exact material transactions, typed graph identity, per-cell maintenance and conservation; use guarded delta packages rather than overwriting a prior checkpoint.
2. Demand-based environmental delivery: compute requests from physical nutrient demand, route finite quantities to local external pools, and allow only native uptake and native growth to convert them into cellular material. The planner neither creates cells nor directly restores ATP.
3. In a separate 14-tick matched native fixture, both arms grew from 16 to 21 cells with five funded births and no losses. Demand delivery imported 4.1875 units versus 2,208 in the baseline; total uptake was 7.427 versus 7.503. This is a small controlled fixture, not a claim of universal large-scale performance or faster growth.
4. History storage: exact binary digests and a WITHOUT ROWID SQLite layout; a separate verified native fixture retained exact rows, typed graph, sidecars and subsequent native behavior while using about 32% less storage. The production history reached about 12.3 GB; its compact reconstruction is the immediate operational task. It is not yet complete.
5. Recorded visualization: the latest verified cell geometry is replayed from actual saved positions and cellular state. Illustrative rendering remains distinct from actual simulation data; it is not a live feed.

## Next engineering direction: autonomous growth environment

Growth should be self-directed by cells, not by the developer repeatedly adding cells. The environment needs automatic finite nutrient delivery, waste cycling, space allocation and a capacity policy responsive to local physical readiness. The source of any imported matter or energy must be accounted for. A new site or capacity slot is not a new cell: native assembly, paid maintenance, reproducible lineage and conservation are required before counting births. Compute and storage remain finite and must be monitored. This is an engineering direction, not a completed feature.

The experiment models physiology, metabolism, development and bodily signals; none of these measurements establishes subjective experience or biological equivalence.
