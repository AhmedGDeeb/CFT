# Session 6 — Credible Impact Claims and Measurement

**Venture:** SentinelMesh — Monitoring without infrastructure.

**Session date:** Wed 25 Nov 2026

**Trainer:** Dr Amani Mohamed Ali

**Author:** Ahmad Deeb, Nimra Afzaal, Sular Albalkhi, Zaid Aldeen Mohammad Kiki

**Version:** 1.1 — updated 28/11/2026 to address feedback on the Session 6 submission (three logged timestamps in the controlled trial, matched start and end points in baseline comparisons, and ranger estimates reported separately from timestamped records)

**Status:** ✅ Submitted (v1.1)

---

## Homework Task (from feedback)

> For the controlled trial, log three timestamps: first observable smoke, model detection and alert receipt. That will show where delays occur and let you test the under-two-minute target end to end. Use the same start and end points in any baseline comparison, and report ranger estimates separately from timestamped records.

**Changes in v1.1 (from feedback):**
1. **Three timestamps are logged in the controlled trial** — first observable smoke (T_obs), model detection (T_detect), alert receipt (T_receipt) — so the team can see where delay occurs and test the < 2-minute target end to end.
2. **Start and end points are matched in every baseline comparison** — the baseline and the post-deployment measurement use the same T_start → T_end definition; no "hours (estimated)" vs "minutes (logged)" comparison.
3. **Ranger estimates are reported separately from timestamped records** — the two are not pooled into one baseline number.

---

## 1. Two Indicators

### Indicator 1: Detection-to-Alert Time

- **Change to track:** Decrease in the time it takes for a wildfire to be detected and reported to responders.
- **Indicator & Unit:** Time from **first observable smoke (T_obs)** to **alert receipt at the dispatcher's dashboard (T_receipt)**, measured in **minutes**. Reported as a total and decomposed into **T_obs → T_detect** (model detection) and **T_detect → T_receipt** (relay + delivery), so delay can be attributed to a stage.
- **Data Source:** SentinelMesh gateway logs and dashboard timestamps (T_obs from test control in the trial; from observer log in the field).
- **Collection Frequency:** Continuous (automated logging); aggregated and reviewed monthly during the fire season.
- **Responsible:** Ahmad Deeb (Technical lead).

### Indicator 2: Hectares of Forest Burned per Event

- **Change to track:** Reduction in the physical damage caused by wildfires.
- **Indicator & Unit:** Hectares of forest burned per individual fire event (measured in **hectares/fire**), using a **fixed burn-area definition** (see Section 2) applied identically before and after deployment.
- **Data Source:** Global Forest Watch (GFW) satellite data (same product and same boundary year used for baseline and follow-up), cross-referenced with SANA/ministry incident reports.
- **Collection Frequency:** Annually at the end of the wildfire season (comparing 2026 baseline to 2027+ post-deployment data).
- **Responsible:** Nimra Afzaal or Sular Albalkhi (Research & Impact lead).

---

## 2. Baselines

### 2.1 Matched Start and End Points (v1.1)

Every baseline and follow-up comparison uses the **same start point and the same end point**. This is the rule that makes the comparison credible; a mismatch (e.g. comparing ranger estimates of ignition-to-dispatch against logged model-detection-to-dashboard) is not accepted as evidence.

| Comparison | T_start (same in baseline and follow-up) | T_end (same in baseline and follow-up) | Unit |
|---|---|---|---|
| **Indicator 1 — controlled trial** | First observable smoke (T_obs), set by the test operator | Alert received at the dashboard (T_receipt) | minutes |
| **Indicator 1 — field baseline vs. post-deployment** | **First observable smoke** (T_obs), from the incident record (ranger/observer log) or, where absent, recorded as *estimated* and flagged | **Alert received at the duty dispatcher** (T_receipt) | minutes |
| **Indicator 2 — hectares burned** | Fire event start date (from incident record) | Fire event declared out | hectares/fire |

> **Rule:** if the baseline can only supply an estimate for T_start but the follow-up supplies a logged T_start, the two are reported **side by side and not averaged or subtracted**. The matched-point comparison is only made where both sides have the same kind of record (both logged, or both estimated).

### 2.2 Baseline for Indicator 1 (Detection Time) — Reported in Two Separate Streams

**Stream A — Timestamped records (preferred, used for the matched comparison):**
- **Starting value:** *To be established.* The Session 2 v1.1 reconstructed incident with the duty dispatcher supplies one case; its timestamps are tagged *estimated* or *logged* with a confidence level. The team will seek at least one incident with **logged** first-observation and dispatch-receipt times.
- **Measurement period:** 2025/2026 fire season.
- **Location/Group:** Remote forest areas in Syria (coastal/mountain regions).
- **Source & Method:** Ministry/GORS incident logs and the Civil Defence operations log where available.
- **Future Comparison:** same T_obs → T_receipt definition, drawn from the same record types.

**Stream B — Ranger estimates (reported separately, not pooled with Stream A):**
- **Starting value:** collected via structured interviews with forest rangers, who estimate the average time from ignition to dispatch.
- **Measurement period:** 2025/2026 fire season (retrospective).
- **Source & Method:** structured interview; recorded as **estimates**, with the question wording and sample size logged.
- **Future Comparison:** ranger estimates will be collected with the **same question wording** post-deployment, and reported against the baseline estimates **in their own column** — never merged with timestamped records.

> **Reporting rule:** Stream A and Stream B appear in **separate columns** in every table and in the claim evidence. A Stream B estimate is never presented as a timestamp, and a Stream A timestamp is never presented as a ranger estimate.

### 2.3 Baseline for Indicator 2 (Hectares Burned)

- **Starting value:** 12,000 hectares lost across natural forest areas in 2025 (based on GFW data) — *national context figure; source and definition to be verified before use as evidence of preventable loss (per Session 2 v1.1 note)*.
- **Measurement period:** Full 2025 calendar year.
- **Location/Group:** Syria national forest boundaries.
- **Source & Method:** Global Forest Watch (GFW) platform, accessed 25 Nov 2026. Method is satellite tree-cover loss analysis. **Definition fixed for all comparisons:** the same GFW product, same boundary dataset, same burn-area definition will be used post-deployment; any change of product or definition is recorded as a break in the series, not compared directly.
- **Future Comparison:** same geographical areas and same GFW product/definition post-deployment.

---

## 3. Three-Timestamp Trial Log (v1.1)

The controlled A1/A2 trial logs **three timestamps per smoke event**, so delay can be attributed to a stage and the < 2-minute target is tested end to end.

| Timestamp | Definition | Logged by | Feeds |
|---|---|---|---|
| **T_obs** | First observable smoke at the Edge Node (test control or observer) | Test operator | Indicator 1 start point |
| **T_detect** | On-device YOLO alert raised (model detection) | Edge Node log | Model-detection stage |
| **T_receipt** | Alert received at the dispatcher dashboard (over the mesh) | Backbone / dashboard log | Indicator 1 end point |

**Derived quantities (reported separately, never merged):**
- **Detection latency** = T_detect − T_obs (A1 test, Session 3/4).
- **Relay + delivery latency** = T_receipt − T_detect (A2 test, separate).
- **End-to-end detection-to-alert time** = T_receipt − T_obs — this is the quantity tested against the **< 2-minute target**.

**Trial reporting rule:** each trial row shows all three timestamps and the two derived intervals; the end-to-end figure is only claimed where all three timestamps are logged for that event. The dispatcher's **decision** (T_decide) is *not* part of this trial — it is the separate A3 test (Session 4 v1.1, Section 5).

---

## 4. Climate Impact Claim

> **Claim Structure:**
> **"Our** solar-powered IoT mesh network **is expected to** reduce the time from **first observable smoke to alert receipt at the duty dispatcher** by up to 90% (from hours to under 2 minutes) **for** the Ministry of Emergency and Disaster Management and GORS/FIRMO **over** the pilot year, **based on** the three-timestamp trial design (T_obs → T_detect → T_receipt) and the operational assumption that automated alerts bypass the need for visual confirmation by a human bystander."

- **Claim Label:** **Expected** (forecast based on the technical architecture, not yet a Measured result).
- **Evidence We Have:**
  - **Trial design:** the three timestamps in Section 3 make the < 2-minute target testable end to end, and attribute any delay to detection or to relay.
  - **Technical target:** mesh nodes relay alerts with < 5 s latency (A2 target).
  - **Problem scale:** 12,000 ha lost in 2025 (GFW) — *national context, source and definition to be verified*.
- **Gaps & Plan:**
  - No field data from a deployed mesh yet. *How we will fill it:* run the controlled A1/A2 trial with the three-timestamp log, then pilot to measure real-world T_obs → T_receipt against the matched baseline (Section 2.1).
  - The **90% / under 2 minutes** figure is a **forecast**, stated as a target to be tested, not as a measured reduction. Any measured claim will report Stream A (timestamped) and Stream B (estimates) separately.

---

## 5. Testing Assumptions

Two riskiest assumptions in the Theory of Change (labels aligned with Session 3/4 v1.1).

### Assumption A1: Technical Reliability (edge detection)

- **Assumption:** An ESP32-CAM running YOLO can accurately detect smoke at 50–100 m in daylight with ≥ 80% recall and ≤ 20% false positives.
- **Outcome at risk:** *Immediate Results* (fast alerts). Too many false positives (fog, dust) → alert fatigue; missed smoke → system fails entirely.
- **Quick Test:** Controlled smoke test at 50–100 m with predefined 30-trial mix (fog/dust/haze look-alikes) and the three-timestamp log (Section 3).
- **Check/When:** Ahmad Deeb, within 3 weeks (Session 3/4 RAT plan).
- **Support Threshold:** Recall ≥ 80% (per smoke event), false alerts ≤ 20% of negative trials; precedence rule for mixed results per Session 4 v1.1 §3.3.

### Assumption A3: Institutional Trust (dispatcher action)

- **Assumption:** A forest ranger or dispatcher will act on an automated SentinelMesh alert without sending a patrol to verify it first. *(Label A3, matching Session 4 v1.1; Session 3 also used A3 for this.)*
- **Outcome at risk:** *Longer-term Impact* (fewer hectares burned). Verification delay → fire grows → zero reduction in response time despite the technology working.
- **Quick Test:** Workflow simulation + structured interviews with 2–3 rangers/Ministry officials; log the dispatcher's stated lead-time and false-alert tolerance.
- **Check/When:** Team via evidence log, by **7 Dec 2026** (Round 3 mentoring).
- **Support Threshold:** At least 2 of 3 officials state they would dispatch a team based on the dashboard alert plus an image snapshot.

> **Label note (v1.1):** A2 (mesh relay) and A4 (hardware cost) are unchanged from Session 4 v1.1; this session tests A1 and A3. The evidence log must use these labels (Session 4 v1.1 §2.1).

---

## 6. Revisiting the 2030 Postcard

**The 2030 Postcard (Imagined):**
> *"Dear SentinelMesh team,*
> *Last week, a fire started in the Cilician fir forest at 2:00 PM. By 2:04 PM, our response team in the valley had the exact GPS coordinates and a photo of the smoke on our dashboard. We stopped it before it burned more than half a hectare. My team didn't have to hike for hours into the dark to find it. The forest is still standing."*
> — *Commander, Syrian Civil Defence*

**The Indicator:**
The indicator that proves this postcard is real is **Indicator 1 (Detection-to-Alert Time, minutes)** combined with **Indicator 2 (hectares burned per event)**. The postcard describes a **T_obs → T_receipt** gap of 4 minutes (matching the three-timestamp log in Section 3) and the physical outcome (fire stopped at half a hectare instead of thousands). Both must be measured with the **matched start and end points** in Section 2.1, and with **estimates and timestamped records reported separately**.

---

## 7. Change Log

| Version | Date | Change |
|---|---|---|
| 1.0 | 25/11/2026 | Initial Session 6 submission |
| 1.1 | 28/11/2026 | Added three-timestamp trial log (T_obs / T_detect / T_receipt) and decomposed latency (Section 3); matched start and end points in every baseline comparison (Section 2.1); split Indicator 1 baseline into Stream A (timestamped records) and Stream B (ranger estimates) reported separately (Section 2.2); fixed GFW product/definition for Indicator 2 comparisons (Section 2.3); restated claim in terms of T_obs → T_receipt and flagged the 90% / < 2 min as a forecast to be tested; aligned assumption labels with Session 3/4 v1.1; added version number, date and change log |