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
| `outputFile` | str | path of the primary text report, `None` when `writeReport` is off |
| `outputDir` | str | output folder path |
| `inputConfig` | dict | the config the solver was called with |
| `resolvedConfig` | dict | the config actually in force, defaults merged |
| `materialProps` | dict | the resolved material record, including `Tmelt_C` and `ablationThreshold_J_m2` |
| `warnings` | list | validity warnings as plain strings |
| `diagnostics` | list | the same warnings as dicts with `code`, `level`, `message` and `suggestion`, plus informational notices |
| `Tmelt_C`, `meltDetected`, `meltPulse` | | the melting point in force, whether the peak lattice temperature passed it, and the first pulse on which it did (0 when never) |
| `pulseEnergy_J`, `peakFluence_J_m2`, `absorbedFluence_J_m2` | float | the derived pulse-train quantities |

Where physically meaningful, solvers also return `nPulses` and `wallTime_s`.

Diagnostic codes: `above_melting` when the peak lattice temperature exceeds the melting point, `above_ablation` when the peak fluence exceeds the material's single-shot ablation threshold, `lateral_diffusion` when the depth solver's radial view is past its validity ratio, and the informational `coast_steps_raised` when `Ndiff` was raised to hold the coast Fourier number at 0.5. The model carries no phase change and no ablation, so a run past the first two limits describes deposited energy, not the material.

Every array key declares its axes, one results key per axis, and `describe_results` reports them as `dims`. A depth snapshot stack `TeSnapshots_C` is `[snapshotDelays_s, zGrid_m]`, the depth solver's `crossSections_C` is `[profileSnapshotPulses, radialGrid_um, zGridDiff_m]`, and the scanning maps are `[yGrid, xGrid]`. The test suite checks every returned array against its declaration.

A quick sanity check after any run:

```python
import os
assert results["solverId"]
assert os.path.exists(results["outputFile"])
```

## Per-solver payloads

Beyond the contract each solver returns its own physics payload. The complete lists are in [[Solver Reference]]. The highlights:

- **Surface point.** Full surface temperature histories in `time_s`, `Te_C`, and `Tl_C` and per-pulse accumulation arrays `TeqVals_C` and `TresidVals_C`.
- **Depth profile.** Per-pulse peak, equilibrated, residual, and base temperatures, per-pulse inversion metrics, the surface traces and first-pulse depth snapshots at exactly the requested delays, residual depth profiles at the pulses named in `profileSnapshotPulses`, and the derived radial view with its time-resolved `crossSections_C` when `enableRadialProfile` is on.
- **Radial profile.** `rGrid_um` and `finalRadialProfile_C` for the final residual profile.
- **Single pulse.** Peak and final temperatures, `invDetected` and `maxInv_K`, the surface traces, and depth snapshots at exactly the requested delays.
- **Inversion quantifier.** Inversion statistics across pulses, covering mean, maximum, slope per pulse, and correlation with base temperature.
- **Scanning beam.** `Tpeak_map_C`, `Tsurf_C`, `xGrid`, `yGrid`, the beam position per pulse in `beamX_m`, surface maps kept at `mapSnapshotPulses`, and a `.mat` snapshot path in `matPath`.

## Temperature conventions

- Keys ending `_C` are degrees Celsius and `_K` are kelvin. Inversion magnitudes such as `invMaxPerPulse_K` are temperature differences, so kelvin is the correct unit for them.
- Three recurring per-pulse temperatures describe accumulation:
  - `TePeak`, the peak electron temperature during a pulse
  - `Teq`, the common temperature right after electron-lattice equilibration
  - `Tresid`, the surface temperature after inter-pulse diffusion, which starts the next pulse

Temperatures above the melting point mean the parameter set melts the surface. They are not a melt simulation, because the model carries no latent heat; `meltDetected` and `meltPulse` flag the condition and `above_melting` appears in `diagnostics`. See [[Model Background]].

## Text reports

Each run writes a summary report into its output folder. Filenames encode the run parameters:

```text
TTM_5_MHz_500_fs_10_W_100_um_50p_gaussian.txt
```

That is repetition rate, pulse width, average power, spot radius, pulse count, and pulse profile. The report repeats the console summary, covering material properties, fluence bookkeeping, grid settings, peak temperatures, and the per-pulse accumulation values. Setting `caseTag` prefixes the filename, which is how a sweep keeps its runs apart. Set `reportHistory: False` to leave the per-sample XY table out, which is the bulk of the file on long history runs, or `writeReport: False` to write no report at all; `verbose: False` keeps the console silent.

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
