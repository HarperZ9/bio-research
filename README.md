<p align="center">
  <a href="https://harperz9.github.io/">
    <img src="docs/media/banner-bio-research.svg" alt="bio-research: Preregistered empirical studies and reproducible neurobiology pipelines." width="100%">
  </a>
</p>

<p align="center">
  Part of the <a href="https://harperz9.github.io/">HarperZ9 five-flagship ecosystem</a> |
  Flagship: <a href="https://harperz9.github.io/research.html">harperz9.github.io Research</a> |
  <a href="docs/media/ecosystem-plate.svg">Ecosystem architecture plate</a>
</p>

# bio-research

Preregistered empirical studies and reproducible quantitative pipelines across neurobiology (trauma functional connectivity, dense longitudinal hippocampal MRI metrology, channelrhodopsin kinetics, neuronal microtubule and tau phosphoproteomics) and Pacific Northwest forest pathology and mycology.

[![ecosystem: Sovereign Stack 2026-12-01](https://img.shields.io/badge/ecosystem-Sovereign_Stack_2026.12.01-e6e1d6?style=flat-square&labelColor=1a1712)](https://harperz9.github.io/research.html)
[![python: 3.12+](https://img.shields.io/badge/python-3.12%2B-e6e1d6?style=flat-square&labelColor=1a1712)](https://github.com/HarperZ9/bio-research)
[![license](https://img.shields.io/badge/license-see_LICENSE-e6e1d6?style=flat-square&labelColor=1a1712)](LICENSE)

## Tools Are Philosophy

Scientific credibility depends on keeping every null result in the denominator. Most literature drift begins when hypotheses shift after data inspection, negative runs stay in file drawers, or downstream citations claim mechanisms that the primary experiment never measured. `bio-research` enforces a strict empirical contract in code: pre-registration documents and SHA-256 digests ([`project-docs/prereg/HASHES.md`](project-docs/prereg/HASHES.md)) are committed before external datasets are fetched, primary DOIs are cross-checked against Crossref, positive controls and planted-effect simulations calibrate statistical power up front, and every study separates observed measurements, statistical inferences, follow-up proposals, and open questions.

Inside Zain Dana Harper's Sovereign Epistemics Stack ([harperz9.github.io](https://harperz9.github.io/)), `bio-research` serves as the empirical neurobiology and ecological metrology benchmark lane alongside [`BuildLang v2.1.0`](https://github.com/HarperZ9/buildlang), [`The Playground / Superframe v2.1.0`](https://github.com/HarperZ9/superframe), [`RAW DX12 v7.1.0`](https://github.com/HarperZ9/raw), [`The Flywheel v2.2.0`](https://github.com/HarperZ9/flywheel), and [`The Commons / CMMNS v3.12.0`](https://github.com/HarperZ9/cmmns).

## Preregistered Empirical Findings ([`project-docs/FINDINGS.md`](project-docs/FINDINGS.md))

All five completed studies publish full machine-readable receipts, pre-committed decision criteria, and calibrated null or positive outcomes:

| Study ID | Domain & Primary Dataset | Method & Calibration | Empirical Result |
|:-|:-|:-|:-|
| **F-04-1** | Common mycorrhizal network (CMN) citation audit (`Simard 1997`, `Beiler 2010`) | `200` stratified citing contexts (`100` per paper), independent blind dual coding, Cohen's kappa `0.893` (`92.5%` raw agreement) | Strict citation overreach of **`37.0%`** (`[28.2%, 46.8%]`; `52.9%` of substantive citations) for Simard 1997 and **`25.0%`** (`[17.5%, 34.3%]`; `38.5%` substantive) for Beiler 2010 ([`CODEBOOK.md`](project-docs/audit04/CODEBOOK.md)) |
| **F-07-1** | Neuronal microtubule-regulator mRNA after chronic social defeat (`GSE109315`, `GSE127812`, `GSE161726`) | 32-gene panel (`07-geneset-M.txt`), `10,000` expression-matched random sets, `2,000` within-strata permutations, leave-one-gene-out | **Discovery null** in C57BL/6Crl mPFC (`mean t = -0.18`, `p_DOWN = 0.31`, perm `p = 0.51`); replicated null in DBA/2Crl (`p_DOWN = 0.095`) and `GSE127812` (`p_DOWN = 0.40`), pivoting investigation to phosphoproteomics |
| **F-07b-1** | Stress-linked tau phosphosites in mouse mPFC after CUMS (`PXD016302`, calibrated on `PXD024829`) | Positive control `PXD024829` `Syn1 pS553` passed (`log2FC +1.35`, `t = 6.12`, exact `p_UP = 1/1716`); rotation test calibrated at `7%` false-positive rate (`<= 15%` gate) | **Weak null** across 5 quantified primary tau sites (`S202`, `T205`, `T231`, `S396`, `S404` human 2N4R): set `S = +0.24`, `95%` CI `[-0.72, +0.60]`, exact perm `p_UP = 0.30`, rotation `p_UP = 0.28` |
| **F-07c-1** | Stress-linked tau phosphosites in mouse hippocampus after chronic restraint (`PXD057176`) | Sex-blocked linear moderated-`t` model (`12` CRS vs `6` Ctrl), `2,001` stratified within-sex permutations, byte-identical `07b` positive-control rerun | **Calibrated null excluding a `1.5`-fold rise**: set-score stress coefficient `+0.04`, `95%` CI `[-0.25, +0.33]` (upper bound `< log2(1.5) = 0.585`, perm `p_UP = 0.21`), closing the deposited-table tau arm across two brain regions |
| **F-02-1** | Dense longitudinal hippocampal MRI noise floor & stress lag (`OpenNeuro ds002674`, `60` sessions) | `SynthSeg 2.0` (`robust` mode, `60/60` sessions, `0` failures), block-AR(1) GLS (`rho = 0.11`) + `5,000` block permutations | Measured **`0.77%`** day-to-day hippocampus/TIV CV (`90%` CI `[0.67%, 0.92%]`, TIV CV `0.11%`, `1.8%` two-scan resolution floor); `PSS` lag-0 (`-0.24%`/SD, `p_perm = 0.055`) and lag-1 (`-0.12%`/SD, `p_perm = 0.30`) association not detected |

## Shipped Quantitative Modules (`src/` and `tests/`)

- `src/audit04/`: Semantic Scholar citation-context retrieval, year-stratified sampling, Wilson interval estimation, Cohen's kappa inter-rater agreement, and sensitivity breakdowns for ecological literature audits.
- `src/conn01/`: Amygdala-vmPFC resting-state functional connectivity extraction, AFNI confound regression, framewise-displacement censoring (`fdrules.py`), fieldmap linking, and synthetic ground-truth recovery harnesses.
- `src/gm02/`: Longitudinal grey-matter and hippocampal volume metrology (`SynthSeg` table ingestion, within-study coefficient of variation, profile-likelihood block-AR(1) generalized least squares, and block-permutation inference).
- `src/opsin03/`: Four-state Channelrhodopsin-2 (`ChR2`) photocycle kinetic integration, irradiance-response characterization, and numerical verification against published NEURON reference models (`ModelDB 244414`, [`project-docs/opsin03/STEP1.md`](project-docs/opsin03/STEP1.md)).
- `src/phospho07b/`: Mass-spectrometry phosphoproteomics loaders (`MaxQuant` and `Spectronaut` PTM site reports), 15-mer human-to-mouse tau isoform sequence mapping (`P10637` / `2N4R`), moderated-`t` statistics, design-matrix rotation set tests, and sex-blocked hippocampal models (`07b` and `07c`).
- `src/screen07/`: Bulk transcriptomics differential-expression modeling, 20-bin expression-matched random gene-set benchmarking, leave-one-out stability sweeps, and PCA quality-control diagnostics.

## Getting Started

### User Quickstart (Inspecting Receipts and Committed Study Data)

All pre-registrations, SHA-256 manifests, audit tables, and JSON statistical receipts live directly in git and require zero external downloads to inspect:

```bash
git clone -b research/briefs https://github.com/HarperZ9/bio-research.git
cd bio-research

# Inspect the five completed empirical findings and pre-registration SHA-256 ledger
cat project-docs/FINDINGS.md
cat project-docs/prereg/HASHES.md

# Inspect committed JSON receipts for hippocampal MRI metrology, opsin kinetics, and proteomics
python3 -m json.tool project-docs/prereg/02-results/results.json
python3 -m json.tool data/opsin03/step1_numbers.json
```

Raw external genomics, proteomics, and MRI archives remain in their public scientific repositories (`GEO`, `PRIDE`, `OpenNeuro`, `ModelDB`) and are fetched against the exact byte counts and SHA-256 checksums recorded in `project-docs/prereg/*-DATA.md`. Once downloaded to a local data directory, any pipeline re-executes deterministically from `src/`:

```bash
PYTHONPATH=src python3 -m gm02.run /path/to/ds002674-synthseg /path/to/participants.tsv project-docs/prereg/02-results
PYTHONPATH=src python3 -m screen07.run /path/to/screen07-data .
```

### Developer Verification Walkthrough

Run the full unit and planted-effect calibration suite (`tests/`) across `audit04`, `conn01`, `gm02`, `opsin03`, `phospho07b`, and `phospho07c` without external datasets:

```bash
# Linux / macOS
PYTHONPATH=src python3 -m pytest tests/ -q
```

```powershell
# Windows PowerShell
$env:PYTHONPATH = 'src'; python -m pytest tests/ -q
```

The test suite verifies planted-slope recovery in block-AR(1) GLS (`test_gm02_gls.py`), conservative block-permutation type-I error under autocorrelation (`test_gm02_perm.py`), `ChR2` photocycle kinetics against `ModelDB 244414` (`test_opsin03_reference.py`), exact 15-mer tau phosphosite mapping (`test_phospho07b_seqmap.py`), correlated-set rotation calibration (`test_phospho07b_settest.py`), and sex-blocked orthogonal contrast isolation (`test_phospho07c_blocked.py`).

## Ecosystem Integration and BuildLang v2.1.0 Migration Bridge

`bio-research` serves as the empirical validation ground for the native bio-computation and active-inference stack in [`BuildLang v2.1.0`](https://github.com/HarperZ9/buildlang) (self-hosted Stage-2 zero-C compiler, `GAPS=0`, outperforming `gcc -O3` and `rustc -O3`):

- **`BuildLang v2.1.0` `N105` `stdlib/domains/` (`0`-ULP Scientific Kernels):** Provides `15/15` `0`-ULP exact special functions and domain solvers running `16.3x` to `155.6x` faster than Python (`15.44x` faster than SQLite on `BuildDB`/`qdb`). Through `BuildSDK` (`N109`) and `buildc port`, `bio-research` numerical hot loops (`gm02` profile-likelihood AR(1) GLS and block permutations, `opsin03` stiff photocycle ODEs, and `phospho07b` 10,000-draw rotation matrices) port directly into deterministic zero-allocation `.bld` binaries.
- **`N108` Unified Bio-Cybernetics & `PHY-076` Sim2Real Robotics:** Feeds empirical neurobiology parameterization (opsins, synaptic/endocrine stress timescales, and noise-floor priors) into BuildLang's `N108` Unified Bio-Cybernetics synthesis uniting Sapolsky 4-timescale neurobiology, Levin bioelectric morphogenesis, Friston active inference, and `PHY-076` Sim2Real robotics kinematics.
- **Preregistration Ledger & `The Flywheel v2.2.0` Receipts:** Pre-committed study hashes (`HASHES.md` and `prereg-ledger`) seal directly into [`The Flywheel v2.2.0`](https://github.com/HarperZ9/flywheel) (`31` consolidated packages, `115/115` Three-Plate Oracle recall, `Data Forge` `283.7k` rows/s Merkle-sealed provenance) and [`The Commons / CMMNS v3.12.0`](https://github.com/HarperZ9/cmmns) (`465,147` multimodal records with RFC 6962 `cib-verify`), alongside biophysical visualization in [`The Playground / Superframe v2.1.0`](https://github.com/HarperZ9/superframe) (`40/40` BLD + `600/600` 5-backend GPU shaders) and [`RAW DX12 v7.1.0`](https://github.com/HarperZ9/raw) (`583/583` runtime checks).

## Scope and Biosafety Policy

- Forest pathology and mycology briefs (`04`, `05`, `06`) address ecological auditing, remote-sensing detection, and forest management exclusively; zero work touches pathogen enhancement, virulence, or host-range expansion.
- Human neuroimaging analyses operate strictly on de-identified public datasets (`OpenNeuro` CC0 / public-use terms) with zero re-identification attempts.
