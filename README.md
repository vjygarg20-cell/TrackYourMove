# TrackYourMove

Browser-based home kinematic assessment suite (`kinematic_suite.html`) designed for HTTPS hosting via GitHub Pages and sharing with coded Study IDs (no participant names collected in the web app).

## Live URL & Study ID Links

- Base URL: `https://vjygarg20-cell.github.io/TrackYourMove/kinematic_suite.html`
- Coded participant link example: `https://vjygarg20-cell.github.io/TrackYourMove/kinematic_suite.html?id=SRHU-PD-001`
- Keep the `Study ID` <-> participant identity key strictly offline in a password-protected enrollment log so exported CSV files remain pseudonymous and linkable to clinical scores or biomarker/SAA tables.

## Test Protocol (~1.5 minutes)

1. **Test 1 — Alternating Finger Tapping (30 s):** Tap **A** and **B** alternately as fast and accurately as possible.
2. **Test 2 — Rest Tremor IMU (20 s):** Rest the forearm on a table with the hand relaxed and the phone flat in the palm.
3. **Test 3 — Gait Walk IMU (20 s, skippable):** Place the phone in a front pocket or waist pouch and walk along a clear, well-lit path.

## Exported CSV Files

- `<STUDY_ID>_summary.csv`: Session metadata (`study_id`, `date_iso`, `hand`, `med_state`, `device_info`) and summary metrics (`ks_30`, `at_mean_ms`, `is_var_ms2`, `imu_samples`, `tremor_rms_ms2`, `gait_samples`, `gait_rms_ms2`).
- `<STUDY_ID>_raw_events.csv`: Timestamped event log across `tap`, `imu`, and `imu_gait` streams.

## Local QC & Analysis

- Run `python verify_exports.py SRHU-PD-001` in Command Prompt to verify stream counts, estimated sampling rate, detrended RMS, and band peak frequencies before merging with biomarker/SAA datasets.
- Browser `DeviceMotionEvent` capture requires `https://` (open in Chrome on Android or Safari on iPhone rather than an in-app preview when recording).
