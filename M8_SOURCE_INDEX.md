# M8/M9 public source-only review index

Matching archive: Unknown_Brain6_M8_Source_Review.zip. Each runtime branch is independent; source filenames preserved. Manifest lists exact bytes and SHA-256.

| Source branch | Purpose |
|---|---|
| brain6_native_m7_scale128/ | M7 measured 64/128 waste-clearance controls |
| brain6_native_m8_digestion_guarded/ | Symbolic paid catalytic reaction and direct-helper phase/locality repair |
| brain6_native_m8_integrated_guarded/ | Exact guarded16 normal replay, original integrated behavior and guard tests |
| brain6_native_m8_active_persistence/ | Matching original unguarded normal-path inert JSON checkpoint source and tests; synthetic seed fixtures only |
| brain6_native_m8_habitat/ | 40-tick matched original and relocated habitat choice controls |
| brain6_native_m8_scale128/ | Earlier unguarded completed 32/64 measured source and logs; 128 failure summarized without raw body state |
| brain6_native_m9_respiration/ | Isolated finite symbolic co-reactant proof and four tests |

## Fresh local reproduction

Python3.12 standard library. Extract into a new empty directory. Never overwrite or reuse an existing organism checkpoint.

    (cd brain6_native_m7_scale128 && python -B verify_scale_logs.py)
    (cd brain6_native_m8_digestion_guarded && python -B -m unittest -v test_digestion test_digestion_guards)
    (cd brain6_native_m8_integrated_guarded && python -B -m unittest -v test_m8_integrated test_digestion test_digestion_guards)
    (cd brain6_native_m8_active_persistence && python -B test_active_checkpoint.py)
    (cd brain6_native_m8_habitat && PYTHONPATH=../brain6_native_m8_active_persistence/runtime:. python -B habitat_choice.py && python -B -m unittest -v test_reports)
    (cd brain6_native_m8_scale128 && python -B scale_m8.py 32 --ticks 30 --limit 220)
    (cd brain6_native_m8_scale128 && python -B scale_m8.py 64 --ticks 30 --limit 240)
    (cd brain6_native_m9_respiration && python -B -m unittest -v test_respiration)

The active persistence test builds its own matching local sample and report; the historical sample, replay and graph payloads are excluded. The habitat test first generates its own measured reports via supplied source (historical detailed reports omitted). The earlier unguarded 128 failure is an explained limitation, not a target to rerun blindly. Original branch READMEs may mention separate artifacts or local test outputs not shipped. The habitat test uses exact matching original M8 runtime in the active-persistence runtime directory, not the new guarded version.

Read [development log](M8_M9_DEVELOPMENT_LOG.md), [M8 guarded source](M8_GUARDED_CODE.md), [M9 and choice source](M9_CO_REACTANT_AND_CHOICE_CODE.md). Mirrors contain selected complete code from exact source files with SHA-256; ZIP maintains exact bytes. Excludes all personal data, credentials, private archives, saved organism/replay/diagnostic graphs, pickle loaders/payloads, caches and unrelated binaries. No upload or phone deployment is performed by this source review.
