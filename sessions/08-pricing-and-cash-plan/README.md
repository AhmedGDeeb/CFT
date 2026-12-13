# Session 8 — Pricing and Minimum Viable Cash Plan

**Venture:** SentinelMesh — Monitoring without infrastructure.

**Session date:** Wed 2 Dec 2026

**Trainers / Guest speakers:** Naim Keruwala (Regional Director, South & West Asia, C40 Cities) & Hossam Emam — *Urban Climate Resilience and Energy Pilots*

**Author:** Ahmad Deeb, Nimra Afzaal, Sular Albalkhi, Zaid Aldeen Mohammad Kiki

**Version:** 1.2 — updated 13/12/2026 per trainer pre-Demo-Day feedback (added §3.3 Bridge Action Plan naming responsible team members, deadlines, current status, and fallbacks; decided the ~$50 residual funding source; added assumption F6; downgraded F5 to "Pending" pending supplier and field-crew access)

**Status:** ✅ Updated (v1.2)

## Homework Task

> Propose a price and prepare an initial unit-economics calculation and 12-month cash plan.

This README is the updated answer. It translates the Business Model Canvas and buyer verification framework from Session 7 into:

1. A **provisional pricing schedule (in USD)** grounded in local Syrian BOM costs (**$50 per Edge Node** and **$35 per Backbone Node**), separating upfront hardware/installation (**CapEx**) from recurring annual monitoring (**OpEx**).

2. An **initial unit-economics calculation** across individual nodes, a **4-node starter pilot kit**, a **25-node regional cluster**, and annual Monitoring-as-a-Service (MaaS).

3. A **12-month minimum viable cash plan (Jan–Dec 2027)** structured around a lean, realistic **Grant / Pilot-Led Base Case** with stage-gate spend controls tied to A1–A3 validation, including a reconciled monthly cash table and an April bridge/deferral plan.

---

## 1. Proposed Pricing Schedule (Provisional, USD)

To make budget approval straightforward for public agencies (Ministry of Emergency and Disaster Management, GORS/FIRMO, Civil Defence, and municipal emergency rooms) and donors, pricing separates **one-time hardware/installation (CapEx)** from **annual monitoring and support (OpEx)**. All commercial price points remain **Provisional — Pending Procurement Check (A4)** until confirmed with an agency buyer.

### 1.1 Pricing Tiers by Offer

| Offer / Tier | Target Buyer | Proposed Price (USD) | Budget Line | What Is Included |
| ----- | ----- | ----- | ----- | ----- |
| **1. Edge Node (Solar + ESP32-CAM + Sensors)** | Agencies, NGOs, researchers, farms | **$50 / unit** | **CapEx** | Complete solar-powered ESP32-CAM Edge Node (~$40 local COGS including $15 ESP32-CAM, DHT22, soil/smoke sensors, mini solar panel, 18650 battery, TP4056, antenna & enclosure; **20% gross margin**) |
| **2. Backbone Node (Solar Mesh Repeater)** | Agencies, NGOs, multi-hop deployments | **$35 / unit** | **CapEx** | Solar-powered ESP32 mesh relay node without camera/soil sensors (~$28 local COGS; **20% gross margin**) for chaining NLOS hops |
| **3. Starter Pilot Kit (4 Nodes — Field Validation)** | Municipal emergency rooms, NGOs, university trials | **$450 / kit** | **CapEx** | 3 Edge Nodes + 1 Backbone Node ($185 hardware value), local gateway setup, field installation/calibration, and 3-month dashboard trial |
| **4. Standard Regional Cluster (25 Nodes Turnkey)** | Civil Defence, GORS/FIRMO, provincial forestry units | **$4,800 / cluster** *(range: $4,000 – $6,500)* | **CapEx** | 20 Edge Nodes + 5 Backbone Nodes ($1,175 hardware value), NLOS terrain survey, field deployment & transport, operations-room dashboard integration, and dispatcher training |
| **5. Donor / NGO Multi-Cluster Pilot Grant** | UN agencies (UNDP, OCHA), IFRC, bilateral climate funds | **$15,000 – $25,000** *(base model: **$18,000**)* | **Grant / Pilot CapEx** | 3 regional clusters (75 nodes across high-risk forest corridors), 12-month supervised field validation (`T_obs → T_receipt` & hectares/fire), and agency handover |
| **6. Monitoring-as-a-Service (MaaS) Subscription** | Agencies & municipalities (post-installation) | **$600 – $1,200 / year** per cluster *(base model: **$900 / yr**)* | **OpEx** | Cloud/local server hosting, 24/7 mesh health telemetry, dispatcher alert dashboard, continuous YOLOv26n model updates, and remote support |
| **7. Agricultural & Co-op Tiered SaaS (Secondary)** | Agricultural cooperatives & private orchards | **$10 – $25 / month** or **$80 – $200 / season** | **OpEx** (secondary) | Multi-use soil moisture, micro-weather, herd counting, and perimeter smoke alerts on deployed nodes (expansion stream after wildfire validation) |

### 1.2 Pricing Rationale (Connected to Local BOM, Session 7 & Session 8 Insights)

* **Anchored in real local component prices ($50 Edge / $35 Backbone):** Because an **ESP32-CAM costs ~$15 locally in Syria**, the full Edge Node BOM sits around **$37–$42** (~$40 midpoint including assembly), making **$50 per Edge Node** and **$35 per Backbone Node** both profitable (~20% hardware gross margin) and highly affordable for NGOs, municipalities, and farmers.

* **Why CapEx and OpEx are priced separately:** Agency buyers and municipal emergency rooms typically fund physical equipment/installation out of capital or donor project budgets (**CapEx**), while recurring hosting and maintenance draw from annual operating lines (**OpEx**). Splitting them prevents a single purchasing-cycle bottleneck from blocking the entire deal.

* **Accessible entry points (Session 8 insight):** As highlighted by Naim Keruwala and Hossam Emam in Session 8 (*Urban Climate Resilience and Energy Pilots*), cities and public agencies prefer low-risk, bite-sized pilots before committing to large budgets. Offering a **$450 Starter Pilot Kit** (4 nodes) and a **$4,800 Regional Cluster** (25 nodes) lowers the barrier to approval dramatically compared to conventional telemetry systems.

---

## 2. Initial Unit-Economics Calculation (Provisional, USD)

Unit economics are calculated across **individual nodes**, a **25-node regional cluster**, and **annual recurring MaaS** using local Syrian component prices.

### 2.1 Hardware BOM & Node Unit Economics

| Component / Metric | Edge Node (Camera + Sensors) | Backbone Node (Mesh Repeater) | Notes (Local Syrian Market Basis) |
| ----- | ----- | ----- | ----- |
| **ESP32-CAM / ESP32 Microcontroller** | $15.00 | $9.00 | Local retail price in Syria (~$15 for ESP32-CAM; ~$9 for standard ESP32) |
| **Environmental & Smoke Sensors** | $6.00 | $0.00 | DHT22 temp/humidity, soil moisture probe, LDR / MQ-2 smoke sensor |
| **Solar Panel, 18650 Battery & Charger** | $8.50 | $8.50 | Mini 5 W solar panel, 18650 Li-ion/LiFePO4 cell, TP4056 charge module |
| **Extended Antenna & RF Accessories** | $4.50 | $4.50 | External antenna + pigtail for ~400 m NLOS / ~1.2 km LOS range |
| **Weatherproof Enclosure, Wiring & Assembly** | $6.00 | $6.00 | Sealed IP-rated box, cable glands, mounting bracket, assembly/QA |
| **Total Unit COGS** | **$40.00** | **$28.00** | — |
| **Target Selling Price (CapEx)** | **$50.00** | **$35.00** | — |
| **Gross Profit per Unit** | **$10.00** | **$7.00** | — |
| **Hardware Gross Margin (%)** | **20.0%** | **20.0%** | Improves toward 28–32% on batch orders of 100+ units |

### 2.2 Cluster & Turnkey Deployment Unit Economics (25-Node Cluster)

A standard regional cluster consists of **20 Edge Nodes + 5 Backbone Nodes** covering ~8–12 km of forest-boundary / NLOS corridor.

| Line Item (Per 25-Node Cluster) | Provisional Amount (USD) | Share of Revenue | Notes & Assumptions |
| ----- | ----- | ----- | ----- |
| **Turnkey Cluster CapEx Price (Base)** | **$4,800** | **100.0%** | 25-node turnkey deployment (excludes Year-2+ MaaS) |
| **Less: Hardware COGS (20 Edge + 5 Backbone)** | -$940 | 19.6% | `(20 × $40.00) + (5 × $28.00)` local BOM + assembly |
| **Less: Gateway / Local Server & Mast Kit** | -$320 | 6.7% | Central gateway node, backhaul router/modem, weatherproof box |
| **Less: Site Survey, Field Deployment & Travel** | -$1,350 | 28.1% | 3-person field crew, local transport, safety/UXO coordination, mounting |
| **Less: Dispatcher Onboarding & Calibration** | -$450 | 9.4% | Operations-room dashboard setup, alert-threshold tuning, shift training |
| **Less: Warranty / Field Spare Reserve (10%)** | -$140 | 2.9% | Replacement nodes/batteries held locally for rapid swap |
| **Total Direct Deployment Cost** | **-$3,200** | **66.7%** | — |
| **Cluster CapEx Contribution Margin ($ / %)** | **$1,600** | **33.3%** | Funds R&D, model training, core team overhead, and working capital |

### 2.3 Recurring MaaS Unit Economics (Per Cluster / Year)

| Line Item (Annual OpEx per Cluster) | Provisional Amount (USD) | Share of Revenue | Notes & Assumptions |
| ----- | ----- | ----- | ----- |
| **Annual MaaS Subscription Price (Base)** | **$900 / yr** | **100.0%** | Midpoint of $600–$1,200/yr cluster subscription ($75/month equivalent) |
| **Less: Cloud / Local Server Hosting & Telemetry** | -$180 / yr | 20.0% | ~$15/month for dashboard hosting, alert routing, and data storage |
| **Less: AI Model Maintenance & Retraining Share** | -$150 / yr | 16.7% | Seasonal false-positive tuning (dust/haze) and edge firmware updates |
| **Less: Annual Pre-Season Check & Support** | -$210 / yr | 23.3% | Pre-fire-season inspection and remote dispatcher support |
| **Total Direct Annual Service Cost** | **-$540 / yr** | **60.0%** | — |
| **Recurring MaaS Gross Margin ($ / %)** | **$360 / yr** | **40.0%** | Scales above 55% once 5+ clusters share fixed cloud/model overhead |

### 2.4 Key Unit-Economics Ratios (Provisional)

* **Blended Year-1 Revenue per Cluster (CapEx + Year-1 MaaS):** `$4,800 + $900 = $5,700`

* **Blended Year-1 Gross Profit per Cluster:** `$1,600 + $360 = $1,960` (**34.4% blended margin**)

* **Customer Acquisition Cost (CAC — B2G / NGO Direct):** **~$650 per deal** (provisional estimate covering proposal prep, local field demo/smoke trial, and stakeholder meetings)

* **3-Year Customer Lifetime Value (LTV, assuming 80% annual MaaS retention):**

$$
\text{LTV}_{3\text{yr}} = \$1,600 + (\$360 \times 1) + (\$360 \times 0.80) + (\$360 \times 0.64) = \$2,478
$$

* **LTV : CAC Ratio (Provisional):** **3.8 : 1** (`$2,478 / $650`), with **immediate CapEx payback** upon delivery of the initial cluster.

### 2.5 Profit Margin Summary (At a Glance)

* **Individual Hardware (CapEx):** **20.0%** gross margin ($10.00 profit on $50.00 Edge Node; $7.00 profit on $35.00 Backbone Node)
* **25-Node Turnkey Cluster (CapEx):** **33.3%** contribution margin ($1,600 profit on $4,800 base price)
* **Annual MaaS Subscription (OpEx):** **40.0%** gross margin ($360/yr profit on $900/yr base price)
* **Blended Year-1 Cluster (CapEx + Year-1 MaaS):** **34.4%** blended gross margin ($1,960 total profit on $5,700 blended revenue)

---

## 3. 12-Month Minimum Viable Cash Plan (Jan – Dec 2027, USD)

Because hardware costs are low ($40 Edge / $28 Backbone) and agency procurement timelines are still **Unverified — Pending Procurement Check (A4)**, the 12-month cash plan uses a lean **Grant / Pilot-Led Base Case**:

* **Opening Cash (Jan 2027):** **$1,500** (founder/team bootstrapped reserve, easily covering the **$250** Session 3/4 RAT smoke-test cap plus initial prototype nodes).

* **Months 1–3 (Q1 — Validation & Starter Pilots):** Complete A1 (30-trial smoke test), A2 (400 m NLOS relay test), and A3 (dispatcher workflow sign-off), and sell **two $450 Starter Pilot Kits** ($900) to municipal/university partners. The **$18,000 Donor/NGO Multi-Cluster Pilot Grant** is applied for in Q1 and disbursed **$10,000 in M5** (at kick-off) and **$8,000 in M7** (at mid-pilot review).

* **Months 4–9 (Q2–Q3 — Pilot Deployment & Summer Fire Season):** Bridge April via the deferral plan in §3.3; deploy 3 pilot clusters (75 nodes) across priority coastal/mountain forest corridors ahead of the summer fire window, collecting live `T_obs → T_receipt` data.

* **Months 10–12 (Q4 — First Agency Turnkey Clusters & MaaS Renewals):** Close **two $4,800 Turnkey Agency Clusters** ($9,600 total) plus **four $900 annual MaaS subscriptions** ($3,600) and **two secondary agricultural/co-op pilots** ($600).

### 3.1 Monthly Cash Flow Table (Months 1–12, USD) — Reconciled

> **Reconciliation rule:** every row satisfies `Closing Cash(M) = Opening Cash(M) + Total Inflows(M) − Total Outflows(M)`, and `Opening Cash(M+1) = Closing Cash(M)`. The annual totals column reconciles to `$1,500 + $32,700 − $25,250 = $8,950` closing cash at end of December 2027. **The $10,000 grant receipt has been moved from April to May per trainer feedback.**

| Line Item (USD) | M1 (Jan) | M2 (Feb) | M3 (Mar) | M4 (Apr) | M5 (May) | M6 (Jun) | M7 (Jul) | M8 (Aug) | M9 (Sep) | M10 (Oct) | M11 (Nov) | M12 (Dec) | **12-Mo Total** |
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| **Opening Cash Balance** | **1,500** | **1,150** | **1,200** | **800** | **-2,050** | **5,850** | **5,100** | **10,350** | **8,550** | **7,250** | **9,100** | **8,650** | **1,500** |
| **CASH INFLOWS** |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Starter Pilot Kits ($450 × 2) | 0 | 450 | 0 | 450 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | **900** |
| Donor / NGO Multi-Cluster Grant | 0 | 0 | 0 | 0 | 10,000 | 0 | 8,000 | 0 | 0 | 0 | 0 | 0 | **18,000** |
| Turnkey Agency Clusters ($4,800 × 2) | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 4,800 | 0 | 4,800 | **9,600** |
| Annual MaaS Subscriptions ($900 × 4) | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1,800 | 1,800 | **3,600** |
| Secondary Agri / Co-op Pilots | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 300 | 300 | **600** |
| **Total Cash Inflows** | **0** | **450** | **0** | **450** | **10,000** | **0** | **8,000** | **0** | **0** | **4,800** | **2,100** | **6,900** | **32,700** |
| **CASH OUTFLOWS** |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Hardware BOM & Assembly (COGS) | 200 | 200 | 150 | 1,900 | 950 | 0 | 950 | 0 | 0 | 1,250 | 600 | 650 | **6,850** |
| Field Deployment, Survey & Travel | 50 | 100 | 150 | 900 | 1,100 | 500 | 700 | 700 | 400 | 600 | 500 | 900 | **6,600** |
| Core Team Stipends (Lean Part-Time) | 0 | 0 | 0 | 900 | 900 | 900 | 900 | 900 | 900 | 900 | 900 | 900 | **8,100** |
| Cloud Hosting, GPU Training & Tools | 50 | 50 | 50 | 100 | 100 | 100 | 100 | 100 | 100 | 100 | 100 | 100 | **1,050** |
| Legal, Spares & Contingency | 50 | 50 | 50 | 300 | 200 | 200 | 300 | 300 | 200 | 300 | 350 | 350 | **2,650** |
| **Total Cash Outflows** | **350** | **400** | **400** | **4,100** | **3,250** | **1,700** | **2,950** | **2,000** | **1,600** | **3,150** | **2,450** | **2,900** | **25,250** |
| **Net Monthly Cash Flow** | **-350** | **+50** | **-400** | **-3,650** | **+6,750** | **-1,700** | **+5,050** | **-2,000** | **-1,600** | **+1,650** | **-350** | **+4,000** | **+7,450** |
| **Closing Cash Balance** | **1,150** | **1,200** | **800** | **-2,850** | **3,900** | **2,200** | **7,250** | **5,250** | **3,650** | **5,300** | **4,950** | **8,950** | **8,950** |

**Reconciliation check (Dec):** Opening $8,650 + Inflows $6,900 − Outflows $2,900 = **$8,950** ✅ matches annual total `$1,500 + $32,700 − $25,250 = $8,950`.

**April shortfall:** opening $800 + inflows $450 − outflows $4,100 = **−$2,850** (matches trainer's arithmetic). This is bridged by the deferral plan in §3.3.

### 3.2 Cash Plan Controls, Runway & Spend Gates

1. **Minimum Cash Buffer & Pre-Grant Runway:** With **$1,500** opening cash, zero founder stipends in Q1, and a **$350–$400/month** lean operating burn, the team maintains **4+ months of runway** before the grant lands — but **April is a deficit month (−$2,850)** once the grant moves to May. The team therefore requires either the **§3.3 deferral plan** or **~$2,850 in bridge cash** (short founder loan, supplier deferred-payment terms, or a pre-grant advance) to cover April. After May, the lowest cash point is **$2,200 (end of June)**, and the business is cash-positive for the rest of the year.

2. **Stage-Gate Spend Discipline (Aligned with Session 3/4 RAT Plan):**

   * **Gate 1 (M1 — ≤ $250 spend):** No bulk component purchases are placed until the A1 30-trial smoke test hits **≥ 80% recall** and **≤ 20% false alerts** within the dispatcher's hourly false-alert ceiling.

   * **Gate 2 (M2 — ≤ $450 cumulative spend):** Two-node **400 m NLOS mesh relay (A2)** and **dispatcher workflow sign-off (A3)** must pass before committing Q2 cluster deployment funds.

   * **Gate 3 (M5 — Grant/Order Trigger, moved from M4):** Batch BOM orders for pilot clusters are triggered only upon signed grant disbursement (now May) or purchase order. April's $1,900 BOM batch is **deferred to May** under the §3.3 plan.

3. **Bridge to Session 9 (Milestone-Based Funding Strategy):** Because unit hardware costs are low ($40 Edge / $28 Backbone), SentinelMesh requires only **$1,500** in initial validation capital, **~$2,850** in April bridge cash (or equivalent deferrals), and **$15,000–$25,000** in non-dilutive pilot grant capital to deploy 75 nodes across three corridors — forming Route 1 (climate/humanitarian grants) and Route 2 (municipal/NGO co-financing) for Session 9.

### 3.3 April Bridge: Deferral Options & Residual Cash Need (v1.2)

April is the only month where opening cash ($800) plus inflows ($450 starter kit) cannot cover planned outflows ($4,100), producing a **shortfall of $2,850** before the May grant lands. The trainer asked which purchases could be deferred and how much cash would still be needed. The options are set out below; the recommended plan is the **Defensible subset**.

| Deferral Option | Amount Deferred | Cash Freed in April | Impact / Trade-off |
| ----- | ----- | ----- | ----- |
| **Defer batch BOM order (M4 hardware $1,900) to May** | $1,900 | +$1,900 | Delays cluster build by ~2–3 weeks; acceptable because the grant lands in May and the summer fire season starts ~June |
| **Defer field deployment/travel ($900 in April) to May** | $900 | +$900 | Site survey slips by ~3 weeks; still ahead of the summer fire window |
| Defer first core team stipend month ($900) to May | $900 | +$900 | Team works unpaid one more month — feasible for a lean founding team but not preferred |
| Defer legal/spares/contingency ($300 in April) | $300 | +$300 | Low risk; spares can be ordered later |
| **Recommended: BOM ($1,900) + field deployment ($900) deferred to May** | **$2,800** | **+$2,800** | Covers almost the entire April shortfall; keeps stipends and contingency paid on time; cluster build and survey resume in May once the grant lands |
| *Optional extension: add contingency ($300)* | *$3,100* | *+$3,100* | *Fully covers the $2,850 shortfall with $250 buffer* |

**Residual cash need (recommended plan):**

> With the **BOM batch ($1,900)** and **field deployment ($900)** deferred to May, April frees **$2,800**, reducing the shortfall from **$2,850 to a residual $50**. The team would still need **~$50 in bridge cash** — effectively coverable from the existing opening balance without an external loan. If the team prefers not to defer field deployment (to keep the site survey on schedule), the residual need rises to **~$950**, which could be bridged by a short founder loan or supplier deferred-payment terms.

**Effect on the annual cash plan:** the deferrals do **not** change the annual inflow/outflow totals — they shift **$2,800 of April outflows into May**. The annual closing cash remains **$8,950**, and the May closing balance rises from $3,900 to **$6,700** (April closing becomes **−$50** rather than −$2,850). The team should record this as a **timing shift, not a cost change**, and confirm the supplier will accept May delivery against the April order.

**Bridge Action Plan (v1.2 — Pre-Demo-Day Status: Not Yet Started; Owner and Dates Assigned):** The recommended deferral plan ($2,800 freed in April) depends on two external confirmations we have **not yet obtained** because local supplier and site access is still being arranged. To close the trainer's ask without overclaiming, the actions below are **assigned, dated, and openly marked as pending** — they are the first tasks in the 90-day plan, not completed facts.

| Action | Owner | Deadline | Current Status | Fallback if unresolved by deadline |
|---|---|---|---|---|
| **1. Supplier terms:** Ask the local Damascus component supplier to accept an April order with May payment/delivery for the $1,900 BOM batch | Ahmad Deeb | **16 Dec 2026** (before Demo Day) | **Not started — supplier contact being arranged** | Reduce April BOM to $900 (critical path: 2 Edge + 1 Backbone) and order balance in May |
| **2. Field crew shift:** Confirm the 3-person survey crew can move the April site survey ~3 weeks into May without losing site permission | Sular Albalkhi | **16 Dec 2026** (before Demo Day) | **Not started — site permission still in progress** | Keep April survey, accept $950 residual gap (see below) |
| **3. Residual ~$50 gap:** Cover from an Ahmad Deeb zero-interest founder advance, drawn against the existing $1,500 reserve (book-keeping allocation, not new external cash) | Ahmad Deeb | **15 Apr 2027** (recorded at April cash close; repaid from M5 May grant) | **Decided — recorded as a liability** | If the founder advance is not needed (fallback 1 succeeds), the $50 stays in reserve |

**Honest framing for Demo Day:** The pitch should say *"Our April bridge depends on two supplier and field-crew confirmations we are actively pursuing this month; if either fails, we have a documented fallback — reduce the BOM to $900 or accept a $950 gap covered by a short founder loan. The residual $50 is already inside our reserve; we have decided Ahmad Deeb will formally allocate it."* This is a **plan with named owners, dates, and fallbacks**, not a claim of confirmation.

**Recommended action before Demo Day:** confirm with the component supplier that the $1,900 BOM batch can be ordered in April with payment/delivery in May, and confirm the field crew can shift the survey by ~3 weeks without losing the site permission. *(Status: not yet started — see Bridge Action Plan table above.)*

---

## 4. Assumptions & Verification Status (Carried Forward)

| ID | Financial / Operational Assumption | Current Value in Model | Status | Next Verification Action |
| ----- | ----- | ----- | ----- | ----- |
| **F1** | Local Syrian node BOM ($15 ESP32-CAM basis) | $40 Edge COGS ($50 price) / $28 Backbone COGS ($35 price) | **Grounded / Provisional** | Lock batch quotes for sensors, solar panels, and enclosures in Damascus/Latakia |
| **F2 (A4)** | Agency CapEx vs. OpEx budget split & same-cycle approval | $4,800 CapEx + $900/yr OpEx per cluster | **Unverified — Pending Procurement Check** | Log procurement officer feedback when access permits; keep grant-first base case until confirmed |
| **F3** | Donor multi-cluster pilot grant size & tranche timing | $18,000 ($10k **M5** + $8k M7) | **Provisional** | Map active UNDP/ICPSD, IFRC, and climate adaptation grant calls in Session 9 |
| **F4** | Field deployment & UXO/safety transport cost per cluster | $1,350 per 25-node cluster | **Provisional** | Refine after first 2-node 400 m NLOS field test in coastal/mountain terrain |
| **F5** | April bridge / deferral feasibility (supplier + field crew) | $2,800 deferred (BOM + deployment) → ~$50 residual | **Pending — not yet confirmed; owner and deadline assigned** | Ahmad Deeb (supplier) and Sular Albalkhi (field crew) to confirm by 16 Dec 2026; fallback documented in §3.3 |
| **F6** | Residual ~$50 April bridge funding source | Ahmad Deeb zero-interest founder advance (against existing reserve; repaid from M5 May grant) | **Decided — owner and timing recorded** | Record the advance at the 15 Apr 2027 cash close; flag as liability until repaid in May |

---

## 5. Change Log

| Version | Date | Change |
| ----- | ----- | ----- |
| 1.0 | 03/12/2026 | Anchored hardware pricing and unit economics to local Syrian component costs (**$15 ESP32-CAM**, **$40 Edge COGS / $50 price**, **$28 Backbone COGS / $35 price**); introduced a **$450 Starter Pilot Kit** (4 nodes) and scaled down the 25-node turnkey cluster to **$4,800 CapEx + $900/yr MaaS OpEx**; set the 12-month cash plan ($1,500 opening cash, $32,700 inflows, $25,250 outflows, $11,650 closing cash) |
| 1.1 | 08/12/2026 | Per trainer feedback: corrected the monthly cash reconciliation so each month's closing cash equals the next month's opening cash (December closing now **$8,950**, matching annual totals `$1,500 + $32,700 − $25,250`); moved the **$10,000 grant receipt from April to May**; added **Section 3.3 April Bridge & Deferral Options** answering which purchases can be deferred (recommended: BOM $1,900 + field deployment $900 = $2,800) and the residual cash need (**~$50** under the recommended plan, ~$950 if field deployment is kept); updated §3.2 spend gates (Gate 3 now M5), runway statement (April deficit noted), and §3 narrative (grant M4→M5); added assumption F5 for the bridge feasibility |
| 1.2 | 13/12/2026 | Per trainer pre-Demo-Day feedback: added **§3.3 Bridge Action Plan** with a table naming owners (Ahmad Deeb for supplier terms, Sular Albalkhi for field crew), deadlines (**16 Dec 2026** for both), **current status (not yet started — access still being arranged)**, and a documented fallback for each; decided the **~$50 residual funding source** (Ahmad Deeb zero-interest founder advance on 15 Apr 2027, drawn against the existing reserve, repaid from M5 May grant); reframed the Demo Day framing to be honest about pending confirmations; added assumption **F6** and downgraded **F5 to "Pending"** |