# Session 11 — Strategic Partnerships and Legal Foundations for Climate Ventures

**Venture:** SentinelMesh — Monitoring without infrastructure.

**Session date:** Fri 11 Dec 2026

**Trainers / Guest Speakers:** Thiago Souza da Costa (Partnerships for Climate Solutions in Brazil), Ahmed Ragab Alkotby (Legal Foundations and Commercial Agreements for Climate Startups)

**Author:** Ahmad Deeb, Nimra Afzaal, Sular Albalkhi, Zaid Aldeen Mohammad Kiki

**Version:** 1.1 — updated 13/12/2026 per trainer feedback (added a quantified pass criterion to Risk 2: ≥ 90% of 30 test alerts delivered at 400 m NLOS within 10 s, with a defined 30-alert trial design, Proceed/Revise/Stop thresholds, and a LoRa pivot trigger if delivery falls below 70%)

**Status:** ✅ Updated (v1.1)

---

## Homework Task

> Summarize the ownership and disclosure decisions for your idea and list the five risks that need the most attention.

---

## 1. Ownership and Disclosure Decisions

Based on Mr. Ahmed Ragab Alkotby's session on Legal Foundations, we have made the following decisions to protect SentinelMesh's intellectual property (IP) and ensure clear governance as we begin discussions with external partners (e.g., UNDP, universities).

### A. Ownership Structure
- **Current Status:** Pre-incorporation. The venture is currently owned equally by the four founding team members (Ahmad Deeb, Nimra Afzaal, Sular Albalkhi, Zaid Aldeen Mohammad Kiki).
- **Decision:** We will formalize a **Founders' Agreement** prior to any external funding or paid pilot. Equity will be divided based on a standard vesting schedule (e.g., 4 years with a 1-year cliff) to protect the venture if a founder departs.
- **IP Assignment:** All hardware designs (schematics, PCB layouts), firmware code, and AI model weights created by the team must be formally assigned to the legal entity once incorporated, ensuring the company—not the individuals—owns the core technology.

### B. Disclosure and Confidentiality
- **Public Disclosure (Open vs. Closed):** The high-level problem, solution, and impact metrics (as documented in the pitch deck) are **public** and can be shared freely to attract partners and donors. However, the specific YOLOv26n model weights, custom PCB routing, and the detailed mesh routing protocol (ESP-MESH/LoRA configuration) remain **confidential**.
- **Confidentiality Agreements (NDAs):** We will require NDAs for any technical discussions with third-party manufacturers, software contractors, or commercial partners. 
- **Government / Donor Disclosure:** For discussions with the Ministry of Emergency and Disaster Management and UNDP, we will operate under a **Non-Disclosure and Non-Use Agreement** to protect our proprietary data handling and alert-logic architecture, while sharing enough technical detail to prove feasibility.

### C. Commercial Agreements (Pilot & Partnership)
- **Pilot Agreements:** The upcoming A1/A2 field test and the proposed 25-node pilot will be governed by a written **Pilot Agreement**. This will clearly define: (1) data ownership (SentinelMesh retains the sensor data rights, while the partner receives operational access), (2) liability limitations, and (3) success criteria (e.g., the ≤ 2-minute detection target).
- **Partnership Contracts:** Any strategic partnership (e.g., with an academic institution for model validation) will include a **Research Collaboration Agreement** to ensure that any resulting IP improvements belong to SentinelMesh, with a license-back to the academic partner if needed.

---

## 2. Five Risks That Need the Most Attention

Drawing from Thiago Souza da Costa's session on collaborative networks and our previous assumption mapping (Session 4 v1.2), these are the five highest-priority risks currently facing SentinelMesh, ordered by their potential impact on the venture.

### Risk 1: Technical Failure of Smoke Detection (A1 Assumption)
- **Description:** The YOLOv26n model fails to achieve the target **≥ 80% recall and ≤ 20% false positives** in real-world daylight conditions at 50–100 m. This is our riskiest assumption (score 25/25 in Session 4).
- **Impact:** If the AI cannot reliably detect smoke, the entire hardware and software solution is invalidated.
- **Mitigation:** Conduct the January 2027 field test (within the ≈ $169 budget). We have predefined a "Pivot" threshold: if recall falls below 60% or false positives exceed 35%, we will pivot to thermal/smoke-gas sensors as the primary detection method (Session 9 README, §3.C).

### Risk 2: Mesh Network Range Failure (A2 Assumption)
- **Description:** The ESP32 mesh relay (Backbone Nodes) fails to achieve the required **400 m NLOS (Non-Line-of-Sight)** range in forested conditions, breaking the chain of communication to the Gateway.
- **Impact:** If the range is significantly less than 400 m, the number of nodes needed to cover a forest increases, destroying our low-cost pricing model and making deployment financially unviable for the Ministry.
- **Pass criterion (A2 Pass/Revise/Stop):** In a dedicated 30-alert mesh relay trial at **400 m NLOS** (same January field trip as A1), we require **≥ 90% of transmitted alerts to be received intact at the dispatcher dashboard (≥ 27 of 30)** within **10 seconds of the Edge Node firing**. This is the **A2 minimum delivery share** the trainer asked for, and it is the threshold we will report the observed result against.
- **Trial design (attached to the January field test):** 30 sequential alerts fired from the Edge Node at 400 m NLOS through one Backbone Node, each timestamped at fire (`T_fire`) and receipt (`T_receipt_A2`); success = received within 10 s with the correct payload (alert ID + snapshot). Trial mix includes the same fog/dust/haze negatives as A1 so false triggers don't mask delivery issues.
- **Proceed / Revise / Stop thresholds:**
  - **Proceed:** ≥ 90% (≥ 27/30) delivered within 10 s → A2 validated, scale the 25-node cluster design as planned.
  - **Revise:** 70–89% (21–26/30) delivered → keep the ESP32 mesh but add 1–2 extra Backbone Nodes per cluster to shorten hops; re-price the $4,800 cluster upward by ~$70–$140 (2–4 extra Backbone COGS at $28) and re-test before scaling.
  - **Stop (Pivot):** < 70% (< 21/30) → ESP32 mesh is not viable at 400 m NLOS for this terrain; pivot the Backbone Node to a **LoRa mesh module** (e.g., SX1262) for the relay layer, keeping the ESP32 Edge Nodes on Wi-Fi for the last ~100 m to the nearest Backbone.
- **Mitigation (execution):** The January field test includes one Backbone Node to run this 30-alert A2 trial in the same trip as A1 (Session 9 v1.2 §3.B). Observed result will be reported against the ≥ 90% target, not against a qualitative "it worked" claim.

### Risk 3: Institutional Distrust and Alert Fatigue (A3 Assumption)
- **Description:** The duty dispatcher in the Civil Defence operations room does not trust the automated AI alerts (or is overwhelmed by false positives) and refuses to dispatch teams without manual confirmation, nullifying the 2-minute latency advantage.
- **Impact:** The product fails its core value proposition of faster response times.
- **Mitigation:** Include visual thumbnails alongside sensor data. Apply the **false-alert ceiling of ≤ 0.25 alerts/hour** (≤ 2 per 8-hour shift) and run a workflow simulation with dispatchers before scaling (Session 6 v1.2).

### Risk 4: Funding Delay and Cash Flow Gap (A4 Viability)
- **Description:** The micro-grant payment (late Feb–early Mar 2027) or the UNDP/FAO tender funding is delayed beyond our expected timelines, leaving us without cash to scale after the January test.
- **Impact:** The venture becomes dormant or cannot afford the $4,800 25-node cluster pilot.
- **Mitigation:** Keep burn rate near zero (rely on the $1,500 opening reserve). We have a documented **April deferral plan** to free up $2,800 and will pursue multiple small hackathon prizes in parallel (Session 8 v1.2 §3.3).

### Risk 5: Government Procurement and Legal Friction
- **Description:** The Ministry of Emergency and Disaster Management requires a lengthy, complex procurement process, or demands full ownership of the IP as a condition of the pilot contract. (New risk highlighted by Ahmed Ragab Alkotby).
- **Impact:** A 6–12 month procurement delay could exhaust our runway, and losing IP ownership would destroy our ability to sell our hardware/software to other regions.
- **Mitigation:** 
  1. Avoid direct procurement early on by routing the first pilot through a **donor-funded grant** (UNDP/FAO), which is faster.
  2. Have our Founders' Agreement and IP assignment finalized before the pilot, and negotiate a **Data Access / License** model rather than handing over the underlying IP.

---

## 3. How This Connects to Previous Sessions

| Topic | Source Session | Key Artifact |
|---|---|---|
| Risk 1 & 2 (Technical & Mesh) | Sessions 3, 4, 9, 11 | `assumption-map.md`, A1/A2 field test plan, **A2 pass criterion (≥ 90% / 27 of 30 at 400 m NLOS, ≤ 10 s)** |
| Risk 3 (Trust/Fatigue) | Sessions 2, 6 | Dispatcher thresholds, false-alert ceiling |
| Risk 4 (Cash Flow) | Session 8 | 12-month cash plan, April deferral |
| Risk 5 (Legal/Procurement) | Session 11 | New; informed by Ahmed Ragab Alkotby |

---

## 4. Change Log

| Version | Date | Change |
|---|---|---|
| 1.0 | 12/12/2026 | Initial Session 11 README. Summarized ownership and disclosure decisions (Founders' Agreement, NDAs, Pilot Agreements) and defined the top 5 risks (A1 Technical, A2 Mesh, A3 Trust, A4 Viability, Procurement/Legal) with mitigation strategies. |
| 1.1 | 13/12/2026 | Per trainer pre-Demo-Day feedback: added a quantified **A2 pass criterion** to Risk 2 — **≥ 90% of 30 test alerts (≥ 27/30) delivered intact at 400 m NLOS within 10 s of Edge Node fire**, with a defined 30-alert trial design attached to the January field test, Proceed (≥ 90%) / Revise (70–89%, add extra Backbone Nodes) / Stop (pivot to LoRa) thresholds, and an explicit commitment to report the observed result against the target. Updated §3 connections table to reference the new criterion. |