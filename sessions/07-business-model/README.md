# Session 7 — Business Model and Customer Value: Homework

**Venture:** SentinelMesh — Monitoring without infrastructure.

**Session date:** Fri 27 Nov 2026

**Trainer:** Dr Amani Mohamed Ali

**Guest speaker:** Paula Quintas — *What we plan, what we do, and how we adapt along the way: climate innovation cases from Brazil*

**Author:** Ahmad Deeb, Nimra Afzaal, Sular Albalkhi, Zaid Aldeen Mohammad Kiki

**Version:** 1.2 — updated 01/12/2026 to add the detailed revenue & pricing table (in USD), reconcile unit COGS vs. full node-pair BOMs, add a pre-Demo Day procurement outreach script, and update the Buyer Verification Log beside Revenue Streams

**Status:** ✅ Updated (v1.2)

---

## Homework Task

> Use the climate impact case you developed in Session 6 to explain who would pay for your solution, why they would choose it, and what evidence you need next. Include your canvas and the short note described in the brief.
>
> **Trainer feedback (A4 / Buyer Verification):** Your canvas gives the dispatcher a clear reason to use the alert and explains how hardware sales and annual support could earn revenue. Before Demo Day, ask a procurement contact at one proposed agency which budgets, if any, could cover the installation and the yearly fee. Record their answer beside the revenue block to show what you’ve verified about your first buyer.

This README is the updated answer. It contains:
1. The **Business Model Canvas** (HP LIFE template, blocks filled 1→9), plus the **Detailed Revenue Streams, Budget Mapping & Buyer Verification Log** beside Revenue Streams.
2. The **seven Climate Business Case questions**, answered against Session 6's impact case.
3. The **theory-of-change connection check** from Paula Quintas's presentation — which link depends on an assumption, and who could help test it.
4. The **short note**: who pays, why they choose us, and the next evidence needed.

---

## 1. Business Model Canvas

Filled using the HP LIFE *Business Models for Entrepreneurs* template, in the numbered order (1 → 9). The canvas is presented twice: as a block-by-block table (for reading) and as a position map (for orientation on the A1 sheet).

### 1.1 Block-by-block

| # | Block | Content |
|---|---|---|
| **1** | **Customer Segments** | **Primary:** Ministry of Emergency and Disaster Management; General Organization for Remote Sensing (GORS/FIRMO); Civil Defence forest-fire operations — the **duty dispatcher** is the named recipient of the alert (Session 2 v1.1). **Secondary:** farmers and agricultural cooperatives; ecological researchers and universities; UN/NGO/bilateral climate adaptation programs. |
| **2** | **Value Propositions** | **For the duty dispatcher:** an alert from first smoke that arrives faster than a citizen call or a patrol sighting, with a location and an image — measured as T_obs → T_receipt in Session 6. **For agencies:** monitoring that works where cellular coverage and grid power do not, lowering total cost of ownership (TCO) and potential fire-suppression/damage losses. **For farmers and researchers:** the same nodes log herds, wildlife, soil and weather — one deployment, multiple monitoring needs. |
| **3** | **Channels** | Direct engagement with agencies (pilots, tenders such as the UNDP Syria early-detection tender, Nov 2025); UNDP/ICPSD network; university partnerships for field validation; on-site deployment team for installation, training, and procurement walkthroughs. |
| **4** | **Customer Relationships** | Pilot partnership with a named dispatcher team; training and workflow integration with the operations room; an annual support/maintenance contract; co-design of the alert format and false-alert tolerance; structured procurement check-ins ahead of Demo Day. |
| **5** | **Revenue Streams** | **(a) One-time hardware & installation (CapEx, USD):** direct hardware sales ($25–$37.50 per scaled/base sensor unit; full Edge + Backbone node-pair pricing scaled to BOM), turnkey institutional deployments ($15,000–$40,000), and donor/NGO pilot grants ($25,000–$75,000).<br>**(b) Recurring annual support & monitoring (OpEx, USD):** Monitoring-as-a-Service (MaaS) subscription ($1,200–$3,000 / year per regional cluster up to 25 nodes) covering maintenance, hosting, and model updates; plus secondary agricultural tiered SaaS ($15–$40/month or $120–$350/season per farm). *(See Section 1.1b for full table and Buyer Verification Log.)* |
| **6** | **Key Resources** | ESP32-CAM/solar node design and firmware; the YOLO smoke model; the mesh + dashboard stack; the deployment, procurement-documentation, and field-support team. |
| **7** | **Key Activities** | Hardware assembly and QA; model training and validation; site survey and deployment; mesh operations and maintenance; alert workflow integration with the dispatcher; buyer budget and procurement verification. |
| **8** | **Key Partners** | Component suppliers (ESP32, solar, batteries); a local university/research partner for field validation; UNDP/ICPSD and climate donors; Civil Defence as operational partner. |
| **9** | **Cost Structure** | Hardware COGS/BOM (USD): $20–$30 target bulk/base sensor unit COGS; $80–$110 full solar Edge node BOM and $50–$70 Backbone gateway BOM (prototype/low-volume); assembly and QA labour; field deployment and transport; model development and compute; cloud/local hosting; support and maintenance. |

### 1.1b Detailed Revenue Streams, Budget Mapping & Buyer Verification Log (Beside Block 5)

To keep commercial claims grounded before Demo Day, all figures are stated in **USD ($)**, **CapEx** (one-time hardware/installation) and **OpEx** (annual support/subscription) are separated explicitly, and all unverified budget assumptions are marked **Unverified — Pending Procurement Check** until confirmed with a target buyer.

| Revenue Stream / Service | Target Customer | Approx. Pricing & Margin / Unit Notes (USD) | Budget Bucket | Buyer Verification Status & Procurement Notes |
|---|---|---|---|---|
| **Direct Hardware Sales (Edge & Backbone Nodes)** | Civil Defence units, forestry agencies, NGOs, and large farms | **$25 – $37.50 / unit** based on $20 – $30 scaled/base unit COGS (**25% gross margin**, $5–$7.50 profit/node); full prototype solar Edge ($80–$110 BOM) + Backbone ($50–$70 BOM) priced with matching 25% target margin | **CapEx** | **Unverified — Pending Procurement Check** (confirm direct-purchase vs. tender thresholds and multi-year contract currency terms) |
| **Monitoring-as-a-Service (MaaS) Subscription** | Ministry of Emergency & Disaster Mgmt, GORS/FIRMO, municipalities | **$1,200 – $3,000 / year** per regional cluster (up to 25 nodes); covers cloud/local server hosting, mesh health telemetry, dispatcher dashboard access, and continuous YOLOv26n model updates | **OpEx** | **Unverified — Pending Procurement Check** (confirm annual recurring OpEx budget line, fiscal cycle timing, and renewal commitment rules) |
| **Institutional Tenders & Public Procurement** | National forestry authorities & municipal emergency rooms | **$15,000 – $40,000** per turnkey deployment; includes site survey, NLOS mesh network installation, operations-room dashboard integration, and staff training | **CapEx** (turnkey bundle) | **Unverified — Pending Procurement Check** (verify whether turnkey tender can bundle year-1 support or must split CapEx and OpEx lines) |
| **Donor-Funded & NGO Pilot Grants** | UN agencies (UNDP, OCHA), IFRC, bilateral climate adaptation funds | **$25,000 – $75,000** per pilot grant; non-dilutive funding to deploy initial high-risk forest corridors (e.g., Latakia & Tartous) and validate early-warning impact | **Grant / Pilot CapEx** | **Unverified — Pending Procurement Check** (confirm donor co-financing rules and post-grant OpEx handover to agency budget) |
| **Agricultural Tiered SaaS** | Agricultural cooperatives & private orchard owners | **$15 – $40 / month** per farm (or **$120 – $350 / season**); secondary commercial tier offering micro-climate alerts, soil-moisture telemetry, and perimeter smoke warnings | **OpEx** (secondary) | **Unverified — Pending Procurement Check** (secondary commercial segment; seasonal billing aligned to harvest cycles) |

> **Unit-Economics Reconciliation Note (USD):** The **$20–$30 COGS** ($25–$37.50 sale price at 25% gross margin) reflects scaled volume assembly of base sensor nodes, whereas **$80–$110 (Edge)** and **$50–$70 (Backbone)** in Block 9 reflect low-volume prototype BOMs including oversized solar panels, high-capacity LiFePO4 batteries, weatherproof enclosures, and long-range antennas. Both tiers target a **25% gross hardware margin** in USD.

**Pre-Demo Day Procurement Outreach Checklist (4 Questions for Buyer Contact):**
1. *Budget split:* Which internal budget line covers one-time hardware and field installation (**CapEx**), and which separate budget line covers recurring annual hosting, maintenance, and model updates (**OpEx**)?
2. *Procurement thresholds & timelines:* What USD value triggers a formal public tender vs. direct procurement, and when do annual budget submissions close?
3. *Multi-year & USD contracting:* Can the agency sign USD-denominated contracts (or USD-indexed equivalents) and commit to recurring annual MaaS renewals beyond Year 1?
4. *Grant co-funding:* If a UN/NGO pilot grant funds initial hardware deployment, what documentation is needed for the agency to assume the annual OpEx support fee in Year 2?

**Buyer Verification Record (Pre-Demo Day Log):**
- **Target Agency / Department:** *[To fill — e.g., Civil Defence / Ministry of Emergency and Disaster Management / GORS-FIRMO]*
- **Procurement Contact (Role & Name):** *[To fill before Demo Day]*
- **Date & Channel of Inquiry:** *[To fill — e.g., DD/MM/2026, interview / email / meeting]*
- **Budget Identified for One-Time Installation (CapEx):** *[Unverified — Pending Procurement Check; record exact budget name/line and conditions]*
- **Budget Identified for Annual Support Fee (OpEx):** *[Unverified — Pending Procurement Check; record exact budget name/line, renewal cycle, and constraints]*
- **Key Constraints / Next Step:** *[Record tender thresholds, USD contracting notes, fiscal calendar alignment, or required documentation before Demo Day]*

### 1.2 Position map (A1 sheet orientation)

<table border="1" cellspacing="0" cellpadding="8" width="100%">
  <tr>
    <td width="20%" valign="top"><strong>8 · Key Partners</strong><br>Suppliers, university, UNDP, Civil Defence</td>
    <td width="20%" valign="top"><strong>7 · Key Activities</strong><br>Assemble, validate, deploy, maintain, verify budgets</td>
    <td width="20%" valign="top" rowspan="2"><strong>2 · Value Propositions</strong> <em>(the heart)</em><br>Fast, located, image-backed alert where no infrastructure exists; lower TCO</td>
    <td width="20%" valign="top"><strong>4 · Customer Relationships</strong><br>Pilot with dispatcher team; train; co-design; budget check</td>
    <td width="20%" valign="top"><strong>1 · Customer Segments</strong> <em>(start here)</em><br>Agencies; dispatcher; farmers; researchers; donors</td>
  </tr>
  <tr>
    <td valign="top"></td>
    <td valign="top"><strong>6 · Key Resources</strong><br>Node design, model, stack</td>
    <td valign="top"><strong>3 · Channels</strong><br>Direct; UNDP network; universities; field team</td>
    <td valign="top"></td>
  </tr>
  <tr>
    <td colspan="5" valign="top"><strong>9 · Cost Structure (USD)</strong> — $20–$30 scaled unit COGS ($80–$110 Edge / $50–$70 Backbone prototype BOM) · assembly · deployment · model dev · hosting · support</td>
  </tr>
  <tr>
    <td colspan="5" valign="top"><strong>5 · Revenue Streams & Buyer Check (USD)</strong> — CapEx ($25–$37.50/unit, $15k–$40k turnkey, $25k–$75k grants) + OpEx ($1,200–$3,000/yr MaaS, $15–$40/mo Agri SaaS) · <em>Buyer Verification Log: Pending Procurement Check</em></td>
  </tr>
</table>

### 1.3 Three circled riskiest assumptions

| Circle | Assumption | Label | Test |
|---|---|---|---|
| ① | Edge camera + YOLO detects smoke at ≥ 80% recall, ≤ 20% false positives at 50–100 m daylight | **A1** | Session 3/4 predefined 30-trial smoke test |
| ② | The duty dispatcher acts on the alert without independent verification | **A3** | Session 4/6 workflow simulation + interview |
| ③ | The agency's procurement budget covers per-node cost/installation (CapEx) and annual support fee (OpEx) in USD | **A4** | Pre-Demo Day procurement check (Section 1.1b) + Session 8 pricing/cash plan |

---

## 2. The Seven Climate Business Case Questions

Checked against the Session 6 impact case (Indicator 1: T_obs → T_receipt in minutes; Indicator 2: hectares burned per event).

| # | Question | SentinelMesh answer |
|---|---|---|
| **1** | **Who hurts, and how?** | The **duty dispatcher** in the Civil Defence forest-fire operations room — a specific role, not a sector. Today they rely on citizen calls and patrol sightings: a fire is reported late, with approximate location and unknown size (Session 2 v1.1 reconstructed incident). Forest agencies, adjacent communities and farmers bear the loss. |
| **2** | **What changes for the planet?** | Reduces **hectares burned per fire event** by shortening T_obs → T_receipt. Baseline: the Session 6 matched-point comparison (same start = first observable smoke, same end = alert received), anchored by documented 2025 coastal wildfire records (such as July 2025 Latakia & Tartous at 11,675 ha forest & woodland damaged per UN OCHA / ReliefWeb `WF-2025-000109-SYR`). National aggregates remain context only until verified against a fixed definition. |
| **3** | **Why would they choose you?** | The buyer's language is **time, containment, and total cost of ownership (TCO)**, not climate alone: an alert that reaches the dispatcher before a patrol could, with a location and an image, where cellular and grid power are absent. Climate benefit is the bonus; operational speed and cost-efficiency drive adoption. |
| **4** | **Who actually pays?** | The **agency** (Ministry / GORS / Civil Defence) or a **donor/NGO pilot grant** pays for deployment and the subscription — not the dispatcher, who is the user. Specific CapEx vs. OpEx budget lines (in USD) are logged in Section 1.1b as *Unverified — Pending Procurement Check* until confirmed by a procurement contact. Farmers/researchers may pay per use case as secondary buyers. |
| **5** | **How does money flow?** | One-time hardware/installation (**CapEx**: $25–$37.50/unit scaled or $15k–$40k turnkey / $25k–$75k grant) → recurring annual monitoring/support subscription (**OpEx**: $1,200–$3,000/yr per cluster) → optional agricultural SaaS ($15–$40/mo). The subscription covers maintenance, hosting and model updates; hardware/installation covers unit economics (25% target gross margin) and deployment. |
| **6** | **One partner who unlocks access?** | **Civil Defence as operational partner** — access to the dispatcher team, the incident records, the pilot site, and procurement introductions. Without their cooperation the A3 test, baseline, and budget check cannot be completed. UNDP/ICPSD is the second door for funding and credibility. |
| **7** | **What do you test first?** | **A1** (technical detection) — already scheduled as the Session 3/4 30-trial smoke test. It is the assumption that, if false, invalidates the whole platform, and it is the cheapest to test. **A3** follows with the dispatcher team, and **A4** (procurement budget verification) is logged ahead of Demo Day and refined in Session 8. |

---

## 3. Theory-of-Change Connection Check (Paula Quintas)

Following Paula Quintas's presentation, each link in the theory of change is checked: which links are assumptions, and who could help test them.

| Link | From → To | Assumption-dependent? | Who could help test it |
|---|---|---|---|
| **L1** | Edge node detects smoke → alert is raised | **Yes — A1** | Ahmad Deeb + independent team observer (Session 3/4 test) |
| **L2** | Alert is raised → alert crosses the mesh to the dashboard | **Yes — A2** (mesh relay) | Field test at 400 m NLOS; component suppliers for antenna modules |
| **L3** | Alert reaches dashboard → dispatcher acts | **Yes — A3** | **Civil Defence duty dispatcher team** (workflow simulation + interview) |
| **L4** | Dispatcher acts → fire is contained sooner → fewer hectares burned | **Yes — depends on L1–L3 plus response capability & budget/OpEx sustainability (A4)** | Civil Defence operational data; procurement contact (Section 1.1b); GFW / OCHA / UNOSAT for hectares (matched definition) |
| **L5** | Fewer hectares burned → climate benefit (avoided emissions, preserved forest) | **Partially — conversion assumption** | Research partner / university; verified GFW/satellite and emissions-factor source |

**The connection that most depends on an assumption:** **L3 — dispatcher acts on the alert without independent verification (A3).** It is the link where technology success does not guarantee impact: even a perfect alert fails if the dispatcher waits to send a patrol. It is also the link **Paula Quintas's "adapt along the way" point** applies to most directly — the alert format and trust threshold may need to change after the first pilot.

**Who could help test it:** the **Civil Defence duty dispatcher team** as operational partner, supported by the UNDP/ICPSD network for introductions. The test is the Session 4/6 workflow simulation + structured interview, with the dispatcher's stated lead-time and false-alert tolerance recorded as acceptance criteria.

---

## 4. Short Note — Who Pays, Why They Choose Us, What Evidence Next

> **Who would pay.** The **Ministry of Emergency and Disaster Management / GORS-FIRMO / Civil Defence** (or a donor/NGO pilot grant) is the target payer — distinct from the **duty dispatcher**, who is the user and needs their own reason to trust the alert. Because installation and annual support often draw from different budgets, we separate one-time hardware/deployment (**CapEx**: $25–$37.50/unit scaled, $15,000–$40,000 turnkey, or $25,000–$75,000 pilot grants) from recurring annual maintenance/hosting (**OpEx**: $1,200–$3,000/yr per cluster) and mark both as **Unverified — Pending Procurement Check** in Section 1.1b until confirmed with an agency procurement contact before Demo Day. Farmers and researchers are secondary payers ($15–$40/month or $120–$350/season) for the same hardware.

> **Why they would choose it.** Because the alert reaches the dispatcher faster and with more usable information (location + image) than a citizen call or a patrol sighting, in terrain where cellular coverage and grid power cannot be assumed, while offering lower total cost of ownership than infrastructure-heavy alternatives. The climate benefit — fewer hectares burned — is the bonus; operational speed, containment, and cost fit drive adoption.

> **What evidence we need next.** Four things: **(1) A1** — the 30-trial smoke test showing ≥ 80% recall per smoke event and ≤ 20% false alerts, including fog/dust/haze look-alikes; **(2) A2** — the two-node 400 m NLOS relay test showing the alert arrives; **(3) A3** — the dispatcher workflow simulation showing the duty dispatcher would act without independent verification, and stating their lead-time and false-alert tolerance; and **(4) A4** — pre-Demo Day procurement verification identifying which CapEx and OpEx budgets (and rules/timelines) can cover installation and the annual fee in USD, refined in Session 8. Only when technical and operational evidence are combined can the Session 6 claim be stated as **Measured** rather than **Expected**.

---

## 5. Change Log

| Version | Date | Change |
|---|---|---|
| 1.0 | 28/11/2026 | Initial Session 7 submission: Business Model Canvas (9 blocks + position map + three circled assumptions), seven Climate Business Case questions answered, theory-of-change connection check with the assumption-dependent link and who can test it, and the short note on payer, choice reason and next evidence |
| 1.1 | 01/12/2026 | Separated CapEx (one-time hardware/installation/grants) and OpEx (annual support/MaaS) lines in Revenue Streams; added Buyer Verification Log & Budget Mapping beside the revenue block with *Unverified — Pending Procurement Check* flags and procurement constraint fields; framed value around TCO and operational risk reduction |
| 1.2 | 01/12/2026 | Added the full 5-stream Revenue & Pricing table (in USD) to Section 1.1b, reconciled scaled unit COGS ($20–$30 at 25% margin) with prototype Edge/Backbone BOMs ($80–$110 / $50–$70), and added a 4-question pre-Demo Day procurement outreach checklist |