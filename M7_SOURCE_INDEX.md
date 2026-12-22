# M7 source-only review index

Matching archive: Unknown_Brain6_M7_Source_Review.zip. Relative branch names preserve provenance. Manifest lists each included relative path, byte count and SHA-256. Four complete source snapshots include their original source dependencies; they are not merged runtime branches.

| Archived branch | Purpose |
|---|---|
| brain6_native_m6_scale128_integrated/ | Actual M6 local nutrient transport/episodes, 64/128 coverage, exact optimization |
| brain6_native_m6_active_persistence/ | Inert JSON active checkpoint and fresh continuation test, exact frozen matching runtime |
| brain6_native_m7_waste_clearance/ | Local metabolic waste export, lesion, energy, finite-sink and experimental occupancy controls |
| brain6_native_m7_integrated/ | Actual16 integrated movement, charge, nutrient and clearance |
| evidence/ | Measured logs: independent foundation4096 and distinct continuous checkpoint lineage through2048; not M7 runtime states |

## Run in a new extracted local directory

Python 3.12 standard library. Never run over an existing organism.

    (cd brain6_native_m6_scale128_integrated && python -B verify_scale_logs.py)
    (cd brain6_native_m6_scale128_integrated && python -B -m unittest -v test_m6_integrated test_transport_episodes)
    (cd brain6_native_m6_scale128_integrated && python -B scale_integrated.py 64 --ticks 12 --limit 220)
    (cd brain6_native_m6_scale128_integrated && python -B scale_integrated.py 128 --ticks 12 --limit 240)
    (cd brain6_native_m6_active_persistence && python -B test_active_checkpoint.py)
    (cd brain6_native_m7_waste_clearance && python -B -m unittest -v test_waste_clearance)
    (cd brain6_native_m7_integrated && python -B -m unittest -v test_m7_integrated)

Active persistence test creates its own local sample JSON checkpoint and report; generated payloads are intentionally not shipped. Original measured report and logs are evidence. Original runtime READMEs may mention historical artifacts not included.

Read [development log](M7_DEVELOPMENT_LOG.md), [M7 waste/integration code](M7_WASTE_AND_INTEGRATION_CODE.md) and [M6 active persistence code](M6_ACTIVE_PERSISTENCE_CODE.md). Code sections contain complete actual selected files; ZIP retains exact source bytes.

Excludes historical private archives, existing organism checkpoints, pickle loaders/binaries, personal records, credentials and unrelated files. Use only matching locally generated test states. Verify source SHA before executing.

An early separate M8 proof is also included in brain6_native_m8_choice/; it layers a paid local rest/move choice on the matching M7 source. Run from extracted ZIP root:

    (cd brain6_native_m8_choice && PYTHONPATH=../brain6_native_m7_integrated:. python -B -m unittest -v test_interoceptive_choice)

Its two tests are separate from integrated M7 and do not establish full organism intelligence.
