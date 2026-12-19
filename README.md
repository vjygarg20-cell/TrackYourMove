# TrackYourMove

Browser-based bilateral home kinematic assessment suite (`kinematic_suite.html`) designed for HTTPS hosting via GitHub Pages and sharing with coded Study IDs (no participant names collected in the web app).

## Live URL & Study ID Links

- Base URL: `https://vjygarg20-cell.github.io/TrackYourMove/kinematic_suite.html`
- Coded participant link example: `https://vjygarg20-cell.github.io/TrackYourMove/kinematic_suite.html?id=SRHU-PD-001`
- Keep the `Study ID` <-> participant identity key strictly offline in a password-protected enrollment log so exported CSV files remain pseudonymous and linkable to clinical scores, CRF sheets, or biomarker/SAA tables.

## Consent & Registration

- Mandatory research consent checkbox gates entry to the test menu (`consent_research`, `consent_iso`).
- Optional basic covariates captured in the app: `age_years`, `sex`, `weight_kg`, `med_state`, plus optional coordinator-entered `hy_stage` and `moca_score`.
- Sensitive medical history (comorbidities, tobacco/smoking, alcohol, substance use) stays in a separate offline clinician CRF keyed by `study_id`.

## Test Menu Protocol

1. **1a. Tap Test — Right Hand (30 s):** Alternating **A**/**B** tapping.
2. **1b. Tap Test — Left Hand (30 s):** Alternating **A**/**B** tapping.
3. **2a. Tremor Test — Right Palm (20 s):** Forearm on table, phone flat in right palm.
4. **2b. Tremor Test — Left Palm (20 s):** Forearm on table, phone flat in left palm.
5. **3. Gait Test — Walk (20 s):** Phone in front pocket or waist pouch along a clear path.

## Exported CSV Files

- Per-test: `<STUDY_ID>_<slot>_summary.csv` and `<STUDY_ID>_<slot>_raw_events.csv` (`tap_right`, `tap_left`, `tremor_right`, `tremor_left`, `gait`).
- Combined session: `<STUDY_ID>_all_summary.csv` and `<STUDY_ID>_all_raw_events.csv`.
- `exploratory_kinematic_tier` is a research-only screening label and does not replace clinician-rated MDS-UPDRS, Hoehn & Yahr, or MoCA scores.

## Local QC & Analysis

- Run `python verify_exports.py SRHU-PD-001` in Command Prompt to validate streams and sampling rates.
- Run `python evaluate_efficacy.py merged_cohort.csv` to compare kinematic metrics/tiers against clinical scores and SAA kinetics.
- Open in Chrome (Android) or Safari (iPhone) over `https://` for `DeviceMotionEvent` access.
