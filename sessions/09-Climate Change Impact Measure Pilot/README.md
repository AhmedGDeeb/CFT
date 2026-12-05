# Session 9 — Designing a Pilot to Measure Climate Impact & Starting Your Project Plan

**Venture:** SentinelMesh — Monitoring without infrastructure.

**Session date:** Fri 4 Dec 2026

**Trainers:** Dr. Omar Elhosseiny Elnady (Guest Speaker - Pilot Design), Prof. Afonso Zinga (Project Documentation)

**Author:** Ahmad Deeb, Nimra Afzaal, Sular Albalkhi, Zaid Aldeen Mohammad Kiki

**Version:** 1.0.

**Status:** ✅ Updated (v1.0)

---

## Homework Task

> Identify your next milestone and the resources it requires. Compare two realistic funding routes.

---

## 1. Next Milestone

**Milestone:** Complete the **A1 Technical Field Test** (from Session 3/4).
Specifically, deploy a working Edge Node (ESP32-CAM + YOLOv8n) in an outdoor environment at 50–100 m distance in daylight to prove ≥ 80% recall and ≤ 20% false positives across 30 trials. 

**Target Completion Date:** End of January 2027 (8 weeks from now).

### Resources Required

To achieve this milestone, we need the following resources:

| Resource Type | Details | Estimated Cost (USD) |
|---|---|---|
| **Human Capital** | Ahmad Deeb (Lead Engineer/Build), 1 Observer (Nimra, Sular, or Zaid for scoring), 1 Local Guide/Spotter (for safe outdoor testing). | $0 (In-kind team time) |
| **Hardware (BOM)** | 1x ESP32-CAM, 1x Solar Panel (5W), 1x 18650 Battery, 1x TP4056, Weatherproof Enclosure, Antenna module. | $45 |
| **Testing Supplies** | Controlled smoke generator (smoke pellets/cold-smoke machine), tripods, measuring tape. | $50 |
| **Logistics** | Transport to a permitted outdoor test site (university farm or open rural land), meals for the team. | $50 |
| **Software** | Cloud hosting for the basic test dashboard (Firebase/AWS tier). | $25 |
| **Contingency** | 10% buffer for broken components or repeat trips. | $30 |
| **TOTAL REQUIRED** | | **$200** |

---

## 2. Two Realistic Funding Routes

To fund the $200 milestone and support the broader venture, we are evaluating two distinct funding routes: **Institutional Grant/Tender** (long-term, large scale) and **Micro-Grant/Hackathon** (short-term, fast capital).

### Route 1: Institutional Donor Funding (UNDP / FAO Tenders)
- **Target:** UNDP Syria's "Integrated Early Detection and Response System for Forest Wildfires" tender (Nov 2025) or FAO Syria's ECHO-funded early warning project.
- **Amount:** $10,000 – $50,000 (Pilot deployment funding).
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
- **Amount:** $2,000 – $5,000 (Pre-seed / Prize money).
- **Pros:** 
  - Fast turnaround (funds received in 2–4 weeks).
  - Designed for early-stage hardware risk (like our A1 test).
  - Provides mentorship and networking.
- **Cons:** 
  - Smaller ticket size.
  - Highly competitive (low acceptance rate).
  - Sometimes requires giving up small equity (accelerators) or pitch time.

### Comparison & Decision

| Feature | Route 1: Institutional Tender | Route 2: Micro-Grant / Hackathon |
|---|---|---|
| **Speed** | Slow (3–6 months) | Fast (2–4 weeks) |
| **Funding Size** | High ($10k–$50k) | Low ($2k–$5k) |
| **Credibility** | Very High (UN/Government) | Medium (Startup ecosystem) |
| **Equity Required** | None (Non-dilutive) | None (Prizes) or 5% (Accelerator) |
| **Best for...** | Scaling the pilot after A1 is validated | Funding the immediate $200 A1 field test |

**Our Strategy (The "Dual-Track" Approach):**
We will apply for **Route 2 (Micro-grants)** immediately to secure the $200 needed for the January 2027 field test. Simultaneously, we will build the relationships and technical evidence required to apply for **Route 1 (UNDP/FAO Tender)** in Q2 2027, using the successful A1 field test results as our proof of capability.

---

## 3. Project Document Draft (Starting Your Project Plan)

Per Prof. Afonso's session on Project Documentation, here is the first draft of the core project document, including identified gaps that still need validation.

### A. Executive Summary
SentinelMesh is a decentralized, solar-powered IoT mesh network with edge AI that detects wildfires in remote Syria without relying on damaged infrastructure. We seek a $200 micro-grant to fund our critical A1 technical field test in January 2027.

### B. Project Description & Pilot Design (Dr. Omar's Framework)
- **Problem:** Wildfires in remote Syria go undetected due to lack of grid/cellular coverage (12,000 ha lost in 2025).
- **Pilot Activity:** Deploy 1 Edge Node (ESP32-CAM + YOLO) and 1 Backbone Node in a controlled outdoor environment.
- **Baseline Metric:** Current detection time (hours, via ranger interviews) vs. SentinelMesh detection time (target < 2 minutes).
- **Efficiency Metric:** Hardware cost per node ($45 COGS) vs. current satellite monitoring or manual patrol costs.

### C. Assumptions and Gaps (To Validate)
- **Gap 1:** We have not yet confirmed the availability of a suitable local outdoor test site with permission.
- **Gap 2:** The YOLOv8n model needs to be trained on a specific local dataset (smoke in Syrian forest types) — this is an ongoing R&D task.
- **Gap 3:** We assume local 4G/LTE coverage at the gateway location to upload alerts (we will test this).

---

## 4. Certifications (HP LIFE)

As required by the programme, I have completed both HP LIFE courses for this session:
1. **Basics of Finance** — completed.
2. **Sales Forecasting** — completed.

*Certificates have been saved to the repository as `certificates_AhmadDeeb.pdf`.*