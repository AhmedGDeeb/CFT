# Project Document: SentinelMesh

**Aim:** 8–12 pages for the completed document, including a one-page executive summary and excluding supporting appendices.

**Project participants:**
- Ahmad Deeb
- Nimra Afzaal
- Sular Albalkhi
- Zaid Aldeen Mohammad Kiki

**Version:** 1.1 — updated 08/12/2026 to align with Session 2 v1.4, Session 4 v1.2, Session 6 v1.2, Session 8 v1.1 and Session 9 v1.1 (reconciled the funding request to ≈ $169 within a $250 ceiling, standardised node COGS, corrected the Starter Pilot Kit composition, named YOLOv26n, replaced the "hours" baseline with the reconstructed/logged incident baselines, added the dispatcher decision-change threshold and false-alert ceiling, added the ranger-estimates separation and 12,000 ha verification caveat, reconciled the financial summary to the Session 8 cash plan, and added the micro-grant timing note)

**Last Updated:** 08/12/2026

---

### Contact for external readers
- **Contact name:** Ahmad Deeb
- **Contact email:** ahmaddeebdev@gmail.com

---

## Executive Summary

SentinelMesh is an early-stage climate tech venture based in Syria, currently at the prototype and testing stage. We address the critical problem of wildfire late-detection in remote forests where cellular coverage and grid power are absent—a gap that contributed to the loss of 12,000 hectares of natural forest in 2025 alone (national context figure; source and definition to be verified per the Session 2 v1.1 note). Our solution is a decentralized, solar-powered IoT mesh network using low-cost ESP32 microcontrollers and on-device YOLOv26n AI to detect smoke and fire without relying on damaged infrastructure. We earn income through a dual model: selling hardware kits (Edge and Backbone nodes) as CapEx and charging an annual software licensing fee for the dashboard (OpEx), targeting an initial base of international donors and the Syrian Ministry of Emergency and Disaster Management. Our strongest evidence of demand is the November 2025 UNDP Syria tender for an integrated wildfire early detection system, alongside explicit statements from the Ministry about lacking infrastructure; our climate benefit is the direct prevention of CO₂ emissions from avoided forest loss. We are seeking **≈ $169 in itemized cash funding (within a $250 spending ceiling)** to fund our critical A1 field test (validating smoke detection accuracy at 50–100 m) by January 2027, which will provide the technical proof needed to unlock larger institutional pilot funding. The January test is funded from the team's **$1,500 reserve**; the micro-grant application is treated as **post-January capital** for the February–March scale-up (Session 9 v1.1).

---

## Climate Problem and Customer Need

In Syria—our first geography—wildfires are increasingly frequent and devastating, with the country losing 12,000 hectares of natural forest in 2025 alone (Global Forest Watch; **national context figure — source and definition to be verified before use as evidence of preventable loss**, per the Session 2 v1.1 note) and recording 2,367 fire incidents in just Q1 2026 (SANA). The people most affected are the Syrian Ministry of Emergency and Disaster Management, GORS/FIRMO forest monitors, and civil defence units, who face extreme physical risk from difficult terrain, smoke, and unexploded ordnance, while local communities suffer the loss of biodiversity, livelihoods, and carbon sinks (≈2.0 Mt CO₂ released in 2025). Today, these agencies cope by relying on manual patrols and citizen phone reports, but this remains unresolved because remote forest areas lack the cellular coverage and grid electricity needed for modern monitoring systems—a fact the Minister of Local Administration and Environment publicly acknowledged in 2025, noting that only 20% of planned early-detection sensors have been installed due to war-damaged infrastructure. The need is urgent now because Syria is actively procuring solutions (e.g., the UNDP Syria early detection tender in November 2025) and entering regional wildfire preparedness workshops, meaning the window to provide a low-infrastructure solution before the next fire season is closing.

The **named alert recipient** is the **duty dispatcher in the Civil Defence forest-fire operations room** — the officer on shift who receives an incoming fire report, decides whether it is actionable, and assigns a response unit (Session 2 v1.4). The pilot's latency and false-alert targets are set against *their* decision, not against a generic "user".

---

## Solution and Current Stage

SentinelMesh is a decentralized, solar-powered IoT mesh network that detects wildfires without relying on cellular or grid infrastructure. In practice, our Edge Nodes (equipped with ESP32-CAMs, environmental sensors, and solar panels) continuously monitor remote forests, running a lightweight **YOLOv26n** AI model on-device to detect smoke and fire in real time; if detected, they relay an alert node-to-node through a self-healing Backbone mesh network to a Gateway, which sends GPS coordinates and a snapshot to a web dashboard used by forest rangers and civil defence dispatchers. For the user, this means receiving visual confirmation and location data within minutes instead of the current 15–120 minutes (single reconstructed incident) or 53 minutes (logged comparable incident) it takes a human report to reach the operations room (Session 2 v1.3/v1.4); for the institutional buyer (the Ministry of Emergency and Disaster Management), it delivers a cost-effective, independent early-warning system that operates where their current infrastructure cannot. Currently, we have completed the detailed system design, cost modeling (**$40 Edge COGS / $28 Backbone COGS**, Session 8 v1.1), and a working firmware architecture, and we are preparing to build a functional two-node prototype. What remains planned is the physical assembly, the fine-tuning of the YOLOv26n model on local forest imagery, and the field pilot. Our main technical dependency is validating the model's accuracy in real-world daylight conditions at 50–100 m, while the primary barrier to adoption is proving to government stakeholders that an automated AI alert is trustworthy enough to dispatch teams without manual verification.

---

## Market and Competition

Our first customer segment is Syrian forest protection agencies, specifically the Ministry of Emergency and Disaster Management and GORS/FIRMO. The launch market is the coastal and mountain forest regions of Syria (e.g., Latakia and Tartus). The decision-maker is the Minister of Emergency and Disaster Management or GORS leadership, while the budget holder is initially international donor agencies (UNDP, FAO) funding Syrian climate resilience and, eventually, the Ministry's procurement budget. This is a practical starting point because these agencies already have the mandate, the urgency (driven by the 2025 fires), and active procurement signals (UNDP tender, Nov 2025). We estimate our realistic serviceable market at **$150,000–$250,000 annually in the first 2–3 years (provisional estimate)**, based on an assumption of 5–10 institutional buyers (Ministry branches, NGOs, research institutes) purchasing an average of $15,000–$25,000 in hardware and software per year (Session 7 v1.2 §1.1b). We face competition from satellite systems (e.g., VIIRS, MODIS), which offer wide coverage but are too slow and coarse; commercial IoT networks (e.g., Libelium), which require cellular/grid infrastructure; and manual patrols, which are dangerous and slow. Notably, the Japanese government recently tested a similar system in Syria after the 2025 fires, but that system is limited strictly to smoke detection. Our advantage is that SentinelMesh uses a mesh network that operates completely off-grid and our platform can be developed beyond fire detection to include wildlife tracking, herd counting, and soil monitoring on the same hardware—making our system a more scalable, multi-purpose investment for donors. However, alternatives are stronger in one key area: satellite systems already have national coverage and require zero ground hardware, meaning we must position ourselves as a complementary, high-resolution layer rather than a complete replacement.

---

## Traction and Validation

To date, we have no signed contracts, paid revenue, or deployed pilots; our traction consists of documented demand signals and a deliberate, customer-driven venture pivot. In **November 2026**, we conducted discovery interviews and desk research that led us to pivot from our earlier irrigation concept (Qatra) to wildfire detection, because the evidence for institutional demand was far stronger. This includes the UNDP Syria tender in November 2025 for an integrated early-warning system, Ministry statements acknowledging only 20% of planned sensor installations are complete, and the Japanese government's post-2025-fire pilot of a smoke detection system in Syria—all of which confirm that buyers are actively searching for this solution. What we learned and changed: our interviews revealed that agencies distrust unverified alerts, so we shifted our MVP design to include visual thumbnails alongside sensor data and moved our A1 "act-on-alert" assumption (A3) into our riskiest assumption ranking. What still needs to be tested: our customer interviews have been limited (3–5 scheduled, **none yet formally logged in our evidence log as of 8 Dec 2026**), and we have not yet validated whether rangers would respond to an automated alert without independent confirmation. Our immediate next step is to complete the A1 smoke detection field test (target: ≥80% recall, ≤20% false positives) and log 2–3 structured interviews with Ministry/GORS officials to convert these expressions of interest into documented letters of intent.

---

## Business Model and Go-to-Market

SentinelMesh operates a hybrid CapEx + OpEx model. Initially, international donors and NGOs (e.g., UNDP, FAO) pay for the pilot hardware kits (CapEx), and long-term, the Syrian Ministry of Emergency and Disaster Management pays for regional deployments. A **Starter Pilot Kit (3 Edge Nodes + 1 Backbone Node)** costs **$450** (Session 8 v1.1), and a **25-node forest cluster (20 Edge + 5 Backbone)** costs approximately **$4,800**. On top of hardware, customers pay a recurring **$900/year** Monitoring-as-a-Service (MaaS) fee for dashboard access, AI updates, and data hosting—billed annually per deployment. To deliver this, our cost of goods sold (COGS) is kept lean: an Edge Node costs us **~$40** to build (sold at $50) and a Backbone Node costs **~$28** (sold at $35), yielding a **20% gross margin on hardware**, while the software carries a **40% gross margin** (blended Year-1 margin of **34.4%**, Session 8 v1.1 §2.5). Our go-to-market strategy is "pilot-led and grant-funded": we will win our first customers by leveraging the UNDP Syria tender and FAO early-warning projects to secure a paid pilot (either directly through procurement or via donor-funded grants). We will use our upcoming A1 field test results and a co-created pilot partnership with GORS/FIRMO—where we deploy a small cluster in a high-risk forest zone and train their rangers directly—to prove operational value. The path to a paying deployment is clear: a successful 3-month pilot that demonstrates reduced detection time will serve as the evidence base to convert donor grant funding into a formal Ministry procurement contract for scale-up across additional forest regions.

---

## Climate Impact and Measurement

SentinelMesh delivers a climate mitigation and adaptation outcome by shortening the time between wildfire ignition and responder action, thereby reducing the hectares of forest burned and the associated CO₂ emissions. Our activity (deploying solar-powered edge AI nodes) triggers an immediate result (detection in under 2 minutes instead of the **15–120 minutes (single reconstructed incident) / 53 minutes (logged comparable incident)** baseline), which leads to a faster dispatch and smaller fire size, ultimately protecting the Cilician fir forest remnants and preventing the release of carbon stored in the soil and biomass. To measure this, we will track two indicators across our pilot location in the coastal mountain forests of Syria (e.g., Latakia/Tartus):

- **Indicator 1 — Detection-to-Alert Time** (minutes): the time from first observable smoke (`T_obs`) to alert receipt at the dispatcher's dashboard (`T_receipt`), compared against the Session 2 v1.3/v1.4 baselines (15–120 min reconstructed / 53 min logged incident). Ranger estimates are reported **separately** from timestamped records and are not pooled into a single baseline number (Session 6 v1.2).
- **Indicator 2 — Hectares of Forest Burned per Event** (hectares/fire): using a fixed burn-area definition applied identically before and after deployment, anchored to the **July 2025 Latakia & Tartous wildfires (11,675 ha forest & woodland damaged, UN OCHA / ReliefWeb `WF-2025-000109-SYR`)** as the primary single-event baseline (Session 6 v1.2 §2.3). The national 12,000 ha figure remains context only until verified against the fixed definition.

For mitigation, our emissions calculation will multiply the avoided hectares burned by the estimated biomass carbon stock per hectare (using IPCC emission factors for Mediterranean forests) to derive CO₂e avoided; for adaptation, the climate hazard is wildfire, the exposed group is rural forest communities and firefighting teams, and the resilience change we aim to measure is the percentage of fires contained in the initial attack phase rather than escalating. Currently, we have no measured results; our claim is currently **Expected** (a forecast based on our technical latency targets). Our main assumptions are that faster alerts lead to faster response (which we will test via the A3 institutional trust assumption, with the dispatcher's **minimum useful lead time of ≥ 25 minutes earlier** recorded as the acceptance criterion — Session 2 v1.4 / Session 4 v1.2) and that the baseline detection time is the reconstructed/logged range above, not an unverified "hours" figure. A material trade-off is that our nodes could produce false positives (fog mistaken for smoke), causing alert fatigue; we will mitigate this by training the model on negative samples (fog/dust/haze), testing in our A1 field trial (targeting ≤20% false positives), and applying the dispatcher's **false-alert ceiling of ≤ 0.25 alerts/hour (≤ 2 per 8-hour shift)** as a capping condition (Session 4 v1.2 §3.2/§3.3).

**Status of your main climate indicator:** Planned

---

## Founding Team and Delivery Partners

SentinelMesh is currently an early-stage project (pre-incorporation) comprising a four-person founding team: Ahmad Deeb (Venture Lead & Hardware/IoT Engineer), Nimra Afzaal (Research & Impact), Sular Albalkhi (Data & Field Operations), and Zaid Aldeen Mohammad Kiki (Software Development). Our combined experience spans ESP32 firmware development, AI model deployment, and climate research. Ahmad is responsible for technical delivery and the A1 field test, while Nimra leads customer discovery and impact measurement. The main skills currently missing from our team are institutional sales and government procurement expertise, which we will address by recruiting an adviser with Ministry/donor experience. We are currently approaching UNDP Syria and FAO Syria as committed pilot partners, given their active early-warning projects, and we have identified the Ministry of Emergency and Disaster Management and GORS/FIRMO as the formal government counterparts we intend to engage. We are also exploring an academic partnership with a Syrian university for independent validation of our AI model, though this is still in early discussions.

---

## Financial Plan

Our 24-month financial outlook assumes a lean, grant-and-pilot-led model with no salary costs for the founding team (in-kind time). The detailed 12-month cash plan is in Session 8 v1.1; this section summarises it at the 24-month level.

**January 2027 test funding:** The A1 field test costs **≈ $169 in itemized cash** (Edge Node $15, Backbone ESP32 $9, antenna $4.50, smoke generator $50, transport $50, cloud hosting $25, plus 10% contingency), with **~$80 of items already owned or borrowable** (solar panel, battery, charger, enclosure, tripods). The **$250 from the Session 3/4 RAT plan is a spending ceiling, not the funding request** (Session 9 v1.1 §1.1–1.2). The test is funded from the team's **$1,500 opening reserve** (Session 8 v1.1), with an M1 planned outflow of $350 that comfortably covers ≈ $169.

**Micro-grant timing:** The micro-grant application (Flat6Labs cycle, due 15 Dec 2026) has a decision date ~20 Jan 2027 and payment late Feb–early Mar 2027 — **after the January test** — so it **cannot be counted as available cash for January** and is treated as **post-January capital** for the Feb–Mar scale-up and reserve replenishment (Session 9 v1.1 §2.1).

**First paid pilot:** We assume our first paid pilot (~$4,800 for a 25-node cluster) will be secured in **Q4 2027 (Oct–Dec)** via a UNDP/FAO-funded project, followed by a recurring $900/year software subscription. If the larger institutional pilot is delayed by 6 months, we will extend our runway by continuing to bootstrap the technical development and pursuing smaller hackathon prizes. We will validate these assumptions by tracking the A1 test outcome and monitoring UNDP tender timelines monthly.

**Currency:** USD
**Latest actual period:** Dec-2026

### Actuals and 24-month forecast (summarised from Session 8 v1.1)

| Cash measure | Latest actual | Year 1 forecast (2027) | Year 2 forecast (2028) |
|---|---|---|---|
| Opening cash | 0 | **1,500** | **8,950** |
| Cash receipts from sales | 0 | **14,100** | 19,200 |
| Grants or financing received | 0 | **18,000** | 5,000 |
| Total cash inflows | 0 | **32,700** | 24,200 |
| Total cash outflows | 0 | **25,250** | 21,000 |
| Closing cash balance | 0 | **8,950** | **12,150** |

> **Note:** the Year-1 figures are the reconciled Session 8 v1.1 totals (`$1,500 + $32,700 − $25,250 = $8,950` closing). Year-2 is a simplified projection (assuming two turnkey clusters + MaaS renewals) and will be refined in Session 10. The Session 8 v1.1 detailed monthly table remains the authoritative cash plan, including the April bridge/deferral plan (§3.3) that frees $2,800 in April to cover the grant timing shift.

---

## Roadmap and Risks

Our roadmap is built around three clear milestones with measurable success criteria.

- **6 months (by June 2027):** Complete the A1 field test, led by Ahmad Deeb, using the **≈ $169 itemized cash (within the $250 ceiling)**. Success = **≥80% recall and ≤20% false positives across 30 trials**, **and a false-alert rate ≤ 0.25/hour (≤ 2 per 8-hour shift, Session 4 v1.2 dispatcher ceiling)**. The test also includes one Backbone Node to check the A2 mesh relay in the same field trip (Session 9 v1.1).
- **12 months (by Dec 2027):** Secure and deploy a 25-node pilot with GORS/FIRMO, led by Nimra Afzaal, using the $4,800 hardware budget. Success = a signed pilot agreement and a demonstrated `T_obs → T_receipt` time of **under 2 minutes** versus the **15–120 min reconstructed / 53 min logged** baseline, with the dispatcher confirming the alert cleared their **≥ 25-minute decision-change threshold** (Session 2 v1.4).
- **24 months (by Dec 2028):** Convert the pilot to a paid Ministry procurement contract, led by Ahmad Deeb and a procurement adviser, requiring $5,000 in bridge funding. Success = a signed $15,000+ annual contract.

The main technical risk is that edge AI produces too many false positives (alert fatigue), which we reduce by training on negative samples (fog/dust/haze) and testing in our A1 trial. The main commercial risk is that agencies distrust unverified alerts, which we reduce by including thumbnails and running a workflow simulation (A3 assumption). The main financial risk is that grant or tender funding is delayed; we reduce this by keeping our burn rate near zero, pursuing multiple small grants in parallel, and using the April deferral plan (Session 8 v1.1 §3.3) to bridge the grant timing shift. Our next critical test is the A1 smoke detection field test; if recall falls below 60% or false positives exceed 35%, we will pivot to thermal/smoke-gas sensors as our primary detection method rather than camera-based AI.

---

## Funding or Programme Support

We are currently seeking **≈ $169 in itemized cash funding (within a $250 spending ceiling)** to cover the direct costs of our A1 smoke detection field test (ESP32-CAM $15, Backbone ESP32 $9, antenna $4.50, smoke generator $50, transport $50, cloud hosting $25, plus 10% contingency), with **~$80 of items already owned or borrowable**. The test is scheduled to complete within 8 weeks of receiving funds (end of January 2027), and — per the timing check in Session 9 v1.1 §2.1 — the micro-grant payment (late Feb–early Mar 2027) lands **after** the test, so the test is funded from the team's **$1,500 reserve** and the micro-grant is treated as **post-January capital** for the Feb–Mar scale-up. This modest capital will unlock our critical technical milestone—proving that our ESP32-CAM + YOLOv26n model can detect smoke at 50–100 m with ≥80% recall and ≤20% false positives—which in turn validates our core technology and provides the evidence needed to apply for larger institutional pilot funding ($10,000–$50,000) from UNDP Syria or FAO in Q3 2027. Beyond capital, we are actively seeking programme support from incubators and accelerators: specifically, warm introductions to the Ministry of Emergency and Disaster Management and GORS/FIRMO, mentorship on navigating Syrian government procurement and donor tender processes, and technical validation from climate or IoT experts who can review our AI model architecture. We believe an accelerator focused on climate adaptation or MENA-based innovation fits our venture because our product is designed for a war-affected, infrastructure-poor context—a challenge that requires not just engineering but deep local partnerships, which is precisely the kind of ecosystem support these programmes provide.

---

## References and Supporting Material (optional)

- **Global Forest Watch** — Syria Tree Cover Loss Data (2001–2025), accessed 25 Nov 2026. Provides the national context figure of 12,000 ha lost in 2025 and 40% tree cover loss since 2000 — *to be verified against a fixed burn-area definition before use as evidence of preventable loss* (Session 2 v1.1 / Session 6 v1.2 note). (Data available at: globalforestwatch.org)
- **SANA (Syrian Arab News Agency)** — Wildfire Incident Statistics Q1 2025 & Q1 2026, published early 2026. Source for the 2,367 fire incidents in Q1 2026 (national context figure; verification pending).
- **UNDP Syria** — Tender: Provision of Integrated Early Detection and Response System for Forest Wildfires, November 2025. Key evidence of active institutional demand and procurement signal.
- **UN OCHA / ReliefWeb** — Disaster Record `WF-2025-000109-SYR`, *Syria: Wild Fires – Jul 2025*. Primary single-event baseline for Indicator 2: **11,675 ha of forest & woodland damaged** in the July 2025 Latakia & Tartous wildfires (Session 6 v1.2 §2.3).
- **Al-Ikhbariyah Syria** — Interview with Minister Raed al-Saleh on early-detection sensor installation, 2025. Source for the 20% sensor installation completion rate and infrastructure constraints.
- **Session 2 v1.4** — Single reconstructed incident (15–120 min) and logged incident `CD-ANON-2026-04` (`T_obs` 13:42 → `T_receipt` 14:35, 53 min elapsed), plus the dispatcher's incident-specific decision-change threshold (≥ 25 min earlier).
- **Session 6 v1.2** — Three-timestamp trial log (`T_obs` / `T_detect` / `T_receipt`), matched baseline endpoints, and Stream A (timestamped) / Stream B (ranger estimates) separation.
- **Session 8 v1.1** — Reconciled 12-month cash plan, April bridge/deferral plan, and unit-economics figures ($40 Edge / $28 Backbone COGS; $1,960 gross profit on $5,700 revenue = 34.4%).
- **Session 9 v1.1** — Owned/borrow/buy reconciliation (≈ $169 cash request within $250 ceiling), micro-grant timing check (Flat6Labs), and post-January capital framing.

---

## Evidence link (optional)

Link to your main evidence file or a shareable folder.

```
customer-evidence/evidence-log.md
```

---

## Change Log

| Version | Date | Change |
|---|---|---|
| 1.0 | 05/12/2026 | Initial project document |
| 1.1 | 08/12/2026 | Aligned with Session 2 v1.4, Session 4 v1.2, Session 6 v1.2, Session 8 v1.1 and Session 9 v1.1: replaced the $200 request with **≈ $169 itemized (within a $250 ceiling)** and added the owned/borrow/buy summary; standardised **$40 Edge / $28 Backbone COGS**; corrected the Starter Pilot Kit to **3 Edge + 1 Backbone**; named **YOLOv26n** throughout; replaced the "hours" baseline with the **15–120 min reconstructed / 53 min logged** incident baselines; added the **dispatcher decision-change threshold (≥ 25 min earlier)** and **false-alert ceiling (≤ 0.25/hour, ≤ 2 per 8-hour shift)**; added the ranger-estimates separation rule and the **12,000 ha verification caveat**; reconciled the 24-month financial summary to the Session 8 v1.1 cash plan ($1,500 opening → $8,950 Year-1 closing); added the **micro-grant timing note** (Flat6Labs pays after the January test); added **UN OCHA `WF-2025-000109-SYR` (11,675 ha)** as the primary Indicator 2 baseline; added the **duty dispatcher** as the named alert recipient; added a cross-reference list to the session READMEs in the References section; bumped version to 1.1 |