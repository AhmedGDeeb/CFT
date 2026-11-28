# Session 7 — Business Model and Customer Value: Homework

**Venture:** SentinelMesh — Monitoring without infrastructure.

**Session date:** Fri 27 Nov 2026

**Trainer:** Dr Amani Mohamed Ali

**Guest speaker:** Paula Quintas — *What we plan, what we do, and how we adapt along the way: climate innovation cases from Brazil*

**Author:** Ahmad Deeb, Nimra Afzaal, Sular Albalkhi, Zaid Aldeen Mohammad Kiki

**Version:** 1.0 — submitted 28/11/2026

**Status:** ✅ Submitted

---

## Homework Task

> Use the climate impact case you developed in Session 6 to explain who would pay for your solution, why they would choose it, and what evidence you need next. Include your canvas and the short note described in the brief.

This README is the submitted answer. It contains:
1. The **Business Model Canvas** (HP LIFE template, blocks filled 1→9).
2. The **seven Climate Business Case questions**, answered against Session 6's impact case.
3. The **theory-of-change connection check** from Paula Quintas's presentation — which link depends on an assumption, and who could help test it.
4. The **short note**: who pays, why they choose us, and the next evidence needed.

---

## 1. Business Model Canvas

Filled using the HP LIFE *Business Models for Entrepreneurs* template, in the numbered order (1 → 9). The canvas is presented twice: as a block-by-block table (for reading) and as a position map (for orientation on the A1 sheet).

### 1.1 Block-by-block

| # | Block | Content |
|---|---|---|
| **1** | **Customer Segments** | **Primary:** Ministry of Emergency and Disaster Management; General Organization for Remote Sensing (GORS/FIRMO); Civil Defence forest-fire operations — the **duty dispatcher** is the named recipient of the alert (Session 2 v1.1). **Secondary:** farmers and agricultural cooperatives; ecological researchers and universities. |
| **2** | **Value Propositions** | **For the duty dispatcher:** an alert from first smoke that arrives faster than a citizen call or a patrol sighting, with a location and an image — measured as T_obs → T_receipt in Session 6. **For agencies:** monitoring that works where cellular coverage and grid power do not. **For farmers and researchers:** the same nodes log herds, wildlife, soil and weather — one deployment, multiple monitoring needs. |
| **3** | **Channels** | Direct engagement with agencies (pilots, tenders such as the UNDP Syria early-detection tender, Nov 2025); UNDP/ICPSD network; university partnerships for field validation; on-site deployment team for installation and training. |
| **4** | **Customer Relationships** | Pilot partnership with a named dispatcher team; training and workflow integration with the operations room; a support/maintenance contract; co-design of the alert format and false-alert tolerance. |
| **5** | **Revenue Streams** | (a) Hardware sale per node pair (Edge + Backbone); (b) annual **monitoring-as-a-service subscription** covering maintenance, hosting and model updates; (c) donor/grant-funded deployments for NGOs. |
| **6** | **Key Resources** | ESP32-CAM/solar node design and firmware; the YOLO smoke model; the mesh + dashboard stack; the deployment and field-support team. |
| **7** | **Key Activities** | Hardware assembly and QA; model training and validation; site survey and deployment; mesh operations and maintenance; alert workflow integration with the dispatcher. |
| **8** | **Key Partners** | Component suppliers (ESP32, solar, batteries); a local university/research partner for field validation; UNDP/ICPSD and climate donors; Civil Defence as operational partner. |
| **9** | **Cost Structure** | Node bill of materials ($80–$110 Edge, $50–$70 Backbone); assembly and QA labour; field deployment and transport; model development and compute; cloud hosting; support and maintenance. |

### 1.2 Position map (A1 sheet orientation)

<table border="1" cellspacing="0" cellpadding="8" width="100%">
  <tr>
    <td width="20%" valign="top"><strong>8 · Key Partners</strong><br>Suppliers, university, UNDP, Civil Defence</td>
    <td width="20%" valign="top"><strong>7 · Key Activities</strong><br>Assemble, validate, deploy, maintain</td>
    <td width="20%" valign="top" rowspan="2"><strong>2 · Value Propositions</strong> <em>(the heart)</em><br>Fast, located, image-backed alert where no infrastructure exists</td>
    <td width="20%" valign="top"><strong>4 · Customer Relationships</strong><br>Pilot with dispatcher team; train; co-design</td>
    <td width="20%" valign="top"><strong>1 · Customer Segments</strong> <em>(start here)</em><br>Agencies; dispatcher; farmers; researchers</td>
  </tr>
  <tr>
    <td valign="top"></td>
    <td valign="top"><strong>6 · Key Resources</strong><br>Node design, model, stack</td>
    <td valign="top"><strong>3 · Channels</strong><br>Direct; UNDP network; universities; field team</td>
    <td valign="top"></td>
  </tr>
  <tr>
    <td colspan="5" valign="top"><strong>9 · Cost Structure</strong> — BOM · assembly · deployment · model dev · hosting · support</td>
  </tr>
  <tr>
    <td colspan="5" valign="top"><strong>5 · Revenue Streams</strong> — hardware sale · annual subscription · donor-funded deployments</td>
  </tr>
</table>

### 1.3 Three circled riskiest assumptions

| Circle | Assumption | Label | Test |
|---|---|---|---|
| ① | Edge camera + YOLO detects smoke at ≥ 80% recall, ≤ 20% false positives at 50–100 m daylight | **A1** | Session 3/4 predefined 30-trial smoke test |
| ② | The duty dispatcher acts on the alert without independent verification | **A3** | Session 4/6 workflow simulation + interview |
| ③ | The agency's procurement budget covers per-node cost and annual subscription | **A4** | Session 8 pricing and cash plan; procurement review |

---

## 2. The Seven Climate Business Case Questions

Checked against the Session 6 impact case (Indicator 1: T_obs → T_receipt in minutes; Indicator 2: hectares burned per event).

| # | Question | SentinelMesh answer |
|---|---|---|
| **1** | **Who hurts, and how?** | The **duty dispatcher** in the Civil Defence forest-fire operations room — a specific role, not a sector. Today they rely on citizen calls and patrol sightings: a fire is reported late, with approximate location and unknown size (Session 2 v1.1 reconstructed incident). Forest agencies, adjacent communities and farmers bear the loss. |
| **2** | **What changes for the planet?** | Reduces **hectares burned per fire event** by shortening T_obs → T_receipt. Baseline: the Session 6 matched-point comparison (same start = first observable smoke, same end = alert received). The 12,000 ha / 2.0 Mt CO₂ figures are **national context only** — source and definition to be verified before use as preventable loss. |
| **3** | **Why would they choose you?** | The buyer's language is **time and containment**, not climate: an alert that reaches the dispatcher before a patrol could, with a location and an image, where cellular and grid power are absent. Climate benefit is the bonus; the operational gain is the sale. |
| **4** | **Who actually pays?** | The **agency** (Ministry / GORS / Civil Defence) pays for deployment and the subscription — not the dispatcher, who is the user. Farmers/researchers may pay per use case, but the primary payer is the institution with a budget line for fire response. |
| **5** | **How does money flow?** | Hardware sale per node pair → annual monitoring subscription → optional donor/grant-funded deployments. The subscription covers maintenance, hosting and model updates; the hardware sale covers the BOM and assembly. |
| **6** | **One partner who unlocks access?** | **Civil Defence as operational partner** — access to the dispatcher team, the incident records, and the pilot site. Without their cooperation the A3 test and the baseline cannot be run. UNDP/ICPSD is the second door for funding and credibility. |
| **7** | **What do you test first?** | **A1** (technical detection) — already scheduled as the Session 3/4 30-trial smoke test. It is the assumption that, if false, invalidates the whole platform, and it is the cheapest to test. A3 and A4 follow on the same hardware and the same partner. |

---

## 3. Theory-of-Change Connection Check (Paula Quintas)

Following Paula Quintas's presentation, each link in the theory of change is checked: which links are assumptions, and who could help test them.

| Link | From → To | Assumption-dependent? | Who could help test it |
|---|---|---|---|
| **L1** | Edge node detects smoke → alert is raised | **Yes — A1** | Ahmad Deeb + independent team observer (Session 3/4 test) |
| **L2** | Alert is raised → alert crosses the mesh to the dashboard | **Yes — A2** (mesh relay) | Field test at 400 m NLOS; component suppliers for antenna modules |
| **L3** | Alert reaches dashboard → dispatcher acts | **Yes — A3** | **Civil Defence duty dispatcher team** (workflow simulation + interview) |
| **L4** | Dispatcher acts → fire is contained sooner → fewer hectares burned | **Yes — depends on L1–L3 plus response capability** | Civil Defence operational data; GFW for hectares (matched definition) |
| **L5** | Fewer hectares burned → climate benefit (avoided emissions, preserved forest) | **Partially — conversion assumption** | Research partner / university; verified GFW and emissions-factor source |

**The connection that most depends on an assumption:** **L3 — dispatcher acts on the alert without independent verification (A3).** It is the link where technology success does not guarantee impact: even a perfect alert fails if the dispatcher waits to send a patrol. It is also the link **Paula Quintas's "adapt along the way" point** applies to most directly — the alert format and trust threshold may need to change after the first pilot.

**Who could help test it:** the **Civil Defence duty dispatcher team** as operational partner, supported by the UNDP/ICPSD network for introductions. The test is the Session 4/6 workflow simulation + structured interview, with the dispatcher's stated lead-time and false-alert tolerance recorded as acceptance criteria.

---

## 4. Short Note — Who Pays, Why They Choose Us, What Evidence Next

> **Who would pay.** The **Ministry of Emergency and Disaster Management / GORS-FIRMO / Civil Defence** pays — the institution with a fire-response budget line — for a node deployment plus an annual monitoring subscription. The **duty dispatcher** is the user, not the payer, and needs their own reason to trust the alert. Farmers and researchers are secondary payers for the same hardware.
>
> **Why they would choose it.** Because the alert reaches the dispatcher faster and with more usable information (location + image) than a citizen call or a patrol sighting, in terrain where cellular coverage and grid power cannot be assumed. The climate benefit — fewer hectares burned — is the bonus; the operational gain is the purchase reason.
>
> **What evidence we need next.** Three things, in order: **(1) A1** — the 30-trial smoke test showing ≥ 80% recall per smoke event and ≤ 20% false alerts, including fog/dust/haze look-alikes; **(2) A2** — the two-node 400 m NLOS relay test showing the alert arrives; **(3) A3** — the dispatcher workflow simulation showing the duty dispatcher would act without independent verification, and stating their lead-time and false-alert tolerance. Only when all three are combined can the Session 6 claim (T_obs → T_receipt, and hectares burned per event) be stated as **Measured** rather than **Expected**. **A4** (procurement budget fit) is the fourth evidence item, priced in Session 8.

---

## 5. Change Log

| Version | Date | Change |
|---|---|---|
| 1.0 | 28/11/2026 | Initial Session 7 submission: Business Model Canvas (9 blocks + position map + three circled assumptions), seven Climate Business Case questions answered, theory-of-change connection check with the assumption-dependent link and who can test it, and the short note on payer, choice reason and next evidence |