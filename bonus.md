# Bonus Objective: Call the Next Meeting

**Roll Number:** `260102210`

## Network Pattern Summary

From the training period (`train.csv`, 1–21 February 2025), the covert network consists of **Taxi 9** (the Ghost) and two rotating contacts—**Taxi 426** (2–10 Feb) and **Taxi 339** (12–20 Feb). Across all 10 training meetings, the network followed a strict schedule:

- **Zone:** `la defense` (La Défense)
- **Time:** `03:00` (Paris local time)
- **Cadence:** Every 2nd day (even-numbered dates)
- **Behavioral Signature:** Extended synchronized stops (`longest_stop_min >= 20 min`) and near-zero hourly distance (`km_driven < 1.0 km`)

Filtering `test.csv` for `taxi_id` in `[9, 339, 426]`, `zone == "la defense"`, and `longest_stop_min >= 10` (without hard-filtering the hour, so any time shift would still be caught) confirms that **Taxi 9** and **Taxi 339** maintained the exact same schedule throughout the entire test period (22 February to 2 March 2025).

---

## Part 1: Network Meetings in the Test Period (22 February – 2 March 2025)

| Date | Hour | Zone | Taxi IDs Involved | Evidence from `test.csv` |
| :--- | :--- | :--- | :--- | :--- |
| **2025-02-22** | 03:00 | La Défense (`la defense`) | 9, 339 | **Taxi 339** directly observed (`row_id: 27166`, `km_driven: 0.75 km`, `longest_stop_min: 36.1 min`, `to_predict = 1`). Taxi 9's matching 03:00 row is not in `test.csv` (its shift either started on Feb 21 or was cut off prior to 03:00), while Taxi 339's stationary signature matches the unbroken every-2-day schedule. |
| **2025-02-24** | 03:00 | La Défense (`la defense`) | 9, 339 | **Both taxis directly observed together:** Taxi 9 (`row_id: 29348`, `km_driven: 0.79 km`, `longest_stop_min: 20.2 min`, `to_predict = 0`) and Taxi 339 (`row_id: 28495`, `km_driven: 0.30 km`, `longest_stop_min: 20.5 min`, `to_predict = 0`). |
| **2025-02-26** | 03:00 | La Défense (`la defense`) | 9, 339 | **Both taxis directly observed together:** Taxi 9 (`row_id: 27403`, `km_driven: 0.75 km`, `longest_stop_min: 23.2 min`, `to_predict = 0`) and Taxi 339 (`row_id: 31525`, `km_driven: 0.84 km`, `longest_stop_min: 22.1 min`, `to_predict = 0`). |
| **2025-02-28** | 03:00 | La Défense (`la defense`) | 9, 339 | **Taxi 9** directly observed (`row_id: 26893`, `km_driven: 0.99 km`, `longest_stop_min: 28.6 min`, `to_predict = 1`). Taxi 339's 03:00 record is hidden past its shift cut-off, and Taxi 9's long stop and sub-1 km distance confirm the scheduled rendezvous. |
| **2025-03-02** | 03:00 | La Défense (`la defense`) | 9, 339 | **Taxi 339** directly observed (`row_id: 28576`, `km_driven: 0.61 km`, `longest_stop_min: 22.4 min`, `to_predict = 1`). **Taxi 9** is active one hour earlier at 02:00 in `saint-germain` (`row_id: 29581`, `km_driven: 29.19 km`, `to_predict = 1`), placing its next hour (`03:00`) directly on the meeting slot. |

**Key takeaway:** All 5 expected even-day meetings between 22 February and 2 March occurred at `la defense` at `03:00`, with no handoff away from Taxi 339. Across all 7 observed meeting rows in `test.csv`, `km_driven` ranged from **0.30 km to 0.99 km** (mean **0.72 km**, median **0.75 km**) and `longest_stop_min` ranged from **20.2 to 36.1 minutes**.

---

## Part 2: `to_predict = 1` Rows Whose Next Hour Is a Network Meeting

Checking every `to_predict = 1` row belonging to `[9, 339, 426]` where `timestamp + 1 hour` falls on a test-period meeting timestamp yields **1 exact row**:

- **`row_id: 29581`**
  - **Taxi ID:** `9` (the Ghost)
  - **Current Row Timestamp:** `2025-03-02 02:00:00` (`zone: saint-germain`)
  - **Target Hour:** `2025-03-02 03:00:00` (scheduled meeting with Taxi 339 at `la defense`, where Taxi 339 is confirmed at `row_id: 28576` with a `22.4 min` stop)
  - **Current Hour Telemetry:** `km_driven = 29.19 km`, `active_min = 38.5 min`, `idle_min = 17.2 min`, `longest_stop_min = 5.8 min`, `avg_speed_kmh = 45.4 km/h`, `prev_km_driven = 12.02 km`
  - **Model Prediction (`260102210_submissions.csv`):** **`12.24 km`** (`12.244901`)
  - **Why:**
    - The leakage-free 15-feature CatBoost model (trained on current-hour telemetry + 1-hour lag features; validation MAE **6.56 km** vs. naive baseline **8.66 km**) does not include a taxi-specific meeting indicator, so it predicts a typical late-night driving hour (`12.24 km`) given Taxi 9's high 02:00 activity (`29.19 km` driven to transit into La Défense).
    - **Domain expectation:** Because the `03:00` hour is a scheduled covert rendezvous at `la defense`—where observed network meeting rows consistently record **0.30–0.99 km** (mean **0.72 km**)—Taxi 9's true `next_hour_km` for `row_id: 29581` will be near zero (**~0.7–1.0 km**) rather than a normal driving hour.
