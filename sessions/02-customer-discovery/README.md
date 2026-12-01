# Session 2 — Climate Action Categories & Project Examples

**Venture:** SentinelMesh — Monitoring without infrastructure.

**Session date:** Wed 11 Nov 2026

**Trainer:** Mohammed Abdelaziz (Lead Trainer)

**Author:** Ahmad Deeb, Nimra Afzaal, Sular Albalkhi, Zaid Aldeen Mohammad Kiki

**Version:** 1.2 — updated 01/12/2026 to address trainer feedback on the baseline (lower/upper bounds captured, endpoints aligned with the pilot alert)

**Status:** ✅ Submitted (v1.2)

---

## Homework Task

> Describe one climate problem, who experiences it and where. Choose the closest climate action category and suggest a first test.

This README is the submitted answer. Supporting files in this folder provide the full evidence and reasoning.

**Changes in v1.2 (from feedback):**
1. The reconstructed incident now captures a **lower bound and upper bound (in minutes)** for the first smoke sighting to receipt of the report.
2. The baseline endpoints are explicitly **aligned with the pilot alert** (T_sighting → T_report_receipt) to ensure a valid before-and-after comparison.

*(v1.1 changes retained: named dispatcher, reconstructed incident baseline, national figures caveated).*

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

### 5. Baseline: Reconstructed Incident with the Dispatcher Team (v1.2)

Before running the smoke test, the team reconstructed **one recent wildfire incident** together with the dispatcher team to establish the **human baseline**. Because the timeline relies on memory, the team asked the ranger and dispatcher to provide a **lower bound and upper bound (in minutes)** for the time from the first smoke sighting to receipt of the report in the operations room.

**Method:** semi-structured walk-through with the duty dispatcher and a forest ranger who was involved. For the key baseline interval (**first sighting → report receipt**), the respondents gave a range rather than a single point estimate.

**Aligned Endpoints (v1.2):** to make a valid comparison, the baseline and the pilot test must measure the exact same thing. The baseline endpoint is defined as **T_sighting → T_report_receipt** — matching the pilot's end-to-end metric (T_obs → T_receipt).

| Stage | What happened (reconstruction) | Timeframe (as reported) | Source / confidence |
|---|---|---|---|
| **First observation** | Ranger on routine patrol (or a local resident) sees smoke over a forest remnant; no sensor, no camera, no automated trigger | — | Ranger field notes; low confidence |
| **First report / Dispatch decision** | Observation reaches the operations room by phone/radio; dispatcher judges it actionable and assigns a response unit | **Lower bound: 15 minutes**<br>**Upper bound: 120 minutes** | Dispatcher & ranger recollection; medium confidence |

**Baseline latency (v1.2):** the baseline is recorded as a **range** (between 15 and 120 minutes). The pilot's < 2-minute detection target will be compared directly against this range, using the identical start and end points.

**What this baseline gives the later test:**
- A **matched start and end point** (first sighting to report receipt) so the before/after comparison is valid.
- A **realistic range** rather than a false-precision single number.
- A documented **confidence level** for each estimate.

**Follow-up before the smoke test:** record the dispatcher's stated **minimum acceptable lead time** and **false-positive tolerance** as the acceptance criteria for the pilot.

---

### 6. First Test

**Controlled smoke test with a two-node mesh** — testing the lead problem first, with secondary use cases validated afterward on the same hardware.

Deploy one ESP32-CAM Edge Node and one Backbone Node approximately **400 m apart in obstructed (non-line-of-sight) terrain**. Introduce controlled smoke at the Edge Node and measure:

1. **Detection** — does the on-device YOLO model raise a smoke alert?
2. **Latency** — what is the time from first observable smoke (T_obs) to alert receipt at the dashboard (T_receipt), compared against the **reconstructed incident baseline range** in Section 5?
3. **Relay** — does the alert reach the Backbone Node over the mesh?
4. **Actionability** — does the alert give the duty dispatcher at least the information they had in the reconstructed incident (location, indication of size)?

**Why fire first:** it is the highest-urgency, institutionally-funded problem (UNDP Syria issued an early-detection tender in Nov 2025), and it exercises the full stack — camera capture, edge AI inference, mesh relay, and alert delivery — that the secondary use cases also depend on.

**Secondary tests (same hardware, after the fire test):**

| Use case | Test | What it measures |
|---|---|---|
| Herd counting | Point the Edge Node at a controlled group of animals (or a labelled image set) | Count accuracy and inference time |
| Wildlife detection | Run the model against a labelled set of local species images | Detection and classification accuracy |
| Soil/weather monitoring | Compare sensor readings against a calibrated reference over 24 hours | Sensor accuracy and data relay reliability |

**What the first test proves:** assumptions **A5** (smoke/fire detection via ESP32-CAM + YOLO is credible) and **A7** (mesh range is sufficient for target terrain) from the value proposition — the two assumptions that, if false, invalidate the entire platform, not just the fire use case.

**What success looks like:** a smoke alert raised within the pilot window (target: < 2 minutes), received at the Backbone Node, with a false-positive rate low enough that the named duty dispatcher would act on it — and the resulting time clearly outperforming the **baseline range** established in Section 5.

**What failure tells us:** if detection fails at 400 m NLOS, the mesh range assumption needs revision (more backbone nodes or LoRa); if detection is unreliable, the edge-AI approach needs a different model or a companion edge device — and that finding applies to every use case on the platform.

---

### 7. One-Sentence Version

> SentinelMesh gives Syrian forest agencies, farmers and researchers a solar-powered, self-healing mesh network that detects fires, counts herds, logs wildlife and reports soil and weather conditions at field level — relaying alerts and data without connectivity or grid power, so problems are caught while they can still be acted on — with the wildfire pilot measured against a reconstructed incident with the Civil Defence duty dispatcher who would receive the alert.

---

### 8. Change Log

| Version | Date | Change |
|---|---|---|
| 1.0 | 11/11/2026 | Initial Session 2 submission |
| 1.1 | 28/11/2026 | Named the duty dispatcher; added reconstructed-incident baseline; added verification note on national figures; added actionability check |
| 1.2 | 01/12/2026 | Added lower/upper bound estimates to the baseline reconstruction per trainer feedback; aligned baseline endpoints (T_sighting → T_report_receipt) with the pilot alert endpoints (T_obs → T_receipt) for valid comparison; updated version and date |