# TrackYourMove — Kinematic Suite (PMDL)

Client-side browser tool (`kinematic_suite.html`) developed for the **Protein Misfolding Disorder Lab (PMDL)** to capture bilateral motor kinematics with zero cloud storage. All recordings remain local on the participant's device as CSV files and are linked offline exclusively via coded Study IDs (e.g., `PMDL-PD-001`).

## Assessment Slots
- **1a / 1b. Finger Tapping (Right / Left):** 30 s active capture (`ks_30`, `switches`, `at_mean_ms`, `is_var_ms2`).
- **2a / 2b. Rest Tremor IMU (Right / Left Palm):** 5 s prep countdown + 20 s capture (`prep_5s` excluded from summary `detrended_rms_ms2`).
- **3. Gait, Turn, Sit & Stand (`gait_60s_voice`):** 60 s guided IMU protocol with optional Web Speech voice-over and chimes (`prep_5s` 5 s → `walk_out_15s` 15 s → `turn_5s` 5 s → `walk_back_15s` 15 s → `sit_5s` 5 s → `stand_15s` 15 s). Voice cues apply only to this slot, with visual/chime fallback if TTS is unavailable.

## Local Exports & Schema
Each completed run prepares a pair of local CSV downloads:
- `<study_id>_<slot_id>_<med_state>_<run_stamp>_summary.csv`
- `<study_id>_<slot_id>_<med_state>_<run_stamp>_raw.csv`

Summary exports include `lab_code` (`PMDL`), `study_id`, `slot_id`, `med_state`, `run_stamp`, optional CRF covariates (`age_years`, `sex`, `weight_kg`, `hy_stage`, `moca_score`), `voice_enabled`, tapping metrics, and IMU sample/RMS fields. Session summaries can also be exported locally.

## Privacy & Deployment
- Runs over HTTPS (e.g., GitHub Pages) with no backend database or external upload.
- Sensitive identifiers, comorbidities, and clinical scales (MDS-UPDRS, H&Y, MoCA) belong in offline clinician CRFs, not in the browser.
- Uses a frosted-card layout over a subtle ambient mesh/aurora background; `DeviceMotionEvent` permission may need to be granted manually on mobile browsers.

## Downstream QC & Research Scope
- Research/screening tool only—not a standalone diagnostic or replacement for neurological examination.
- Align `verify_exports.py` and `evaluate_efficacy.py` with `gait_60s_voice` and the phase labels above before cohort analysis.
