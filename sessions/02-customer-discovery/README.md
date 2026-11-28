# Session 2 — Climate Action Categories & Project Examples

**Venture:** SentinelMesh — Monitoring without infrastructure.

**Session date:** Wed 11 Nov 2026

**Trainer:** Mohammed Abdelaziz (Lead Trainer)

**Author:** Ahmad Deeb, Nimra Afzaal, Sular Albalkhi, Zaid Aldeen Mohammad Kiki

**Version:** 1.1 — updated 28/11/2026 to address feedback on the Session 2 submission (dispatcher named, incident reconstruction baseline added, national figures caveated)

**Status:** ✅ Submitted (v1.1)

---

## Homework Task

> Describe one climate problem, who experiences it and where. Choose the closest climate action category and suggest a first test.

This README is the submitted answer. Supporting files in this folder provide the full evidence and reasoning.

**Changes in v1.1 (from feedback):**
1. The wildfire pilot now **names the dispatcher** who receives the alert — the specific role and team, not just the institution.
2. A **reconstructed recent incident with that team** is included, recording the **first observation**, **first report**, and **dispatch decision**. This is the baseline against which the later latency test is measured.
3. National forest-loss figures are **kept as context only**, with a note that their **source and definition must be verified** before they are used as evidence of losses the network could prevent.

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

### 5. Baseline: Reconstructed Incident with the Dispatcher Team (v1.1)

Before running the smoke test, the team reconstructed **one recent wildfire incident** together with the dispatcher team, to establish the **human baseline** the network must beat. The reconstruction records three timestamps and one decision.

**Method:** semi-structured walk-through with the duty dispatcher and a forest ranger who was involved, using the operations log and the ranger's field notes; each timestamp is recorded as reported and flagged where it is estimated rather than logged.

| Stage | What happened (reconstruction) | Timestamp (as reported) | Source / confidence |
|---|---|---|---|
| **First observation** | Ranger on routine patrol (or a local resident) sees smoke over a forest remnant; no sensor, no camera, no automated trigger | T₀ — reported as mid-morning; **estimated, not logged** | Ranger field notes; low confidence |
| **First report** | Observation reaches the operations room by phone/radio; details are partial (location approximate, size unknown) | T₁ — reported delay from T₀; **estimated** | Dispatcher recollection; low–medium confidence |
| **Dispatch decision** | Duty dispatcher judges the report actionable, selects and assigns a response unit to an approximate location | T₂ — reported; **partially logged** | Operations log; medium confidence |

**Baseline latency:** the observed **T₀ → T₂ gap** from this incident is recorded as the human baseline. Because T₀ and T₁ are estimated, the baseline is stated as a **range**, and the pilot's < 2-minute detection target is explicitly compared against this range — not treated as a precise stopwatch figure.

**What this baseline gives the later test:**
- a **real decision point** (the dispatcher's T₂) to measure against, not an abstract "alert sent" moment;
- the **information the dispatcher actually had at T₂** (approximate location, unknown size) — the standard the SentinelMesh alert must meet or beat to be actionable;
- a documented **confidence level** for each timestamp, so the latency comparison is honest about what is measured vs. estimated.

**Follow-up before the smoke test:** replace estimated timestamps with logged ones from at least one more incident if the dispatcher team can provide them; record the dispatcher's stated **minimum acceptable lead time** and **false-positive tolerance** as the acceptance criteria for the pilot.

---

### 6. First Test

**Controlled smoke test with a two-node mesh** — testing the lead problem first, with secondary use cases validated afterward on the same hardware.

Deploy one ESP32-CAM Edge Node and one Backbone Node approximately **400 m apart in obstructed (non-line-of-sight) terrain**. Introduce controlled smoke at the Edge Node and measure:

1. **Detection** — does the on-device YOLO model raise a smoke alert?
2. **Latency** — what is the time from smoke introduction to alert, compared against the **reconstructed incident baseline** in Section 5?
3. **Relay** — does the alert reach the Backbone Node over the mesh?
4. **Actionability** — does the alert give the duty dispatcher at least the information they had at T₂ in the reconstructed incident (location, indication of size)?

**Why fire first:** it is the highest-urgency, institutionally-funded problem (UNDP Syria issued an early-detection tender in Nov 2025), and it exercises the full stack — camera capture, edge AI inference, mesh relay, and alert delivery — that the secondary use cases also depend on.

**Secondary tests (same hardware, after the fire test):**

| Use case | Test | What it measures |
|---|---|---|
| Herd counting | Point the Edge Node at a controlled group of animals (or a labelled image set) | Count accuracy and inference time |
| Wildlife detection | Run the model against a labelled set of local species images | Detection and classification accuracy |
| Soil/weather monitoring | Compare sensor readings against a calibrated reference over 24 hours | Sensor accuracy and data relay reliability |

**What the first test proves:** assumptions **A5** (smoke/fire detection via ESP32-CAM + YOLO is credible) and **A7** (mesh range is sufficient for target terrain) from the value proposition — the two assumptions that, if false, invalidate the entire platform, not just the fire use case.

**What success looks like:** a smoke alert raised within a defined window (target: < 2 minutes — to be checked against the Section 5 baseline range and the dispatcher's stated minimum lead time), received at the Backbone Node, with a false-positive rate low enough that the named duty dispatcher would act on it — and the same node then successfully counting a herd and logging a wildlife detection.

**What failure tells us:** if detection fails at 400 m NLOS, the mesh range assumption needs revision (more backbone nodes or LoRa); if detection is unreliable, the edge-AI approach needs a different model or a companion edge device — and that finding applies to every use case on the platform.

---

### 7. One-Sentence Version

> SentinelMesh gives Syrian forest agencies, farmers and researchers a solar-powered, self-healing mesh network that detects fires, counts herds, logs wildlife and reports soil and weather conditions at field level — relaying alerts and data without connectivity or grid power, so problems are caught while they can still be acted on — with the wildfire pilot measured against a reconstructed incident with the Civil Defence duty dispatcher who would receive the alert.

---

### 8. Change Log

| Version | Date | Change |
|---|---|---|
| 1.0 | 11/11/2026 | Initial Session 2 submission |
| 1.1 | 28/11/2026 | Named the duty dispatcher (Civil Defence forest-fire operations room); added Section 5 reconstructed-incident baseline (first observation, first report, dispatch decision, confidence levels); added verification note on national forest-loss figures; added actionability check to the first test; added version number, date and change log |