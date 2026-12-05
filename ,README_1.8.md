# SentinelMesh: Solution Description, Cost, and Coverage

<p align="center">
  <img src="assets/logo/sentinelmesh-logo.svg" alt="SentinelMesh logo" width="360">
</p>

Personal documentation repository for my participation in the **Climate Founders Track**, the climate tech edition of UNDP ICPSD's Virtual Digital Business Pre-Incubation (VDBI) programme.

**Team:** Ahmad Deeb, Nimra Afzaal, Sular Albalkhi, Zaid Aldeen Mohammad Kiki

**Venture:** SentinelMesh — a solar-powered, self-healing IoT mesh for independent environmental monitoring in remote Syria.

**Programme dates:** Fri 6 Nov – Wed 16 Dec 2026.

**Status:** 🔄 In progress — Sessions 1–8 complete, provisional pricing, unit economics, and 12-month cash plan drafted; preparing funding strategy for Session 9.

---

## 1. About the Programme

The Climate Founders Track is a seven-week, fully online pre-incubation programme run by the **United Nations Development Programme — Istanbul International Center for Private Sector in Development (UNDP ICPSD)**.

Over seven weeks, participants take a climate idea or early venture from a clear problem and first customer to an evidence-based pitch. Every session adds one section to a venture workbook, so participants finish with:

- a complete **venture workbook**
- a **pitch deck** (8–10 slides)
- a **90-day action plan**

### Who is supporting it

| Role | Name / Organisation | Background |
|---|---|---|
| Programme owner | UNDP ICPSD (Istanbul International Center for Private Sector in Development) | United Nations Development Programme centre focused on private-sector development, based in Istanbul |
| Programme coordination | Halit Duran, PhD — Entrepreneurship Research and Partnerships Analyst, UNDP ICPSD | Researcher and partnerships analyst coordinating the Climate Founders Track |
| Lead Trainer | **Mohammed Abdelaziz** | Lead Trainer, Program Designer and Organiser. International expert in technology, entrepreneurship education and climate action. An HP LIFE Master Trainer; at HST Systemtechnik connects smart water systems and water efficiency with climate resilience. Also a BMW Foundation Network Connector and a UNDP subject matter expert in entrepreneurship education. |
| Trainer | **Prof. Afonso Zinga** | Assistant Professor at Universidade Agostinho Neto (Trainer for the riskiest-assumption and MVP test design sessions) |
| Trainer | **Dr Amani Mohamed Ali** | Master Trainer and Management Consultant (Trainer for climate problem, first customer, and business model sessions) |
| Guest contributors | Climate and investment specialists (masterclasses from Week 2); jury of mentors, incubator managers and climate specialists at Demo Day | Practitioners and investors who deliver masterclasses and sit on the Demo Day jury (e.g., Paula Quintas, Naim Keruwala, Hossam Emam) |
| Optional learning partner | HP LIFE (free self-paced courses, own certificates) | Free online business and entrepreneurship learning platform by HP |

### Programme format

- **12 live sessions** of 2 hours, Wednesdays and Fridays, 15:00–17:00 Istanbul time (UTC+3). Session 12 is on Monday 14 December.
- **Weekly outputs**, each becoming a section of the venture workbook.
- **Three individual 60-minute mentoring sessions** per venture (Rounds: 9–13 Nov, 23–27 Nov, 7–11 Dec).
- **Guest masterclasses** from Week 2.
- **Demo Day** on Wed 16 Dec 2026: 4-minute pitch + 3 minutes of jury Q&A.

### Certificate requirements

Issued after Demo Day only if **all three** are met:

- [ ] Attend at least **8 of 12** live sessions (recordings do not count)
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
| **Edge Node** | Data collection and AI processing | ESP32-CAM, environmental sensors (temperature, humidity, soil moisture, smoke/LDR), solar panel, battery |
| **Backbone Node** | Mesh routing and data relay | ESP32, solar panel, battery, long-range antenna |

Edge nodes capture images and sensor readings, run lightweight AI models locally, and transmit alerts and data through the mesh to a central dashboard. The mesh topology ensures that if one node fails or loses connection, data still reaches its destination through alternative paths.

### How it works

**1. Data collection.** Edge nodes are deployed in forests, farms or remote areas. Each is equipped with an ESP32-CAM for image capture, a DHT22 temperature/humidity sensor, a soil moisture sensor, and a smoke/light sensor (LDR / MQ-2). Data is collected at regular intervals (e.g. every 5 minutes); images are captured periodically (e.g. every 30 minutes) or triggered by motion or anomaly detection.

**2. Edge AI processing.** Lightweight YOLO models (e.g. YOLOv26n or TinyYOLO) run directly on the ESP32 or a companion edge device. The model performs wildfire detection (smoke or fire in captured images), wildlife monitoring (detection and classification) and herd counting. Only metadata (detection results, sensor readings) and thumbnail images are transmitted, reducing bandwidth and power consumption.

**3. Mesh networking.** Nodes communicate using ESP-MESH or LoRa mesh protocols. Each node can act as a repeater, forwarding data from other nodes. The mesh is self-healing: if a node fails, data automatically routes through alternative paths. The network is independent of cellular or Wi-Fi infrastructure, making it suitable for remote areas.

**4. Data transmission and dashboard.** Data is relayed through the mesh to a Gateway Node connected to the internet via satellite or a local server. The gateway uploads to a cloud dashboard providing real-time sensor readings, fire and anomaly alerts, historical trends, and wildlife and herd tracking logs.

**5. Power management.** Each node is powered by a solar panel and 18650 Li-ion / LiFePO4 battery with a TP4056 charge controller. ESP32 deep sleep between readings, edge AI models optimised for efficiency, and a mesh protocol that minimises transmission power ensure continuous operation during outages or in off-grid locations.

### MVP use cases

- **Hyper-local weather and soil monitoring** — real-time data for farmers and researchers
- **Wildfire early warning** — smoke and fire detection via edge AI
- **Automated wildlife tracking** — species identification and logging for ecological research
- **Herd counting** — livestock monitoring for farmers

### Primary customer for the pitch

**Forest rangers and environmental agencies** — wildfire early warning is the lead problem. **Named alert recipient:** the duty dispatcher in the Civil Defence forest-fire operations room (per Session 2 v1.1). Secondary users: farmers and agricultural cooperatives, researchers and universities.

### Users, needs and value

| User group | Primary need | SentinelMesh value |
|---|---|---|
| Forest rangers & environmental agencies | Early fire detection | Real-time alerts via mesh network |
| Farmers & agricultural cooperatives | Yield and herd management | Direct economic impact through improved data |
| Researchers & universities | Validation and field data | Early adopters who validate the technology and provide feedback |

### Why this matters for Syria

- **War-affected infrastructure:** Syria's communication and power networks are severely damaged; SentinelMesh provides an independent solution.
- **Climate threats:** wildfires and droughts are increasing; early warning systems save lives and livelihoods.
- **Agricultural support:** farmers need real-time data to make informed decisions.
- **Low cost, high impact:** grounded in local Syrian component availability (~$15 for an ESP32-CAM), a single node sells for **$35–$50**, making it highly accessible for NGOs, municipalities, researchers, and communities.

---

## 3. Technical Stack

| Component | Technology |
|---|---|
| Microcontroller | ESP32 / ESP32-CAM |
| Mesh protocol | ESP-MESH (or LoRa mesh for longer range) |
| AI framework | TensorFlow Lite for Microcontrollers (YOLOv26n / TinyYOLO) |
| Sensors | DHT22, soil moisture, LDR, MQ-2 (smoke) |
| Power | Solar panel (5 W), 18650 Li-ion / LiFePO4 battery, TP4056 charge controller |
| Dashboard | Web app (Flask/Django) or Power BI |
| Data storage | Local SQLite / Cloud (Firebase, AWS IoT) |

---

## 4. Cost and Coverage

### Local Syrian BOM & node pricing (grounded in Session 8)

| Node type | Core components | Local COGS (USD) | Target Selling Price (USD) |
|---|---|---|---|
| **Edge Node** (camera + sensors) | ESP32-CAM (~$15), DHT22, soil moisture & smoke sensors, 5 W solar panel, 18650 battery, TP4056 charger, weatherproof enclosure, antenna | **$40.00** | **$50.00** (20% gross margin) |
| **Backbone Node** (mesh router) | ESP32 module (~$9), 5 W solar panel, 18650 battery, TP4056 charger, weatherproof enclosure, antenna | **$28.00** | **$35.00** (20% gross margin) |

*Cost basis: anchored in local Syrian retail component pricing (~$15 for ESP32-CAM, ~$9 for standard ESP32), yielding $40 unit COGS for Edge Nodes and $28 unit COGS for Backbone Nodes, with gross margins improving toward 28–32% on 100+ unit batch orders.*

### Coverage range with antenna module

| Condition | Range with antenna module |
|---|---|
| Line-of-sight (LOS) | Up to 1.2 km |
| Non-line-of-sight (NLOS, e.g. through vegetation or obstacles) | Up to 400 m |

A single Edge Node with the antenna module can transmit approximately 1 km to a Backbone Node in open terrain, and maintain a reliable link at 400 m in forested or obstructed environments. With Backbone Nodes acting as repeaters, coverage extends further by chaining hops — suitable for large agricultural fields, forest boundaries or remote ranger stations.

### Summary specifications

| Specification | Value |
|---|---|
| Edge Node COGS / Selling Price | $40.00 COGS / $50.00 CapEx price |
| Backbone Node COGS / Selling Price | $28.00 COGS / $35.00 CapEx price |
| Range (LOS, with antenna) | ~1.2 km |
| Range (NLOS, with antenna) | ~400 m |
| Power source | Solar panel + 18650 battery (off-grid) |
| Sensors (Edge Node) | Camera, temperature, humidity, soil moisture, smoke/solar irradiance |
| Modularity | New sensors can be added without redesign |

### Key features and benefits

| Feature | Description | Benefit |
|---|---|---|
| Independent network | Operates without government infrastructure | Works in remote areas with no connectivity |
| Solar-powered | Off-grid operation with battery backup | Continuous operation during power outages |
| Edge AI | YOLO models run locally on nodes | Low latency, reduced bandwidth, privacy |
| Self-healing mesh | Data routes around failed nodes | High reliability and resilience |
| Multi-use case | Fire detection, wildlife tracking, herd counting, weather monitoring | Cost-effective for multiple stakeholders |
| Low cost | Grounded in local ESP32 components ($40 Edge / $28 Backbone COGS) | Accessible for NGOs, municipalities, and large deployments |

---

## 5. Business Model Canvas (Session 7 output)

Drafted from the HP LIFE *Business Models for Entrepreneurs* session and the Climate Founders Track *Building Your Climate Business Case* session (Dr Amani Mohamed Ali, with guest speaker Paula Quintas on climate innovation cases from Brazil). Filled in the 9-block order from the HP LIFE tool; assumptions circled as the three riskiest are listed at the end.

| Block | Content |
|---|---|
| **1 · Customer Segments** | Primary: **Ministry of Emergency and Disaster Management, GORS/FIRMO, Civil Defence forest-fire operations** (duty dispatcher as named recipient). Secondary: farmers and agricultural cooperatives; ecological researchers and universities. |
| **2 · Value Propositions** | **For the duty dispatcher:** an alert from first smoke that arrives faster than a citizen call or a patrol sighting, with a location and an image. **For agencies:** a monitoring network that works where cellular and grid power do not. **For farmers/researchers:** the same nodes also log herds, wildlife, soil and weather — one deployment, multiple monitoring needs. |
| **3 · Channels** | Direct engagement with agencies (tenders, pilots), the UNDP/ICPSD network, university partnerships for field validation, and an on-site deployment team for installation and training. |
| **4 · Customer Relationships** | Pilot partnership with a named dispatcher team; training and workflow integration; a support/maintenance contract; co-development of alert formats with the operations room. |
| **5 · Revenue Streams** | (a) Hardware & turnkey cluster sale (CapEx); (b) an annual **Monitoring-as-a-Service (MaaS) subscription** (OpEx) covering maintenance, data hosting and model updates; (c) donor/NGO-funded multi-cluster pilots and secondary agricultural/co-op SaaS tiers. |
| **6 · Key Resources** | The ESP32-CAM/solar node design and firmware; the YOLO smoke model; the mesh + dashboard stack; the deployment and field-support team. |
| **7 · Key Activities** | Hardware assembly and QA; model training and validation; deployment and site survey; mesh operations and maintenance; alert workflow integration with the dispatcher. |
| **8 · Key Partners** | Component suppliers (ESP32, solar, batteries); a local university or research partner for field validation; UNDP/ICPSD and climate donors; Civil Defence as the operational partner. |
| **9 · Cost Structure** | Node bill of materials ($40 Edge COGS, $28 Backbone COGS); assembly and QA labour; gateway hardware, field survey, deployment and transport; model development and cloud hosting; support and warranty spares. |

**Three riskiest assumptions on the canvas (circled):**

1. **A1 — Technical:** the edge camera + YOLO detects smoke at ≥ 80% recall and ≤ 20% false positives at 50–100 m daylight (Session 3/4 test).
2. **A3 — Demand:** the duty dispatcher acts on the alert without independent verification (Session 4/6 test).
3. **A4 — Viability:** the agency's procurement budget covers the per-node/cluster CapEx cost and the annual OpEx subscription (priced in Session 8; pending procurement check).

**Positioning sentence (Session 7 output):**

> *SentinelMesh sells forest-protection agencies a solar-powered mesh that turns the first minutes of a fire into a located, image-backed alert on the duty dispatcher's dashboard — and, on the same hardware, gives farmers and researchers field data where no other monitoring reaches.*

---

## 6. Pricing, Unit Economics & 12-Month Cash Plan (Session 8 output)

Developed in Session 8 (*Urban Climate Resilience and Energy Pilots* with guest speakers **Naim Keruwala**, Regional Director for South & West Asia at C40 Cities, and **Hossam Emam**). To align with how municipal emergency rooms and public agencies approve climate pilots, pricing splits one-time hardware/installation (**CapEx**) from recurring annual monitoring (**OpEx**) and offers a low-friction entry pilot. Full calculations are documented in `sessions/08-pricing-and-cash-plan/README.md`.

### Provisional Pricing Tiers (USD)

| Offer / Tier | Target Buyer | Proposed Price (USD) | Budget Line | Scope |
|---|---|---|---|---|
| **Edge Node** | Agencies, NGOs, researchers, farms | **$50 / unit** | **CapEx** | Solar ESP32-CAM node + sensors ($40 local COGS; 20% margin) |
| **Backbone Node** | Agencies, NGOs, multi-hop relays | **$35 / unit** | **CapEx** | Solar ESP32 mesh repeater ($28 local COGS; 20% margin) |
| **Starter Pilot Kit (4 Nodes)** | Municipal emergency rooms, NGOs, universities | **$450 / kit** | **CapEx** | 3 Edge + 1 Backbone Node, gateway setup, installation & 3-month trial |
| **Standard Regional Cluster (25 Nodes)** | Civil Defence, GORS/FIRMO, forestry units | **$4,800 / cluster** *(range: $4,000–$6,500)* | **CapEx** | 20 Edge + 5 Backbone Nodes ($1,175 hardware value), survey, deployment & training |
| **Donor / NGO Multi-Cluster Grant** | UN agencies (UNDP, OCHA), IFRC, climate funds | **$15,000 – $25,000** *(base: **$18,000**)* | **Grant CapEx** | 3 regional clusters (75 nodes), 12-month field validation & agency handover |
| **Monitoring-as-a-Service (MaaS)** | Agencies & municipalities (post-install) | **$600 – $1,200 / yr** *(base: **$900 / yr**)* | **OpEx** | 24/7 mesh telemetry, alert dashboard, YOLOv26n model updates & support |
| **Agri / Co-op Tiered SaaS (Secondary)** | Agricultural cooperatives & orchards | **$10 – $25 / mo** or **$80 – $200 / season** | **OpEx** | Soil moisture, micro-weather, herd counting & perimeter smoke alerts |

### Profit Margin & Unit-Economics Summary (Provisional)

* **Individual Hardware (CapEx):** **20.0%** gross margin ($10.00 gross profit on $50.00 Edge Node; $7.00 gross profit on $35.00 Backbone Node)
* **25-Node Turnkey Cluster (CapEx):** **33.3%** contribution margin ($1,600 contribution margin on $4,800 base price after $3,200 direct hardware, gateway, field deployment, onboarding, and spare-reserve costs)
* **Annual MaaS Subscription (OpEx):** **40.0%** gross margin ($360/yr gross profit on $900/yr base subscription after $540/yr hosting, AI retraining, and pre-season support)
* **Blended Year-1 Cluster (CapEx + Year-1 MaaS):** **34.4%** blended gross margin ($1,960 total gross profit on $5,700 blended revenue)
* **3-Year LTV : CAC:** **3.8 : 1** ($2,478 3-year LTV at 80% MaaS retention vs. ~$650 direct B2G/NGO CAC, with immediate CapEx payback on cluster delivery)

### 12-Month Minimum Viable Cash Plan Summary (Jan–Dec 2027, Grant/Pilot-Led Base Case)

| Metric | Value (USD) | Notes |
|---|---|---|
| **Opening Cash (Jan 2027)** | **$1,500** | Founder bootstrapped reserve covering Session 3/4 RAT smoke-test caps ($250–$450) |
| **Total 12-Month Inflows** | **$32,700** | 2 Starter Pilot Kits ($900), 1 Donor Multi-Cluster Grant ($18,000 in M4/M7), 2 Q4 Agency Clusters ($9,600), 4 MaaS subscriptions ($3,600), 2 Agri pilots ($600) |
| **Total 12-Month Outflows** | **$25,250** | Hardware BOM ($6,850), field deployment & travel ($6,600), lean team stipends from M4 ($8,100), cloud/GPU ($1,050), spares/contingency ($2,650) |
| **Net 12-Month Cash Flow** | **+$7,450** | Lowest cash trough: **$800** at end of M3 prior to M4 grant tranche; 4+ months pre-grant runway |
| **Closing Cash (Dec 2027)** | **$11,650** | Stage-gated spend tied to A1–A3 validation passes and signed grant/PO triggers |

---

## 7. What I Expect to End With

By the end of the programme (Wed 16 Dec 2026), I expect to have:

1. A **complete venture workbook** — one section per session, built on real customer evidence.
2. A **validated problem and customer segment** — a primary user (forest rangers / environmental agencies) with an evidence log of interviews.
3. A **tested MVP hypothesis** — a one-page MVP test plan and, ideally, a working demonstration of two ESP32 nodes (1 Edge + 1 Backbone) with sensors and AI, relaying data over the mesh.
4. A **credible climate impact claim**, with a baseline, boundaries and at least two measurable indicators (Session 6 v1.1: T_obs → T_detect → T_receipt; hectares burned per event).
5. A **business model, pricing and 12-month cash plan**, plus a milestone-based funding strategy with two funding routes.
6. A **final pitch deck** (8–10 slides) covering problem, solution, impact, evidence, business model, competition, team, and next milestone/ask.
7. A **90-day action plan** for after Demo Day.
8. **Written jury feedback** from Demo Day and, potentially, a referral to incubation or acceleration programmes.
9. The **UNDP ICPSD digital certificate**, subject to meeting the three certificate conditions.

---

## 8. Expected Deliverables

| Deliverable | Description |
|---|---|
| Working prototype | 2 ESP32 nodes (1 Edge + 1 Backbone) with sensors and AI |
| Mesh network demo | Proof-of-concept showing data relay between nodes |
| Dashboard | Web interface for real-time monitoring and alerts |
| Documentation | Full technical documentation, setup guide and code repository |
| Business model page | Completed Business Model Canvas + positioning sentence (Session 7) |
| Pricing & cash plan | Provisional pricing, unit economics & 12-month cash plan (Session 8) |
| Final presentation | Slides and live demo for the capstone review |

---

## 9. My Personal Task List

### Before Friday 6 November

- [x] Read the Participant Guide
- [x] Choose one climate problem, one customer segment and one geography
- [x] Prepare a 60-second introduction (problem, solution, target customer)
- [x] Accept calendar invitations for all 12 sessions and Demo Day
- [x] Test session link, audio and camera
- [x] Join the cohort channel
- [x] Reply to confirmation email (deadline: COB Thu 5 Nov 2026)

### Weekly commitment

- [ ] Attend live sessions (Wed + Fri, 15:00–17:00 Damascus time)
- [ ] Produce and upload each weekly output by Friday
- [ ] Block ~6–8 hours per week (4h live + output + mentoring)
- [ ] Inform programme team in advance of any absence

### Mentoring

- [x] Book Round 1 session (9–13 Nov)
- [x] Book Round 2 session (23–27 Nov)
- [ ] Book Round 3 session (7–11 Dec)
- [ ] Prepare materials + 2 concrete questions before each session

### Masterclasses & optional learning

- [ ] Attend masterclasses from Week 2 (dates in cohort channel)
- [x] Complete Session 5 required courses: *AI for Business Professionals* (HP LIFE) & *AI Fundamentals: Core Concepts & Principles* (HP AI Foundry / edX)
- [x] Complete Session 7 HP LIFE course: *Business Models for Entrepreneurs*

### Final submission & Demo Day

- [ ] Upload first complete pitch draft before Session 12 (Mon 14 Dec)
- [ ] Submit final workbook, pitch deck and 90-day action plan by **Tue 15 Dec**
- [ ] Pitch at Demo Day — **Wed 16 Dec**

---

## 10. Session Tracker

Legend: ⬜ Not started · 🔄 In progress · ✅ Done

| # | Date | Session | Output | Status | Output file |
|---|---|---|---|---|---|
| 1 | Fri 6 Nov | Onboarding and programme introduction | — | ✅ Done | — |
| 2 | Wed 11 Nov | Climate action categories and project examples | Session README (homework answer), value proposition, interview guide | ✅ Done | `sessions/02-customer-discovery/` |
| 3 | Fri 13 Nov | Climate problem, first customer and MVP test design | One-page RAT plan (problem, customer, riskiest assumption A1, test, thresholds, decision rule) | ✅ Done | `sessions/03-mvp-test-plan/` |
| 4 | Wed 18 Nov | Riskiest assumption and MVP test design: follow-up | Ranked assumptions (A1 Technical 25, A2 Mesh relay 20, A3 Dispatcher 20, A4 Viability 16), test plan & assumption map | ✅ Done | `sessions/04-riskiest-assumption/` |
| 5 | Fri 20 Nov | AI Foundations for Climate Founders | Completed *AI for Business Professionals* (HP LIFE) & *AI Fundamentals: Core Concepts & Principles* (HP AI Foundry / edX); certificates prepared | ✅ Done | — |
| 6 | Wed 25 Nov | Credible impact claims and measurement | Impact section with two indicators, three-timestamp trial log, matched baseline endpoints | ✅ Done | `sessions/06-impact-claims-and-measurement/` |
| 7 | Fri 27 Nov | Business model and customer value (Dr Amani Mohamed Ali; guest Paula Quintas) | Business Model Canvas (9 blocks), positioning sentence, three circled riskiest assumptions | ✅ Done | `sessions/07-business-model/` |
| 8 | Wed 2 Dec | Pricing and minimum viable cash plan (guests Naim Keruwala & Hossam Emam) | Provisional pricing schedule (CapEx/OpEx split), unit economics & margins, and 12-month minimum viable cash plan | ✅ Done | `sessions/08-pricing-and-cash-plan/README.md` |
| 9 | Fri 4 Dec | Milestone-based funding strategy | Milestone-and-funding page with two funding routes | ⬜ Not started | — |
| 10 | Wed 9 Dec | Regulatory and market entry screening | Market-entry screening page | ⬜ Not started | — |
| 11 | Fri 11 Dec | IP decisions and priority risks | IP-and-risk page; first complete pitch draft | ⬜ Not started | — |
| 12 | Mon 14 Dec | Pitch rehearsal and the next 90 days | Revision list and 90-day action plan | ⬜ Not started | — |
| — | Tue 15 Dec | Final submission (no live session) | Workbook, pitch deck and 90-day action plan | ⬜ Not started | — |
| — | Wed 16 Dec | **Demo Day** | Live pitch | ⬜ Not started | — |

---

## 11. Key Dates

| Item | Date |
|---|---|
| Confirmation deadline | Thu 5 Nov 2026 |
| Programme start | Fri 6 Nov 2026 |
| Mentoring Round 1 | 9–13 Nov 2026 |
| Mentoring Round 2 | 23–27 Nov 2026 |
| Mentoring Round 3 | 7–11 Dec 2026 |
| Final submission | Tue 15 Dec 2026 |
| Demo Day | Wed 16 Dec 2026 |

---

## 12. Contacts

### Programme

| Role | Contact |
|---|---|
| Programme coordination | Halit Duran, PhD — halit.duran@undp.org |
| Lead Trainer | Mohammed Abdelaziz — mfathy@gmail.com |
| Trainer | Afonso Zinga — afonso1zinga@yahoo.co.uk |
| Cohort channel | [link to be shared] |

### Venture team

| Name | Email |
|---|---|
| Ahmad Deeb | ahmaddeebdev@gmail.com |
| Nimra Afzaal | nimraafzaal1998@gmail.com |
| Sular Albalkhi | sularalbalkhi@gmail.com |
| Zaid Aldeen Mohammad Kiki | kikizaid2@gmail.com |

---

## 13. Repository Structure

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
│   ├── 02-customer-discovery/
│   │   ├── README.md
│   │   ├── value-proposition.md
│   │   └── interview-guide.md
│   ├── 03-mvp-test-plan/
│   │   └── README.md
│   ├── 04-riskiest-assumption/
│   │   ├── README.md
│   │   ├── Session_4_Riskiest_Assumption_and_MVP.pdf
│   │   └── assumption-map.md
│   ├── 05-AI Foundations for Climate Founders/
│   │   ├── certificates_AhmadDeeb.pdf
│   │   └── Session_5_AI_Foundations.pdf
│   ├── 06-impact-claims-and-measurement/
│   │   ├── README.md
│   │   └── Prove Your Impact.pptx
│   ├── 07-business-model/
│   │   ├── README.md
│   │   ├── Business Models for Entrepreneurs-HP.pptx
│   │   ├── Climate_Business_Case_HP.pptx
│   │   └── PQ_27NOV_UNDP_CFT.pdf
│   ├── 08-pricing-and-cash-plan/
│   │   └── README.md
│   ├── 09-milestone-and-funding/
│   ├── 10-market-entry-screening/
│   ├── 11-ip-and-risk/
│   └── 12-pitch-rehearsal/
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
│   └── esp32-node/
│       ├── src/
│       ├── include/
│       ├── lib/
│       ├── platformio.ini
│       └── README.md
├── server/
│   ├── app/
│   │   ├── __init__.py
│   │   ├── models.py
│   │   ├── routes.py
│   │   └── services/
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
|---|---|
| `firmware/` | ESP32 node firmware — sensor reading, on-device YOLO inference, ESP-MESH networking, power management |
| `server/` | Backend API — ingests node data via gateway, stores readings and detections, serves the dashboard and mobile app |
| `mobile/` | Field-facing app — real-time alerts, sensor readings, detection logs |

---

## 14. Progress Log

| Date | Update |
|---|---|
| 04-Nov-2026 | Selected for the programme; received Participant Guide |
| 04-Nov-2026 | Chose climate problem, customer segment and geography |
| 04-Nov-2026 | Prepared 60-second introduction (Qatra — irrigation focus) |
| 11-Nov-2026 | ✅ **Session 2 complete.** Wildfire late-detection defined as the climate problem; primary customer named (forest protection agencies — Ministry of Emergency and Disaster Management, GORS/FIRMO, civil defence); category **Climate data and early warning**; first test a two-node smoke test at ~400 m NLOS. Produced `value-proposition.md` and `interview-guide.md`. |
| 11-Nov-2026 | **Value proposition narrowed to v1** — one lead problem (wildfire early detection), one named primary customer; multi-use retained as expansion. |
| 13-Nov-2026 | ✅ **Session 3 complete.** Trainers: Dr Amani Mohamed Ali and Prof. Afonso Zinga. One-page RAT plan; A1 (ESP32-CAM + YOLO smoke detection ≥ 80% recall / ≤ 20% false positives at 50–100 m daylight) as riskiest assumption; Proceed/Revise/Stop thresholds; 3-week, $250, 30-trial caps. |
| 18-Nov-2026 | ✅ **Session 4 complete.** Trainer: Prof. Afonso Zinga. Ranked assumptions with harmonised labels — **A1 Technical (25), A2 Mesh relay (20), A3 Dispatcher (20), A4 Viability (16)**; predefined 30-trial mix with fog/dust/haze negatives; precedence rule for mixed results; three-timestamp scheme (T_event, T_detect, T_deliver, T_decide). Produced `sessions/04-riskiest-assumption/README.md` and `assumption-map.md`. |
| 20-Nov-2026 | ✅ **Session 5 complete.** Lead Trainer: Mohammed Abdelaziz. Completed *AI for Business Professionals* (HP LIFE) and *AI Fundamentals: Core Concepts & Principles* (HP AI Foundry / edX) with certificates prepared. |
| 25-Nov-2026 | ✅ **Session 6 complete.** Trainer: Dr Amani Mohamed Ali. Two impact indicators (Detection-to-Alert Time in minutes; Hectares Burned per Event); three-timestamp trial log (T_obs → T_detect → T_receipt); matched baseline endpoints; ranger estimates separated from timestamped records; climate claim labelled **Expected**. Produced `sessions/06-impact-claims-and-measurement/README.md`. |
| 27-Nov-2026 | ✅ **Session 7 complete.** Trainers: Dr Amani Mohamed Ali (Business model and customer value), guest speaker **Paula Quintas** (*What we plan, what we do, and how we adapt along the way: climate innovation cases from Brazil*). Completed HP LIFE *Business Models for Entrepreneurs*. Produced the **Business Model Canvas** (9 blocks, filled in the HP LIFE order 1→9), a **positioning sentence**, and **three circled riskiest assumptions** (A1 Technical, A3 Demand, A4 Viability). |
| 28-Nov-2026 | **README v1.7** — Session 7 marked complete, Canvas and positioning sentence added, tracker/repository structure updated, version number and date added. |
| 02-Dec-2026 | ✅ **Session 8 complete.** Guest speakers: **Naim Keruwala** (Regional Director, South & West Asia, C40 Cities) & **Hossam Emam** (*Urban Climate Resilience and Energy Pilots*). Grounded hardware pricing in local Syrian BOM costs (**$40 Edge COGS / $50 price**, **$28 Backbone COGS / $35 price**; 20% gross margin), split CapEx ($450 Starter Pilot Kit; $4,800 25-node cluster at 33.3% contribution margin) from recurring OpEx ($900/yr MaaS at 40% gross margin; 34.4% blended Year-1 margin; 3.8:1 3-year LTV:CAC), and built a lean Grant/Pilot-Led 12-month cash plan ($1,500 opening, $32,700 inflows, $25,250 outflows, $11,650 closing). Produced `sessions/08-pricing-and-cash-plan/README.md`. |
| 03-Dec-2026 | **README v1.8** — Session 8 marked complete, local Syrian node pricing aligned across sections, Section 6 (Pricing, Unit Economics & 12-Month Cash Plan) added, and Session Tracker, Repository Structure, Progress Log, and Change Log updated. |

---

## 15. Change Log

| Version | Date | Change |
|---|---|---|
| 1.0–1.5 | Nov 2026 | Initial repository, venture pivot, Sessions 1–6 outputs |
| 1.6 | 25-Nov-2026 | Session 6 v1.1: three timestamps, matched baseline endpoints, separate estimates |
| 1.7 | 28-Nov-2026 | Session 7 complete: Business Model Canvas section, positioning sentence, three circled assumptions, Session 7 tracker row, repository folders for session 07, progress log entry, version number and change log |
| 1.8 | 02-Dec-2026 | Session 8 complete: aligned local Syrian hardware COGS/prices ($40/$50 Edge, $28/$35 Backbone), added Section 6 (Pricing, Unit Economics, Profit Margins & 12-Month Cash Plan summary), marked Session 8 ✅ Done in tracker, updated repository structure and progress log |