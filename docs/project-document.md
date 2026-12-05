# Project Document: SentinelMesh

**Aim:** 8–12 pages for the completed document, including a one-page executive summary and excluding supporting appendices.

**Project participants:**
- Ahmad Deeb
- Nimra Afzaal
- Sular Albalkhi
- Zaid Aldeen Mohammad Kiki

**Version:** 1.0

**Last Updated:** 05/12/2026

---

### Contact for external readers
- **Contact name:** Ahmad Deeb
- **Contact email:** ahmaddeebdev@gmail.com

---

## Executive Summary

SentinelMesh is an early-stage climate tech venture based in Syria, currently at the prototype and testing stage. We address the critical problem of wildfire late-detection in remote forests where cellular coverage and grid power are absent—a gap that contributed to the loss of 12,000 hectares of natural forest in 2025 alone. Our solution is a decentralized, solar-powered IoT mesh network using low-cost ESP32 microcontrollers and on-device YOLO AI to detect smoke and fire without relying on damaged infrastructure. We earn income through a dual model: selling hardware kits (Edge and Backbone nodes) as CapEx and charging an annual software licensing fee for the dashboard (OpEx), targeting an initial base of international donors and the Syrian Ministry of Emergency and Disaster Management. Our strongest evidence of demand is the November 2025 UNDP Syria tender for an integrated wildfire early detection system, alongside explicit statements from the Ministry about lacking infrastructure; our climate benefit is the direct prevention of CO₂ emissions from avoided forest loss. We are seeking a $200 micro-grant to fund our critical A1 field test (validating smoke detection accuracy at 50–100m) by January 2027, which will provide the technical proof needed to unlock larger institutional pilot funding.

---

## Climate Problem and Customer Need

In Syria—our first geography—wildfires are increasingly frequent and devastating, with the country losing 12,000 hectares of natural forest in 2025 alone (Global Forest Watch) and recording 2,367 fire incidents in just Q1 2026 (SANA). The people most affected are the Syrian Ministry of Emergency and Disaster Management, GORS/FIRMO forest monitors, and civil defence units, who face extreme physical risk from difficult terrain, smoke, and unexploded ordnance, while local communities suffer the loss of biodiversity, livelihoods, and carbon sinks (≈2.0 Mt CO₂ released in 2025). Today, these agencies cope by relying on manual patrols and citizen phone reports, but this remains unresolved because remote forest areas lack the cellular coverage and grid electricity needed for modern monitoring systems—a fact the Minister of Local Administration and Environment publicly acknowledged in 2025, noting that only 20% of planned early-detection sensors have been installed due to war-damaged infrastructure. The need is urgent now because Syria is actively procuring solutions (e.g., the UNDP Syria early detection tender in November 2025) and entering regional wildfire preparedness workshops, meaning the window to provide a low-infrastructure solution before the next fire season is closing.

---

## Solution and Current Stage

SentinelMesh is a decentralized, solar-powered IoT mesh network that detects wildfires without relying on cellular or grid infrastructure. In practice, our Edge Nodes (equipped with ESP32-CAMs, environmental sensors, and solar panels) continuously monitor remote forests, running lightweight YOLO AI models on-device to detect smoke and fire in real time; if detected, they relay an alert node-to-node through a self-healing Backbone mesh network to a Gateway, which sends GPS coordinates and a snapshot to a web dashboard used by forest rangers and civil defence dispatchers. For the user, this means receiving visual confirmation and location data within minutes instead of hours; for the institutional buyer (the Ministry of Emergency and Disaster Management), it delivers a cost-effective, independent early-warning system that operates where their current infrastructure cannot. Currently, we have completed the detailed system design, cost modeling ($40 Edge COGS), and a working firmware architecture, and we are preparing to build a functional two-node prototype. What remains planned is the physical assembly, the fine-tuning of the AI model on local forest imagery, and the field pilot. Our main technical dependency is validating the YOLO model's accuracy in real-world daylight conditions at 50–100m, while the primary barrier to adoption is proving to government stakeholders that an automated AI alert is trustworthy enough to dispatch teams without manual verification.

---

## Market and Competition

Our first customer segment is Syrian forest protection agencies, specifically the Ministry of Emergency and Disaster Management and GORS/FIRMO. The launch market is the coastal and mountain forest regions of Syria (e.g., Latakia and Tartus). The decision-maker is the Minister of Emergency and Disaster Management or GORS leadership, while the budget holder is initially international donor agencies (UNDP, FAO) funding Syrian climate resilience and, eventually, the Ministry's procurement budget. This is a practical starting point because these agencies already have the mandate, the urgency (driven by the 2025 fires), and active procurement signals (UNDP tender, Nov 2025). We estimate our realistic serviceable market at $150,000–$250,000 annually in the first 2–3 years, based on an assumption of 5–10 institutional buyers (Ministry branches, NGOs, research institutes) purchasing an average of $15,000–$25,000 in hardware and software per year. We face competition from satellite systems (e.g., VIIRS, MODIS), which offer wide coverage but are too slow and coarse; commercial IoT networks (e.g., Libelium), which require cellular/grid infrastructure; and manual patrols, which are dangerous and slow. Notably, the Japanese government recently tested a similar system in Syria after the 2025 fires, but that system is limited strictly to smoke detection. Our advantage is that SentinelMesh uses a mesh network that operates completely off-grid and our platform can be developed beyond fire detection to include wildlife tracking, herd counting, and soil monitoring on the same hardware—making our system a more scalable, multi-purpose investment for donors. However, alternatives are stronger in one key area: satellite systems already have national coverage and require zero ground hardware, meaning we must position ourselves as a complementary, high-resolution layer rather than a complete replacement.

---

## Traction and Validation

To date, we have no signed contracts, paid revenue, or deployed pilots; our traction consists of documented demand signals and a deliberate, customer-driven venture pivot. In November 2026, we conducted discovery interviews and desk research that led us to pivot from our earlier irrigation concept (Qatra) to wildfire detection, because the evidence for institutional demand was far stronger. This includes the UNDP Syria tender in November 2025 for an integrated early-warning system, Ministry statements acknowledging only 20% of planned sensor installations are complete, and the Japanese government's post-2025-fire pilot of a smoke detection system in Syria—all of which confirm that buyers are actively searching for this solution. What we learned and changed: our interviews revealed that agencies distrust unverified alerts, so we shifted our MVP design to include visual thumbnails alongside sensor data and moved our A1 "act-on-alert" assumption (A3) into our riskiest assumption ranking. What still needs to be tested: our customer interviews have been limited (3–5 scheduled, none yet formally logged in our evidence log as of 4 Dec 2026), and we have not yet validated whether rangers would respond to an automated alert without independent confirmation. Our immediate next step is to complete the A1 smoke detection field test (target: ≥80% recall, ≤20% false positives) and log 2–3 structured interviews with Ministry/GORS officials to convert these expressions of interest into documented letters of intent.

---

## Business Model and Go-to-Market

SentinelMesh operates a hybrid CapEx + OpEx model. Initially, international donors and NGOs (e.g., UNDP, FAO) pay for the pilot hardware kits (CapEx), and long-term, the Syrian Ministry of Emergency and Disaster Management pays for regional deployments. A Starter Pilot Kit (Gateway + 2 Edge Nodes + 2 Backbone Nodes) costs $450, and a 25-node forest cluster costs approximately $4,800. On top of hardware, customers pay a recurring $900/year Monitoring-as-a-Service (MaaS) fee for dashboard access, AI updates, and data hosting—billed annually per deployment. To deliver this, our cost of goods sold (COGS) is kept lean: an Edge Node costs us ~$40 to build (sold at $50) and a Backbone Node costs ~$28 (sold at $35), yielding a 20% gross margin on hardware, while the software carries a 40% gross margin (blended Year-1 margin of 34.4%). Our go-to-market strategy is "pilot-led and grant-funded": we will win our first customers by leveraging the UNDP Syria tender and FAO early-warning projects to secure a paid pilot (either directly through procurement or via donor-funded grants). We will use our upcoming A1 field test results and a co-created pilot partnership with GORS/FIRMO—where we deploy a small cluster in a high-risk forest zone and train their rangers directly—to prove operational value. The path to a paying deployment is clear: a successful 3-month pilot that demonstrates reduced detection time will serve as the evidence base to convert donor grant funding into a formal Ministry procurement contract for scale-up across additional forest regions.

---

## Climate Impact and Measurement

SentinelMesh delivers a climate mitigation and adaptation outcome by shortening the time between wildfire ignition and responder action, thereby reducing the hectares of forest burned and the associated CO₂ emissions. Our activity (deploying solar-powered edge AI nodes) triggers an immediate result (detection in under 2 minutes instead of hours), which leads to a faster dispatch and smaller fire size, ultimately protecting the Cilician fir forest remnants and preventing the release of carbon stored in the soil and biomass. To measure this, we will track two indicators across our pilot location in the coastal mountain forests of Syria (e.g., Latakia/Tartus): Indicator 1 is Detection-to-Alert Time (measured in minutes, comparing our dashboard logs against the 2025 baseline of manual patrol detection); Indicator 2 is Hectares of Forest Burned per Event (measured in hectares/fire, using Global Forest Watch data to compare the 2025 fire season baseline of 12,000 ha total loss against post-deployment results). For mitigation, our emissions calculation will multiply the avoided hectares burned by the estimated biomass carbon stock per hectare (using IPCC emission factors for Mediterranean forests) to derive CO₂e avoided; for adaptation, the climate hazard is wildfire, the exposed group is rural forest communities and firefighting teams, and the resilience change we aim to measure is the percentage of fires contained in the initial attack phase rather than escalating. Currently, we have no measured results; our claim is currently Expected (a forecast based on our technical latency targets). Our main assumptions are that faster alerts lead to faster response (which we will test via the A3 institutional trust assumption) and that the baseline detection time is indeed hours, not minutes (which we will verify through ranger interviews). A material trade-off is that our nodes could produce false positives (fog mistaken for smoke), causing alert fatigue; we will mitigate this by training the model on negative samples and verifying via our A1 field test (targeting ≤20% false positives).

**Status of your main climate indicator:** Planned

---

## Founding Team and Delivery Partners

SentinelMesh is currently an early-stage project (pre-incorporation) comprising a four-person founding team: Ahmad Deeb (Venture Lead & Hardware/IoT Engineer), Nimra Afzaal (Research & Impact), Sular Albalkhi (Data & Field Operations), and Zaid Aldeen Mohammad Kiki (Software Development). Our combined experience spans ESP32 firmware development, AI model deployment, and climate research. Ahmad is responsible for technical delivery and the A1 field test, while Nimra leads customer discovery and impact measurement. The main skills currently missing from our team are institutional sales and government procurement expertise, which we will address by recruiting an adviser with Ministry/donor experience. We are currently approaching UNDP Syria and FAO Syria as committed pilot partners, given their active early-warning projects, and we have identified the Ministry of Emergency and Disaster Management and GORS/FIRMO as the formal government counterparts we intend to engage. We are also exploring an academic partnership with a Syrian university for independent validation of our AI model, though this is still in early discussions.

---

## Financial Plan

Our 24-month financial outlook assumes a lean, grant-and-pilot-led model with no salary costs for the founding team (in-kind time). For the first six months, we project zero revenue and are actively seeking a $200 micro-grant to cover the A1 field test; our main costs are hardware components ($45 per Edge Node), travel to test sites, and cloud hosting. We assume our first paid pilot (~$4,800 for a 25-node cluster) will be secured in Q3 2027 via a UNDP/FAO-funded project, followed by a recurring $900/year software subscription. Our present cash position is effectively $0 (self-funded), so we cannot cover costs if the micro-grant is delayed; however, because our immediate hardware needs are under $300, this risk is manageable through small personal contributions. If the larger institutional pilot is delayed by 6 months, we will extend our runway by continuing to bootstrap the technical development and pursuing smaller hackathon prizes. We will validate these assumptions by tracking the A1 test outcome and monitoring UNDP tender timelines monthly.

**Currency:** USD
**Latest actual period:** Dec-2026

### Actuals and 24-month forecast

| Cash measure | Latest actual | Year 1 forecast | Year 2 forecast |
|---|---|---|---|
| Cash receipts from sales | 0 | 0 | 4,800 |
| Grants or financing received | 0 | 200 | 5,000 |
| Total cash outflows | 0 | 200 | 3,500 |
| Closing cash balance | 0 | 0 | 6,300 |

---

## Roadmap and Risks

Our roadmap is built around three clear milestones with measurable success criteria. In 6 months (by June 2027), we will complete the A1 field test, led by Ahmad Deeb, using the $200 micro-grant; success is defined as ≥80% recall and ≤20% false positives across 30 trials. In 12 months (by Dec 2027), we will secure and deploy a 25-node pilot with GORS/FIRMO, led by Nimra Afzaal, using the $4,800 hardware budget; success is a signed pilot agreement and a demonstrated detection time of under 2 minutes versus the 2025 baseline. In 24 months (by Dec 2028), we will convert the pilot to a paid Ministry procurement contract, led by Ahmad Deeb and a procurement adviser, requiring $5,000 in bridge funding; success is a signed $15,000+ annual contract. The main technical risk is that edge AI produces too many false positives (alert fatigue), which we reduce by training on negative samples (fog/dust) and testing in our A1 trial. The main commercial risk is that agencies distrust unverified alerts, which we reduce by including thumbnails and running a workflow simulation (A3 assumption). The main financial risk is that grant or tender funding is delayed; we reduce this by keeping our burn rate near zero and pursuing multiple small grants in parallel. Our next critical test is the A1 smoke detection field test; if recall falls below 60% or false positives exceed 35%, we will pivot to thermal/smoke-gas sensors as our primary detection method rather than camera-based AI.

---

## Funding or Programme Support

We are currently seeking $200 (USD) in micro-grant or prize funding to cover the direct costs of our A1 smoke detection field test (hardware components, test-site transport, and cloud hosting), which we expect to complete within 8 weeks of receiving funds. This modest capital will unlock our critical technical milestone—proving that our ESP32-CAM + YOLO model can detect smoke at 50–100m with ≥80% recall and ≤20% false positives—which in turn validates our core technology and provides the evidence needed to apply for larger institutional pilot funding ($10,000–$50,000) from UNDP Syria or FAO in Q3 2027. Beyond capital, we are actively seeking programme support from incubators and accelerators: specifically, warm introductions to the Ministry of Emergency and Disaster Management and GORS/FIRMO, mentorship on navigating Syrian government procurement and donor tender processes, and technical validation from climate or IoT experts who can review our AI model architecture. We believe an accelerator focused on climate adaptation or MENA-based innovation fits our venture because our product is designed for a war-affected, infrastructure-poor context—a challenge that requires not just engineering but deep local partnerships, which is precisely the kind of ecosystem support these programmes provide.

---

## References and Supporting Material (optional)

- **Global Forest Watch** — Syria Tree Cover Loss Data (2001–2025), accessed 25 Nov 2026. Provides the baseline of 12,000 ha lost in 2025 and 40% tree cover loss since 2000. (Data available at: globalforestwatch.org)
- **SANA (Syrian Arab News Agency)** — Wildfire Incident Statistics Q1 2025 & Q1 2026, published early 2026. Source for the 2,367 fire incidents in Q1 2026.
- **UNDP Syria** — Tender: Provision of Integrated Early Detection and Response System for Forest Wildfires, November 2025. Key evidence of active institutional demand and procurement signal.
- **Al-Ikhbariyah Syria** — Interview with Minister Raed al-Saleh on early-detection sensor installation, 2025. Source for the 20% sensor installation completion rate and infrastructure constraints.

---

## Evidence link (optional)

Link to your main evidence file or a shareable folder.

```

```