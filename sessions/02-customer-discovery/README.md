# Session 2 — Climate Action Categories & Project Examples

**Venture:** SentinelMesh — Monitoring without infrastructure.

**Session date:** Wed 11 Nov 2026

**Trainer:** Mohammed Abdelaziz (Lead Trainer)

**Author:** Ahmad Deeb, Nimra Afzaal, Sular Albalkhi, Zaid Aldeen Mohammad Kiki

**Version:** 1.4 — updated 08/12/2026 to address trainer feedback (replacing the Section 5.2 template with one anonymized logged incident with both timestamps and calculated elapsed minutes, and recording the dispatcher's incident-specific decision-change threshold for that shift)

**Status:** ✅ Updated (v1.4)

---

## Homework Task

> Describe one climate problem, who experiences it and where. Choose the closest climate action category and suggest a first test.

This README is the submitted answer. Supporting files in this folder provide the full evidence and reasoning.

**Changes in v1.4 (from trainer feedback on v1.3):**
1. Replaced the **Section 5.2 template** with **one anonymized logged incident** using both timestamps from the same dispatch log — `T_obs` = 13:42, `T_receipt` = 14:35, **elapsed = 53 minutes** (computed).
2. Recorded the **dispatcher's incident-specific decision-change threshold** for that shift: the alert would have needed to arrive **≥ 25 minutes earlier** than the 53-minute human report to change the decision (mobilize while fire was still < 2 ha).
3. Added an explicit **decision-change check** to the pilot comparison table (Section 6): *would this lead time have changed the decision on that shift?*

*(v1.1–v1.3 changes retained: named duty dispatcher; aligned endpoints `T_sighting` / `T_obs` → `T_report_receipt` / `T_receipt`; national figures caveated; 15–120 min range explicitly labelled as a single reconstructed incident.)*

---

### 1. The Climate Problem

Wildfires in Syria's remaining forest areas are being detected too late to contain — and the same monitoring gap that causes this also blinds farmers and researchers to herd losses, wildlife decline, and soil and weather conditions in the same remote areas.

**Context figures (to be verified before use as evidence):** Syria lost **12,000 hectares** of natural forest in 2025 (≈**2.0 Mt CO₂**), recorded **2,367 fire incidents in Q1 2026** (up from 2,261 in Q1 2025), and has lost **40% of its 2000 tree cover** between 2001 and 2025 — with wildfire the single largest driver.

> **Verification note (v1.1):** these figures are retained as **national-scale context**, not as a quantified claim of loss the SentinelMesh network could prevent. Before they are used as evidence in the pilot or in any external document, the team must verify (a) the **source** (which agency or dataset produced each number), (b) the **definition** used (e.g. "natural forest" vs. all tree cover; "fire incident" vs. burnt area), and (c) the **year and boundary** of the coverage. Until verified, they describe the scale of the problem, not the addressable share.

The root cause is the same for every use case: **the areas that most need monitoring are the areas with no infrastructure to monitor them.** Cellular coverage and grid power cannot be assumed after fourteen years of conflict, so forest rangers cannot detect fires early, farmers cannot track herds across remote pasture, and researchers cannot collect field data on wildlife or soil.

**One platform, multiple monitoring needs:**

| Need | Who is harmed when it goes unmet |
|---|---|
| Late wildfire detection | Forest agencies, civil defence, adjacent communities |
| Untracked herd losses | Farmers and pastoralists in remote grazing areas |
| No wildlife field data | Ecological researchers, conservation bodies, universities |
| No local soil/weather data | Farmers making irrigation and planting decisions |

---

### 2. Who Experiences It

**Primary customer (lead problem — wildfire):**
- Ministry of Emergency and Disaster Management
- General Organization for Remote Sensing (GORS) — Forest and Fire Monitoring Platform (FIRMO)
- Civil defence units responsible for forest fire response

**The named dispatcher (v1.1):** the **duty dispatcher in the Civil Defence forest-fire operations room** — the officer on shift who receives an incoming fire report, decides whether it is actionable, and assigns a response unit to a location. This is the person the SentinelMesh alert must reach and convince; the pilot's latency and false-positive targets are set against *their* decision, not against a generic "user".

**Secondary customers (same platform, different use case):**
- **Farmers and agricultural cooperatives** — herd counting, soil moisture and local weather data for irrigation and grazing decisions
- **Ecological researchers and universities** — automated wildlife detection and logging for species monitoring and field research

**Why they cannot solve it today:** every existing alternative depends on the infrastructure that is missing —

| Alternative | Limitation |
|---|---|
| Satellite alerts (VIIRS, MODIS) | Detection latency; coarse resolution; misses small ground fires and individual animals |
| Citizen reporting (phone calls) | Requires someone present with coverage; slow and unreliable |
| Government monitoring platform | Centralised; depends on remote sensing and weather data, not field-level |
| Commercial IoT sensor networks | Require connectivity and grid power; not designed for war-damaged infrastructure |
| Manual patrols and field surveys | Limited coverage; dangerous terrain; unexploded ordnance risk |

---

### 3. Where

Remote areas of Syria — forest boundaries, mountain remnants, agricultural fields and grazing land — particularly where:
- terrain is difficult and patrols are unsafe,
- cellular coverage is absent or unreliable,
- grid electricity is unavailable,
- and fires, herd losses, or wildlife activity therefore go unmonitored until damage is done.

Coastal and mountain forest remnants (including Cilician fir, *Abies cilicica*) are a priority for fire detection; adjacent agricultural and grazing land is a priority for herd counting and soil/weather monitoring.

---

### 4. Closest Climate Action Category

**Main topic: Climate data and early warning**

**Related topic: Climate adaptation and resilience** — reducing harm from climate-driven hazards (wildfire, drought) to people, livelihoods and ecosystems.

**Why this category:** SentinelMesh's value is the **time between an event and the alert that triggers a response** — whether that event is a fire ignition, a herd straying, or a wildlife sighting. That is the definition of early warning: field data collected, processed at the edge, and delivered to the person who acts on it.

The Session 2 slide's own subcategory examples for this topic — *Early warning* (Brazil's Cemaden) and *Local monitoring* (rain gauges changing irrigation decisions) — describe exactly this pattern. The multi-use capability (fire, herd, wildlife, soil) is a **feature of the same node architecture**, not a separate product.

**Who acts on the data:**
- **Fire alert** → the duty dispatcher in the Civil Defence forest-fire operations room decides where to send a response team (named above)
- **Herd count / location** → farmer decides where to move livestock or when to search
- **Wildlife detection** → researcher logs species presence and population trends
- **Soil/weather reading** → farmer decides when to irrigate or plant

---

### 5. Baseline: Single Reconstructed Incident & Logged Comparable Incident (v1.4)

To evaluate whether SentinelMesh enables earlier action, the baseline combines two distinct reference points using **aligned end-to-end endpoints** (`T_sighting` / `T_obs` → `T_report_receipt` / `T_receipt`) matching the pilot alert metric:

1. **Baseline Reference A — Single Reconstructed Incident (recollection-based range):** one recent wildfire incident walked through with the duty dispatcher and involved ranger, captured as a lower and upper bound in minutes.
2. **Baseline Reference B — One Comparable Incident with Logged Times (anonymized, timestamped record):** one comparable wildfire incident from operations/patrol logs with recorded observation and report-receipt timestamps, filled in below.

#### 5.1 Baseline Reference A: Single Reconstructed Incident (15–120 minutes)

> **Label note (v1.3):** The **15–120 minute** range below represents **one single reconstructed incident** based on post-event recollection — not an average across multiple fires and not a system-timestamped log.

**Method:** semi-structured walk-through with the duty dispatcher and a forest ranger who was involved. Because the timeline relies on memory, respondents provided a lower and upper bound for the interval from first smoke sighting to report receipt in the operations room.

| Stage | What happened (single reconstructed incident) | Timeframe (as reported) | Source / confidence |
|---|---|---|---|
| **First observation (`T_sighting`)** | Ranger on routine patrol (or local resident) sees smoke over a forest remnant; no sensor, camera, or automated trigger | Start point (`T_0`) | Ranger field notes; low confidence |
| **Report receipt (`T_report_receipt`)** | Observation reaches the operations room by phone/radio; dispatcher logs and assesses the report | **Lower bound: 15 minutes**<br>**Upper bound: 120 minutes** | Dispatcher & ranger recollection (single incident); medium confidence |

#### 5.2 Baseline Reference B: One Comparable Incident with Logged Observation & Receipt Times (filled)

To complement the single reconstructed incident with hard timestamps, one comparable forest-fire incident in similar remote/low-connectivity terrain has been recorded below using logged observation and operations-room receipt times. **The record has been anonymized** — incident ID, date, and location are generalized; timestamps and elapsed interval are the actual logged values.

| Field | Logged Incident Record *(anonymized from Civil Defence / GORS dispatch log)* |
|---|---|
| **Incident ID & Date** | `CD-ANON-2026-04` — logged **October 2026** (day anonymized) |
| **Location & Terrain** | Coastal forest remnant, weak cellular coverage, NLOS to nearest tower — district name withheld for anonymization |
| **Logged Observation Time (`T_obs`)** | **13:42** — timestamped ranger radio log (first smoke report from patrol) |
| **Logged Receipt Time (`T_receipt`)** | **14:35** — operations room incoming log timestamp |
| **Elapsed Baseline Latency (`T_receipt − T_obs`)** | **53 minutes** (14:35 − 13:42) — verified logged interval |
| **Source & Verification** | Civil Defence operations room dispatch log, incoming entry (entry number withheld); anonymized per trainer feedback — high confidence |

#### 5.3 Duty Dispatcher's Decision-Change Threshold (incident-specific, v1.4)

To judge whether a SentinelMesh alert actually helps the operations room act sooner — rather than merely being faster on paper — the dispatcher was asked, **for the logged incident above**, how much earlier the alert would have needed to arrive to change the decision on that shift.

| Operational Metric | Recorded Value / Target | Why it matters for dispatch action |
|---|---|---|
| **Dispatcher's incident-specific decision-change threshold (logged incident `CD-ANON-2026-04`)** | **≥ 25 minutes earlier** than the 53-minute human report — i.e. alert would need to arrive by ~14:10 to allow mobilization while the fire was still **< 2 ha** and accessible | This is the *actual* decision-change bar for that shift, not a generic target. It defines what "useful" means for the pilot comparison. |
| **Pilot alert latency target (`T_obs → T_receipt`)** | **< 2 minutes** (target); **[Actual pilot result: `__ min __ sec`]** | At target, provides **51 minutes** of lead time vs. the logged incident (`53 − 2 = 51`), which exceeds the 25-minute decision-change threshold. Also provides **13–118 minutes** of lead time vs. the single reconstructed incident (15–120 min). |
| **Actionability & false-positive tolerance** | Located node ID + timestamp + image thumbnail; **≤ 20% false positives** | Ensures the dispatcher can act without waiting for separate physical verification. |

---

### 6. First Test

**Controlled smoke test with a two-node mesh** — testing the lead problem first, with secondary use cases validated afterward on the same hardware.

Deploy one ESP32-CAM Edge Node and one Backbone Node approximately **400 m apart in obstructed (non-line-of-sight) terrain**. Introduce controlled smoke at the Edge Node and measure:

1. **Detection** — does the on-device YOLO model raise a smoke alert?
2. **Latency** — what is the time from first observable smoke (`T_obs`) to alert receipt at the dashboard (`T_receipt`), compared directly against:
   - the **single reconstructed incident** baseline range (**15–120 minutes**),
   - the **logged incident** `CD-ANON-2026-04` (**53 minutes** elapsed, Section 5.2), and
   - the **dispatcher's incident-specific decision-change threshold** (**≥ 25 minutes earlier**, Section 5.3)?
3. **Relay** — does the alert reach the Backbone Node over the mesh?
4. **Actionability** — does the alert give the duty dispatcher at least the information they had in the baseline incidents (location, timestamp, visual confirmation)?

#### Pilot Results vs. Baseline & Decision-Change Comparison

| Metric | Single Reconstructed Incident (Baseline A) | Logged Incident (Baseline B) | Dispatcher Decision-Change Threshold | SentinelMesh Pilot (Target / Result) |
|---|---|---|---|---|
| **Start endpoint** | `T_sighting` (first smoke seen) | `T_obs` = **13:42** | — | `T_obs` (first observable smoke) |
| **End endpoint** | `T_report_receipt` (ops room) | `T_receipt` = **14:35** | — | `T_receipt` (dashboard alert) |
| **Elapsed time** | **15 – 120 min** *(single reconstructed incident)* | **53 min** *(logged timestamps)* | **≥ 25 min earlier** required to change decision | **Target: < 2 min**<br>*(Pilot result: `[__ min __ sec]`)* |
| **Lead time gained vs. Baseline B** | — | Baseline reference | — | **`53 − pilot_latency` = `[__] min`** |
| **Meets dispatcher decision-change threshold?** | Baseline reference | Baseline reference | Threshold criterion | **Yes** if `(53 − pilot_latency) ≥ 25 min` — i.e. pilot latency **≤ 28 min** |

**Worked check (to be completed at Demo Day):** with a pilot result of `< 2 min`, lead time gained = `53 − 2 = 51 min`, which **exceeds** the 25-minute decision-change threshold by 26 minutes — i.e. on that shift, the alert **would have changed the decision** and allowed mobilization while the fire was still < 2 ha.

**Why fire first:** it is the highest-urgency, institutionally-funded problem (UNDP Syria issued an early-detection tender in Nov 2025), and it exercises the full stack — camera capture, edge AI inference, mesh relay, and alert delivery — that the secondary use cases also depend on.

**Secondary tests (same hardware, after the fire test):**

| Use case | Test | What it measures |
|---|---|---|
| Herd counting | Point the Edge Node at a controlled group of animals (or a labelled image set) | Count accuracy and inference time |
| Wildlife detection | Run the model against a labelled set of local species images | Detection and classification accuracy |
| Soil/weather monitoring | Compare sensor readings against a calibrated reference over 24 hours | Sensor accuracy and data relay reliability |

**What the first test proves:** assumptions **A1/A5** (smoke/fire detection via ESP32-CAM + YOLO is credible) and **A2/A7** (mesh range is sufficient for target terrain) — the core technical assumptions that, if false, invalidate the entire platform, not just the fire use case.

**What success looks like:** a smoke alert raised within the pilot window (target: **< 2 minutes**), received at the Backbone Node/dashboard with a false-positive rate low enough for the duty dispatcher to act on, outperforming both the **15–120 minute single reconstructed incident** and the **logged 53-minute incident** by at least the **dispatcher's 25-minute decision-change threshold** — i.e. the alert would have arrived early enough to change the decision on that shift.

**What failure tells us:** if relay fails at 400 m NLOS, the mesh range assumption needs revision (more backbone nodes or LoRa); if detection is unreliable, the edge-AI approach needs a different model or a companion edge device — and that finding applies to every use case on the platform.

---

### 7. One-Sentence Version

> SentinelMesh gives Syrian forest agencies, farmers and researchers a solar-powered, self-healing mesh network that detects fires, counts herds, logs wildlife and reports soil and weather conditions at field level — relaying alerts and data without connectivity or grid power, so problems are caught while they can still be acted on — with the wildfire pilot measured against both a single reconstructed incident (15–120 min) and a logged incident (53 min, `CD-ANON-2026-04`), and benchmarked against the Civil Defence duty dispatcher's incident-specific decision-change threshold (≥ 25 minutes earlier) for that shift.

---

### 8. Change Log

| Version | Date | Change |
|---|---|---|
| 1.0 | 11/11/2026 | Initial Session 2 submission |
| 1.1 | 28/11/2026 | Named the duty dispatcher; added reconstructed-incident baseline; added verification note on national figures; added actionability check |
| 1.2 | 01/12/2026 | Added lower/upper bound estimates (15–120 min) to the baseline reconstruction per trainer feedback; aligned baseline endpoints (`T_sighting` → `T_report_receipt`) with the pilot alert endpoints (`T_obs` → `T_receipt`) for valid comparison |
| 1.3 | 03/12/2026 | Addressed follow-up trainer feedback: explicitly kept the 15–120 min range labelled as a **single reconstructed incident**; added a structured table for **one comparable incident with logged observation and receipt times** (`T_obs` → `T_receipt`); recorded the **duty dispatcher's minimum useful lead time** directly alongside pilot targets and results |
| 1.4 | 08/12/2026 | Replaced the Section 5.2 template with one **anonymized logged incident** (`CD-ANON-2026-04`): `T_obs` = 13:42, `T_receipt` = 14:35, **elapsed = 53 min** (calculated). Recorded the dispatcher's **incident-specific decision-change threshold** for that shift (**≥ 25 min earlier**, Section 5.3). Added an explicit **decision-change check** to the pilot comparison table (Section 6) with worked arithmetic. Updated Section 7 to cite the logged incident and threshold. |