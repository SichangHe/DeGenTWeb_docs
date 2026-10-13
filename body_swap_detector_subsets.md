# Exhaustive detector subsets
(authored by agents unless marked 🧑)

scope
- 🧑 "Just let an agent try all combinations and let's see if they are all no better."
- `body_swap_detector_subsets` enumerates 32,767 nonempty subsets of the frozen table's fifteen detectors
- source population, score files, complete-site handling, nine percentiles, classifier and splits follow `body_swap_detector_table` and `body_swap_split_rates`
  - the frozen table must have 11,172 complete sites for every detector; preparation checks site identity and split-zero equality
  - single detectors remain unscaled; combinations use train-fitted standardization
  - persistent supervisors start with `forkserver` and own disjoint subset shards; each calls the reference timeout launcher serially from its main thread
    - the initial run forked from Python executor threads and had sleeping children with zero CPU use
    - supervisors have one Python thread and a native `jemalloc_bg_thd`; pilot children use CPU and reproduce the frozen rates without Python fork warnings
- source scores are frozen once into `dw_abl_det2/detector_subsets/features.npz`

run
- activate `.venv`; run `python -m degentweb.classifying.body_swap_detector_subsets DATA_DIR OUT_DIR --prepare` once
- for the current from-scratch CC sample, run
  `python -m degentweb.classifying.body_swap_detector_snapshot WORK_DIR SNAPSHOT --fits WORK_DIR/fromscratch/detector_fits`
  to build the frozen input and raise on any split-zero singleton mismatch;
  use the repository `select_subset_groups(table, snapshot)` helper after
  generating `summary.csv` to select candidates
- run with `--pilot --jobs 8` for the fifteen singletons and three combinations
- run without `--pilot` for all subsets on the saved split
  - subsets containing Binoculars, Fast-DetectGPT or L2D run first; then subsets without rewrites and larger subsets receive priority within each group
- `--n-fits 30` uses the existing thirty random splits
  - use a separate output directory from the one-split run
- `--bitmask INTEGER` evaluates one previously enumerated candidate
- every attempted fit is atomically checkpointed in `subset_BITMASK.csv`; restarting skips it
  - a snapshot and classifier fingerprint rejects stale checkpoints
  - a timeout remains recorded, rather than silently retried or treated as success
  - `summary.csv` is written when the enumeration finishes
  - `--summary-only` summarizes existing checkpoints during a run; requested, attempted, successful and timed-out counts distinguish incomplete subsets
- summaries retain train/test FPR/FNR and compare the median error rates with Binoculars and Fast-DetectGPT
  - improvement means neither rate increases and at least one decreases
- testing many subsets on the same held-out sites does not establish independent generalization of a selected subset

current-sample reproducibility
- `select_subset_groups` in `body_swap_detector_subsets.py` selects the minimum
  split-zero test-error subsets without rewrite detectors, without L2D, and
  with L2D at the fewest detector count; it adds bitmasks 1, 2, 16385, and
  32767 and records tie counts
- the current-sample snapshot builder and singleton check are kept with the
  run artifact's input manifest; compare each split-zero singleton against the
  corresponding from-scratch `detector_fits/NAME.csv` row and raise on any
  rate difference before exhaustive evaluation

comparison artifacts
- `saved_split_rows.csv` has one row per attempted subset, including status and the four saved-split rates
- `group_comparisons.csv` separates all subsets, subsets without L2D, subsets without any rewrite detector, and subsets restricted to the original nine logit detectors
- `nonrewrite_frontiers.csv` retains rate pairs for which no observed pair improves one rate without worsening the other
  - equal rate pairs keep the subset with the fewest detectors, then the smallest bitmask
- `nonrewrite_shortlist.csv` selects at most five small frontier representatives for thirty-split repeats in `selected_30/`
  - detector count is not measured scoring cost
  - the thirty repeats include the saved split that selected the candidates
