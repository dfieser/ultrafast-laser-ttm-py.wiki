# Results and Outputs

Every solver returns a results dict and writes a plain-text report. This page explains both.

## The shared result contract

All six solvers expose a minimal shared contract, so scripts and automated tools can treat them uniformly.

| Key | Type | Meaning |
| --- | --- | --- |
| `solver` | str | human-readable label, for example `SurfacePoint` |
| `solverId` | str | stable machine-friendly identifier, for example `surface_point` |
| `contractVersion` | str | contract version, currently `v1` |
| `material` | str | the active material preset or mode |
| `outputFile` | str | path of the primary text report |
| `outputDir` | str | output folder path |
| `inputConfig` | dict | the config the solver was called with |

Where physically meaningful, solvers also return `nPulses` and `wallTime_s`.

A quick sanity check after any run:

```python
import os
assert results["solverId"]
assert os.path.exists(results["outputFile"])
```

## Per-solver payloads

Beyond the contract each solver returns its own physics payload. The complete lists are in [[Solver Reference]]. The highlights:

- **Surface point.** Full surface temperature histories in `time_s`, `Te_C`, and `Tl_C`, per-pulse accumulation arrays `TeqVals_C` and `TresidVals_C`, and `projectedSteadyState_C` from a fitted baseline envelope.
- **Depth profile.** Per-pulse peak, equilibrated, residual, and base temperatures, per-pulse inversion metrics, and the derived radial view when `enableRadialProfile` is on.
- **Radial profile.** `rGrid_um` and `finalRadialProfile_C` for the final residual profile.
- **Single pulse.** Peak and final temperatures, plus `invDetected` and `maxInv_C`.
- **Inversion quantifier.** Inversion statistics across pulses, covering mean, maximum, slope per pulse, and correlation with base temperature.
- **Scanning beam.** `Tpeak_map`, `Tsurf`, `xGrid`, `yGrid`, and a `.mat` snapshot path in `matPath`.

## Temperature conventions

- Keys ending `_C` are degrees Celsius and `_K` are kelvin. Inversion magnitudes such as `invMaxPerPulse_K` are temperature differences, so kelvin is the correct unit for them.
- Three recurring per-pulse temperatures describe accumulation:
  - `TePeak`, the peak electron temperature during a pulse
  - `Teq`, the common temperature right after electron-lattice equilibration
  - `Tresid`, the surface temperature after inter-pulse diffusion, which starts the next pulse

Temperatures above the melting point mean the parameter set melts the surface. They are not a melt simulation, because the model carries no latent heat. See [[Model Background]].

## Text reports

Each run writes a summary report into its output folder. Filenames encode the run parameters:

```text
TTM_5_MHz_500_fs_10_W_100_um_50p_gaussian.txt
```

That is repetition rate, pulse width, average power, spot radius, pulse count, and pulse profile. The report repeats the console summary, covering material properties, fluence bookkeeping, grid settings, peak temperatures, and the projected steady state. Setting `caseTag` prefixes the filename, which is how a sweep keeps its runs apart.

## Figures

With `makePlots` true, which is the default for direct Python calls, solvers create diagnostic figures. Set `saveFigures` to true to also write them into the output folder. The command line and the MCP server default to no figures, since neither has a display to show them on.

## Saving results for later

The command line writes either a JSON summary or a `.npz` of the arrays:

```bash
laserttm run study.json --out results.json
laserttm run study.json --out results.npz
```

The JSON form summarizes very large arrays rather than inlining them, with shape, dtype, range, and samples, so a summary stays a readable size. The `.npz` form carries the arrays in full.

## The outputs folder

Generated artifacts land under `outputs/` in the working directory, overridable with `outputDir`. The folder is tracked in the repository only as a placeholder, and its contents stay out of version control by design. Treat everything inside as reproducible and disposable.
