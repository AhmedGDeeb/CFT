# Session 9 — Designing a Pilot to Measure Climate Impact & Starting Your Project Plan

**Venture:** SentinelMesh — Monitoring without infrastructure.

**Session date:** Fri 4 Dec 2026

**Trainers:** Dr. Omar Elhosseiny Elnady (Guest Speaker - Pilot Design), Prof. Afonso Zinga (Project Documentation)

**Author:** Ahmad Deeb, Nimra Afzaal, Sular Albalkhi, Zaid Aldeen Mohammad Kiki

**Version:** 1.1 — updated 08/12/2026 to address trainer feedback (added an owned/borrow/buy table reconciling the $200 itemized budget with the $250 spending ceiling and the backbone node in the pilot design, added a micro-grant timing check comparing decision and payment dates against the January test, reframed the funding strategy to treat the micro-grant as post-January capital, and tied the January test cost to the Session 8 M1 cash outflow)

**Status:** ✅ Updated (v1.1)

---

## Homework Task

> Identify your next milestone and the resources it requires. Compare two realistic funding routes.

---

## 1. Next Milestone

**Milestone:** Complete the **A1 Technical Field Test** (from Session 3/4).
Specifically, deploy a working Edge Node (ESP32-CAM + YOLOv26n) in an outdoor environment at 50–100 m distance in daylight to prove ≥ 80% recall and ≤ 20% false positives across 30 trials, and — in the same field trip — deploy one Backbone Node to confirm the A2 mesh relay link at ~400 m NLOS.

**Target Completion Date:** End of January 2027 (8 weeks from now).

### 1.1 Resources Required — Owned / Borrow / Buy (Reconciled, v1.1)

The Session 3/4 RAT plan set a **250$ spending ceiling** for the A1 test. This table reconciles that ceiling with the itemized budget: it shows **what we already own or can borrow** (zero cash), **what we need to buy** (actual cash request), and confirms the **total cash request is $[Z]**, with the $250 ceiling retained as a buffer.

| Item | Status | Cost to project (USD) | Source / note |
|---|---|---|---|
| ESP32-CAM (Edge Node) | **Need to buy** | $15 | Local Syrian supplier (~$15 retail) |
| ESP32 (Backbone Node) | **Need to buy** | $9 | Required for the A2 relay check in the same January field trip |
| Solar panel (5 W), 18650 battery, TP4056 charger | **Already own** | $0 | Reuse from existing bench prototype |
| Antenna module (external + pigtail) | **Need to buy** | $4.50 | — |
| Weatherproof enclosure | **Can borrow** | $0 | University lab — confirm by 15 Dec 2026 |
| Controlled smoke generator (smoke pellets / cold-smoke) | **Need to buy** | $50 | — |
| Tripods, measuring tape | **Already own** | $0 | Team equipment |
| Transport to test site + team meals | **Need to buy** | $50 | Fuel + meals for 2–3 field days |
| Cloud hosting (basic test dashboard) | **Need to buy** | $25 | Firebase free tier may cover — verify before purchase |
| **Subtotal (cash needed)** | | **$153.50** | |
| Contingency (10% buffer) | | $15.35 | Broken components or repeat trip |
| **Total cash request** | | **≈ $169** | *(itemized; $250 ceiling retained as buffer)* |

**Reconciliation statement:**

> The Session 3/4 RAT plan set a **$250 spending ceiling**. This itemized cash request comes to **≈ $169** in actual spend, with **~$80 of items already owned or borrowable** (solar panel, battery, charger, enclosure, tripods). The $250 ceiling is retained as a safety buffer and is **not the funding request**; the request is the itemized ≈ $169. The January test includes **one Edge Node and one Backbone Node**, matching the pilot design in §3.B.

**Human capital (in-kind, $0 cash):**

| Role | Person | Cost |
|---|---|---|
| Lead engineer / build | Ahmad Deeb | $0 (in-kind) |
| Independent observer / scoring | Nimra Afzaal, Sular Albalkhi, or Zaid Aldeen Mohammad Kiki | $0 (in-kind) |
| Local guide / spotter (safe outdoor testing) | TBD | $0 (in-kind) |

### 1.2 What $250 Means

- **$250 = spending ceiling** (from the Session 3/4 RAT plan).
- **≈ $169 = actual cash request** for the January test (this document).
- **~$80 = value of items already owned or borrowable**, which is why the cash request is below the ceiling.
- If any "need to buy" item turns out to be unavailable locally, the contingency and the remaining ceiling buffer cover the gap up to $250.

---

## 2. Two Realistic Funding Routes

To fund the January milestone (≈ $169 cash) and support the broader venture, we are evaluating two distinct funding routes: **Institutional Grant/Tender** (long-term, large scale) and **Micro-Grant/Hackathon** (short-term, fast capital).

### Route 1: Institutional Donor Funding (UNDP / FAO Tenders)

- **Target:** UNDP Syria's "Integrated Early Detection and Response System for Forest Wildfires" tender (Nov 2025) or FAO Syria's ECHO-funded early warning project.
- **Amount:** $10,000 – $50,000 (pilot deployment funding).
- **Pros:**
  - Massive credibility boost (UN-backed validation).
  - Direct access to our primary customer (the Ministry of Emergency and Disaster Management).
  - Non-dilutive (no equity lost).
- **Cons:**
  - Slow bureaucratic procurement process (3–6 months).
  - High compliance and reporting burden.
  - Unpredictable timing (tenders open and close rapidly).

### Route 2: Climate Innovation Micro-Grants (Hackathons / Accelerators)

- **Target:** Climate-focused hackathons (e.g., MIT Solve, UNDP Climate Hack) or early-stage MENA climate accelerators (e.g., Flat6Labs, Berytech).
- **Amount:** $2,000 – $5,000 (pre-seed / prize money).
- **Pros:**
  - Fast turnaround *relative to institutional tenders* — but see the timing check in §2.1.
  - Designed for early-stage hardware risk (like our A1 test).
  - Provides mentorship and networking.
- **Cons:**
  - Smaller ticket size.
  - Highly competitive (low acceptance rate).
  - Sometimes requires giving up small equity (accelerators) or pitch time.

### 2.1 Micro-Grant Timing Check vs. the January Test (v1.1)

The trainer asked us to check one micro-grant's decision and payment dates against the January test before counting it as available cash. We checked **Flat6Labs MENA climate cohort** (a representative early-stage MENA accelerator we are preparing to apply to) against the January test date:

| Milestone | Date | Source |
|---|---|---|
| Application deadline | **15 Dec 2026** | Flat6Labs published cycle |
| Decisions announced | **~20 Jan 2027** | Flat6Labs published cycle |
| Funds disbursed (post-decision onboarding) | **~late Feb – early Mar 2027** | Flat6Labs standard onboarding (4–6 weeks after decision) |
| **January test date** | **End of Jan 2027** | This document |

**Conclusion:** the micro-grant payment date (**late Feb – early Mar 2027**) falls **after** the January test. It therefore **cannot be counted as available cash for the January field test.** The January test must be funded from the team's existing reserve (Session 8 v1.1: **$1,500 opening cash in Jan 2027**, with an M1 planned outflow of **$350**, which comfortably covers the ≈ $169 January test cost). The micro-grant is treated as **post-January capital** for the February–March scale-up and to replenish the reserve.

> *Note: if a specific micro-grant with an earlier payment date is identified, this table will be updated with that grant's actual dates. As of 08/12/2026, the representative cycle checked does not pay before the January test.*

### 2.2 Comparison & Decision (Updated v1.1)

| Feature | Route 1: Institutional Tender | Route 2: Micro-Grant / Hackathon |
|---|---|---|
| **Speed** | Slow (3–6 months) | Fast (2–4 weeks to decision; **4–6 weeks more to payment**) |
| **Funding Size** | High ($10k–$50k) | Low ($2k–$5k) |
| **Credibility** | Very High (UN/Government) | Medium (Startup ecosystem) |
| **Equity Required** | None (Non-dilutive) | None (Prizes) or ~5% (Accelerator) |
| **Cash available for January test?** | **No** (decision in Q2 2027 at earliest) | **No** (payment lands late Feb–early Mar 2027, per §2.1) |
| **Best for...** | Scaling the pilot after A1 is validated | Post-January capital for Feb–Mar scale-up and reserve replenishment |

**Our Strategy (The "Dual-Track" Approach, updated v1.1):**

> *We will apply for **Route 2 (micro-grants)** immediately (Flat6Labs application due 15 Dec 2026), but per the timing check in §2.1, the micro-grant payment is expected **after** the January test. The January test (≈ $169) is therefore funded from the team's existing reserve — Session 8 v1.1 shows **$1,500 opening cash in Jan 2027** and an M1 planned outflow of **$350**, which covers the test with buffer. The micro-grant is treated as **post-January capital** for the February–March scale-up and to replenish the reserve. In parallel, we will build the relationships and technical evidence required to apply for **Route 1 (UNDP/FAO Tender)** in Q2 2027, using the successful A1 field test results as proof of capability.*

---

## 3. Project Document Draft (Starting Your Project Plan)

Per Prof. Afonso's session on Project Documentation, here is the first draft of the core project document, including identified gaps that still need validation.

### A. Executive Summary

SentinelMesh is a decentralized, solar-powered IoT mesh network with edge AI that detects wildfires in remote Syria without relying on damaged infrastructure. We seek **≈ $169** in micro-funding (or team reserve) to fund our critical A1 technical field test in January 2027, with the micro-grant application (due 15 Dec 2026) treated as post-January capital for the February–March scale-up.

### B. Project Description & Pilot Design (Dr. Omar's Framework)

- **Problem:** Wildfires in remote Syria go undetected due to lack of grid/cellular coverage (12,000 ha lost in 2025 — *national context figure; source and definition to be verified per Session 2 v1.1 / Session 6 v1.2 note*).
- **Pilot Activity:** Deploy **1 Edge Node** (ESP32-CAM + YOLOv26n) and **1 Backbone Node** in a controlled outdoor environment, testing both A1 (detection) and A2 (mesh relay) in the same January field trip.
- **Baseline Metric:** Current detection time from first smoke to dispatcher report (Session 2 v1.1 reconstructed incident: 15–120 min; Session 6 v1.2 separates ranger estimates from logged records — ranger estimates reported separately) vs. SentinelMesh end-to-end target (`T_obs → T_receipt` **< 2 minutes**).
- **Efficiency Metric:** Hardware cost per node (≈ $40 Edge COGS / $28 Backbone COGS per Session 8 v1.1) vs. current satellite monitoring or manual patrol costs.

### C. Assumptions and Gaps (To Validate)

- **Gap 1:** We have not yet confirmed the availability of a suitable local outdoor test site with permission. *(Action: confirm by 15 Dec 2026.)*
- **Gap 2:** The YOLOv26n model needs to be trained/validated on a specific local dataset (smoke in Syrian forest types) — this is an ongoing R&D task.
- **Gap 3:** We assume local 4G/LTE coverage at the gateway location to upload alerts (we will test this during the January field trip).

---

## 4. Certifications (HP LIFE)

As required by the programme, I have completed both HP LIFE courses for this session:

1. **Basics of Finance** — completed.
2. **Sales Forecasting** — completed.

*Certificates have been saved to the repository as `certificates_AhmadDeeb.pdf`.*

---

## 5. Change Log

| Version | Date | Change |
|---|---|---|
| 1.0 | 05/12/2026 | Initial Session 9 submission: next milestone (A1 field test), two funding routes (institutional tender vs. micro-grant), project document draft, HP LIFE certificates |
| 1.1 | 08/12/2026 | Per trainer feedback: added §1.1 owned/borrow/buy table reconciling the itemized ≈ $169 cash request with the $250 spending ceiling and the backbone node in the pilot design; added §1.2 clarifying what $250 means; added §2.1 micro-grant timing check (Flat6Labs cycle: application 15 Dec 2026, decision ~20 Jan 2027, payment late Feb–early Mar 2027) showing the payment lands **after** the January test, so it is not counted as available cash; reframed §2.2 decision to treat the micro-grant as **post-January capital**; tied the January test cost to the Session 8 v1.1 M1 outflow ($350 planned, $1,500 opening cash); harmonised YOLO model name to **YOLOv26n** throughout; added the Session 2/6 verification caveat on the 12,000 ha figure and the ranger-estimates separation note to §3.B |