🧵 LoomLink

**Voice-first, zero-hallucination agentic commerce for rural Indian handloom weavers.**

- **Live Prototype:** https://starrock7205-pixel.github.io/Loom-Link-/
- **GitHub Repository:** https://github.com/starrock7205-pixel/Loom-Link-

---

## 1. Problem Statement

**Tech4Bharat: GAVS Hackathon 2026 — Theme 07 (Arts, Crafts, Heritage & Talent) | Problem Statement 7.1:**
> *“Artisans and weavers depend on middlemen and rarely reach buyers who value their craft.”*

**The weaver creates the value. The middleman captures the margin.**
- Artisans depend on traders and master weavers for yarn credit, design cues, and market access.
- Conventional e-commerce assumes English literacy, studio photography, SKU cataloguing, and digital confidence.
- The maker’s name, village, and craft story disappear across a 5-hop intermediary chain (`Artisan → Trader / Master Weaver → Wholesaler → Urban Retail → Buyer`).
- Bulk orders are negotiated blindly without retail benchmarks, pushing younger family members out of the craft.

---

## 2. Solution Overview

**LoomLink** is a voice-first, evidence-gated agentic commerce platform where **the weaver keeps the story and the weaver keeps the price**:
- **Vernacular Voice Intake:** Weavers speak craft details in Telugu, Kannada, Hindi, or English—no typing or English cataloguing required.
- **Zero-Hallucination Provenance:** Every claim (GI tag, Handloom Mark, pure silk, natural dye) is strictly gated by physical or documentary evidence.
- **Deterministic Pricing & HITL Control:** Floor prices are computed transparently, explained by **Loom Dost**, and locked only via the primary weaver’s **Artisan Voice-PIN**.
- **Assisted Village Operations:** Local **JanAI Café** operators support studio photography, quality checks, packaging, and dispatch without holding financial authority.

---

## 3. Six-Agent Architecture Diagram

```mermaid
flowchart LR
    V[Vernacular Voice Intake\nTelugu / Kannada / Hindi / English] --> A1[1. Intake & Truth-Checking Agent]
    A1 --> A2[2. Provenance & Verification Agent]
    A2 --> M[(Claim-Evidence Matrix\nVERIFIED / ARTISAN-REPORTED / PENDING / BLOCKED)]
    M --> A3[3. Market-Rate Benchmarking Agent\nDeterministic Floor Price]
    A3 --> A4[4. Buyer Discovery & Negotiation Agent]
    A4 --> A5{5. Human-in-the-Loop\nApproval Agent\nArtisan Voice-PIN}
    A5 -->|Approved| A6[6. JanAI Café Assisted\nOperations Agent]
    A6 --> R[QC, Dispatch & 72h Payout\n+ Provenance Receipt]

    style A5 fill:#B84A39,stroke:#1B2A4A,color:#FFFFFF
    style M fill:#FAF6F0,stroke:#1B2A4A,color:#1B2A4A
```

| # | Agent | Core Responsibility | Guardrail |
| :-: | :--- | :--- | :--- |
| **1** | **Intake & Truth-Checking Agent** | Captures spoken craft attributes in regional voice | Never auto-upgrades stated claims to Verified |
| **2** | **Provenance & Verification Agent** | Assembles Evidence Pack (loom photos, yarn bills, cluster ID) | Blocks unverified GI, Handloom Mark, and silk claims |
| **3** | **Market-Rate Benchmarking Agent** | Computes deterministic floor price and retail benchmarks | Itemizes every rupee in plain language |
| **4** | **Buyer Discovery & Negotiation Agent** | Matches verified listings with boutique and B2B buyers | Cannot accept offers below the artisan floor price |
| **5** | **Human-in-the-Loop Approval Agent** | Enforces Artisan Voice-PIN confirmation | Zero autonomous price or order commitments |
| **6** | **JanAI Café Assisted Operations Agent** | Coordinates local photography, QC, packaging, and dispatch | Logistics support only; no financial authority |

---

## 4. Zero-Hallucination Claim-Evidence Matrix

> **AI must never invent the weaver’s truth.**

GI tags, Handloom Mark, pure silk, natural dye, and handloom claims **cannot be displayed as verified without evidence**.

| Status | Meaning | Enforcement Rule | Example Gate |
| :--- | :--- | :--- | :--- |
| **VERIFIED** | Backed by evidence | Displayed with provenance badge | Loom geo-photo + yarn invoice |
| **ARTISAN-REPORTED** | Stated by the weaver | Preserved in weaver’s words; never silently upgraded | Self-reported weave hours or dye note |
| **PENDING** | Awaiting verification | Queued for JanAI Café or cooperative check | Submitted GI registration ID |
| **BLOCKED** | Unsupported or contradictory | Automatically withheld from buyer listings | Unbacked Handloom Mark claim |

---

## 5. Deterministic Pricing Formula

LoomLink never lets an LLM guess or negotiate a price blindly. Floor prices are computed deterministically from verified inputs:

```text
Production Cost     = Yarn & Zari Cost + Dye / Consumables
Artisan Floor Price = Production Cost + Family Labour Value + Packaging & Local Margin Floor
Net Realization     = Direct Verified Retail Price - (Logistics + Platform / Buyer-Side Service Fee)
```

**Illustrative Gadwal Cotton-Silk Saree Comparison** *(Illustrative model; to be validated in the 90-day pilot)*:

| Metric | Trader-Led Baseline (Illustrative) | LoomLink Direct Model (Illustrative) |
| :--- | :---: | :---: |
| Production / Raw Material Cost | ₹3,200 (yarn) | ₹4,400 (total production cost) |
| Artisan Floor Price | — | **₹5,400** |
| Final / Direct Verified Retail | ₹9,500–₹11,000 | **₹7,800** |
| Artisan Net Realization / Labour | ₹1,200 (~12%) | **₹6,514 (83.5% retail retained)** |
| Modelled Net Labour Uplift | Baseline | **+176% (illustrative)** |

---

## 6. Human-in-the-Loop (HITL) Approval Flow

```mermaid
sequenceDiagram
    participant B as Boutique / B2B Buyer
    participant A4 as Buyer Discovery Agent
    participant LD as Loom Dost (Read-Only)
    participant W as Primary Weaver (Voice-PIN)

    B->>A4: Submits offer (must meet ≥ ₹5,400 floor)
    A4->>LD: Sends offer & rupee breakdown
    LD->>W: Explains offer in Telugu / Kannada / Hindi / EN & highlights button
    Note over LD,W: Loom Dost NEVER scrolls, submits, or approves automatically
    W->>A4: Confirms via Artisan Voice-PIN
```

- **Role-Based Access Control (RBAC):** Younger **Household Handlers** or **JanAI Café Operators** can upload photos and drafts, but only the primary weaver’s **Artisan Voice-PIN** can lock a floor price or accept an order.

---

## 7. Loom Dost Companion

> **Loom Dost explains every rupee in the weaver’s own language.**

- Speaks **Telugu, Kannada, Hindi, or English**
- Highlights the relevant button or price on screen while speaking
- Explains evidence status, GI tag state, floor price, buyer offers, and approvals
- **Never scrolls, submits, approves, or makes decisions automatically**

```text
Loom Dost : “This is your floor price: ₹5,400. Do not accept less unless you choose to.”
Artisan   : “Why ₹5,400?”
Loom Dost : “₹3,200 is yarn. ₹2,200 is your family’s work. ₹350 is delivery.”
```

---

## 8. JanAI Café Assisted Operations Workflow

```text
1. Weaver arrives / requests pickup ──▶ 2. JanAI Café captures studio-lit loom & saree photos
3. Physical QC & yarn/GI document scan ──▶ 4. Evidence Pack attached to listing
5. Buyer order approved via Voice-PIN ──▶ 6. JanAI Café packages & dispatches with provenance receipt
```

---

## 9. Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend & Pitch UI** | React, TypeScript, Vite, Tailwind CSS, Lucide Icons |
| **Voice & Agentic Layer** | Browser Web Speech API, deterministic client-side workflow and pricing engine |
| **Trust & Governance** | 4-State Claim-Evidence Matrix, RBAC (Household Handler / JanAI Café / Artisan Voice-PIN) |
| **Commerce & Deployment** | Browser `localStorage`, static GitHub Pages deployment |

---

## 10. Local Setup Instructions

```bash
# 1. Clone the repository
git clone https://github.com/starrock7205-pixel/Loom-Link-.git
cd Loom-Link-

# 2. Install dependencies
npm install

# 3. Start the development server
npm run dev
```

Open the local URL printed by Vite. `npm run build` creates the static site in `dist/`.
No environment variables, API keys, or external server are required.

---

## 11. Local Demo & Production Rails

- The six-agent commerce demo runs deterministically in the browser; products, evidence, pricing, offers, and the order ledger are stored in `localStorage`.
- Browser-native speech recognition is optional and depends on browser/device support. Text entry and one-click Gadwal, Pochampally, and Mangalgiri presets work without a microphone.
- GI/certificate status is never fetched from an external registry; claims remain pending until the required demo evidence is attached. Market prices are local illustrative estimates, not live market data.
- WhatsApp messaging, payments, settlement, registry lookup, courier tracking, and cross-device sync require production server-side APIs and are not implemented in this static demo.
- All unit economics and cluster baselines are illustrative models pending validation during the 90-day pilot.

---

## 12. 90-Day Pilot Roadmap

> **From Gadwal to a scalable craft-commerce OS.**

| Phase | Timeline | Milestones |
| :--- | :--- | :--- |
| **Phase 1** | **Days 1–30** | Onboard 25–50 households in Gadwal/Narayanpet, conduct field interviews, calibrate voice & pricing |
| **Phase 2** | **Days 31–60** | Publish 100 evidence-backed listings, onboard 5–10 boutique buyers |
| **Phase 3** | **Days 61–90** | Run one cooperative-led bulk-order pilot end to end |

---

## 13. Business Model

**Zero upfront fee for artisans. Sustainable value for the cluster.**

**North Star Metric:** *Artisan net realization per product and percentage of final retail price retained by the artisan household.*

- **Buyer-side service fee** on verified direct orders
- **B2B sourcing fee** for boutique and institutional bulk orders
- **Cooperative / cluster SaaS** for inventory and provenance management
- **ONDC enablement** for interoperable network discovery
- **Premium provenance / traceability** verification packages

---

## 14. Target Impact Metrics *(To Be Validated in 90-Day Pilot)*

| Metric | Target |
| :--- | :---: |
| **Artisan net-realization uplift** | **25–35%** |
| **Return / dispute rate** | **Under 5%** |
| **HITL approval compliance** | **100%** |
| **Artisan payout window** | **Within 72 hours** |

---

## 15. Team

- **Team Name:** **Ryomen Sukuna**
- **Hackathon:** Tech4Bharat: GAVS Hackathon 2026
- **Track:** Theme 07 — Arts, Crafts, Heritage & Talent (Problem Statement 7.1)
- **Live Prototype:** https://starrock7205-pixel.github.io/Loom-Link-/
- **Repository:** https://github.com/starrock7205-pixel/Loom-Link-

---

## 16. License

This project is licensed under the **MIT License** — see the [LICENSE](./LICENSE) file for details.
