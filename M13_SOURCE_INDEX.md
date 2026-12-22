# Source review index

Each named archive directory is a separate historical native runtime, not automatically interoperable with another runtime or checkpoint. Python stdlib, local no network. Run from inside each matching directory:
- guarded M8 digestion/integrated: python -B -m unittest discover -v (actual source tests)
- M9 integrated: python -B -m unittest -v test_m9_integrated
- M9 scale: python -B verify_m9_exact.py; python -B scale_m9.py 32 --ticks 30 --limit 240. All six measured 32/64/128 paired branches completed; python -B verify_logs.py checks actual coverage and conservation.
- M10: python -B -m unittest -v test_m10 test_m9_integrated
- M11: python -B -m unittest -v test_m11 test_m10 test_m9_integrated
- M12: python -B -m unittest -v test_m12 test_m11 test_m10 test_m9_integrated
- M13 motor causality: python -B -m unittest -v test_m13
- M11 X-memory: cd brain6_native_m11_x_memory; PYTHONPATH="../brain6_native_m11_transport_differentiation:$PWD" python -B -m unittest -v test_x_memory. Prospective evaluation: cd brain6_native_m11_x_memory_evaluation; PYTHONPATH="../brain6_native_m11_transport_differentiation:../brain6_native_m11_x_memory" python -B evaluate.py.
- M9/10/11 active persistence: python -B test_active_checkpoint.py (generates own local synthetic test state, source-locked matching runtime included). No stored sample or replay state is distributed.

Selected source and tests directly readable in M10_M11_CODE.md, M12_CODE.md and M13_MOTOR_CODE.md. Complete branch trees, minimal synthetic initial seeds, measured text logs, and hash manifest in the ZIP. Source identifiers in the manifest are exact SHA-256 hashes; originals were compared to the archived source. No saved organism, raw diagnostic, or private archive. See branch READMEs for assumptions, test definitions, exact physical rules, and limitations.
