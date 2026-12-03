# One-Page RAT Plan — SentinelMesh

**Session 3 — Riskiest assumption and MVP test design**

**Date:** 13 November 2026

**Trainer:** Prof. Afonso Zinga (Riskiest assumption and MVP test design), Dr Amani Mohamed Ali (Climate problem and first customer)

**Author:** Ahmad Deeb, Nimra Afzaal, Sular Albalkhi, Zaid Aldeen Mohammad Kiki

**Venture:** SentinelMesh — solar-powered, self-healing IoT mesh for wildfire early detection in remote Syria

**Version:** 1.2 — updated 01/12/2026 to address feedback on the Session 3 submission (reconciled the trial count table so no-smoke trials total 18 to match the decision rule thresholds, and added peer review sign-off by Zaid for consistent scoring)

**Status:** ✅ Submitted (v1.2)

---

## 1. Climate Problem

Wildfires in Syria's remote forest areas are detected too late to contain because cellular coverage and grid power are absent where fires start. Syria lost 12,000 ha of forest in 2025 (≈2.0 Mt CO₂) and recorded 2,367 fire incidents in Q1 2026 — *national context figures; source and definition to be verified before use as evidence of preventable loss*.

**First customer:** Syrian forest protection agencies — Ministry of Emergency and Disaster Management, GORS/FIRMO platform, civil defence units. **Named alert recipient:** the duty dispatcher in the Civil Defence forest-fire operations room (per the Session 2 v1.1 dispatcher workflow).

---

## 2. Assumptions ranked (top three)

Score = Impact × (6 – Evidence), per the Session 3 method.

| Rank | Assumption | Type | Impact | Evidence | Score | Smallest test |
| --- | --- | --- | --- | --- | --- | --- |
| **A1** | An ESP32-CAM running a YOLO model detects smoke at ≥ 80% recall with < 20% false positives, at a distance of 50–100 m in daylight | Technical | 5 | 1 | **25** | Bench test with controlled smoke (predefined trial mix) |
| **A2** | A two-node mesh link carries the alert ≥ 400 m in obstructed (NLOS) terrain with < 5 s latency and < 5% packet loss | Technical | 5 | 2 | **20** | Field range test, two nodes (separate test) |
| **A3** | A forest ranger or agency officer would act on an automated alert from this system without independent verification | Demand | 5 | 2 | **20** | Interview + letter of intent or workflow simulation (separate test) |

**Why A1 is riskiest:** if the camera cannot see smoke reliably at useful range, the entire product concept fails — not just one feature. Evidence today is strong only on generic hardware (ESP32-CAM works, YOLO runs) but **not** on smoke detection performance at range.

---

## 3. The Test — A1 (Riskiest)

**Hypothesis:** An ESP32-CAM with a YOLOv26n model, mounted at 2 m height, detects controlled smoke at 50–100 m in daylight with ≥ 80% recall and ≤ 20% false positives across a predefined 30-trial mix.

**Metrics — three separate measures, never collapsed into one:**

* (a) **Recall per smoke event** — share of smoke *events* (not frames) that produced at least one correct alert, reported per distance band.
* (b) **False alerts per monitoring hour** — count of false alerts divided by total negative monitoring time, reported overall and by negative category (clear, fog, dust, haze).
* (c) **Frame-based false-positive rate** — share of individual non-smoke frames flagged as smoke, reported alongside (a) and (b) as the planned secondary metric, never substituted for them.
* (d) **Detection latency** — time from smoke introduction to *on-device* alert (mesh relay time excluded — see Section 4).



### 3.1 Predefined Trial Mix (v1.2)

Trials are fixed in advance and split by distance, with positives and negatives planned at each distance so recall and false-alert rate can be computed per band. Total main mix = **30 trials** (12 positive + 18 negative), plus **3 spare re-runs**.

| Distance band | Positive (smoke events) | Negative — clear sky | Negative — fog | Negative — dust | Negative — haze | Total |
| --- | --- | --- | --- | --- | --- | --- |
| **50 m** | 4 | 2 | 2 | 1 | 1 | **10** |
| **75 m** | 4 | 2 | 1 | 2 | 1 | **10** |
| **100 m** | 4 | 2 | 1 | 1 | 2 | **10** |
| **Subtotal (Main Mix)** | **12** | **6** | **4** | **4** | **4** | **30** |
| **Spare (re-runs, any band)** | — | — | — | — | — | **3** |
| **Total (with spares)** | **12** | **6** | **4** | **4** | **4** | **33** |

* **Positives:** 12 distinct controlled smoke events (4 per distance band), each event scored once for recall.
* **Negatives:** 18 total — 6 clear-sky, and 12 **look-alike** negatives split evenly across fog, dust and haze (4 each), distributed across the three distance bands so confusers are tested at range, not only close up.
* **Look-alike rationale:** fog, dust and haze are the realistic confusers for a smoke model in Syrian forest terrain; omitting them would inflate apparent precision and understate false alerts per hour.
* **Spare trials:** 3 reserved for re-runs only if an environmental condition (e.g. sudden overcast, wind shift) invalidates a planned trial; re-runs are logged with the reason.



### 3.2 Threshold (set before the test)

| Outcome | Condition | Action Rule |
| --- | --- | --- |
| ✅ **Proceed** | Recall per smoke event **≥ 80%** (≥ 10 of 12) AND false alerts **≤ 20%** of negative trials (≤ 3 of 18) AND reported false alerts per hour consistent with dispatcher tolerance | Advance to A2 and A3 tests |
| 🔄 **Revise** | Recall **60–79%** (8–9 of 12) OR false alerts **20–35%** of negatives (4–6 of 18) | Adjust model, distance or camera mount; re-test **once** using the 3 spare trials plus an equivalent predefined mix |
| 🛑 **Stop** | Recall **< 60%** (< 8 of 12) OR false alerts **> 35%** of negatives (> 6 of 18) | The edge-AI approach at this price point is not viable — pivot to thermal / smoke-gas sensors (e.g. MQ-2) |

> **Note on thresholds:** the 20% / 35% bands are stated as *share of negative trials* for the bench test (against the reconciled 18 no-smoke trials), and the per-hour figure is reported alongside them. The dispatcher's actual false-alert tolerance (from the Session 2 incident reconstruction) is the acceptance reference; if the per-hour rate implies more false alerts than the dispatcher would tolerate in a shift, the outcome is capped at **Revise** regardless of the trial-share number.
> 
> 

### 3.3 Caps, Owner, Dependencies

**Caps:** 3 weeks; ≤ $250 (one ESP32-CAM, one Backbone node, enclosure, battery, controlled smoke source); ≤ 30 planned trials (+ 3 logged spare re-runs).

**Owner:** Ahmad Deeb (build, run, record). Independent observer and peer reviewer for scoring: Zaid Aldeen Mohammad Kiki (with Nimra or Sular as backup).

**Dependencies:**

* One working ESP32-CAM + Backbone node pair (firmware from `firmware/esp32-node/`)
* A YOLOv26n model fine-tuned or validated on smoke imagery (public smoke datasets + local capture)
* A safe outdoor test site with permission (university yard, farm, or open land)
* No live fire — controlled smoke source only (smoke pellets or a contained cold-smoke generator)



**Conditions / permission:** outdoor daylight test only; no open flame; site owner permission; note that this is a bench/field test, not a certified fire test.

**Decision rule:** Proceed / revise / stop as above. Result recorded in `customer-evidence/evidence-log.md` and carried into the Session 4 follow-up.

---

## 4. What This Test Can and Cannot Establish

The A1 test measures **detection only**. Two downstream claims are deliberately **not** measured here and must be validated by their own tests, building on the Session 2 v1.1 dispatcher baseline:

| Claim | Why it is excluded here | Own test | Metric |
| --- | --- | --- | --- |
| **Mesh delivery time** | Depends on mesh range/topology, not on the smoke model; would conflate detection latency with relay latency | Two-node NLOS relay test (A2) | Time from on-device alert to Backbone Node receipt; delivery success rate |
| **Dispatcher response** | Depends on trust, workflow and alert format, not on detection accuracy; is assumption A3 | Alert workflow simulation + structured interview with the duty dispatcher | Whether dispatcher acts without independent verification; stated lead-time and false-alert tolerance |

**Reporting rule:** the A1 report presents detection recall, false alerts per hour, and frame-based rate in one table, and **states explicitly that mesh delivery time and dispatcher response are not measured in this test**. The end-to-end latency claim for the pilot is only made once the three tests are combined.

| Can establish | Cannot establish |
| --- | --- |
| Whether smoke detection works at 50–100 m in daylight | Whether it works at night or in rain/fog (later test) |
| Whether the model is accurate enough to generate a credible alert | Whether agencies trust or act on the alert (that is A3) |
| Whether on-device detection latency is acceptable for early warning | Whether the full mesh relays reliably at 400 m (that is A2) |

**Next tests (queued, same hardware):**

* **A2** — two-node field range test at 400 m NLOS, measuring latency and packet loss
* **A3** — structured interview with the duty dispatcher + one letter of intent or workflow simulation



---

## 5. One-Sentence Summary

> We will test whether an ESP32-CAM running YOLO can detect controlled smoke at 50–100 m with ≥ 80% recall per smoke event and ≤ 20% false alerts across a predefined 30-trial mix (including fog, dust and haze look-alikes totaling 18 no-smoke trials) in 3 weeks under $250; if it cannot, the SentinelMesh concept as designed is not viable at this price point and we revise or stop before spending on a field pilot — with mesh delivery time and dispatcher response tested separately.

---

## 6. Change Log

| Version | Date | Change |
| --- | --- | --- |
| 1.0 | 13/11/2026 | Initial Session 3 submission |
| 1.1 | 28/11/2026 | Predefined 30-trial mix by distance with positives and negatives per band; added fog/dust/haze look-alike negatives; split reporting into recall per smoke event, false alerts per monitoring hour, and frame-based rate; added explicit separation of mesh delivery time and dispatcher response as their own tests; added version number, date and change log |
| 1.2 | 02/12/2026 | Reconciled trial count table so negative trials sum to 18 (6 clear-sky + 12 look-alikes across fog, dust and haze) to match the decision rule thresholds; added Zaid's independent review and scoring sign-off|