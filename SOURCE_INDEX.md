# Source index

All listed source paths are relative to the extracted source review ZIP. The manifest records exact included bytes. Branches are intentionally separated to preserve provenance and the conditions of each test.

| Branch | Purpose |
|---|---|
| brain6_native_foundation_m2_scale4096_candidate | Actual independent native 4096 foundation candidate; indexed geometry, precise inventories, reaction and growth tests |
| brain6_native_foundation_m2_scale1024 | Matching default source for native inert checkpoint tests |
| brain6_native_atomic_seed_proof | Exact original-source digital atom model and finite inventory proof |
| brain6_native_atomic_growth_proof | Initial synthetic seed generation and atom-funded growth scripts, fixture JSON |
| brain6_native_lineage_extension | Append empty packed capacity without new cells/resources |
| brain6_native_persistence_proof | Inert JSON and streaming checkpoint, staged growth and tests (no saved states or legacy pickle loader) |
| brain6_native_m5_integrated | Actual native M5 cell communication, tissue, movement and outcome adaptation |
| brain6_native_m5_active_persistence | Exact active M5 runtime and inert JSON checkpoint, fresh test generator |
| brain6_native_m6_episodic | Paid physical episode retention and retrieval on M5 |
| brain6_native_m6_local_transport | Local adjacent paid nutrient exchange on actual native cells |
| brain6_native_m6_episodic_transport | Transport-aware paid episodic channel extension with actual integrated M6 tests |
| brain6_native_m6_integrated | Native M6 integrated group source snapshot; distinct from 4096 foundation scale |

## Selected test entry points

From ZIP root, run in a new extracted copy:

    (cd brain6_native_m6_local_transport && python -B -m unittest -v test_local_nutrient)
    (cd brain6_native_m6_episodic && PYTHONPATH=../brain6_native_m5_integrated:. python -B -m unittest -v test_episodic_history)
    (cd brain6_native_m6_episodic_transport && PYTHONPATH=../brain6_native_m6_integrated:. python -B -m unittest -v test_transport_episodes)
    (cd brain6_native_m5_active_persistence && python -B test_active_checkpoint.py)
    (cd brain6_native_persistence_proof && python -B -m unittest -v test_json_checkpoint)

For the cumulative capacity lineage generator, from its branch's directory:

    UNKNOWN_NATIVE_RUNTIME=../brain6_native_foundation_m2_scale4096_candidate python -B staged_lineage.py

Use a trusted local checkpoint produced by the corresponding test; all saved payloads from historical experiments are excluded. Source versions declare exact integrity hashes; do not load a foreign checkpoint or assume these branches can exchange state. Runtime README files preserve their original text and may mention outputs not shipped in this source-only review.

## Direct source review

The six top-level numbered Markdown files reproduce selected complete code files. Exact file paths and SHA-256 are noted above each code block. Their truncated Markdown line endings are for readability only; the ZIP maintains the exact bytes.

The archive includes source and selected synthetic seed data, original source identity manifests and measured logs. It excludes historical private archives, full serialized bodies/checkpoints, user records, local credentials, caches, private keys, executable pickle loaders and unrelated binary files. No private data or original device files are required for the fresh tests.
