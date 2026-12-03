# PyAutoCTI Workspace — Agent Instructions

This is the tutorial and example workspace for **PyAutoCTI**, a Python library for calibrating and
modelling Charge Transfer Inefficiency (CTI) in CCD imaging. These are the canonical,
agent-agnostic instructions for this repo.

## Repository Structure

- `scripts/` — Runnable Python scripts, organised by topic:
  - `overview/` — the six-part introduction to CTI and CTI calibration
  - `dataset_1d/` — 1D CTI calibration datasets: simulators, modeling, correction, results,
    advanced (database, temporal)
  - `imaging_ci/` — 2D charge injection imaging: simulators, modeling, correction,
    data_preparation, results, advanced (chaining pipelines)
  - `plot/` — the plotting API guides (function-based `autocti.plot` API)
- `notebooks/` — Jupyter notebook versions, generated from `scripts/` (do not edit directly)
- `config/` — PyAutoCTI configuration YAML files
- `dataset/` — Example 1D and charge injection datasets (simulators regenerate them)
- `output/` — Model-fit results (generated at runtime, not committed)

## Running Scripts

Scripts are run **from the repository root** so relative paths to `dataset/` and `output/`
resolve correctly:

```bash
python scripts/dataset_1d/modeling/start_here.py
```

Each topic folder has a `start_here.py` that is the canonical, always-current reference for that
topic. Results/database examples depend on outputs produced by their section's modeling scripts.

### Standard imports

```python
import autofit as af
import autocti as ac
import autocti.plot as aplt
```

### arcticpy

`import autocti` requires **arcticpy** (the C++ arctic clocking code). It is not a pip
dependency of `autocti` — it is a source-only C++ sdist, and a naive `pip install arcticpy`
downgrades numpy below 2.0. Install it with:

```bash
sudo apt-get update && sudo apt-get install -y libgsl-dev
pip install --upgrade pip setuptools wheel   # BUILD deps — --no-build-isolation
pip install numpy cython                     #   will not supply these
pip install scipy matplotlib                 # RUNTIME deps --no-deps suppresses
pip install arcticpy==2.6 --no-build-isolation --no-deps
```

Both flags have to be paid back by hand, which is where installs go wrong:
`--no-build-isolation` means pip does not read arcticpy's `build-system.requires`, so build
deps must already be present (without `setuptools` the build fails with `BackendUnavailable:
Cannot import 'setuptools.build_meta'`, and Python 3.12+ venvs no longer ship it);
`--no-deps` means `arcticpy/__init__.py`'s import of `read_noise` — which imports `scipy` and
`matplotlib` — has nothing to import, so a successful build still fails at `import arcticpy`.

Verify with `python -c "import arcticpy; from importlib.metadata import version;
print(version('arcticpy'))"`. Note arcticpy exposes **no** `__version__` attribute, so
`arcticpy.__version__` raises `AttributeError` even on a healthy install.

The full note — including the no-root header workaround — is `PyAutoCTI/AGENTS.md`
§arcticpy. The recipe's single owner, and the single `arcticpy==2.6` pin, is
`PyAutoHeart/.github/actions/install-arcticpy`, the action every CTI repo's CI runs.

## Testing / validation

Fast structural validation of scripts that run a non-linear search uses the test-mode knob:

```bash
PYAUTO_TEST_MODE=2 python scripts/dataset_1d/modeling/start_here.py
```

(`2` bypasses sampling entirely; `1` runs a reduced-iteration search; the variable is
`PYAUTO_TEST_MODE`, not `PYAUTOFIT_TEST_MODE`.)

### Smoke tests (CI)

`smoke_tests.txt` is the curated allowlist run by CI on every PR, through
PyAutoHeart's reusable smoke workflow (thin caller in
`.github/workflows/smoke_tests.yml`, chain
`PyAutoNerves PyAutoFit PyAutoArray PyAutoCTI`). Run it locally with:

```bash
python .github/scripts/run_smoke.py
```

Per-script environment comes from `config/build/profile_smoke.yaml`
(`PYAUTO_TEST_MODE=2` by default). arcticpy is **not** installed by this repo's
epilogue — the caller passes `arcticpy: true` and Heart runs its own
`install-arcticpy` action first, so the recipe has one owner across every CTI
repo.

**The list is a representative set, ordered by dependency.** Since 2026-11-05
(cti-upkeep 3a, autocti_workspace#43) it covers every area — `overview/`,
`dataset_1d/`, `imaging_ci/`, `plot/` — with 44 scripts. Scripts run in the file's
order, so each group lists its simulator before the scripts that load its data,
and a fit before the database and plot scripts that read its results. Add a new
entry in its group, after anything it depends on, and time it from a fresh clone
before promoting it. The same list is a **release gate**: PyAutoHands
`release.yml` runs it under `config/build/profile_release.yaml` (reduced real
sampler), so check both profiles.

Measured 2026-11-05 from a fresh clone (Python 3.13, run one after the other):

| group | scripts | `profile_smoke` | `profile_release` |
|---|---|---|---|
| `overview/` | 5 | 20 s | 26 s |
| `dataset_1d/` | 15 | 67 s | 98 s |
| `imaging_ci/` | 8 | 79 s | 127 s |
| `plot/` | 8 | 47 s | 67 s |
| **total** | **36** | **213 s** | **317 s** |

2026-12-03 (autocti_workspace#52): `plot/fpa/imaging_ci/database.py` now loads the
full-dataset and max-likelihood fit lists once each, and its Classic Aggregator
section reads from the `ClassicAggregator` it builds. Local laptop timings
(Python 3.13, through PyAutoHands `run_python.py`; machine load varied, so the
interleaved old/new pair on the same fit output is the fairer comparison):

| `database.py` | `profile_smoke` | `profile_release` |
|---|---|---|
| before, after a fresh fpa group run (two runs) | 156 s, 150 s | 167 s, 191 s |
| after, after a fresh fpa group run | 74 s, 80 s | 63 s |
| interleaved, same output: before / after | 90 s / 83 s, 86 s | 90 s / 68 s, 78 s |

Most of what remains is the masked-dataset load (about 26 s of an 80 s smoke run).
Group totals in the table above were not re-measured.

Left out on purpose, with the reason in `smoke_tests.txt` or the triage below:

- `overview/overview_4_charge_injection_data.py` and
  `imaging_ci/simulators/overview/non_uniform_cosmic_rays.py`: the
  non-uniform cosmic-ray simulation takes ~200–430 s on a fresh clone.
- Five scripts that currently fail (a triage of all 79 on 2026-11-05):
  `plot/fpa/imaging_ci/database.py`, `plot/diagnostics/imaging_ci/well_filling.py`,
  `dataset_1d/advanced/temporal/database.py`, `dataset_1d/advanced/temporal/plot.py`
  and `imaging_ci/advanced/chaining/noise_scaling.py`. They are tracked as their
  own bug; promote each once it is fixed.

The `modeling/start_here.py`-class scripts are smokeable because PyAutoFit#1520
(`438f56fac`) made the `PYAUTO_TEST_MODE=2/3` bypass pick a deterministic
assertion-valid point for ordered trap models with identical priors.

In a sandboxed / restricted environment, point caches at writable directories:

```bash
NUMBA_CACHE_DIR=/tmp/numba_cache MPLCONFIGDIR=/tmp/matplotlib python scripts/...
```

### Navigator catalogue (CI)

`llms-full.txt` and `workspace_index.json` in the repo root are the **generated**
LLM-facing catalogue of every script in `scripts/`. They are checked by the
`Navigator Check` workflow (`.github/workflows/navigator_check.yml`, a thin
caller of PyAutoHands' reusable `navigator_check.yml`), which runs three jobs:
a path/banner lint, an unbatched multi-start search guard, and a **staleness**
job that regenerates the catalogue and fails if it drifts from `scripts/`.

Regenerate after adding, renaming, moving or re-titling any script, and commit
the result alongside the script change:

```bash
git clone https://github.com/PyAutoLabs/PyAutoHands.git ../PyAutoHands
python3 ../PyAutoHands/autohands/regenerate_navigator.py autocti
```

Run it from the workspace root — the generator catalogues the current working
directory. It needs only `pyyaml`, not the science stack, and its output is
deterministic (two runs are byte-identical).

Two things to know before editing a script header:

- The catalogue's per-script summary is the **first prose paragraph** of the
  opening docstring, and the title line is only recognised as a title when the
  line beneath it is a `=` underline. A `-----` underline is not recognised, so
  the dashes become the summary — which is what 12 scripts did before
  autocti_workspace#29. Use `=`.
- 13 scripts still have no prose paragraph at all and catalogue as
  `(no summary in script docstring)`. That is a documentation gap, not a CI
  failure; the check does not gate on it.

## Notebooks vs Scripts

Notebooks in `notebooks/` are **generated** from the `.py` files in `scripts/`. **Always edit the
`.py` scripts, never the `.ipynb` notebooks directly.** The `# %%` marker alternates between code
and markdown cells. The release pipeline (PyAutoHands `pre_build.sh`) regenerates them, and you can
regenerate them yourself from the workspace root:

```bash
pip install ipynb-py-convert
git clone https://github.com/PyAutoLabs/PyAutoHands.git ../PyAutoHands
PYTHONPATH=../PyAutoHands/autohands python3 ../PyAutoHands/autohands/generate.py autocti
```

Commit the regenerated notebooks alongside the script changes.

## Multi-dataset fits

CTI calibration fits many datasets (e.g. injection normalizations) simultaneously. Analysis
summing (`analysis_1 + analysis_2`) was removed from PyAutoFit — multi-dataset fits wrap each
analysis in an `af.AnalysisFactor` sharing the model and combine them in an
`af.FactorGraphModel`:

```python
analysis_factor_list = [
    af.AnalysisFactor(prior_model=model, analysis=analysis) for analysis in analysis_list
]
factor_graph = af.FactorGraphModel(*analysis_factor_list)
result_list = search.fit(model=factor_graph.global_prior_model, analysis=factor_graph)
```

## Related Repos

The PyAutoCTI stack (all on the `PyAutoLabs` GitHub org):

- https://github.com/PyAutoLabs/PyAutoNerves — configuration handling
- https://github.com/PyAutoLabs/PyAutoArray — arrays, layouts, regions, masks
- https://github.com/PyAutoLabs/PyAutoFit — model composition + non-linear search
- https://github.com/PyAutoLabs/PyAutoCTI — CTI clocking (arctic), datasets, fits, analyses
- https://github.com/PyAutoLabs/autocti_workspace_test — regression scripts + Euclid heritage
- https://github.com/PyAutoLabs/PyAutoHands — notebook generation + CI

For local development these are typically cloned as siblings of this repo (`../PyAutoCTI`, etc.).

<!-- repos_sync:history:begin -->
## Never rewrite history

Never rewrite pushed history on any repo with a remote — no `git init` over a
tracked repo, no force-push to `main`, no fresh-start "Initial commit", no
`filter-repo` / `filter-branch` / `rebase -i` on pushed branches. To get a
clean tree: `git fetch origin && git reset --hard origin/main && git clean -fd`.
<!-- repos_sync:history:end -->

<!-- repos_sync:deliverable:begin -->
## Sessions end at their deliverable

A session ends when it reports its deliverable — never arm anything that
outlives the turn to wait for CI, a review or a merge: no `send_later`, no
`subscribe_pr_activity`, `CronCreate`, `ScheduleWakeup`, `/loop`, `RemoteTrigger`
create/update/run, or `Monitor` or background loop on GitHub. Judge once, report,
stop; the human re-runs `/prm` (or the batch review) when it is green. The one
exception, the shift cockpit's stream: PyAutoMind `policy/shift_cockpit_watch.md`.
Measured: five batch members armed hourly check-ins on 2026-08-31, and a mobile
`/prm` re-armed a 60-minute `send_later` all night on 2026-09-03, draining usage.
<!-- repos_sync:deliverable:end -->

<!-- repos_sync:filing:begin -->
## Where to file

Questions, help with code or an analysis, ideas, bug reports and results from a
user or collaborator — or an agent acting for one — go to
<https://github.com/orgs/PyAutoLabs/discussions> in the matching category
(Help & Questions, Ideas & Proposals, Bugs & Errors, Show and tell;
Announcements is maintainers-only), never to this repo's Issues. An agent never
runs `gh issue create` for such a report: it drafts the title, category and
body and hands them to the human (sessions cannot create Discussions). Only the
development flow — Mind prompt → `/start_dev` → `/create_issue` → one issue per
task → PR — opens issues here. Why: `PyAutoMind/policy/community_surface.md`.
<!-- repos_sync:filing:end -->

<!-- repos_sync:standards:begin -->
## Shared standards

Before changing a shared interface, consult the applicable
[organism standard](https://github.com/PyAutoLabs/PyAutoBrain/blob/main/docs/standards.md)
on demand, identify affected consumers, and validate their adoption. Change
generated guidance at its canonical source and regenerate.
<!-- repos_sync:standards:end -->
