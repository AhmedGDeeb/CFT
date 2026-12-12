# SentinelMesh: 
> Solution Description, Cost, and Coverage

<p align="center">
  <img src="assets/logo/sentinelmesh-logo.svg" alt="SentinelMesh logo" width="360">
</p>

Personal documentation repository for my participation in the **Climate Founders Track**, the climate tech edition of UNDP ICPSD's Virtual Digital Business Pre-Incubation (VDBI) programme.

**Team:** Ahmad Deeb, Nimra Afzaal, Sular Albalkhi, Zaid Aldeen Mohammad Kiki

**Venture:** SentinelMesh — a solar-powered, self-healing IoT mesh for independent environmental monitoring in remote Syria

**Programme dates:** Fri 6 Nov – Fri 18 Dec 2026

**Status:** 🔄 In progress — Sessions 1–11 complete, pitch drafted, MVP test design ready, pilot plan drafted

**Version:** 2.1

**Last Updated:** 12/12/2026

---

## 1. About the Programme

The Climate Founders Track is a seven-week, fully online pre-incubation programme run by the **United Nations Development Programme — Istanbul International Center for Private Sector in Development (UNDP ICPSD)**.

Over seven weeks, participants take a climate idea or early venture from a clear problem and first customer to an evidence-based pitch. Every session adds one section to a venture workbook, so participants finish with:

- a complete **venture workbook**
- a **pitch deck** (8–10 slides)
- a **90-day action plan**

### Who is supporting it

| Role | Name / Organisation |
|---|---|
| Programme owner | UNDP ICPSD (Istanbul International Center for Private Sector in Development) |
| Programme coordination | Halit Duran, PhD — Entrepreneurship Research and Partnerships Analyst, UNDP ICPSD |
| Lead Trainer | Mohammed Abdelaziz |
| Trainer | Prof. Afonso Zinga |
| Guest Trainers | Dr. Amani Mohamed Ali (Climate Impact & Theory of Change) <br> Dr. Omar Elhosseiny Elnady (Pilot Design & Measurement) <br> Rania Moheeb (Pitch) |
| Guest contributors | Ahmed Hafez, Thiago Souza da Costa, Ahmed Ragab Alkotby, Paula Quintas, Naim Keruwala, Hossam Emam |
| Optional learning partner | HP LIFE (free self-paced courses, own certificates) |

### Programme format

- **12 live sessions** of 2 hours, Wednesdays and Fridays, 15:00–17:00 Istanbul time (UTC+3). 
- **Weekly outputs**, each becoming a section of the venture workbook.
- **Three individual 60-minute mentoring sessions** per venture (Rounds: 9–13 Nov, 23–27 Nov, 7–11 Dec).
- **Guest masterclasses** from Week 2.
- **Demo Day** on Fri 18 Dec 2026: 4-minute pitch + 3 minutes of jury Q&A.

### Certificate requirements

Issued after Demo Day only if **all three** are met:

- [x] Attend at least **8 of 12** live sessions (recordings do not count)
- [ ] Submit **all weekly outputs** + final workbook, pitch deck and 90-day action plan by **Tue 15 Dec**
- [ ] Complete at least **2 of 3** mentoring sessions

---

## 2. My Venture: SentinelMesh

**Tagline:** *Monitoring without infrastructure.*

### The climate problem

Remote areas of Syria face a compounding environmental risk: wildfires and drought are increasing, while the country's communication and power infrastructure remains severely damaged. Forest rangers, farmers and researchers have no reliable way to monitor fire risk, soil and weather conditions, or wildlife and livestock in areas where cellular coverage and grid electricity cannot be assumed. Early warning is the difference between a contained incident and a lost forest or harvest — but the monitoring systems that provide it depend on exactly the infrastructure that is missing.

### The solution

SentinelMesh is a **decentralised, solar-powered IoT mesh network** that provides independent, real-time environmental monitoring for remote areas. It combines low-cost **ESP32 microcontrollers**, **solar power**, and **edge AI** to create a self-sustaining network that operates without relying on government infrastructure or constant electricity.

The system consists of two node types:

| Node type | Role | Components |
|---|---|---|
| **Edge Node** | Data collection and AI processing | ESP32-CAM, environmental sensors (temperature, humidity, soil moisture, solar irradiance), solar panel, battery |
| **Backbone Node** | Mesh routing and data relay | ESP32, solar panel, battery, long-range antenna |

Edge nodes capture images and sensor readings, run lightweight AI models locally, and transmit alerts and data through the mesh to a central dashboard. The mesh topology ensures that if one node fails or loses connection, data still reaches its destination through alternative paths.

### How it works

**1. Data collection.** Edge nodes are deployed in forests, farms or remote areas. Each is equipped with an ESP32-CAM for image capture, a DHT22 temperature/humidity sensor, a soil moisture sensor, and a solar irradiance sensor. Data is collected at regular intervals (e.g. every 5 minutes); images are captured periodically (e.g. every 30 minutes) or triggered by motion or anomaly detection.

**2. Edge AI processing.** Lightweight YOLO models (e.g. YOLOv8n or TinyYOLO) run directly on the ESP32 or a companion edge device. The model performs wildfire detection (smoke or fire in captured images), wildlife monitoring (detection and classification) and herd counting. Only metadata (detection results, sensor readings) and thumbnail images are transmitted, reducing bandwidth and power consumption.

**3. Mesh networking.** Nodes communicate using ESP-MESH or LoRa mesh protocols. Each node can act as a repeater, forwarding data from other nodes. The mesh is self-healing: if a node fails, data automatically routes through alternative paths. The network is independent of cellular or Wi-Fi infrastructure, making it suitable for remote areas.

**4. Data transmission and dashboard.** Data is relayed through the mesh to a Gateway Node connected to the internet via satellite or a local server. The gateway uploads to a cloud dashboard providing real-time sensor readings, fire and anomaly alerts, historical trends, and wildlife and herd tracking logs.

**5. Power management.** Each node is powered by a solar panel and LiFePO4 battery with a charge controller. ESP32 deep sleep between readings, edge AI models optimised for efficiency, and a mesh protocol that minimises transmission power ensure continuous operation during outages or in off-grid locations.

### Primary customer

Forest protection agencies in Syria — specifically the **Ministry of Emergency and Disaster Management**, the **General Organization for Remote Sensing (GORS/FIRMO platform)**, and civil defence units responsible for forest fire response. Secondary users: farmers/agricultural cooperatives, and researchers/universities.

---

## 3. Technical Stack

| Component | Technology |
|---|---|
| Microcontroller | ESP32 / ESP32-CAM |
| Mesh protocol | ESP-MESH (or LoRa mesh for longer range) |
| AI framework | TensorFlow Lite for Microcontrollers (YOLOv26n / TinyYOLO) |
| Sensors | DHT22, soil moisture, LDR, MQ-2 (smoke) |
| Power | Solar panel (5–10 W), LiFePO4 battery, charge controller |
| Dashboard | Web app (Flask/Django) or Power BI |
| Data storage | Local SQLite / Cloud (Firebase, AWS IoT) |

---

## 4. Cost and Coverage

### Approximate device costs

| Node type | Core components | Approximate cost (USD) |
|---|---|---|
| **Edge Node** (camera + sensors) | ESP32-CAM, DHT22, soil moisture sensor, LDR, solar panel (5 W), 18650 battery, TP4056 charger, weatherproof enclosure, antenna module | $35 – $45 |
| **Backbone Node** (mesh router) | ESP32 module, solar panel (5 W), 18650 battery, TP4056 charger, weatherproof enclosure, antenna module | $25 – $30 |

### Coverage range with antenna module

| Condition | Range with antenna module |
|---|---|
| Line-of-sight (LOS) | Up to 1.2 km |
| Non-line-of-sight (NLOS, e.g. through vegetation or obstacles) | Up to 400 m |

A single Edge Node with the antenna module can transmit approximately 1 km to a Backbone Node in open terrain, and maintain a reliable link at 400 m in forested or obstructed environments. With Backbone Nodes acting as repeaters, coverage extends further by chaining hops.

---

## 5. What I Expect to End With

By the end of the programme (Fri 18 Dec 2026), I expect to have:

1. A **complete venture workbook** — one section per session, built on real customer evidence.
2. A **validated problem and customer segment** — a primary user (forest rangers / environmental agencies) with an evidence log of interviews.
3. A **tested MVP hypothesis** — a one-page MVP test plan and, ideally, a working demonstration of two ESP32 nodes.
4. A **credible climate impact claim**, with a baseline, boundaries and at least two measurable indicators.
5. A **business model, pricing and 12-month cash plan**, plus a milestone-based funding strategy.
6. A **final pitch deck** (8–10 slides) covering problem, solution, impact, evidence, business model, competition, team, and next milestone/ask.
7. A **90-day action plan** for after Demo Day.
8. **Written jury feedback** from Demo Day and, potentially, a referral to incubation or acceleration programmes.
9. The **UNDP ICPSD digital certificate**, subject to meeting the three certificate conditions.

---

## 6. Personal Task List

### Weekly commitment
- [ ] Attend live sessions (Wed + Fri, 15:00–17:00 Damascus time)
- [ ] Produce and upload each weekly output by Friday
- [ ] Block ~6–8 hours per week (4h live + output + mentoring)
- [ ] Inform programme team in advance of any absence

### Mentoring
- [x] Book Round 1 session (9–13 Nov)
- [x] Book Round 2 session (23–27 Nov)
- [x] Book Round 3 session (7–11 Dec)
- [ ] Prepare materials + 2 concrete questions before each session

### Final submission & Demo Day
- [ ] Upload first complete pitch draft before Session 12 (Wed 16 Dec)
- [ ] Submit final workbook, pitch deck and 90-day action plan by **Tue 15 Dec** *(Confirm deadline with programme team)*
- [ ] Pitch at Demo Day — **Fri 18 Dec**

---

## 7. Session Tracker

Legend: ⬜ Not started · 🔄 In progress · ✅ Done

| # | Date | Session | Trainers / Speakers | Output | Status | Output file |
|---|---|---|---|---|---|---|
| 1 | Fri 6 Nov | Onboarding and programme introduction | Mohammed Abdelaziz | — | ✅ Done | — |
| 2 | Wed 11 Nov | Climate action categories and project examples | Mohammed Abdelaziz | Session README, value proposition, interview guide | ✅ Done | `sessions/02-customer-discovery/` |
| 3 | Fri 13 Nov | Climate problem, first customer and MVP test design | Dr. Amani Mohamed Ali, Prof. Afonso Zinga | One-page RAT plan | ✅ Done | `sessions/03-mvp-test-plan/` |
| 4 | Wed 18 Nov | Riskiest assumption and MVP test design: follow-up | Prof. Afonso Zinga | Ranked 3 assumptions & test plan | ✅ Done | `sessions/04-impact-baseline/` |
| 5 | Fri 20 Nov | AI Foundations for Climate Founders | Mohammed Abdelaziz | Completed HP LIFE & HP AI Foundry courses | ✅ Done | `sessions/05-AI Foundations for Climate Founders/` |
| 6 | Wed 25 Nov | Credible impact claims and measurement | Dr. Amani Mohamed Ali | Impact section with two indicators | ✅ Done | `sessions/06-impact-claims-and-measurement/` |
| 7 | Fri 27 Nov | Business model and customer value | Dr. Amani Mohamed Ali, Paula Quintas | Business model canvas & positioning sentence | ✅ Done | `sessions/07-business-model/` |
| 8 | Wed 2 Dec | Urban Climate Resilience and Energy Pilots | Naim Keruwala | Provisional price, unit economics, 12-month cash plan | ✅ Done | `sessions/08-pricing-and-cash-plan/` |
| 9 | Fri 4 Dec | Designing a Pilot to Measure Climate Impact & Starting Your Project Plan | Dr. Omar Elhosseiny Elnady, Prof. Afonso Zinga | Project document draft, pilot efficiency case, milestone & funding routes | ✅ Done | `sessions/09-Climate Change Impact Measure Pilot/` |
| 10 | Wed 9 Dec | Crafting a Winning Pitch | Rania Moheeb, Ahmed Hafez | 2-minute pitch framework, 3 hooks, pitch draft | ✅ Done | `sessions/10-crafting-a-winning-pitch/` |
| 11 | Fri 11 Dec | Strategic Partnerships and Legal Foundations for Climate Ventures | Thiago Souza da Costa, Ahmed Ragab Alkotby | Partnership & legal foundations page (IP, contracts, governance) | ✅ Done | `sessions/11-partnerships-and-legal/` |
| 12 | Wed 16 Dec | Pitch rehearsal and the next 90 days | Mohammed Abdelaziz | Revision list and 90-day action plan | ⬜ Not started | `sessions/12-pitch-rehearsal/` |
| — | Fri 18 Dec | **Demo Day** | UNDP Jury | Live pitch | ⬜ Not started | — |

---

## 8. Key Dates

| Item | Date |
|---|---|
| Mentoring Round 3 | 7–11 Dec 2026 |
| Final submission | Tue 15 Dec 2026 *(TBC)* |
| Demo Day | Fri 18 Dec 2026 |

---

## 9. Contacts

### Programme

| Role | Contact |
|---|---|
| Programme coordination | Halit Duran, PhD — halit.duran@undp.org |
| Lead Trainer | Mohammed Abdelaziz — mfathy@gmail.com |
| Trainer | Prof. Afonso Zinga — afonso1zinga@yahoo.co.uk |

### Venture team

| Name | Email |
|---|---|
| Ahmad Deeb | ahmaddeebdev@gmail.com |
| Nimra Afzaal | nimraafzaal1998@gmail.com |
| Sular Albalkhi | sularalbalkhi@gmail.com |
| Zaid Aldeen Mohammad Kiki | kikizaid2@gmail.com |

---

## 10. Repository Structure

```text
.
├── README.md
├── CONTEXT.md
├── .gitignore
├── assets/
│   └── logo/
│       └── sentinelmesh-logo.svg
├── sessions/
│   ├── 01-problem-and-customer/
│   │   └── 60-second-intro.md
│   ├── 02-customer-discovery/
│   │   ├── .context.txt
│   │   ├── Climate_Action_Categories_Session_2.pdf
│   │   ├── evidence-log.md
│   │   ├── interview-guide.md
│   │   ├── README.md
│   │   └── value-proposition.md
│   ├── 03-mvp-test-plan/
│   │   ├── .README.md
│   │   ├── .todo
│   │   ├── README.md
│   │   ├── Session_3_Climate_Action_Categories_Continued.pdf
│   │   └── Session_3_Riskiest_Assumption_and_MVP.pdf
│   ├── 04-impact-baseline/
│   │   ├── assumption-map.md
│   │   ├── README.md
│   │   └── Session_4_Riskiest_Assumption_and_MVP.pdf
│   ├── 05-AI Foundations for Climate Founders/
│   │   ├── certificates_AhmadDeeb.pdf
│   │   └── Session_5_AI_Foundations.pdf
│   ├── 06-impact-claims-and-measurement/
│   │   ├── Prove Your Impact.pptx
│   │   └── README.md
│   ├── 07-business-model/
│   │   ├── Business Models for Entrepreneurs-HP.pptx
│   │   ├── Climate_Business_Case_HP.pptx
│   │   ├── PQ_27NOV_UNDP_CFT.pdf
│   │   └── README.md
│   ├── 08-pricing-and-cash-plan/
│   │   ├── From Climate Ideas to City Solutions - Naim Keruwala.pdf
│   │   └── README.md
│   ├── 09-Climate Change Impact Measure Pilot/
│   │   ├── certificates_AhmadDeeb.pdf
│   │   └── README.md
│   ├── 10-crafting-a-winning-pitch/
│   │   ├── Preparing for Demo Day.pptx
│   │   ├── README.md
│   │   ├── SentinelMesh UNDP ICPSD Demo Day Pitch Deck_V0.1.pdf
│   │   ├── SentinelMesh UNDP ICPSD Demo Day Pitch Deck_V0.1.pptx
│   │   └── Two-Minute Pitch Lab Workshop.pptx
│   ├── 11-partnerships-and-legal/
│   │   └── README.md
│   └── 12-pitch-rehearsal/
│       └── README.md
├── mentoring/
│   ├── round-1/
│   ├── round-2/
│   └── round-3/
├── customer-evidence/
│   └── evidence-log.md
├── workbook/
│   └── climate-founders-workbook.pdf
├── pitch/
│   ├── draft-v1.pptx
│   └── final-deck.pdf
├── action-plan/
│   └── 90-day-action-plan.md
├── firmware/
│   ├── esp32-edge-node/
│   └── esp32-back-node/
├── server/
│   ├── migrations/
│   ├── tests/
│   ├── requirements.txt
│   ├── .env.example
│   └── README.md
└── mobile/
    ├── lib/
    ├── assets/
    ├── test/
    ├── pubspec.yaml
    └── README.md
```

### Code folders

| Folder | Purpose |
| --- | --- |
| `firmware/` | ESP32 node firmware — sensor reading, on-device YOLO inference, ESP-MESH networking, power management |
| `server/` | Backend API — ingests node data via gateway, stores readings and detections, serves the dashboard and mobile app |
| `mobile/` | Field-facing app — real-time alerts, sensor readings, detection logs |

---

## 11. Progress Log

| Version | Date | Change |
|---|---|---|
| 1.1 | 06-Nov-2026 | ✅ **Session 1 complete.** Programme started. Prepared 60-second introduction (Qatra — irrigation focus). |
| 1.2 | 11-Nov-2026 | ✅ **Session 2 complete.** Wildfire late-detection defined as the climate problem; primary customer named (forest protection agencies — Ministry of Emergency and Disaster Management, GORS/FIRMO, civil defence); category **Climate data and early warning**; first test a two-node smoke test at ~400 m NLOS. Produced `value-proposition.md` and `interview-guide.md`.  **Value proposition narrowed to v1** — one lead problem (wildfire early detection), one named primary customer; multi-use retained as expansion. |
| 1.3 | 13-Nov-2026 | ✅ **Session 3 complete.** Trainers: Dr Amani Mohamed Ali and Prof. Afonso Zinga. One-page RAT plan; A1 (ESP32-CAM + YOLO smoke detection ≥ 80% recall / ≤ 20% false positives at 50–100 m daylight) as riskiest assumption; Proceed/Revise/Stop thresholds; 3-week, $250, 30-trial caps. ||
| 1.4 | 18-Nov-2026 | ✅ **Session 4 complete.** Trainer: Prof. Afonso Zinga. Ranked assumptions with harmonised labels — **A1 Technical (25), A2 Mesh relay (20), A3 Dispatcher (20), A4 Viability (16)**; predefined 30-trial mix with fog/dust/haze negatives; precedence rule for mixed results; three-timestamp scheme (T_event, T_detect, T_deliver, T_decide). Produced `sessions/04-riskiest-assumption/README.md` and `assumption-map.md`. |
| 1.5 | 20-Nov-2026 | ✅ **Session 5 complete.** Lead Trainer: Mohammed Abdelaziz. Completed *AI for Business Professionals* (HP LIFE) and *AI Fundamentals: Core Concepts & Principles* (HP AI Foundry / edX) with certificates prepared. |
| 1.6 | 25-Nov-2026 | ✅ **Session 6 complete.** Trainer: Dr Amani Mohamed Ali. Two impact indicators (Detection-to-Alert Time in minutes; Hectares Burned per Event); three-timestamp trial log (T_obs → T_detect → T_receipt); matched baseline endpoints; ranger estimates separated from timestamped records; climate claim labelled **Expected**. Produced `sessions/06-impact-claims-and-measurement/README.md`. |
| 1.7 | 27-Nov-2026 | ✅ **Session 7 complete.** Trainers: Dr Amani Mohamed Ali (Business model and customer value), guest speaker **Paula Quintas** (*What we plan, what we do, and how we adapt along the way: climate innovation cases from Brazil*). Completed HP LIFE *Business Models for Entrepreneurs*. Produced the **Business Model Canvas** (9 blocks, filled in the HP LIFE order 1→9), a **positioning sentence**, and **three circled riskiest assumptions** (A1 Technical, A3 Demand, A4 Viability).  **README v1.7** — Session 7 marked complete, Canvas and positioning sentence added, tracker/repository structure updated, version number and date added. |
| 1.8 | 02-Dec-2026 | ✅ **Session 8 complete.** Guest speakers: **Naim Keruwala** (Regional Director, South & West Asia, C40 Cities) & **Hossam Emam** (*Urban Climate Resilience and Energy Pilots*). Grounded hardware pricing in local Syrian BOM costs (**$40 Edge COGS / $50 price**, **$28 Backbone COGS / $35 price**; 20% gross margin), split CapEx ($450 Starter Pilot Kit; $4,800 25-node cluster at 33.3% contribution margin) from recurring OpEx ($900/yr MaaS at 40% gross margin; 34.4% blended Year-1 margin; 3.8:1 3-year LTV:CAC), and built a lean Grant/Pilot-Led 12-month cash plan ($1,500 opening, $32,700 inflows, $25,250 outflows, $11,650 closing). Produced `sessions/08-pricing-and-cash-plan/README.md`.  **README v1.8** — Session 8 marked complete, local Syrian node pricing aligned across sections, Section 6 (Pricing, Unit Economics & 12-Month Cash Plan) added, and Session Tracker, Repository Structure, Progress Log, and Change Log updated. |
| 1.9 | 04-Dec-2026 | ✅ **Session 9 complete.** Guest speakers Dr. Omar Elhosseiny Elnady and Prof. Afonso Zinga. Drafted the project document. Answered the business task: identified the next critical milestone (A1 Smoke Detection Field Test) and compared two realistic funding routes (UNDP Syria Tender vs. Climate Tech Grants). Completed HP LIFE courses *Basics of Finance* and *Sales Forecasting*. Produced `sessions/09-Climate Change Impact Measure Pilot/README.md`. |
| 2.0 | 11-Dec-2026 | ✅ **Session 10 complete.** Trainers: Rania Moheeb (Session Trainer) and Ahmed Hafez (Guest Speaker). Completed the pitch framework and market-readiness training.  <br>**Homework Task 1 (Project Plan):** Updated the `docs/project-document.md`, ensuring the climate problem, target customer, proposed solution, and evidence (from Sessions 2–9) are clearly and cohesively explained. <br>**Homework Task 2 (Pitch Draft):** Drafted the first version of the 5-minute Demo Day pitch deck using the "Preparing for Demo Day" slides. Structured the narrative to open with the climate problem, present the solution, showcase evidence, explain the revenue model, and close with a clear ask. <br>Produced `sessions/10-crafting-a-winning-pitch/README.md`, updated `project-document.md`, and generated the initial `SentinelMesh UNDP ICPSD Demo Day Pitch Deck_V0.1.pptx/.pdf`. **README v2.0** — Session 10 marked complete, dates and tracker aligned with the actual schedule (Session 11 partnership/legal, Session 12 pitch rehearsal, Demo Day on 18 Dec), repository structure updated with new pitch files. |
| 2.1 | 12-Dec-2026 | ✅ **Session 11 complete.** Guest speakers: Thiago Souza da Costa (*Partnerships for Climate Solutions in Brazil*) and Ahmed Ragab Alkotby (*Legal Foundations and Commercial Agreements*). **Solution delivered:** Documented the venture's legal and IP strategy—deciding on an equal Founders' Agreement with 4-year vesting, assigning all hardware/AI IP to the future legal entity, and setting strict disclosure rules (NDAs for technical partners, Pilot Agreements for government). Defined the top 5 risks (A1 Technical, A2 Mesh Range, A3 Dispatcher Trust, A4 Funding Gap, Procurement/IP Loss) and mapped clear mitigation strategies for each. Produced `sessions/11-partnerships-and-legal/README.md`. **README v2.1** — Session 11 marked complete, version bumped. |
```