# Session 4 — Riskiest Assumption and MVP Test Design: Follow-up

**Venture:** SentinelMesh — Monitoring without infrastructure.

**Session date:** Wed 18 Nov 2026

**Trainer:** Prof. Afonso Zinga

**Author:** Ahmad Deeb, Nimra Afzaal, Sular Albalkhi, Zaid Aldeen Mohammad Kiki

**Version:** 1.2 — updated 01/12/2026 to address trainer feedback on dispatcher workload (added pre-test shift-length and false-alert tolerance capture, calculated explicit hourly false-alert ceiling in the decision table, and synchronized the 18 no-smoke trial count with Session 3 v1.2)

**Status:** ✅ Submitted (v1.2)

---

## Homework Task

> Use the session materials to rank three assumptions and draft the smallest useful test. State what you will measure, your success threshold and how the result will guide your next step.

**Changes in v1.2 (from feedback):**

1. **Dispatcher workload & hourly false-alarm ceiling added:** Added a mandatory pre-test check with the duty dispatcher to record shift length (hours) and manageable false alerts per shift, converting them into an explicit hourly limit in the Section 3.2 decision table.
2. **Synchronized trial counts:** Updated Section 3.1 to match the reconciled 30 main trials (12 positive + 18 negative) from Session 3 v1.2.

*(v1.1 changes retained: precedence rule for mixed results, harmonised assumption labels A1–A4, and three-timestamp scheme T_detect / T_deliver / T_decide).*

---

## 1. Climate Problem & First Customer

* **Climate Problem:** Wildfires in Syria's remote forest areas are detected too late to contain because cellular coverage and grid power are absent where fires start (12,000 ha of natural forest lost in 2025, ≈2.0 Mt CO₂; 2,367 fire incidents in Q1 2026 — *national context figures; source and definition to be verified per the Session 2 v1.1 note before use as evidence of preventable loss*).
* **First Customer:** Syrian forest protection agencies — Ministry of Emergency and Disaster Management, General Organization for Remote Sensing (GORS / FIRMO platform), and civil defence units responsible for forest fire response. **Named alert recipient:** the duty dispatcher in the Civil Defence forest-fire operations room (per Session 2 v1.1).

---

## 2. Assumption Ranking

Formula: **Score = Impact × (6 – Evidence)** (Impact 1–5; Evidence 1–5 based on discovery to date).

| Rank | Assumption | Type | Impact | Evidence | Score | Smallest Useful Test |
| --- | --- | --- | --- | --- | --- | --- |
| **A1** | An ESP32-CAM running a YOLOv26n model detects controlled smoke at 50–100 m in daylight with **≥ 80% recall** and **≤ 20% false positives**. | Technical | 5 | 1 | **25** | Controlled smoke bench/field test (predefined 30-trial mix) |
| **A2** | A two-node mesh link carries the alert **≥ 400 m in obstructed (NLOS) terrain** with **< 5 s latency** and **< 5% packet loss**. | Technical | 5 | 2 | **20** | Two-node field range test (separate test) |
| **A3** | A forest ranger or agency dispatcher will act on an automated SentinelMesh alert **without independent verification**. | Demand | 5 | 2 | **20** | Structured interview + alert workflow simulation (separate test) |

### 2.1 Label Alignment with Session 3

Session 3 and the evidence log use the labels below. This file adopts them so the same assumption keeps the same name across sessions.

| Label | Meaning (canonical, all sessions) | Session 3 | Session 4 v1.0 (superseded) | Session 4 v1.1 / v1.2 |
| --- | --- | --- | --- | --- |
| **A1** | Edge smoke detection performance | A1 | A1 | **A1** OK |
| **A2** | **Mesh relay** (range, latency, packet loss) | A2 | *was dispatcher action — conflict* | **A2** OK (relay) |
| **A3** | **Dispatcher / ranger acts on alert** (demand) | A3 | *was hardware cost — conflict* | **A3** OK (dispatcher) |
| **A4** | Hardware cost fits procurement budget (viability) | — | A3 (mislabeled) | **A4** (new label, carried forward) |

* **Evidence log action:** Ensure `customer-evidence/evidence-log.md` tags entries using A2 (relay), A3 (dispatcher), and A4 (cost).

### Ranking Rationale

* **A1 (Score 25 — Technical):** Top risk. If the edge camera cannot reliably spot smoke at a practical distance, the core product value fails regardless of mesh range or budget fit.
* **A2 (Score 20 — Technical):** Second risk. Even with perfect detection, if the alert cannot cross 400 m NLOS, the dispatcher never receives it and early containment fails.
* **A3 (Score 20 — Demand):** Third risk. Even if detection and relay work, a dispatcher who requires independent verification defeats the latency advantage.
* **A4 (Score 16 — Viability, ranked fourth, not tested this session):** Unit economics ($80–$110 per Edge Node) must align with institutional/donor procurement budgets; UNDP Syria early-detection tender (Nov 2025) gives slightly more initial signal.

---

## 3. Smallest Useful Test (Testing Top Assumption: A1)

* **Hypothesis:** An ESP32-CAM running a YOLOv26n model, mounted at **2 m height**, detects controlled smoke at **50–100 m** in daylight with **≥ 80% recall**, **≤ 20% false positives**, and a false-alert rate within the duty dispatcher's shift-workload limit across a predefined 30-trial mix.
* **What We Will Measure (four separate metrics, never collapsed into one):**
1. **Recall per smoke event** — share of smoke *events* (not frames) that produced at least one correct alert, reported per distance band.
2. **False alerts per monitoring hour** — count of false alerts divided by total negative monitoring time, reported overall and by negative category (clear, fog, dust, haze).
3. **Frame-based false-positive rate** — share of individual non-smoke frames flagged as smoke, reported alongside (1) and (2) as the planned secondary metric, never substituted for them.
4. **Detection timestamp T_detect** — time from smoke introduction to *on-device* alert (see Section 5 for the three-timestamp scheme).



### 3.1 Reconciled Predefined Trial Mix (Synced with Session 3 v1.2)

Trials are fixed in advance and split by distance, matching Session 3 v1.2 (**12 positive trials** and **18 no-smoke trials** = **30 main trials**, plus 3 designated spare re-runs).

| Distance band | Positive (smoke events) | Negative — clear sky | Negative — fog | Negative — dust | Negative — haze | Total per Band |
| --- | --- | --- | --- | --- | --- | --- |
| **50 m** | 4 | 2 | 2 | 1 | 1 | **10** |
| **75 m** | 4 | 2 | 1 | 2 | 1 | **10** |
| **100 m** | 4 | 2 | 1 | 1 | 2 | **10** |
| **Subtotal (Main Mix)** | **12** | **6** | **4** | **4** | **4** | **30** |
| **Spare (re-runs, any band)** | — | — | — | — | — | **3** |
| **Total (Including Spares)** | **12** | **6** | **4** | **4** | **4** | **33** |

* **Positives:** 12 distinct controlled smoke events (4 per distance band), each event scored once for recall.
* **Negatives:** 18 total — 6 clear-sky, and 12 **look-alike** negatives split across fog (4), dust (4), and haze (4), distributed across the three distance bands so confusers are tested rigorously at range.
* **Look-alike rationale:** fog, dust and haze are the realistic confusers for a smoke model in Syrian forest terrain; omitting them would inflate apparent precision and understate false alerts per hour.
* **Spare trials:** 3 reserved for re-runs only if an environmental condition (e.g. sudden overcast, wind shift) invalidates a planned trial; re-runs are logged with the reason.

### 3.2 Pre-Set Success Thresholds & Dispatcher Workload Limit (v1.2)

Before running the trials, the team confirms the duty dispatcher's shift parameters in the Civil Defence forest-fire operations room:

* **Recorded shift length ($Z$):** **8 hours** (provisional baseline for Syrian Civil Defence shift rotations).
* **Manageable false alerts per shift ($Y$):** **2 false alerts / shift** (reflecting constrained post-war fuel, vehicle availability, and staff capacity).
* **Calculated hourly false-alert limit ($X = Y / Z$):** **$\le 0.25$ false alerts / monitoring hour** (1 false alert per 4 hours).

| Outcome | Condition | Action Rule |
| --- | --- | --- |
| ✅ **Proceed** | Recall per smoke event **≥ 80%** (≥ 10 of 12) AND false alerts **≤ 20%** of negative trials (≤ 3 of 18) AND false-alert rate **$\le 0.25$ alerts/hour** (≤ 2 per 8-hour shift) | Advance to test A2 (mesh relay) and A3 (dispatcher) |
| 🔄 **Revise** | Recall **60–79%** (8–9 of 12) OR false alerts **20–35%** of negatives (4–6 of 18) OR false-alert rate **$> 0.25$ alerts/hour** (> 2 per 8-hour shift) | Adjust camera mount height, shorten distance (e.g. 30 m), or try a lightweight model (TinyYOLO); re-run **once** using the 3 spare trials plus an equivalent predefined mix |
| 🛑 **Stop** | Recall **< 60%** (< 8 of 12) OR false alerts **> 35%** of negatives (> 6 of 18) | Halt camera-based edge AI at this price point and pivot to thermal / smoke-gas sensors (e.g. MQ-2) |

### 3.3 Precedence Rule for Mixed Results (set before the test)

Mixed results are decided by the rules below, **in this order of precedence**, so no outcome is reinterpreted after the data is seen.

| Mixed result | Precedence rule | Final outcome |
| --- | --- | --- |
| Recall **≥ 80%** BUT false alerts **> 35%** of negatives (above stop threshold) | **False-positive stop rule dominates.** A high false-alert rate makes the alert untrustworthy to the dispatcher; good recall does not rescue it | 🛑 **Stop** (pivot to thermal / smoke-gas sensors) |
| Recall **< 60%** BUT false alerts **≤ 20%** of negatives | **Recall stop rule dominates.** A model that misses most fires is not a fire detector regardless of precision | 🛑 **Stop** |
| Recall **≥ 80%** BUT false alerts **20–35%** (revise band) | **Revise dominates a Proceed.** Proceed requires both conditions met | 🔄 **Revise** (one re-run) |
| Recall **60–79%** BUT false alerts **≤ 20%** | **Revise dominates a Proceed.** Proceed requires both conditions met | 🔄 **Revise** (one re-run) |
| Recall **60–79%** AND false alerts **20–35%** | Both in revise band | 🔄 **Revise** (one re-run) |
| Recall **≥ 80%** AND false alerts **≤ 20%** BUT hourly false alerts **$> 0.25\text{/hr}$** (> 2 per 8-hr shift) | **Dispatcher-workload cap applies** (protects operations room from alert fatigue and wasted fuel) | 🔄 **Revise** (capped at Revise) |
| Recall **≥ 80%** AND false alerts **≤ 20%** AND hourly rate **$\le 0.25\text{/hr}$** | All conditions met | ✅ **Proceed** |

> **Summary of precedence:** *Stop* beats *Revise* beats *Proceed*. Within Stop, **any single stop-threshold breach on either recall or false positives stops the test** — a strong result on one metric never overrides a stop-threshold breach on the other. The dispatcher-workload cap ($\le 0.25\text{/hr}$) can lower a Proceed to Revise but cannot raise a Stop.

### 3.4 Test Caps, Ownership & Permissions

* **Pre-Test Step (Mandatory):** Confirm the exact shift length ($Z$) and manageable false-alert count ($Y$) with the Civil Defence duty dispatcher and update Section 3.2 if different from the provisional 8-hour / 2-alert baseline.
* **Caps:** Maximum **3 weeks**, ≤ $250$ budget, and **≤ 30 planned trials** (+ 3 logged spare re-runs).
* **Owner & Observer:** **Ahmad Deeb** (build, execute, log); independent team observer (**Nimra Afzaal**, **Sular Albalkhi**, or **Zaid Aldeen Mohammad Kiki**).
* **Dependencies & Permissions:** Safe outdoor daylight site with owner permission; controlled smoke source only (**no open flame / no live fire**); working ESP32-CAM node and fine-tuned YOLOv26n test setup. Results logged in `customer-evidence/evidence-log.md`.

---

## 4. How Results Guide the Next Step

* **If Proceed:** Run the **A2 mesh relay test** (two-node field range test at 400 m NLOS) and the **A3 dispatcher test** (alert workflow simulation + structured interview with the duty dispatcher) using the prototype dashboard.
* **If Revise:** Tune mounting height, shorten distance (e.g. 30 m), or test an alternative lightweight model (e.g. TinyYOLO) and execute a single follow-up round of trials using the spare trials plus an equivalent predefined mix before deciding whether to proceed or stop.
* **If Stop:** Pivot away from camera-based edge AI on ESP32-CAM toward a thermal or smoke-gas sensor array (such as MQ-2) as the primary detection mechanism.

---

## 5. Three-Timestamp Scheme for Session 6

Detection, alert delivery and the dispatcher's decision are **timed and recorded separately** so the team can tell exactly where delay occurs. This is the measurement spine the Session 6 impact case will use.

| Timestamp | Definition | Measured in | Depends on |
| --- | --- | --- | --- |
| **T_event** | Smoke introduced at the Edge Node (test control) | A1 test (this session) | — |
| **T_detect** | On-device alert raised by the YOLO model | **A1 test (this session)** | Detection performance |
| **T_deliver** | Alert received at the Backbone Node over the mesh | **A2 test (separate)** | Mesh range, topology, packet loss |
| **T_decide** | Duty dispatcher makes a dispatch decision on the alert | **A3 test (separate)** | Trust, workflow, alert format |

* **Reported quantities:**
* **Detection latency** = T_detect − T_event → from A1 (this test).
* **Relay latency** = T_deliver − T_detect → from A2 (not measured here).
* **Decision latency** = T_decide − T_deliver → from A3 (not measured here).
* **End-to-end latency** = T_decide − T_event → only claimed once A1, A2 and A3 are combined.


* **Comparison baseline:** the Session 2 v1.2 reconstructed incident (15–120 min range from first sighting to report receipt) gives the human baseline; the three timestamps above let the team say *which stage* the network improves, not just the total.
* **Out of scope for this test:** T_deliver and T_decide are **not** measured in the A1 bench test. The A1 report states this explicitly and reports only **T_detect − T_event**.

---

## 6. Change Log

| Version | Date | Change |
| --- | --- | --- |
| 1.0 | 18/11/2026 | Initial Session 4 submission |
| 1.1 | 28/11/2026 | Added precedence rule for mixed results (Section 3.3) set before the test; harmonised assumption labels with Session 3 (A2 = mesh relay, A3 = dispatcher action, hardware cost moved to A4) with a label-alignment table and evidence-log action; added three-timestamp scheme T_event / T_detect / T_deliver / T_decide for Session 6 (Section 5); predefined 30-trial mix with look-alike negatives and split reporting carried forward; added version number, date and change log |
| 1.2 | 01/12/2026 | Added pre-test dispatcher workload check (shift length and manageable false alerts per shift) and populated the explicit hourly limit ($\le 0.25\text{ alerts/hr}$ based on 2 alerts per 8-hour shift) in Section 3.2 and 3.3; synced the 18 no-smoke trial count table with Session 3 v1.2|