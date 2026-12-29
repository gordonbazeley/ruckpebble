# RuckPebble Current State

App version: **1.4.2**  
Target platform: **emery** (Pebble Time Round)  
Settings key: `ruck_settings_v2`  
Schema version: **2**

---

## What works

### Watch app (C)
- Profile selection screen with up to 3 profiles; touch selects profile, centre button starts ruck
- Rucking screen shows: profile name, session pace, current pace (60s rolling), steps (session + today), current time, distance, heart rate, elapsed time, calories (ruck + walk comparison). Button-only (Up pause/resume, Down/Back menus) — no touch, to avoid accidental touches from sweat/rain during a ruck.
- Pause / resume (up button)
- Save/Resume/Discard prompt, shown in 4 cases, each with its own item order (see `dev_docs/architecture.md` § Ruck Prompt Modes) — buttons or tap a row:
  - Down button pressed: Save, Watch (exit to watchface, ruck keeps going), Music (asks phone JS to open the Music app via the `Pebble.invokeAction` Watch State plugin `launch_app`, then exits like Watch), Discard
  - Back button pressed: Discard, Save, Resume
  - App not opened for 1 minute (wakeup-scheduled check-in): Resume, Discard, Save. With auto pause on, the wakeup goes straight back to the ruck screen instead.
  - No step-count change for 1 minute mid-ruck (stillness check-in): Resume, Discard, Save. Only when Auto pause and resume is off.
- Auto pause and resume (phone setting, default on): pauses after 60s without steps (backdated to the last step), resumes after 5 new steps, keeping those steps and ending the pause when they started (steps followed by 30s of stillness are ignored as a fidget). Manual (Up) pauses auto-resume the same way when auto pause is on, and stay paused when it is off.
  - Save writes totals to persistent storage and sends activity data to phone; Discard clears the session
- Time away from the app counts as active only if you took 5+ steps during it (same day); otherwise it's treated as paused
- One-time "What's new" pop-up on the first launch after an update (`WHATS_NEW_ID`); dismiss with Select or a tap anywhere
- Resume in-progress session on launch: RESTORE prompt (Resume, New) appears, accepting goes straight to the rucking screen (not the profile screen)
- Step counting from Pebble Health, updated roughly every 10 seconds
- Lifetime totals accumulate correctly across sessions
- Timeline pins inserted on save (via phone companion)

### Phone companion JS
- Settings synced to watch on `ready`
- Lifetime totals requested from watch on `ready` (3 attempts, 1.2s timeout each)
- Config page opens GitHub Pages URL with current settings pre-populated
- `webviewclosed` correctly merges saved settings without overwriting live totals with stale data
- Timeline pins sent to Pebble timeline API on new ruck saves

### Settings page (GitHub Pages)
- Three tabs: Profiles, Calories, History
- Profiles tab: "About you" section (body weight, units, stride length) + 3 profile cards
- Profile cards show ruck weight, terrain, grade summary; pencil button opens inline editor
- Profile editor: name, pack weight (with unit suffix), grade, terrain dropdown
- Calorie chart (Calories tab) shows estimated kcal/hr at four pace options for all 3 profiles + walking baseline
- History tab: lifetime distance/calories + last ruck details (read-only)
- Info (ⓘ) buttons on: Units, Ruck weight units, Grade (per profile), Terrain (per profile)
- Save changes button hidden on Calories and History tabs (visible only on Profiles tab)
- Calorie values ≥ 10,000 formatted with comma separator
- Settings persist across browser sessions (passed in URL, returned on save)

### Ruck weight unit handling
- Ruck weight always stored internally as kg-tenths
- `ruck_weight_unit` setting is independent of general `measurement_unit`
- Default is lb (value=1) since ruck plates are sold in lb
- Display converts correctly in both directions

### Dev tooling
- `open_config.js`: local dev server for testing settings page without deploying to GitHub Pages
- `create_screenshots.py`: generates 6 annotated explainer images from real screenshots
  - `ruck_profile_screen_annotated.png`
  - `ruck_tracking_screen_annotated.png`
  - `ruck_settings_about_you_annotated.png`
  - `ruck_settings_profiles_annotated.png`
  - `ruck_settings_calories_annotated.png`
  - `ruck_settings_history_annotated.png`

---

## Recent changes (session history)

### Bug fixes
- **Ruck weight doubled in display:** `profileKcal` was applying `×0.453592` to a value already in kg-tenths. `profileDisplayName` was missing `/10` after `kgTenthsToLbTenths`. Both fixed.
- **Resume goes to profile screen instead of rucking screen:** RESTORE mode only removed the prompt window. Fixed: also remove `s_profile_window` (no animation) before removing the prompt window (animated).
- **Info button double-toggle (click shows then immediately hides):** Static `querySelectorAll(".info-btn")` at init was wiring a handler to ALL `.info-btn` elements including the ones that `renderProfileList()` would later create. After re-render, those dynamic buttons had two handlers (one from init, one from render). Fixed with event delegation on `#profile_list` + scoped static selector excludes profile list buttons.
- **`open_config.js` "Unexpected config URL format":** The phone app now sends an `https://` URL (GitHub Pages). Script only handled `data:` URIs. Fixed: added HTTPS branch that reads local `docs/config.html` and injects `?data=` from the URL params.

### Features added
- Grade info button per profile (tooltip: grade calculation guidance)
- Terrain info button per profile (tooltip: terrain effect explanation)
- "Save changes" bar hidden on Calories and History tabs
- Comma formatting for calorie values ≥ 10,000
- Settings page label change: "General units" → "Units"
- Ruck weight info text updated: "Units for ruck weight. Ruck plates are commonly sold in lb."
- Info button styling: lowercase italic, 15×15px circle

### Reverted
- **Ponytail audit removed `ruckUnit()`, `convertRuckWeightValues()`, and two label assignments from `setSharedLabels()`** — these were identified as "dead code" but the removal broke the GitHub Pages settings page. All four changes reverted; the info button and event delegation work from the same commit is kept.

### Screenshot tooling
- `screenshot_descriptions.md` restructured: settings page sections are now separate `---`-delimited documents (one per settings tab) rather than sections within one document
- `create_screenshots.py` updated accordingly: each settings section generates its own output image; `parse_document` now handles top-level key-values (no `##` heading required)

---

## Known issues / rough edges

- The Pebble SDK Python venv can break when macOS upgrades Python. Fix: `ln -sf $(which python3.13) /path/to/sdk/.venv/bin/python`. Must point to 3.13 specifically (not `python3` which may be 3.14+).
- Timeline pins use `Date.now() + 120000` as the pin time (2 minutes in the future) as a workaround for Pebble timeline ordering — the exact timestamp isn't used for display but must be in the future.
- Step counts are from Pebble Health and lag by ~10 seconds. The rucking screen shows "NB. Steps are updated every ten seconds or so" in the explainer.
- Heart rate shows `--` when no recent reading exists. App now requests a 1s HR sample period via `health_service_set_heart_rate_sample_period()` while subscribed (cancelled on unsubscribe/deinit) — without it, readings depended on the system's own sampling cadence regardless of the phone's "track HR in activities" setting (that setting only governs Workout-flagged sessions).
- What's-new popup ("Down &gt; Watch leaves your ruck running" wording, `WHATS_NEW_ID`) intermittently not appearing on a real watch relaunch with a resumable session, despite the code path looking correct — under investigation with added `APP_LOG` around `prv_maybe_show_whats_new`. Current theory: the persisted "seen" flag gets written before the window is confirmed visible, so an earlier unnoticed/interrupted show burns it permanently for that ID.
- `convertRuckWeightValues` in the settings page converts in-flight input field values when ruck weight unit changes, but `renderProfileList()` immediately rebuilds from `draftProfiles` (which already has the correct kg-tenths value), so `convertRuckWeightValues` is technically redundant. It's kept because removing it broke the live page (likely a timing or edge-case dependency not yet identified).

## Added after 1.5 (unreleased)
- App glance: launcher subtitle "Last: X km · N kcal" (`prv_update_app_glance`, set on save and at init).
- Avg/max HR for a saved ruck from `health_service_get_minute_history` (`prv_capture_session_hr`); persisted (keys 21/22), sent as `last_activity_hr_avg/max`, shown in the timeline pin body.
- Declared capabilities trimmed to `configurable`, `health`.
