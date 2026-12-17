# Microscopy Hackathon 3: code and results

*Team: Gokul Krishna, Kartick Biswas, Abhishek Kumar, Khushal Girish Hatkar (Indian Institute of Science)*

We entered nine challenges. Each has its own folder, and every number on this page can be reproduced with one command. `RESULTS.md` lists each result next to the command that produced it. Each challenge folder has a `NOTES.md` with the details (for 3.9 it is `c4_audit/findings.md`).

A 1-2 page summary of each challenge, including a short literature check, is in [`submission/summaries_pdf/`](submission/summaries_pdf/) as PDF. The limits of our results are at the end of this page, and we suggest reading them before relying on any number.

## The nine challenges at a glance

| Official id | Challenge | Folder | What we got |
|---|---|---|---|
| 1.9 | TEM image and diffraction analysis | `c3_analysis/`, `shared/` | Our CTF fitter self-scores 95.7 / 94.3 on a held-out seed with Poisson noise, against 81.7 for the kit's fitter. Diffraction self-score 89.3. |
| 3.8 | Autonomous TEM/STEM alignment | `c2_alignment/` | With the official evaluator on dev seeds 1-10: TEM 98.6 and corrector 90. The public baseline on the leaderboard is 46.9. |
| 3.9 | TEM-view physics audit | `c4_audit/` | Five reproducible findings, written up in the organisers' report template (`c4_audit/reports/`): scattering factors, dose has no effect, forbidden Au spots, HAADF ignores thickness, and kinematic diffraction compared with real Si. |
| 3.7 | TEM/STEM instrument calibration | `c1_twin/`, `c1_trackB/` | Track A: the fit reaches the noise floor, with a held-out synthetic self-score of 75.4 (seeds 11-13). Track B, on real Titan 300 kV Si [011] data: camLCal 1.0196 ± 0.0007 and ellipticity 1.50 ± 0.12 %. The twin has no double diffraction (28 % of the real intensity), and its high orders are 46-279× too weak. |
| 1.10 | Sample, instrument or beam | `c5_origin/` | Dev macro-F1 86.0 against the kit baseline of 50. The thresholds were tuned on the same 30 dev cases, so this is optimistic. |
| 1.18 | Can we trust the atoms? | `c1p18/` | The kit's atom finder, frozen; positions are fitted on the raw pixels and checked against a raw-image detection. On the synthetic test split (4,848 images), 0.17 % of our most-confident half fail, against 4.4 % with the starter's confidence. On the 10 real images, Gaussian smoothing erased 28 real columns (BM3D 9), and detecting on raw + fit gives F1 0.945 against 0.927 for the official Gaussian route. An optional U-Net scores best (F1 0.993) but puts back 67 % of deliberately deleted atoms. |
| 1.22 | Find it, measure it | `c1p22/` | Correlative workflows for brass, polymer and wire, each with uncertainties, plus a finding that the AFM metadata is inconsistent. |
| 2.1 | Ferroelectric domain dynamics | `c2p1/` | A ferroelastic twin period of 229 nm, hysteresis loops that are inverted and mostly global, and HH relaxation with τ = 92 min. |
| 3.19 | Know when to stop | `c3p19/` | Macro MAE 10.60 pp (11.61 nested), against 14.26 for the training mean and 20.06 for the kit. Our reliability gate does no better than random, so we make no reliability claim. |

## Setup (Windows PowerShell, Python 3.13, Node 20+)

We do not redistribute the organisers' kits (see `.gitignore`). Clone `Advanced-EM/TEM-view-hackathon-2026` and `Advanced-EM/TEM-view` (pinned at commit `54f8bba1`) next to this folder. For 3.19, also clone `DL4EM/michack3-reliable-sem`. Then:

```
$env:PYTHONUTF8="1"
$env:PYTHONPATH="$PWD\tem-view-hackathon-2026\kit;$PWD\TEM-view\tools\temview-py"
$env:TEMVIEW_ROOT="$PWD\TEM-view"
pip install numpy scipy scikit-learn matplotlib torch igor2 abtem openpyxl pillow
```

For 3.19, `$env:PYTHONPATH` also needs the starter's `src` folder (see `c3p19/NOTES.md`). The data folders `1p22/`, `2_1/` and `3_19/` hold the organisers' downloads and are not part of the code.

## How to reproduce each result

- **1.9:** run `python shared/ctf_tune.py eval 1` and `eval 2`. The predictions are in `c3_analysis/predictions.csv`.
- **3.8:** run the official `evaluate.py` with `c2_alignment/submission.py`. The logged run is `results_full_1-10.json`.
- **3.9:** run `python c4_audit/ref_f.py`, `noise_probe.py`, `forbidden_probe.py` and `thick_all.py`. The command for each finding is in `c4_audit/findings.md`. F5 comes from the 3.7 Track B real data.
- **3.7:** `python c1_twin/fit_all.py mystery` writes `c1_twin/mystery-A.profile.json`, and `python c1_twin/fit_all.py synth 11 12 13` runs the validation. For Track B, run `python c1_trackB/run_notebook.py` (or the scripts listed in `c1_trackB/NOTES.md`). It needs the real data in `c1_trackB_realdata/`.
- **1.10:** `python c5_origin/feat3.py && python c5_origin/predict.py`.
- **1.18:** open `c1p18/trustworthy_atoms_final.ipynb` and run all cells (Linux or Google Colab, no GPU). Quick mode reruns the frozen pipeline on the 10 experimental images (about 2-5 min on a CPU), scores it with the organisers' scorer and rebuilds the main figure. The notebook clones the starter `DL4EM/michack3-trustworthy-atoms` if it is missing; Section 6 lists the commands for the synthetic test split.
- **1.22:** run the `c1p22/` scripts in the order given in `c1p22/NOTES.md`.
- **2.1:** run `c2p1/load_raw.py`, `raw_loops.py` and `hh_raw.py`.
- **3.19:** run the notebook `c3p19/3_19_know_when_to_stop.ipynb`, which writes the decision trace to `c3p19/decision_trace.csv`. Or run `python c3p19/perview.py; python c3p19/policy.py; python c3p19/shift.py; python c3p19/trace.py`.

One Windows quirk: in PowerShell, `node c4_audit/probe2.mjs > c4_audit/twin_f.json` writes UTF-16. `ref_f.py` reads either encoding.

All random seeds are fixed, and we did not modify the organisers' kits.

## Limits

- The self-scores come from simulated cases we generated ourselves, because the organisers hold the truth. Official scores may differ.
- In 3.8, the corrector solver uses the simulator's known fixed phase film, which we read from the TEM-view source. It would not work on a real specimen.
- In 1.10, we set the thresholds on the same 30 dev cases we scored on, and had no independent validation set.
- In 1.18, none of the 10 real images failed, so the image-level confidence is untested on real failures. The synthetic noise levels are indexed by SSIM, not calibrated to dose, and the fitted position uncertainties underestimate the true error by 1.2-2.5×.
- In 3.7, only the focal spread is observable in these data, so Cc and dE cannot be separated. That caps the score for those two parameters.
- In 3.19, there are only 12 ROIs from 3 specimens, and our reliability (abstention) score does not predict the error.

## How we used Valency

We ran the 15 literature questions in `submission/VALENCY_PROMPTS.md` through Valency (`semantic_search_papers`, one query per question, top 8 results, on 2026-12-17). We read titles and metadata only, not abstracts. The Literature grounding section at the end of each summary lists the 38 distinct sources we kept, with title, authors, year and DOI or link, and says what each source does not cover. Valency found nothing usable for the published extinction distances, the HCCI dataset paper, SEM-AFM registration, stretched-exponential relaxation in PZT ceramics, or the focal-spread formula. Those claims therefore have no literature check. No finding was changed because of the search.
