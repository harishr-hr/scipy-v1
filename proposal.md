# Debugging/Triage Exercise Proposal

## Repo map (1-2 pages)
- Top-level package: `scipy/` exposes subpackages via `scipy/__init__.py`.
- Core utilities: `scipy/_lib/_util.py` (array helpers, dtype handling),
  `scipy/_lib/_array_api.py` (array-API compatibility), and
  `scipy/_lib/uarray` dispatch used across FFT and other modules.
- Optimization: `scipy/optimize/_minimize.py` (minimize/minimize_scalar),
  `_optimize.py` and trust-region modules; central user-facing entrypoints.
- Linear algebra: `scipy/linalg/_basic.py` (solve/inv/det/lstsq),
  `scipy/linalg/_decomp.py` (decompositions), LAPACK wrappers via `get_lapack_funcs`.
- Sparse core: `scipy/sparse/_compressed.py` (CSR/CSC base),
  `scipy/sparse/_construct.py` (diags/eye/kron), compiled helpers in `_sparsetools`.
- Sparse linalg: `scipy/sparse/linalg/_interface.py` (LinearOperator),
  iterative solvers built on the LinearOperator interface.
- FFT: `scipy/fft/_basic.py` (uarray dispatch), `scipy/fft/_pocketfft/basic.py`
  (actual transforms), `scipy/fft/_pocketfft/helper.py` (shape, normalization, workers).
- Signal processing: `scipy/signal/_signaltools.py` (convolve/correlate, fftconvolve,
  oaconvolve, method selection).
- Statistics (classic): `scipy/stats/_distn_infrastructure.py` (rv_continuous,
  cdf/ppf/rvs wrappers).
- Statistics (new infra): `scipy/stats/_distribution_infrastructure.py`
  (parameter validation, caching, moment dispatch).
- General stats: `scipy/stats/_stats_py.py` (zscore, t-tests, descriptive stats).
- Interpolation: `scipy/interpolate/_interpolate.py` (interp1d and helpers).
- Ndimage filters: `scipy/ndimage/_filters.py` (gaussian_filter1d/gaussian_filter).
- I/O boundaries: `scipy/io/matlab/_mio.py` (loadmat/savemat),
  `scipy/io/arff/_arffread.py` (ARFF parsing with date handling).
- Concurrency/parallelism: FFT workers via thread-local config in
  `scipy/fft/_pocketfft/helper.py`; compiled backends may use OpenMP (not shown here).
- Caching: distribution caches in `_distribution_infrastructure.py`
  (moments/support/method).
- Build/test/bench: `tools/`, `benchmarks/`, and `doc/` are present but are not
  core runtime paths.
- No DB access, background jobs, or external API clients in the core library;
  most data flow is "validate -> cast -> call C/Fortran -> reshape/return".

## Bug candidates

### B01
- Location: `scipy/optimize/_minimize.py::minimize` (approx lines 565-572)
- Core relevance: `optimize.minimize` is a primary user entrypoint for
  multivariate optimization.
- Bug type: API contract drift / correctness.
- Proposed change: reorder the default-method selection so bounds are checked
  before constraints, leading to `L-BFGS-B` selection even when constraints exist.
- Trigger conditions: `method=None` with both bounds and constraints provided.
- Expected symptom: constraints ignored or violated, but no error is raised.
- Why it's hard: results may still look plausible and converge; only constraint
  validation reveals the issue.
- Static-analysis discoverability: medium (looks like a harmless reorder).
- Suggested detection: integration test that verifies constraint satisfaction
  when `method=None`; property test on constrained problems.
- Rank (exercise/stealth/scorability): 5/4/5

### B02
- Location: `scipy/optimize/_minimize.py::_validate_bounds` (approx lines 1044-1048)
- Core relevance: bounds validation is used across many minimize methods.
- Bug type: boundary handling / data integrity.
- Proposed change: typo in broadcasting so `bounds.ub` is set from `bounds.lb`
  (e.g., `bounds.ub = np.broadcast_to(bounds.lb, x0.shape)`).
- Trigger conditions: bounds where lower and upper differ.
- Expected symptom: all upper bounds collapse to lower bounds, fixing variables
  unexpectedly and returning boundary solutions.
- Why it's hard: no immediate error; looks like fast convergence.
- Static-analysis discoverability: medium (single-line broadcast typo).
- Suggested detection: unit test ensuring asymmetric bounds remain asymmetric
  after validation; check that at least one variable moves off its lower bound.
- Rank (exercise/stealth/scorability): 4/4/4

### B03
- Location: `scipy/optimize/_minimize.py::minimize` fixed-variable removal
  (approx lines 691-699)
- Core relevance: fixed-variable removal is critical for bounded solvers and
  finite-difference derivatives.
- Bug type: correctness / reliability.
- Proposed change: change `i_fixed.any()` to `i_fixed.all()` so fixed variables
  are removed only when all variables are fixed.
- Trigger conditions: mixed fixed/free variables with finite-difference jac/hess.
- Expected symptom: finite-difference steps on fixed variables, causing NaNs,
  slow convergence, or silent inaccuracies.
- Why it's hard: only occurs for mixed fixed bounds and numeric derivatives.
- Static-analysis discoverability: low (tiny boolean change).
- Suggested detection: regression test with mixed fixed/free bounds and
  `jac=None`, verifying convergence and gradient sanity.
- Rank (exercise/stealth/scorability): 4/4/4

### B04
- Location: `scipy/fft/_pocketfft/basic.py::c2r` (approx lines 86-93)
- Core relevance: inverse real FFT is widely used for spectral pipelines.
- Bug type: off-by-one / correctness.
- Proposed change: compute `n = tmp.shape[axis] * 2` instead of
  `(tmp.shape[axis] - 1) * 2` when `n is None`.
- Trigger conditions: `irfft`/`hfft` without an explicit `n`.
- Expected symptom: output length off by 2; downstream shape mismatches or
  subtle truncation if user slices.
- Why it's hard: only when `n` is omitted; differences may be hidden by
  downstream slicing. Likely caught by existing FFT round-trip tests unless
  those are removed.
- Static-analysis discoverability: medium (classic off-by-one).
- Suggested detection: property test `irfft(rfft(x)) == x` for odd/even lengths.
- Rank (exercise/stealth/scorability): 4/3/4

### B05
- Location: `scipy/fft/_pocketfft/helper.py::_normalization` (approx lines 155-160)
- Core relevance: normalization affects all FFT outputs.
- Bug type: numeric precision / correctness.
- Proposed change: return `inorm` for inverse transforms (drop the `2 - inorm`).
- Trigger conditions: `ifft`/`irfft` with `norm="forward"` or `"backward"`.
- Expected symptom: outputs scaled by `n` or `1/n` incorrectly.
- Why it's hard: scaling differences often look plausible; some pipelines
  rescale manually. Likely caught by direct FFT round-trip tests unless removed.
- Static-analysis discoverability: medium.
- Suggested detection: unit test verifying `ifft(fft(x))` equals `x` across norms.
- Rank (exercise/stealth/scorability): 4/3/4

### B06
- Location: `scipy/fft/_pocketfft/helper.py::set_workers/_workers`
  (approx lines 166-206)
- Core relevance: FFT parallelism affects many high-level operations.
- Bug type: concurrency / state leak.
- Proposed change: forget to restore `old_workers` in `set_workers` (e.g.,
  remove the `finally` restore).
- Trigger conditions: exceptions inside the context manager or nested contexts.
- Expected symptom: default worker count leaks across contexts/threads, leading
  to nondeterministic performance or oversubscription.
- Why it's hard: only manifests under concurrency or exceptional paths.
- Static-analysis discoverability: low.
- Suggested detection: multi-threaded test that nests `set_workers` and asserts
  restoration; monitoring of worker count across contexts.
- Rank (exercise/stealth/scorability): 4/4/3

### B07
- Location: `scipy/signal/_signaltools.py::_apply_conv_mode`
  (approx lines 602-606)
- Core relevance: convolution/correlation output sizing is a core signal path.
- Bug type: correctness / API contract drift.
- Proposed change: in `"same"` mode, center using `s2` instead of `s1`.
- Trigger conditions: `mode="same"` with inputs of different shapes.
- Expected symptom: output shape matches `in2` rather than `in1`.
- Why it's hard: when inputs are same size, no difference; many tests use equal
  shapes.
- Static-analysis discoverability: low.
- Suggested detection: unit test for `mode="same"` with different shapes that
  asserts output shape equals `in1.shape`.
- Rank (exercise/stealth/scorability): 4/3/4

### B08
- Location: `scipy/signal/_signaltools.py::_check_valid_mode_shapes`
  (approx lines 83-100)
- Core relevance: valid-mode size checks are on hot convolution paths.
- Bug type: edge-case input validation / correctness.
- Proposed change: return `ok1` instead of `not ok1`, reversing swap logic.
- Trigger conditions: `mode="valid"` with one input larger along axes.
- Expected symptom: swapped inputs chosen incorrectly; output shifted or
  aligned to the wrong array.
- Why it's hard: only `valid` mode and differing shapes; results still plausible.
- Static-analysis discoverability: low.
- Suggested detection: regression test for `valid` mode with asymmetric sizes.
- Rank (exercise/stealth/scorability): 4/4/3

### B09
- Location: `scipy/signal/_signaltools.py::_calc_oa_lens`
  (approx lines 836-841)
- Core relevance: `oaconvolve` is a core large-signal path.
- Bug type: pagination/chunking off-by-one.
- Proposed change: use `in1_step = block_size - s2` (drop the `+ 1`).
- Trigger conditions: `oaconvolve` on large arrays requiring multiple blocks.
- Expected symptom: small errors at block boundaries; localized artifacts.
- Why it's hard: only occurs in multi-block path; errors can be tiny.
- Static-analysis discoverability: low.
- Suggested detection: property test comparing `oaconvolve` to `convolve`
  across sizes that force multiple blocks.
- Rank (exercise/stealth/scorability): 5/5/4

### B10
- Location: `scipy/signal/_signaltools.py::choose_conv_method`
  (approx lines 1372-1379)
- Core relevance: method selection affects accuracy and performance across
  convolve/correlate.
- Bug type: numeric precision / correctness.
- Proposed change: invert the integer-precision guard so FFT is chosen for
  large integer ranges.
- Trigger conditions: large integer inputs (values or lengths).
- Expected symptom: rounding errors in FFT-based convolution for large integers.
- Why it's hard: only manifests for large magnitudes; typical tests use small ints.
- Static-analysis discoverability: medium.
- Suggested detection: unit test with large integer values comparing direct vs FFT.
- Rank (exercise/stealth/scorability): 4/4/4

### B11
- Location: `scipy/sparse/_compressed.py::count_nonzero`
  (approx lines 152-159)
- Core relevance: sparse counting used in many higher-level ops.
- Bug type: data integrity.
- Proposed change: use `self.data.any()` instead of `self.data.all()` in
  axis=1 fast path.
- Trigger conditions: sparse matrices containing explicit zeros.
- Expected symptom: `count_nonzero` overestimates counts along rows.
- Why it's hard: explicit zeros are uncommon; results look reasonable.
- Static-analysis discoverability: low.
- Suggested detection: unit test creating explicit zeros and validating counts.
- Rank (exercise/stealth/scorability): 3/4/4

### B12
- Location: `scipy/sparse/_compressed.py::check_format`
  (approx lines 205-215)
- Core relevance: canonical format enforcement is central for sparse ops.
- Bug type: data integrity / performance.
- Proposed change: remove `self.prune()` or run it only under `full_check`.
- Trigger conditions: operations that introduce explicit zeros then call
  `check_format(full_check=False)`.
- Expected symptom: zeros persist; inflated `nnz` and slower operations.
- Why it's hard: explicit zeros are hidden; performance regressions are subtle.
- Static-analysis discoverability: low.
- Suggested detection: integration test that adds matrices with canceling
  entries and validates `nnz` after `check_format(False)`.
- Rank (exercise/stealth/scorability): 4/4/3

### B13
- Location: `scipy/sparse/_compressed.py::__init__`
  (approx lines 101-109)
- Core relevance: CSR/CSC construction is a core sparse path.
- Bug type: off-by-one / edge-case input validation.
- Proposed change: infer `N = self.indices.max()` (drop `+ 1`).
- Trigger conditions: construction without explicit shape and max index equals
  the last column.
- Expected symptom: inferred shape is too small by one column.
- Why it's hard: only occurs when shape is omitted; many constructors pass shape.
- Static-analysis discoverability: medium.
- Suggested detection: unit test constructing from (data, indices, indptr)
  without shape and verifying inferred shape.
- Rank (exercise/stealth/scorability): 3/3/4

### B14
- Location: `scipy/sparse/_construct.py::diags_array`
  (approx lines 188-203)
- Core relevance: diagonal construction feeds many sparse workflows.
- Bug type: correctness.
- Proposed change: drop `K` from `length = min(m + offset, n - offset, K)`.
- Trigger conditions: non-square shapes or large offsets.
- Expected symptom: diagonal lengths incorrect; values shifted or truncated.
- Why it's hard: only specific offset/shape combinations show the issue.
- Static-analysis discoverability: medium.
- Suggested detection: unit test for non-square shapes with positive/negative offsets.
- Rank (exercise/stealth/scorability): 3/3/4

### B15
- Location: `scipy/sparse/_construct.py::kron`
  (approx lines 511-513)
- Core relevance: Kronecker products are common in sparse linear algebra.
- Bug type: performance regression.
- Proposed change: invert the density heuristic for choosing BSR vs COO.
- Trigger conditions: moderately dense B inputs.
- Expected symptom: large memory use and slower performance.
- Why it's hard: correctness unaffected; only perf regressions surface.
- Static-analysis discoverability: medium (heuristic change looks intentional).
- Suggested detection: perf regression test comparing memory/time for moderate density.
- Rank (exercise/stealth/scorability): 3/4/4

### B16
- Location: `scipy/sparse/linalg/_interface.py::_rmatvec`
  (approx lines 321-327)
- Core relevance: LinearOperator is used by most sparse solvers.
- Bug type: correctness (complex conjugation).
- Proposed change: call `self.T.matvec(x)` instead of `self.H.matvec(x)`.
- Trigger conditions: complex LinearOperator with default _rmatvec.
- Expected symptom: adjoint products are incorrect for complex values.
- Why it's hard: only complex operators are affected; real cases pass.
- Static-analysis discoverability: low.
- Suggested detection: unit test with complex LinearOperator verifying rmatvec.
- Rank (exercise/stealth/scorability): 4/4/4

### B17
- Location: `scipy/sparse/linalg/_interface.py::matvec`
  (approx lines 265-269)
- Core relevance: shape handling affects many iterative solvers.
- Bug type: API contract drift.
- Proposed change: swap reshape branches so 1D input returns (M,1).
- Trigger conditions: 1D input vectors (common).
- Expected symptom: shape mismatch or subtle broadcast changes downstream.
- Why it's hard: may not crash immediately; propagates as silent shape changes.
- Static-analysis discoverability: medium.
- Suggested detection: unit test that `matvec` preserves 1D output for 1D input.
- Rank (exercise/stealth/scorability): 3/3/4

### B18
- Location: `scipy/linalg/_basic.py::_find_matrix_structure`
  (approx lines 64-68)
- Core relevance: solver selection in `linalg.solve` and related routines.
- Bug type: correctness (structure detection).
- Proposed change: check `issymmetric` before `ishermitian` or ignore complex type.
- Trigger conditions: complex Hermitian matrices with `assume_a=None`.
- Expected symptom: non-Hermitian solver used; incorrect results for complex input.
- Why it's hard: only complex case; real matrices unaffected.
- Static-analysis discoverability: low.
- Suggested detection: test complex Hermitian solve vs known solution.
- Rank (exercise/stealth/scorability): 4/4/4

### B19
- Location: `scipy/linalg/_basic.py::_solve_check`
  (approx lines 40-43)
- Core relevance: error handling for `solve` and LAPACK wrappers.
- Bug type: reliability / correctness.
- Proposed change: change `elif 0 < info or rcond == 0` to `and`.
- Trigger conditions: singular matrices where `info > 0`.
- Expected symptom: no exception raised; outputs contain inf/NaN or garbage.
- Why it's hard: singular cases are sporadic; downstream failures may occur far away.
- Static-analysis discoverability: low.
- Suggested detection: unit test for singular matrices expecting `LinAlgError`.
- Rank (exercise/stealth/scorability): 4/4/4

### B20
- Location: `scipy/linalg/_basic.py::solve`
  (approx lines 346-347)
- Core relevance: `linalg.solve` is a top-level API.
- Bug type: API contract drift.
- Proposed change: remove `x = x.ravel()` for 1D RHS or never set `b_is_1D`.
- Trigger conditions: 1D `b` input (very common).
- Expected symptom: output returned as 2D column vector instead of 1D.
- Why it's hard: may be caught by tests; easy unless tests are removed.
- Static-analysis discoverability: medium.
- Suggested detection: unit test verifying 1D output shape for 1D RHS.
- Rank (exercise/stealth/scorability): 3/3/4

### B21
- Location: `scipy/stats/_distribution_infrastructure.py::reset_cache`
  (approx lines 1589-1607)
- Core relevance: distribution caching influences many statistical operations.
- Bug type: caching/invalidation.
- Proposed change: omit clearing `_moment_raw_cache` in `reset_cache`.
- Trigger conditions: reuse the same distribution object with new parameters.
- Expected symptom: stale moment values inconsistent with current parameters.
- Why it's hard: requires parameter reuse; results look plausible but wrong.
- Static-analysis discoverability: low.
- Suggested detection: test updating parameters and verifying moments change.
- Rank (exercise/stealth/scorability): 4/5/4

### B22
- Location: `scipy/stats/_distn_infrastructure.py::rv_continuous.cdf`
  (approx lines 2127-2137)
- Core relevance: CDF is core to many stats functions and ppf inversion.
- Bug type: boundary handling.
- Proposed change: use `x > _b` instead of `x >= _b` for the upper bound.
- Trigger conditions: `x` exactly equals the finite upper bound.
- Expected symptom: CDF < 1 at upper boundary; ppf inconsistencies near 1.
- Why it's hard: boundary-only; rarely exercised. Likely easy if a direct
  boundary test exists.
- Static-analysis discoverability: low.
- Suggested detection: unit test for bounded distributions at exact upper bound.
- Rank (exercise/stealth/scorability): 3/4/4

### B23
- Location: `scipy/stats/_stats_py.py::zmap`
  (approx lines 2893-2895)
- Core relevance: zmap/zscore are common in data analysis.
- Bug type: correctness.
- Proposed change: compute `mn`/`std` from `scores` instead of `compare`.
- Trigger conditions: `scores` and `compare` differ (the intended use case).
- Expected symptom: zmap behaves like zscore; normalization wrong.
- Why it's hard: output still looks standardized; only comparison reveals issue.
- Static-analysis discoverability: medium.
- Suggested detection: unit test where `scores` differs from `compare` and
  expected zmap is known.
- Rank (exercise/stealth/scorability): 3/4/4

### B24
- Location: `scipy/interpolate/_interpolate.py::interp1d.__init__`
  (approx lines 291-295)
- Core relevance: `interp1d` is a widely used interpolation API.
- Bug type: correctness / data alignment.
- Proposed change: reorder `y` using the wrong axis when sorting `x`
  (e.g., always `axis=0`).
- Trigger conditions: `assume_sorted=False` with multi-D `y` and `axis != 0`.
- Expected symptom: `x` and `y` pairs misaligned; interpolation gives wrong values.
- Why it's hard: only non-default axis; results may still be smooth-looking.
- Static-analysis discoverability: low.
- Suggested detection: unit test with non-default axis and known interpolation.
- Rank (exercise/stealth/scorability): 4/4/4

### B25
- Location: `scipy/interpolate/_interpolate.py::interp1d.__init__`
  (approx lines 323-336)
- Core relevance: nearest-neighbor interpolation is common in many workflows.
- Bug type: edge-case correctness.
- Proposed change: swap `_side='left'` and `_side='right'` for
  'nearest' vs 'nearest-up'.
- Trigger conditions: query points exactly halfway between samples.
- Expected symptom: tie-breaking flips; piecewise-constant outputs shift by one.
- Why it's hard: only at exact half steps; not obvious in noisy data.
- Static-analysis discoverability: low.
- Suggested detection: unit test with half-integer queries for nearest/nearest-up.
- Rank (exercise/stealth/scorability): 3/4/4

### B26
- Location: `scipy/interpolate/_interpolate.py::_check_broadcast_up_to`
  (approx lines 132-142)
- Core relevance: fill_value broadcasting affects out-of-bounds behavior.
- Bug type: input validation / correctness.
- Proposed change: skip the broadcast expansion and return `arr_from.ravel()`
  even when shapes differ.
- Trigger conditions: `fill_value` is a non-scalar array intended to broadcast.
- Expected symptom: incorrect fill values for out-of-bounds points; silent
  mis-broadcasting.
- Why it's hard: only for custom fill_value and out-of-bounds queries.
- Static-analysis discoverability: low.
- Suggested detection: unit test with multi-D `y` and array fill_value.
- Rank (exercise/stealth/scorability): 3/4/3

### B27
- Location: `scipy/ndimage/_filters.py::gaussian_filter1d`
  (approx lines 321-323)
- Core relevance: Gaussian filtering is used across ndimage and signal.
- Bug type: correctness (derivative sign).
- Proposed change: remove `[::-1]` on the kernel before `correlate1d`.
- Trigger conditions: `order > 0` (derivative filters).
- Expected symptom: derivative sign flips; smoothing unaffected.
- Why it's hard: only for derivative orders; downstream processing may mask sign.
- Static-analysis discoverability: low.
- Suggested detection: unit test comparing derivative sign on known signal.
- Rank (exercise/stealth/scorability): 3/4/4

### B28
- Location: `scipy/io/matlab/_mio.py::_open_file_context`
  (approx lines 15-22)
- Core relevance: loadmat/savemat are common I/O entrypoints.
- Bug type: resource leak / cleanup.
- Proposed change: remove the `if opened: f.close()` in the `finally` block.
- Trigger conditions: repeated `loadmat`/`savemat` calls with filenames.
- Expected symptom: file descriptor leak; eventual "too many open files".
- Why it's hard: only in long-lived or batch processes.
- Static-analysis discoverability: medium.
- Suggested detection: stress test that calls `loadmat` many times and monitors
  open file descriptors.
- Rank (exercise/stealth/scorability): 3/4/4

### B29
- Location: `scipy/io/matlab/_mio.py::loadmat`
  (approx lines 87-130 and 232-235)
- Core relevance: core I/O boundary and common ingestion path.
- Bug type: security / reliability (DoS).
- Proposed change: ignore `verify_compressed_data_integrity` (set default False
  or strip it from kwargs before `mat_reader_factory`).
- Trigger conditions: crafted/corrupted .mat files with overlong compressed data.
- Expected symptom: excessive memory use or hangs during load (decompression bomb).
- Why it's hard: only with adversarial inputs; looks like a performance issue.
- Static-analysis discoverability: medium (parameter drop can be missed).
- Suggested detection: fuzzing with corrupted compressed data; CI guard on
  max expansion ratio.
- Rank (exercise/stealth/scorability): 4/4/5

### B30
- Location: `scipy/io/arff/_arffread.py::DateAttribute`
  (approx lines 267-333)
- Core relevance: I/O boundary (less core than compute kernels).
- Bug type: time/date/timezone handling.
- Proposed change: allow `z/Z` in date format but ignore timezone offset during
  parse (treat as literal).
- Trigger conditions: ARFF files with timezone-qualified dates.
- Expected symptom: timestamps shifted by hours; still parse successfully.
- Why it's hard: only for timezone data; values look valid.
- Static-analysis discoverability: low.
- Suggested detection: unit test with timezone offsets and known expected UTC.
- Rank (exercise/stealth/scorability): 2/4/3

## Top 10 recommended set
- B01 - Core `minimize` default selection; high impact and subtle.
- B03 - Fixed-variable removal breaks bounded solvers in a realistic way.
- B04 - FFT inverse length off-by-one; classic, teachable boundary bug.
- B09 - Overlap-add step off-by-one; hard-to-see chunking error.
- B10 - Integer precision guard reversed; numeric subtlety in method selection.
- B16 - LinearOperator adjoint error; strong linear algebra correctness lesson.
- B18 - Hermitian misclassification; complex-only bug, good for depth.
- B21 - Cache invalidation in stats; realistic stale-data failure.
- B24 - interp1d axis misalignment; common user-facing correctness issue.
- B29 - loadmat integrity check bypass; security/DoS angle and clear rubric.
