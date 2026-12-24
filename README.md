# Awesome CRA Compliance [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of resources for the EU **Cyber Resilience Act** — Regulation (EU) 2024/2847 — covering the regulation itself, harmonised standards, conformity assessment, vulnerability handling, sector-specific guidance, research, tools, and community projects.

[![License: CC0-1.0](https://img.shields.io/badge/License-CC0%201.0-lightgrey.svg)](https://creativecommons.org/publicdomain/zero/1.0/)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

The CRA is the first EU-wide horizontal regulation setting mandatory cybersecurity requirements for all hardware and software products with digital elements placed on the Union market. It entered into force on **10 December 2024**, its reporting obligations have applied since **11 September 2026**, and its full requirements apply from **11 December 2027**. This list gathers the most useful public resources for engineers, assessors, lawyers, and managers working on CRA compliance.

*Last reviewed: 23 December 2026. Status notes on standards, notified bodies, and pending acts reflect that date.*

> **Disclaimer**: This list curates and describes publicly available resources related to the EU Cyber Resilience Act. Paid standards (ISO, IEC, EN, IEEE) and published books are linked to their **official catalogue pages only** and are not hosted in this repository. The PDFs stored in `presentations/` and `docs/eu/` are either (a) official EU publications published under the Commission's reuse policy (Decision 2011/833/EU), or (b) webinar slide decks released publicly by CEN, CENELEC, ETSI, ENISA, or other EU projects. The `Vertical_Standards/` folder holds archived working drafts of the ETSI EN 304-6xx standards as ETSI released them on its public docbox before the 2026 public enquiry; they are superseded, remain © ETSI, and are kept for reference only — use the current drafts linked below. All descriptions are factual summaries for informational purposes.

---

## Start Here

| If you want to… | Go to |
|---|---|
| Understand what the CRA requires and from when | [Official Regulation & Legislation](#official-regulation--legislation) · [Timeline & Milestones](#timeline--milestones) |
| See where things stand today: standards, notified bodies, pending acts | [Timeline & Milestones](#timeline--milestones) |
| Find the standard, drafts, slides, and videos for your product | [ETSI product standards](#vertical-standards-etsi-en-304-6xx-series) · [CEN and CENELEC product standards](#vertical-standards-cen-and-cenelec) |
| Report an actively exploited vulnerability or a severe incident | [Reporting & the Single Reporting Platform](#reporting--the-single-reporting-platform) |
| Know which conformity route applies and whether you need a notified body | [Conformity Assessment Procedures](#conformity-assessment-procedures-modules-a-bc-h) · [Notified Bodies & Accreditation](#notified-bodies--accreditation) |
| Set up SBOMs and vulnerability handling | [SBOM & Transparency](#sbom--transparency) · [Coordinated Vulnerability Disclosure](#coordinated-vulnerability-disclosure) · [Tools](TOOLS.md) |
| Check how the CRA fits with RED, NIS2, the AI Act, and other rules | [Relationship to Other EU Regulation](#relationship-to-other-eu-regulation) |
| Get support as an SME or an open-source project | [EU CRA Cluster Projects](#eu-cra-cluster-projects) · [ENISA Guidelines](#enisa-guidelines) · [Community, Portals & Further Reading](#community-portals--further-reading) |
| Watch an introduction first | [CEN-CENELEC Horizontal Webinars](#cen-cenelec-horizontal-webinars) |

<details>
<summary>Key terms in plain words</summary>

- **CRA** - The Cyber Resilience Act, Regulation (EU) 2024/2847: the EU law that sets cybersecurity requirements for products with digital elements.
- **Product with digital elements** - Any software or hardware product, including its remote data processing solutions, that is placed on the EU market.
- **Essential requirements** - The mandatory requirements in Annex I: Part I covers the security properties of the product, Part II covers how the manufacturer handles vulnerabilities.
- **Important and critical products** - Product categories listed in Annex III (important, Class I and Class II) and Annex IV (critical) that face stricter conformity assessment.
- **Harmonised standard** - A European standard requested by the Commission. Once its reference is published in the Official Journal, following it gives a presumption of conformity with the requirements it covers.
- **M/606** - The Commission's standardisation request asking CEN, CENELEC, and ETSI (the European Standardisation Organisations, ESOs) to write the CRA standards.
- **Conformity assessment** - The procedure by which a manufacturer shows that a product meets the essential requirements, either by self-assessment or with a third party.
- **Notified body** - An independent conformity assessment body that a Member State has notified to carry out third-party assessment.
- **EUCC** - The EU certification scheme based on Common Criteria, set up under the Cybersecurity Act.
- **SBOM** - Software bill of materials: a formal record of the components contained in a product.
- **CVD** - Coordinated vulnerability disclosure: a process for receiving vulnerability reports and publishing fixes in an orderly way.
- **SRP** - The single reporting platform run by ENISA, through which manufacturers send the notifications required by Art. 14.

</details>

---

## Contents

- [The Cyber Resilience Act](#the-cyber-resilience-act)
  - [Official Regulation & Legislation](#official-regulation--legislation)
  - [Commission Guidance & FAQ](#commission-guidance--faq)
  - [Delegated & Implementing Acts](#delegated--implementing-acts)
  - [Timeline & Milestones](#timeline--milestones)
- [Standards & Standardisation](#standards--standardisation)
  - [M/606 Standardisation Request](#m606-standardisation-request)
  - [Horizontal Standards (CEN/CLC JTC 13)](#horizontal-standards-cenclc-jtc-13)
  - [Vertical Standards (ETSI EN 304-6xx series)](#vertical-standards-etsi-en-304-6xx-series)
  - [Vertical Standards (CEN and CENELEC)](#vertical-standards-cen-and-cenelec)
  - [Reference Standards (ISO/IEC, IEC 62443, BSI TR-03183)](#reference-standards-isoiec-iec-62443-bsi-tr-03183)
- [Conformity Assessment & Certification](#conformity-assessment--certification)
  - [EUCC (Common Criteria)](#eucc-common-criteria)
  - [Conformity Assessment Procedures (Modules A, B+C, H)](#conformity-assessment-procedures-modules-a-bc-h)
  - [Notified Bodies & Accreditation](#notified-bodies--accreditation)
- [Vulnerability Handling & Reporting](#vulnerability-handling--reporting)
  - [Reporting & the Single Reporting Platform](#reporting--the-single-reporting-platform)
  - [SBOM & Transparency](#sbom--transparency)
  - [Tools (separate file)](TOOLS.md)
  - [Coordinated Vulnerability Disclosure](#coordinated-vulnerability-disclosure)
  - [ENISA Guidelines](#enisa-guidelines)
- [Product-Category Deep Dives (Webinars & Slides)](#product-category-deep-dives-webinars--slides)
  - [CEN-CENELEC Horizontal Webinars](#cen-cenelec-horizontal-webinars)
  - [ETSI Vertical-Standard Deep Dives (STAN4CRA)](#etsi-vertical-standard-deep-dives-stan4cra)
  - [CRA Standards Unlocked: EU Tour 2026](#cra-standards-unlocked-eu-tour-2026)
  - [Conferences & Other Events 2026](#conferences--other-events-2026)
  - [Short Videos on Individual Standards](#short-videos-on-individual-standards)
  - [Q&A and Workshop Reports](#qa-and-workshop-reports)
- [Relationship to Other EU Regulation](#relationship-to-other-eu-regulation)
- [EU CRA Cluster Projects](#eu-cra-cluster-projects)
- [Books & Long-Form References](#books--long-form-references)
- [Academic & Research](#academic--research)
- [Community, Portals & Further Reading](#community-portals--further-reading)
- [Contributing](#contributing)
- [License](#license)
- [Maintainer](#maintainer)

---

## The Cyber Resilience Act

### Official Regulation & Legislation

The authoritative sources. Always read these before secondary material.

- [Regulation (EU) 2024/2847 — Cyber Resilience Act](https://eur-lex.europa.eu/eli/reg/2024/2847/oj) — The full legal text: 71 articles, 8 annexes. *Essential reading.* Local copy: [`docs/eu/cra-regulation-2024-2847.pdf`](docs/eu/cra-regulation-2024-2847.pdf).
- [Commission Implementing Regulation on important and critical products](https://eur-lex.europa.eu/eli/reg_impl/2025/2392/oj/eng) — Clarifies which product classes fall under Annex III (important, Class I/II) and Annex IV (critical). Local copy: [`docs/eu/important-and-critical-products-regulation.pdf`](docs/eu/important-and-critical-products-regulation.pdf).
- [CRA Impact Assessment (European Commission, 2022)](https://digital-strategy.ec.europa.eu/en/library/cyber-resilience-act-impact-assessment) — The Commission's 4-part impact assessment (main report, annexes, Part 3, summary). Useful for understanding policy rationale behind each obligation.

### Commission Guidance & FAQ

Non-binding but highly influential. Notified bodies and market-surveillance authorities will reference these.

- [Commission guidance on the application of Regulation (EU) 2024/2847 (C/2026/6013)](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=OJ:C_202606013) — The Commission's guidance on applying the CRA, approved as C(2026) 5252 on 27 July 2026 and published in the Official Journal on 17 November 2026 in 257 numbered paragraphs. Non-binding. See also the [Commission announcement](https://digital-strategy.ec.europa.eu/en/library/commission-publishes-new-guidance-support-timely-cyber-resilience-act-implementation). The local copy [`docs/eu/commission-guidance-on-cra-application.pdf`](docs/eu/commission-guidance-on-cra-application.pdf) is the earlier consultation draft, from the Commission's [consultation page](https://ec.europa.eu/info/law/better-regulation/have-your-say/initiatives/16959-Draft-Commission-guidance-on-the-Cyber-Resilience-Act_en).
- [CRA FAQ (European Commission)](https://digital-strategy.ec.europa.eu/en/library/cyber-resilience-act-implementation-frequently-asked-questions) — The Commission services' living FAQ on scope, definitions, timelines, and common manufacturer questions; first published 3 December 2025 and last updated 4 September 2026 (v1.4). The local copy [`docs/eu/cra-faq.pdf`](docs/eu/cra-faq.pdf) is the first, preliminary edition.
- [FAQ on the conformity assessment regime under the CRA (European Commission)](https://digital-strategy.ec.europa.eu/en/library/frequently-asked-questions-implementation-conformity-assessment-regime-under-cyber-resilience-act) — Commission services' answers to 28 questions on notified bodies, accreditation, and Modules B+C and H, published 11 December 2026.
- [Cyber Resilience Act — Implementation (European Commission)](https://digital-strategy.ec.europa.eu/en/factpages/cyber-resilience-act-implementation) — The Commission's implementation timeline, with topic pages on [standardisation](https://digital-strategy.ec.europa.eu/en/policies/cra-standardisation), [reporting obligations](https://digital-strategy.ec.europa.eu/en/policies/cra-reporting), [conformity assessment](https://digital-strategy.ec.europa.eu/en/policies/cra-conformity-assessment), [open source](https://digital-strategy.ec.europa.eu/en/policies/cra-open-source), and [micro, small and medium-sized enterprises](https://digital-strategy.ec.europa.eu/en/policies/cra-msmes).
- [Cyber Resilience Act Requirements Standards Mapping — Joint Research Centre & ENISA Joint Analysis](https://www.enisa.europa.eu/publications/cyber-resilience-act-requirements-standards-mapping) — Joint JRC and ENISA analysis (April 2024) mapping each CRA essential requirement to existing standards and identifying gaps. It predates the M/606 standardisation request and the EN 40000 series, so treat it as background, not as a list of harmonised standards. Local copy: [`docs/eu/cra-requirements-to-standards-mapping.pdf`](docs/eu/cra-requirements-to-standards-mapping.pdf).
- [EU Supply-Chain Toolbox](https://digital-strategy.ec.europa.eu/en/library/toolbox-improve-ict-supply-chain-security) — Commission guidance on supply-chain security due diligence, informs Art. 13(5) and Annex I Part II (1) SBOM. Local copy: [`docs/eu/eu-supply-chain-toolbox.pdf`](docs/eu/eu-supply-chain-toolbox.pdf).

### Delegated & Implementing Acts

- [Standardisation Request M/606 — Implementing Decision C(2025) 618](https://ec.europa.eu/transparency/documents-register/detail?ref=C(2025)618&lang=en) — The mandate of 3 February 2025 asking CEN, CENELEC, and ETSI to draft 41 European standards supporting the CRA; see also the [mandate database entry](https://ec.europa.eu/growth/tools-databases/enorm/mandate/606_en). The local file [`docs/eu/M606-standardisation-request-work-programme.pdf`](docs/eu/M606-standardisation-request-work-programme.pdf) is the ESOs' work programme of 2 April 2025, not the decision itself.
- [Amendment of M/606 — Implementing Decision C(2026) 7861](https://ec.europa.eu/transparency/documents-register/detail?ref=C(2026)7861&lang=en) — Adopted 10 November 2026. Moves the deadline for entries 1 and 15 to 30 November 2026 and for all vertical standards (entries 16–41) to 31 January 2027; entries 2–14 stay at 30 October 2027.
- [Delegated Regulation (EU) 2026/881](https://eur-lex.europa.eu/eli/reg_del/2026/881/oj) — Adopted 11 December 2025 under Art. 14(9) and published 20 April 2026. Sets the conditions under which the CSIRT that first receives a notification may delay passing it on to other CSIRTs.
- [Delegated Regulation (EU) 2026/339 repealing RED Delegated Regulation (EU) 2022/30](https://eur-lex.europa.eu/eli/reg_del/2026/339/oj) — Adopted 16 February 2026 and published 29 April 2026. Repeals the RED cybersecurity requirements for radio equipment (Art. 3(3)(d)-(f) of Directive 2014/53/EU) with effect from 11 December 2027, when the CRA applies in full. The local file [`docs/eu/red-delegated-act-repeal.pdf`](docs/eu/red-delegated-act-repeal.pdf) is the Council cover note of 17 February 2026 transmitting the act.
- **Delegated act on EUCC presumption of conformity** *(pending)* — The Commission's implementation timeline lists, for Q4 2026, a delegated act under Art. 27(9) specifying how the EUCC scheme can be used to demonstrate CRA conformity. It had not been adopted as of 23 December 2026.

### Timeline & Milestones

| Date | Milestone |
|---|---|
| 10 December 2024 | CRA entered into force |
| 28 November 2025 | Implementing Regulation (EU) 2025/2392 adopted (technical descriptions of important and critical products) |
| 11 December 2025 | Delegated Regulation (EU) 2026/881 adopted (published 20 April 2026) |
| 11 June 2026 | Chapter IV applies (Art. 35-51): Member States designate notifying authorities, which can then notify conformity assessment bodies |
| 27 July 2026 | Commission guidance approved (published in the Official Journal on 17 November 2026) |
| 11 September 2026 | Reporting obligations apply (Art. 14: actively exploited vulnerabilities, severe incidents); ENISA Single Reporting Platform operational |
| 10 November 2026 | M/606 deadlines amended by Decision C(2026) 7861 |
| 18 November 2026 | EN 40000-1-1:2026 and EN 40000-1-2:2026 made available by CEN-CENELEC |
| 11 December 2026 | Target date for a sufficient number of notified bodies (Art. 35(2)); none listed in NANDO as of 23 December 2026 |
| Pending | Delegated act on EUCC presumption of conformity (Commission timeline: Q4 2026; not adopted as of 23 December 2026) |
| 31 January 2027 | Revised M/606 deadline for the vertical standards (entries 16–41) |
| 30 October 2027 | M/606 deadline for the remaining horizontal standards (entries 2–14) |
| 11 December 2027 | All other obligations apply — full CE marking requirement; reporting obligations of open-source software stewards also start |
| Until 10 December 2027 | RED cybersecurity requirements (Delegated Regulation (EU) 2022/30) remain applicable to in-scope radio equipment; repealed from 11 December 2027 |

---

## Standards & Standardisation

### M/606 Standardisation Request

The M/606 mandate lists **41 standards to be drafted**: entries 1–14 are horizontal standards on product properties, entry 15 is the horizontal standard on vulnerability handling, and entries 16–41 are vertical (product-specific) standards for the Annex III and Annex IV categories. A harmonised standard creates a presumption of conformity with the CRA essential requirements it covers (Art. 27) only once its reference is published in the Official Journal. **As of 23 December 2026 no CRA standard had been cited there.**

- [STAN4CRA Portal](https://www.stan4cra.eu) — The official tracking portal where CEN, CENELEC, and ETSI publish development progress of every CRA harmonised standard. *Bookmark this.*
- [CYBERSTAND Project](https://cyberstand.eu) — EU-funded initiative onboarding 200+ experts to contribute to CRA standards; tracks expert participation and working-group outputs.

### Horizontal Standards (CEN/CLC JTC 13)

The `EN 40000-1-x` family is developed by CEN-CLC/JTC 13 WG 9 and applies across all CRA products. Each title links to the standard's project record in the [CEN-CENELEC standards database](https://standards.cencenelec.eu/), which opens at the table with its status and dates (checked on 23 December 2026). For a plain overview of the series, see the [STAN4CRA page on CEN-CLC/JTC 13](https://www.stan4cra.eu/cenclcjtc13).

- [EN 40000-1-1:2026 — Vocabulary](https://standards.cencenelec.eu/ords/f?p=205:110:::::FSP_PROJECT,FSP_LANG_ID:82349,25&cs=16635E5B87CB4221D8FFC1A74EC94EC6B#DASHBOARD_LISTPROJECT) - Terms and definitions for the series. Published; available since 18 November 2026, with no Official Journal citation expected. *Paid standard.* Draft edition: [DIN Media](https://www.dinmedia.de/en/draft-standard/din-en-40000-1-1/399664868).
- [EN 40000-1-2:2026 — Principles, product risk management, and lifecycle activities](https://standards.cencenelec.eu/ords/f?p=205:110:::::FSP_PROJECT,FSP_LANG_ID:81335,25&cs=12AE5EC727F6FE08205C3342F485FB073#DASHBOARD_LISTPROJECT) - Supports M/606 entry 1 (risk-based design, development, and production; Annex I Part I point 1). Published; available since 18 November 2026, with no Official Journal citation expected according to the CEN record. *Paid standard.* Draft edition: [DIN Media](https://www.dinmedia.de/en/draft-standard/din-en-40000-1-2/399705978).
- [FprEN 40000-1-3:2026 — Vulnerability handling](https://standards.cencenelec.eu/ords/f?p=205:110:::::FSP_PROJECT,FSP_LANG_ID:81343,25&cs=15781C8F1FFD5C2E76320E51B347858F5#DASHBOARD_LISTPROJECT) - Supports M/606 entry 15 and Annex I Part II: vulnerability management, SBOM, coordinated disclosure, security updates. Under approval; CEN lists ratification for 18 January 2027 and availability for 24 February 2027, with Official Journal citation expected. *Final draft.* Draft edition: [DIN Media](https://www.dinmedia.de/en/draft-standard/din-en-40000-1-3/398007938). Short video: [CYBERSTAND](https://www.youtube.com/watch?v=jzLPyJ1SApg).
- [prEN 40000-1-4 — Generic security requirements](https://standards.cencenelec.eu/ords/f?p=205:110:::::FSP_PROJECT,FSP_LANG_ID:81344,25&cs=1A90D9968817B7D255241F6840183BB3A#DASHBOARD_LISTPROJECT) - Supports M/606 entries 2–14, the security requirements of Annex I Part I point 2(a)–(m). Under drafting; M/606 deadline 30 October 2027. *Draft.*

### Vertical Standards (ETSI EN 304-6xx series)

Per-product-category standards under ETSI TC CYBER (working group EUSR), covering 17 of the **Annex III (Important products)** categories. ETSI opened the public enquiry on all 17 on 13 August 2026 ([press release](https://www.etsi.org/newsroom/press-releases/etsi-launches-approval-process-for-17-european-standards-supporting-the-cyber-resilience-act/)); the enquiry drafts (V1.0.x, July–August 2026) are in the ETSI deliver area linked from each entry. None is yet a published EN or cited in the Official Journal; the revised M/606 deadline is 31 January 2027. Final versions will be published at no cost via the [ETSI standards portal](https://www.etsi.org/standards).

> 📥 **Latest working drafts are publicly downloadable** from the ETSI docbox at **<https://docbox.etsi.org/CYBER/EUSR/Open>**. In December 2026 it held drafts after public enquiry (dated November–December 2026) for EN 304 618, 619, 622, 623, 627, 635, and 636. The `Vertical_Standards/` folder of this repository holds older pre-enquiry drafts, kept for reference only.

| Standard | Product | Class | Status, December 2026 | Deep-dive session | Short video |
|---|---|---|---|---|---|
| [EN 304 617](https://www.etsi.org/deliver/etsi_en/304600_304699/304617/) | Browsers | I | Enquiry draft | 29 Jan 2026: [video](https://www.youtube.com/watch?v=RTYrnjoqzaw) · [slides](presentations/Browsers%20Deep%20Dive%20Session%20With%20Two%20Dans.pdf) | [video](https://www.youtube.com/watch?v=HGmWViyErk0) · [with 618](https://www.youtube.com/watch?v=u28ncZlznlA) |
| [EN 304 618](https://www.etsi.org/deliver/etsi_en/304600_304699/304618/) | Password Managers | I | After enquiry: V1.0.1, 14 Dec 2026 | 19 Jan 2026: [video](https://www.youtube.com/watch?v=IJC-70wlRHA) · [slides](presentations/Deep%20Dive%20Session%20on%20Password%20Managers.pdf) | [with 617](https://www.youtube.com/watch?v=u28ncZlznlA) |
| [EN 304 619](https://www.etsi.org/deliver/etsi_en/304600_304699/304619/) | Antivirus / Antimalware | I | After enquiry: V1.0.3, 18 Nov 2026 | 29 Jan 2026: [video](https://www.youtube.com/watch?v=LEF9kcAkn5I) · [slides](presentations/Cybersecurity%20requirements%20for%20software%20that%20searches%20for,%20removes,%20or%20quarantines%20malicious%20software.%20Deep%20Dive%20Session.pdf) | [video](https://www.youtube.com/watch?v=T8vIgLbMWDg) |
| [EN 304 620](https://www.etsi.org/deliver/etsi_en/304600_304699/304620/) | VPN Products | I | Enquiry draft | 15 Jan 2026: [video](https://www.youtube.com/watch?v=JXll0Qw0Yp4) · [slides](presentations/Deep%20Dive%20Session%20on%20VPNs.pdf) | [video](https://www.youtube.com/watch?v=eDmzea-042k) |
| [EN 304 621](https://www.etsi.org/deliver/etsi_en/304600_304699/304621/) | Network Management Systems | I | Enquiry draft | 29 Jan 2026: [video](https://www.youtube.com/watch?v=Q8Pp3mk1Ne8) · [slides](presentations/Deep%20Dive%20Session%20on%20Network%20Management%20Systems%20\(NMS\).pdf) | — |
| [EN 304 622](https://www.etsi.org/deliver/etsi_en/304600_304699/304622/) | SIEM Systems | I | After enquiry: V1.0.1, 24 Nov 2026 | 26 Jan 2026: [video](https://www.youtube.com/watch?v=3PKGpO0Fs-I) · [slides](presentations/Cybersecurity%20requirements%20for%20security%20information%20and%20event%20management%20\(SIEM\)%20systems.pdf) | [video](https://www.youtube.com/watch?v=mPVKEk1UtTI) |
| [EN 304 623](https://www.etsi.org/deliver/etsi_en/304600_304699/304623/) | Boot Managers | I | After enquiry: V1.0.0, 23 Nov 2026 | 19 Jan 2026: [video](https://www.youtube.com/watch?v=pVeg70coS5s) · [slides](presentations/EN%20304%20623%20%20Boot%20Managers%20Deep%20Dive%20Session.pdf) | [video](https://www.youtube.com/watch?v=KdQWT5BwYmQ) |
| [EN 304 624](https://www.etsi.org/deliver/etsi_en/304600_304699/304624/) | PKI & Digital Certificate Issuance Software | I | Enquiry draft | 15 Jan 2026: [video](https://www.youtube.com/watch?v=Jq1D0VexKVc) · [slides](presentations/Deep%20Dive%20Session%20on%20PKI%20and%20digital%20certificate%20issuance%20software.pdf) | [video](https://www.youtube.com/watch?v=3RZPJIzJg88) |
| [EN 304 625](https://www.etsi.org/deliver/etsi_en/304600_304699/304625/) | Physical & Virtual Network Interfaces | I | Enquiry draft | 29 Jan 2026: [video](https://www.youtube.com/watch?v=SDeJE2Uf96k) · [slides](presentations/Deep%20Dive%20Session%20on%20Physical%20and%20Virtual%20Network%20Interfaces.pdf) | — |
| [EN 304 626](https://www.etsi.org/deliver/etsi_en/304600_304699/304626/) | Operating Systems | I | Enquiry draft | 26 Jan 2026: [video](https://www.youtube.com/watch?v=ByQSbsXCtdA) · [slides](presentations/Cybersecurity%20requirements%20for%20Operating%20Systems%20Deep%20Dive%20Session.pdf) | [video](https://www.youtube.com/watch?v=J2jBaANBZD0) |
| [EN 304 627](https://www.etsi.org/deliver/etsi_en/304600_304699/304627/) | Routers, Modems and Switches | I | After enquiry: V1.0.2, 14 Dec 2026 | 17 Dec 2025: [video](https://www.youtube.com/watch?v=j5ND5vv8wZc) · [slides](presentations/Cybersecurity%20requirements%20for%20routers,%20modems%20intended%20for%20the%20connection%20to%20the%20internet,%20and%20switches%20Deep%20Dive%20Session.pdf) | [video](https://www.youtube.com/watch?v=SzkXlb3hThU) |
| [EN 304 631](https://www.etsi.org/deliver/etsi_en/304600_304699/304631/) | Smart Home Virtual Assistants | I | Enquiry draft | 9 Feb 2026: [video](https://www.youtube.com/watch?v=TyEIeUX2u-M) · [slides](presentations/Deep%20dive%20session%20Consumer%20IoT%20Vertical%20Standards.pdf) (joint consumer IoT session) | — |
| [EN 304 632](https://www.etsi.org/deliver/etsi_en/304600_304699/304632/) | Smart Home Security Products | I | Enquiry draft | 9 Feb 2026: [video](https://www.youtube.com/watch?v=TyEIeUX2u-M) · [slides](presentations/Deep%20dive%20session%20Consumer%20IoT%20Vertical%20Standards.pdf) (joint consumer IoT session) | — |
| [EN 304 633](https://www.etsi.org/deliver/etsi_en/304600_304699/304633/) | Connected Toys | I | Enquiry draft | 9 Feb 2026: [video](https://www.youtube.com/watch?v=TyEIeUX2u-M) · [slides](presentations/Deep%20dive%20session%20Consumer%20IoT%20Vertical%20Standards.pdf) (joint consumer IoT session) | — |
| [EN 304 634](https://www.etsi.org/deliver/etsi_en/304600_304699/304634/) | Personal Wearables | I | Enquiry draft | 9 Feb 2026: [video](https://www.youtube.com/watch?v=TyEIeUX2u-M) · [slides](presentations/Deep%20dive%20session%20Consumer%20IoT%20Vertical%20Standards.pdf) (joint consumer IoT session) | [video](https://www.youtube.com/watch?v=HCvMHm_kS7c) |
| [EN 304 635](https://www.etsi.org/deliver/etsi_en/304600_304699/304635/) | Virtualisation and Containers | II | After enquiry: V1.0.9, 30 Oct 2026 | — | [video](https://www.youtube.com/watch?v=2OxVkhEitWY) |
| [EN 304 636](https://www.etsi.org/deliver/etsi_en/304600_304699/304636/) | Firewalls, IDS/IPS | II | After enquiry: V1.0.1, 14 Dec 2026 | 22 Dec 2025: [video](https://www.youtube.com/watch?v=XqSl61ud3PA) · [slides](presentations/Deep%20Dive%20Session%20on%20Firewalls.pdf) | — |

**How to read the table.** *Class* is the Annex III class of important products: under Art. 32, a Class I product may use self-assessment only where harmonised standards, common specifications, or a certification scheme are fully applied, while a Class II product always needs third-party assessment. *Enquiry draft* is the version sent out for public comment in 2026; *after enquiry* is the committee's revised draft, which is not yet final. Deep-dive sessions were run by STAN4CRA and ETSI between December 2025 and February 2026, and their slide decks are mirrored in `presentations/`. Short videos are from the [CYBERSTAND YouTube channel](https://www.youtube.com/@CYBERSTANDEU), published in late November and December 2026.
<details>
<summary>Scope notes for each ETSI standard (17)</summary>

- [EN 304-617 — Browsers](https://www.etsi.org/deliver/etsi_en/304600_304699/304617/) - Cybersecurity requirements for standalone and embedded browsers. *Class I Important product. Free draft.*
- [EN 304-618 — Password Managers](https://www.etsi.org/deliver/etsi_en/304600_304699/304618/) - Requirements for password manager products; covers credential storage, master-password handling, browser-integration threats. *Class I Important product.*
- [EN 304-619 — Antivirus / Antimalware](https://www.etsi.org/deliver/etsi_en/304600_304699/304619/) - Cybersecurity requirements for software that searches for, removes, or quarantines malicious software. *Class I Important product.*
- [EN 304-620 — VPN Products](https://www.etsi.org/deliver/etsi_en/304600_304699/304620/) - Requirements for products with the function of virtual private network. *Class I Important product.*
- [EN 304-621 — Network Management Systems](https://www.etsi.org/deliver/etsi_en/304600_304699/304621/) - Cybersecurity requirements for network management systems. *Class I Important product.*
- [EN 304-622 — SIEM Systems](https://www.etsi.org/deliver/etsi_en/304600_304699/304622/) - Security information and event management system requirements. *Class I Important product.*
- [EN 304-623 — Boot Managers](https://www.etsi.org/deliver/etsi_en/304600_304699/304623/) - Requirements for boot managers including UEFI firmware and multi-stage boot loaders. *Class I Important product.*
- [EN 304-624 — PKI & Digital Certificate Issuance Software](https://www.etsi.org/deliver/etsi_en/304600_304699/304624/) - Public-key infrastructure and certificate issuance software. *Class I Important product.*
- [EN 304-625 — Physical & Virtual Network Interfaces](https://www.etsi.org/deliver/etsi_en/304600_304699/304625/) - Cybersecurity for physical and virtual network interface products. *Class I Important product.*
- [EN 304-626 — Operating Systems](https://www.etsi.org/deliver/etsi_en/304600_304699/304626/) - CRA requirements for operating systems. *Class I Important product.*
- [EN 304-627 — Routers, Modems and Switches](https://www.etsi.org/deliver/etsi_en/304600_304699/304627/) - Covers internet-facing routers, modems, and switches. *Class I Important product.*
- [EN 304-631 — Smart Home Virtual Assistants](https://www.etsi.org/deliver/etsi_en/304600_304699/304631/) - Requirements for voice assistants and smart-home hubs. *Class I Important product.*
- [EN 304-632 — Smart Home Security Products](https://www.etsi.org/deliver/etsi_en/304600_304699/304632/) - Cameras, smart locks, alarm devices. *Class I Important product.*
- [EN 304-633 — Connected Toys](https://www.etsi.org/deliver/etsi_en/304600_304699/304633/) - Children's products with digital elements (Annex III item 18; Recital 10). *Class I Important product.*
- [EN 304-634 — Personal Wearables](https://www.etsi.org/deliver/etsi_en/304600_304699/304634/) - Smartwatches, fitness trackers, other wearables. *Class I Important product.*
- [EN 304-635 — Virtualisation and Containers](https://www.etsi.org/deliver/etsi_en/304600_304699/304635/) - Requirements for hypervisors and container runtimes. *Class II Important product.*
- [EN 304-636 — Firewalls, IDS/IPS](https://www.etsi.org/deliver/etsi_en/304600_304699/304636/) - Class II Important-product standard.

</details>

### Vertical Standards (CEN and CENELEC)

The remaining M/606 vertical entries, plus industrial (OT) profiles that parallel several ETSI standards, are drafted in CEN and CENELEC committees. Numbers and titles follow the [STAN4CRA topics page](https://www.stan4cra.eu/topic); all were drafts at the time of writing.

| Standard | Product category | CRA category | Committee | Webinars and deep dives | Short video |
|---|---|---|---|---|---|
| [prEN 40000-10](https://www.stan4cra.eu/centc244) | Identity management systems and privileged access management software and hardware, including authentication and access control readers and biometric readers | Important, Class I | CEN/TC 224 | Webinar, 25 Feb 2026: [video](https://www.youtube.com/watch?v=mdldrP3Dq1M) · [slides](presentations/2026-02-25-webinar_cra-standards-unlocked-cybersecurity-requirements-for-identity-management-systems.pdf)<br>Deep dive, 18 Mar 2026: [video](https://www.youtube.com/watch?v=sPnvxDujEVg) · [slides](presentations/2026-03-18_cra_unlocked_cybersecurity_requirements_deep-dive_tc224wg17_cra.pdf) | [video](https://www.youtube.com/watch?v=1s1jQNfoUGg) |
| [prEN 40000-11](https://www.stan4cra.eu/centc244) | Hardware devices with security boxes | Critical (Annex IV) | CEN/TC 224 WG 17 | Webinar, 8 Jan 2026: [event page](https://www.cencenelec.eu/news-events/events/2026/2026-01-08-cra-standards-unlocked/) · [slides](presentations/cra-standards-unlocked-cybersecurity-requirements-for-hardware-devices-with-security-boxes.pdf) · [Q&A](presentations/qa-report-0108.pdf)<br>Deep dive, 22 Jan 2026: [video](https://www.youtube.com/watch?v=mprdi2RSoww) · [slides](presentations/cra-standards-unlocked_deep-dive_cybersecurity-requirements-for-hardware-devices-with-security-boxes.pdf) | [video](https://www.youtube.com/watch?v=Jd9E0V3DqyA) |
| [Number not yet assigned](https://www.stan4cra.eu/cenclcjtc13) | Smart meter gateways within smart metering systems | Critical (Annex IV) | CEN-CLC/JTC 13 WG 6 | Webinar, 23 Feb 2026: [video](https://www.youtube.com/watch?v=z4aCSxbHdOU) · [slides](presentations/2026-02-23_cra-standards-unlocked-cybersecurity-requirements-for-smgw_final.pdf) · [Q&A](presentations/q-a_report_webinar_cra_unlocked_smart_meter_gateways_2026-02-23.pdf)<br>Deep dive part 1, 2 Mar 2026: [video](https://www.youtube.com/watch?v=oFdbyRgf7d4) · [slides](presentations/2026-03-02_deepdive_part1-smartmeter-gateways.pdf) | [video](https://www.youtube.com/watch?v=YFYwiTI3XQc) |
| [prEN 50764](https://www.stan4cra.eu/clctc47x) | Platforms of smartcards and similar devices, including secure elements | Critical (Annex IV) | CLC/TC 47X WG 3 | — | [video](https://www.youtube.com/watch?v=bHrXZlyZmig) |
| [Number not shown on STAN4CRA](https://www.stan4cra.eu/centc244) | Smartcard applications, similar devices, and secure elements (companion to prEN 50764) | Critical (Annex IV) | CEN/TC 224 WG 17 | Webinar, 25 Jul 2025: [video](https://www.youtube.com/watch?v=zyVaaW0bNs4) · [slides](presentations/2025-07-25_webinar_cra-standards-unlocked-navigating-smartcards-secure-element-compliance-under-cra.pdf) · [rapporteur's slides](presentations/2025-07-25_ivan_tc224wg17_cra_v41_webinar.pdf)<br>Deep dive, 13 Oct 2025: [video](https://www.youtube.com/watch?v=_C9HGqBT6qw) · [slides](presentations/2025-10-13_webinar_cra-standards-unlocked-navigating-smartcards-secure-element-compliance-under-cra.pdf) · [Q&A](presentations/q-a_report_webinar_cra_unlocked_deep_dive_2025-10-13.pdf) | [video, titled prEN 18330](https://www.youtube.com/watch?v=6Rgxoaml5qY) |
| [prEN 50765](https://www.stan4cra.eu/clctc47x) | Microprocessors and microcontrollers with security-related functionalities | Important, Class I | CLC/TC 47X | — | — |
| [prEN 50766](https://www.stan4cra.eu/clctc47x) | Tamper-resistant microprocessors and microcontrollers | Important, Class II | CLC/TC 47X | — | — |
| [prEN 50767](https://www.stan4cra.eu/clctc47x) | ASICs and FPGAs with security-related functionalities | Important, Class I | CLC/TC 47X | — | — |
| [EN IEC 62443-4-1:2018/prAA and EN IEC 62443-4-2:2019/prAA](https://www.stan4cra.eu/clctc65x) | Industrial (OT) components: draft European amendments that STAN4CRA lists as the common basis for the industrial variants of the VPN, network management, SIEM, network interface, router, and firewall categories | Important, Class I and II | CLC/TC 65X WG 3 | Webinar, 9 Sep 2025: [video](https://www.youtube.com/watch?v=fClHoC_t44E) · [slides](presentations/2025-09-08_webinar_unlocking_cra_iec62443-series-for-cra.pdf)<br>Webinar on ACS technical requirements, 7 May 2026: [video](https://www.youtube.com/watch?v=95SaOfdWmHU) · [slides](https://www.cencenelec.eu/media/CEN-CENELEC/Events/Webinars/2026/2026-05-07_cra_unlocked_clc-tc65x-wg3-acs-technical-requirements.pdf)<br>Deep dive on ACS component requirements, 18 May 2026: [event page](https://www.stan4cra.eu/event-details/cra-standards-unlocked-deep-dive-session-technical-component-requirements-for-acs), no recording published | [video](https://www.youtube.com/watch?v=ZLCl3z8Lusw) |
| [prEN 50770-1 to -6](https://www.stan4cra.eu/clctc65x) | Security profiles for operational technology based on EN IEC 62443: firewalls and IDS/IPS (-1), network management systems (-2), physical and virtual network interfaces (-3), VPN (-4), routers, modems, and switches (-5), SIEM (-6) | Important, Class I and II | CLC/TC 65X WG 3 | — | — |

See also the [AFNOR workshop of 9 December 2026](#conferences--other-events-2026) on the CLC/TC 47X standards.

<details>
<summary>Scope notes for each CEN and CENELEC standard (9)</summary>

- [prEN 40000-10 — Identity management systems and privileged access management](https://www.stan4cra.eu/centc244) - Covers identity management systems, privileged access management software and hardware, and authentication and access control readers, including biometric readers. *CEN/TC 224. Class I Important product. Draft.*
- [prEN 40000-11 — Hardware devices with security boxes](https://www.stan4cra.eu/centc244) - Requirements for hardware devices with a physical envelope for secure storage and cryptographic operations. *CEN/TC 224 WG 17. Critical product (Annex IV). Draft.*
- [Smart meter gateways (number not yet assigned)](https://www.stan4cra.eu/cenclcjtc13) - Cybersecurity requirements for smart meter gateways within smart metering systems. *CEN-CLC/JTC 13 WG 6. Critical product (Annex IV). Draft.*
- [prEN 50764 — Platforms of smartcards and similar devices, including secure elements](https://www.stan4cra.eu/clctc47x) - Hardware platform requirements; a companion standard on smartcard applications is drafted by CEN/TC 224 WG 17. *CLC/TC 47X WG 3. Critical product (Annex IV). Draft.*
- [prEN 50765 — Microprocessors and microcontrollers with security-related functionalities](https://www.stan4cra.eu/clctc47x) - *CLC/TC 47X. Class I Important product. Draft.*
- [prEN 50766 — Tamper-resistant microprocessors and microcontrollers](https://www.stan4cra.eu/clctc47x) - *CLC/TC 47X. Class II Important product. Draft.*
- [prEN 50767 — ASICs and FPGAs with security-related functionalities](https://www.stan4cra.eu/clctc47x) - *CLC/TC 47X. Class I Important product. Draft.*
- [EN IEC 62443-4-1:2018/prAA and EN IEC 62443-4-2:2019/prAA](https://www.stan4cra.eu/clctc65x) - Draft European amendments to the two IEC 62443 component standards, listed by STAN4CRA as the common basis for the industrial variants of the VPN, network management, SIEM, network interface, router, and firewall categories. *CLC/TC 65X WG 3. Draft.*
- [prEN 50770-1 to -6 — Security for Operational Technologies: security profiles](https://www.stan4cra.eu/clctc65x) - Six OT security profiles based on EN IEC 62443: firewalls and IDS/IPS (-1), network management systems (-2), physical and virtual network interfaces (-3), VPN (-4), routers, modems, and switches (-5), and SIEM (-6). *CLC/TC 65X WG 3. Draft.*

</details>

### Reference Standards (ISO/IEC, IEC 62443, BSI TR-03183)

These standards are widely referenced by CRA guidance but are **not** the harmonised standards themselves. They provide methodology and good practice. All are **copyrighted** — purchase from the official catalogue.

- [IEC 62443-4-1 — Secure product development lifecycle](https://webstore.iec.ch/publication/33615) - Process requirements for developing secure industrial products. Often cited as the operational backbone for Annex I Part I (1) security-by-design. *Paid standard.*
- [IEC 62443-4-2 — Technical security requirements for IACS components](https://webstore.iec.ch/publication/34421) - Component-level security requirements for industrial control products; informs prEN 40000-1-4 security controls. *Paid standard.*
- [ISO/IEC 27005:2022 — Information security risk management](https://www.iso.org/standard/80585.html) - Methodology for information-security risk assessment referenced by Art. 13(2) risk-assessment obligation. *Paid standard.*
- [ISO/IEC 29147:2018 — Vulnerability disclosure](https://www.iso.org/standard/72311.html) - Framework for handling external vulnerability reports; CRA Annex I Part II (5) CVD reference. *Paid standard.*
- [ISO/IEC 30111:2019 — Vulnerability handling processes](https://www.iso.org/standard/69725.html) - Internal vulnerability-handling process requirements; paired with 29147 for full CVD lifecycle. *Paid standard.*
- [ISO/IEC 27036-3:2023 — Supply-chain ICT security](https://www.iso.org/standard/78906.html) - Information security for ICT supplier relationships; maps to Art. 13(5) third-party diligence. *Paid standard.*
- [ISO/IEC TR 5895:2022 — Vulnerability disclosure guidance](https://www.iso.org/standard/81981.html) - Explanatory companion to 29147/30111. *Paid standard.*
- [ISO/IEC 27001:2022 — Information security management](https://www.iso.org/standard/27001) - Organisation-level ISMS; referenced by CRA conformity assessment for manufacturer quality processes. *Paid standard.*
- [ETSI TS 102 165-1 — Threat, vulnerability, risk analysis (TVRA)](https://www.etsi.org/deliver/etsi_ts/102100_102199/10216501/) - ETSI methodology for security analysis of communication systems. *Free download from ETSI.*
- [BSI TR-03183-1 — Cyber Resilience Requirements for Manufacturers and Products](https://www.bsi.bund.de/EN/Themen/Unternehmen-und-Organisationen/Standards-und-Zertifizierung/Technische-Richtlinien/TR-nach-Thema-sortiert/tr03183/TR-03183_node.html) - German Federal Office for Information Security's technical guideline — Part 1: general requirements; structured companion to CRA Annex I. *Free download.*
- [BSI TR-03183-2 — Software Bill of Materials (SBOM)](https://www.bsi.bund.de/EN/Themen/Unternehmen-und-Organisationen/Standards-und-Zertifizierung/Technische-Richtlinien/TR-nach-Thema-sortiert/tr03183/TR-03183_node.html) - Part 2: SBOM requirements and formats. *Free download; authoritative for Annex I Part II (1).*
- [BSI TR-03183-3 — Vulnerability Disclosure & Reporting](https://www.bsi.bund.de/EN/Themen/Unternehmen-und-Organisationen/Standards-und-Zertifizierung/Technische-Richtlinien/TR-nach-Thema-sortiert/tr03183/TR-03183_node.html) - Part 3: vulnerability reporting; directly maps to CRA Art. 14 and Annex I Part II. *Free download.*

---

## Conformity Assessment & Certification

### EUCC (Common Criteria)

Under Art. 27(8), a product certified under a European cybersecurity certification scheme is presumed to conform to the essential requirements that the certificate covers. Art. 27(9) empowers the Commission to specify by delegated act which schemes can be used; a certificate at assurance level "substantial" or higher then removes the need for third-party conformity assessment for the corresponding requirements. The delegated act for the EUCC scheme was still pending as of 23 December 2026 (see [Delegated & Implementing Acts](#delegated--implementing-acts)). Critical products (Annex IV: hardware devices with security boxes, smart-meter gateways, smartcards) can additionally be required by delegated act under Art. 8(1) to obtain such a certificate.

- [Regulation (EU) 2024/482 — EUCC Scheme](https://eur-lex.europa.eu/eli/reg_impl/2024/482/oj) - The implementing regulation establishing the EUCC scheme under the Cybersecurity Act.
- [ENISA — CRA Implementation via EUCC (Jan 2025)](https://certification.enisa.europa.eu/publications/cyber-resilience-act-implementation-eucc-and-its-applicable-technical-elements_en) - ENISA's authoritative 128-page report mapping EUCC (TOE, SFRs, SARs, Protection Profiles, ITSEFs, CABs) to CRA Annex I requirements. *Essential for any manufacturer choosing EUCC as the CRA conformity route.* Local copy: [`docs/eu/enisa-cra-implementation-via-eucc.pdf`](docs/eu/enisa-cra-implementation-via-eucc.pdf).
- [ENISA — [ANNEX] CRA Implementation via EUCC — Detailed Mapping Tables](https://certification.enisa.europa.eu/publications/cyber-resilience-act-implementation-eucc-and-its-applicable-technical-elements_en) - Companion annex with row-by-row mapping of each Annex I requirement to specific SFRs/SARs. Local copy: [`docs/eu/enisa-cra-implementation-via-eucc-annex-mapping-tables.pdf`](docs/eu/enisa-cra-implementation-via-eucc-annex-mapping-tables.pdf).
- [ENISA — EUCC Vulnerability Management Guidelines v1.1](https://certification.enisa.europa.eu/publications/eucc-guidelines-vulnerability-management-and-disclosure-and-eccg-opinion_en) - How EUCC-certified products must handle vulnerability management during the certification-maintenance period. Local copy: [`docs/eu/enisa-eucc-vulnerability-management-guidelines-v1.1.pdf`](docs/eu/enisa-eucc-vulnerability-management-guidelines-v1.1.pdf).
- [ISO/IEC 15408 (Common Criteria)](https://www.iso.org/standard/72891.html) - The international standard underlying EUCC. *Paid standard.*
- [ISO/IEC 18045 (CEM — Common Evaluation Methodology)](https://www.iso.org/standard/72889.html) - How evaluators actually test CC Targets of Evaluation. *Paid standard.*

### Conformity Assessment Procedures (Modules A, B+C, H)

- [Commission Blue Guide on the implementation of product rules](https://single-market-economy.ec.europa.eu/news/blue-guide-implementation-product-rules-2022-published-2022-06-29_en) - Reference document explaining Module A (self-assessment), Module B+C (EU-type examination), Module H (full quality assurance) as used under the CRA.
- [Module H under the CRA — Eurosmart](https://www.eurosmart.com/cyberact-conference-why-full-quality-assurance-module-h-is-a-strategic-path-to-cra-compliance/) - Industry briefing on the full quality-assurance route.

### Notified Bodies & Accreditation

Chapter IV of the CRA (notification of conformity assessment bodies) has applied since 11 June 2026, and Art. 35(2) asks Member States to strive for a sufficient number of notified bodies by 11 December 2026. **As of 23 December 2026 the NANDO database listed no notified body for Regulation (EU) 2024/2847.**

- [Commission — CRA conformity assessment page](https://digital-strategy.ec.europa.eu/en/policies/cra-conformity-assessment) - Overview of the conformity assessment regime and the notification process, with links to the designated notifying authorities.
- [FAQ on the conformity assessment regime under the CRA (European Commission)](https://digital-strategy.ec.europa.eu/en/library/frequently-asked-questions-implementation-conformity-assessment-regime-under-cyber-resilience-act) - Commission services' FAQ of 11 December 2026 on notified bodies, accreditation, and Modules B+C and H. It states that a lack of notified-body capacity creates no exemption and no fallback to internal control where third-party assessment is required.
- [ENISA — Technical Competence Requirements for CRA Notified Bodies](https://www.enisa.europa.eu/publications/technical-competence-requirements-for-cra-notified-bodies) - Competence requirements for the personnel of conformity assessment bodies seeking notification under the CRA, by role and by module (B and H). Published 4 June 2026. *Free; non-binding.*
- [ENISA — CRA-Module B and H: CABs accreditation for notification](https://www.enisa.europa.eu/publications/cra-module-b-and-h-cabs-accreditation-for-notification) - Technical reference for notifying authorities and accreditation bodies assessing the competence of conformity assessment bodies. Published 16 November 2026. *Free; non-binding.*
- [NANDO database — notified bodies](https://webgate.ec.europa.eu/single-market-compliance-space/notified-bodies) - EU's registry of notified bodies; CRA notified bodies will appear here once notified. See also the list of [CRA notifying authorities](https://webgate.ec.europa.eu/single-market-compliance-space/notified-bodies/notifying-authorities?filter=legislationId:167953).
- [European co-operation for Accreditation (EA)](https://european-accreditation.org/) - Association of national accreditation bodies. Its Accreditation for Notification project names EN ISO/IEC 17065 as the preferred standard for Module B and EN ISO/IEC 17021-1 for Module H, as cited in the ENISA competence report.

---

## Vulnerability Handling & Reporting

### Reporting & the Single Reporting Platform

Since 11 September 2026 manufacturers must notify actively exploited vulnerabilities and severe incidents (Art. 14) through the single reporting platform established under Art. 16 and operated by ENISA. The reporting obligations of open-source software stewards apply from 11 December 2027.

- [ENISA — Single Reporting Platform (SRP)](https://www.enisa.europa.eu/cra-srp) - ENISA's landing page for the platform, linking all the material below. The platform was upgraded to version 1.6 on 15 December 2026; later announcements appear in [ENISA news](https://www.enisa.europa.eu/news).
- [CRA Single Reporting Platform — portal](https://portal.cra-srp.enisa.europa.eu/) - The live portal where a manufacturer's assigned representatives (ARs) register and submit notifications. ENISA's FAQ states that no API is provided in the initial release.
- [SRP Frequently Asked Questions](https://www.enisa.europa.eu/topics/product-security/vulnerability-services/eu-incident-response-and-cyber-crisis-management/single-reporting-platform-srp/frequently-asked-questions) - What must be reported, the deadlines, registration and roles, and who receives notifications. Updated 17 November 2026.
- [CRA SRP — AR User Manual](https://www.enisa.europa.eu/topics/product-security/vulnerability-services/eu-incident-response-and-cyber-crisis-management/single-reporting-platform-srp/cra-srp-ar-user-manual) - Step-by-step manual for registration, manufacturer association, and submitting the early warning, 72-hour notification, and final report. Version 1.6, updated 15 December 2026.
- [CRA SRP — AR User Registration guidance](https://www.enisa.europa.eu/topics/product-security/single-reporting-platform-srp/cra-srp-guidance-ar-user-registration) - Short guidance page; companion pages cover [notification submission and update](https://www.enisa.europa.eu/topics/product-security/single-reporting-platform-srp/cra-srp-guidance-ar-notification-submission-and-update), [interface functions](https://www.enisa.europa.eu/topics/product-security/single-reporting-platform-srp/cra-srp-guidance-ar-interface-functions), and [particularly exceptional circumstances](https://www.enisa.europa.eu/topics/product-security/vulnerability-services/eu-incident-response-and-cyber-crisis-management/single-reporting-platform-srp/cra-srp-guidance-particularly-exceptional-circumstances-pec).
- [List of CSIRTs Designated as Coordinators](https://www.enisa.europa.eu/topics/product-security/vulnerability-services/eu-incident-response-and-cyber-crisis-management/single-reporting-platform-srp/list-of-csirts-designated-as-coordinators) - The national CSIRTs that receive notifications through the platform.
- [SRP factsheet](https://www.enisa.europa.eu/sites/default/files/2026-07/ENISA_CRA_SRP_Factsheet_v1.0_0.pdf) - ENISA's factsheet on the platform; translations into other EU languages are linked from the SRP page. See also the [glossary](https://www.enisa.europa.eu/topics/product-security/single-reporting-platform-srp/cra-srp-glossary2), the [AR user tutorial video](https://www.enisa.europa.eu/topics/product-security/vulnerability-services/eu-incident-response-and-cyber-crisis-management/single-reporting-platform-srp/cra-srp-ar-user-tutorial-video), and the [platform status page](https://www.enisa.europa.eu/topics/product-security/vulnerability-services/eu-incident-response-and-cyber-crisis-management/single-reporting-platform-srp/cra-srp-status).
- [Commission — CRA reporting obligations page](https://digital-strategy.ec.europa.eu/en/policies/cra-reporting) - The Commission's summary of who must report what, to whom, and by when.
- [Delegated Regulation (EU) 2026/881](https://eur-lex.europa.eu/eli/reg_del/2026/881/oj) - Conditions under which a CSIRT may delay disseminating a notification to other CSIRTs on cybersecurity-related grounds (Art. 14(9)).

### SBOM & Transparency

CRA Annex I Part II (1) obliges manufacturers to identify and document the components and vulnerabilities in their products, including through a software bill of materials. The horizontal standard on vulnerability handling, **EN 40000-1-3** (CEN/CLC JTC 13; final draft FprEN 40000-1-3:2026 under approval), gives that obligation operational shape. The table below paraphrases requirements from the **public enquiry draft, prEN 40000-1-3**, clauses 5.3.8 (software) and 5.3.9 (hardware). Identifiers and wording may differ in the final text, so check the published standard from your national standards body once it is available.

| ID | What the requirement covers (paraphrased) |
|----|-------------------------------------------|
| `[PRE-7-RQ-01]` | Every software component in the product must be inventoried and documented. |
| `[PRE-7-RQ-03]` | Direct dependencies are mandatory; indirect (transitive) dependencies are recommended. |
| `[PRE-7-RQ-04]` | The SBOM has to be machine-readable; SPDX and CycloneDX are the formats explicitly named. |
| `[PRE-7-RQ-06]` | SBOM metadata must include author, version, and ISO-8601 timestamp. |
| `[PRE-7-RQ-07]` | Each component requires a unique identifier — PURL, CPE, and SWHID are given as examples. |
| `[PRE-7-RQ-07-RE]` | Where an upstream vendor supplies a component hash, it must be carried through into the SBOM. |
| `[PRE-8-RQ-02]` | Hardware must also be inventoried: producer, component name, identifier, and firmware version where applicable. |
| `[RLS-2-RQ-03-RE]` | After a vulnerability is fixed, the disclosure must be issued in a machine-readable advisory format; CSAF v2.0 (ISO/IEC 20153:2025) is the named reference. |

> *Summaries paraphrased from the public enquiry draft of prEN 40000-1-3 (© CEN-CENELEC); editorial commentary only. Not yet checked against FprEN 40000-1-3:2026.*

*Specifications and reference publications:*

- [CISA SBOM landing page](https://www.cisa.gov/sbom) - US CISA hub of SBOM resources; aligns with the CRA approach and is referenced across EU material. *Free.*
- [CISA — 2026 Minimum Elements for a Software Bill of Materials (SBOM)](https://www.cisa.gov/resources-tools/resources/2026-minimum-elements-software-bill-materials-sbom) - Version 2.1 of the minimum elements, published 29 July 2026 by CISA with NSA, FBI, and international partners including EU national cybersecurity agencies. It updates the 2021 NTIA baseline. *Free.*
- [CSAF v2.0 (OASIS)](https://csaf.io/) - Machine-readable vulnerability advisory format named by prEN 40000-1-3 `[RLS-2-RQ-03-RE]`, published as ISO/IEC 20153:2025. *Free and open.*
- [CycloneDX Specification](https://cyclonedx.org/specification/overview/) - OWASP-maintained SBOM format satisfying prEN 40000-1-3 `[PRE-7-RQ-04]`. *Free and open; current version 1.7, standardised as ECMA-424 2nd edition (December 2025).*
- [ENISA — SBOM Adoption State of Play 2026](https://www.enisa.europa.eu/publications/sbom-adoption-state-of-play-2026) - Survey-based report on how organisations are adopting SBOMs in response to the CRA. Published 9 June 2026. *Free.*
- [ENISA — Technical Advisory for Software Bill of Materials](https://www.enisa.europa.eu/publications/enisa-technical-advisory-for-software-bill-of-materials) - Practical SBOM guidance for SMEs and open-source stewards covering data fields, formats, lifecycle and CI/CD integration, tooling, and threats. Published 22 October 2026 and since revised (file version 1.20); it replaces the 2025 draft "SBOM Analysis — Towards an Implementation Guide", which ENISA had put out in a [call for feedback](https://www.enisa.europa.eu/news/call-for-feedback-advancing-software-supply-chain-security-together). *Free; non-binding.*
- [NTIA — The Minimum Elements For a Software Bill of Materials](https://www.ntia.doc.gov/report/2021/minimum-elements-software-bill-materials-sbom) - US baseline of seven SBOM data fields, widely implemented by tooling and aligned with BSI TR-03183-2; updated in 2026 by the CISA minimum elements listed above. *Free.*
- [SPDX Specification](https://spdx.dev/specifications/) - Alternative ISO/IEC 5962:2021 SBOM format, equally accepted under prEN 40000-1-3 `[PRE-7-RQ-04]`. *Free and open.*

**Tools.** Open-source and commercial tools for SBOM generation, cryptographic bills of materials, validation and quality scoring, vulnerability analysis, and firmware analysis are listed in [`TOOLS.md`](TOOLS.md).

### Coordinated Vulnerability Disclosure

- [ENISA — Good practice guide on vulnerability disclosure](https://www.enisa.europa.eu/publications/vulnerability-disclosure) - ENISA's multi-stakeholder guide, often cited by Art. 13(8) and Annex I Part II (5). *Free download.*
- [FIRST — PSIRT Services Framework](https://www.first.org/standards/frameworks/psirts/) - Framework for operating a Product Security Incident Response Team; critical for CRA vulnerability-handling obligations. *Free.*
- [OASIS CSAF (Common Security Advisory Framework)](https://csaf.io/) - Machine-readable security advisory format used by Siemens, Red Hat, Cisco and others for CVD automation. *Free and open.*
- [CISA and partners — Establishing a Coordinated Vulnerability Disclosure Program to Work With Security Researchers](https://www.cisa.gov/resources-tools/resources/establishing-coordinated-vulnerability-disclosure-program-work-security-researchers) - Joint guide by CISA, NSA, JPCERT/CC, NCSC-NL, and NCSC-UK (July 2026) on setting up public channels to receive, assess, and respond to vulnerability reports. Practical support for the CVD policy required by Annex I Part II (5). *Free.*

### ENISA Guidelines

- [ENISA](https://www.enisa.europa.eu/) - The EU Agency for Cybersecurity. Operates the CSIRTs Network, coordinates CRA reporting, runs the EUCC scheme, and publishes technical guidance. *Primary institutional source.*
- [ENISA Secure by Design and Default Playbook](https://www.enisa.europa.eu/publications/enisa-secure-by-design-and-default-playbook) - Practical secure-by-design and secure-by-default playbooks for SMEs, published 30 July 2026 and also maintained as a [GitHub repository](https://github.com/enisaeu/enisa-sbd-playbook/). *Free; non-binding.*
- [ENISA Technical Advisory on Secure Update Mechanisms](https://www.enisa.europa.eu/publications/enisa-technical-advisory-on-secure-update-mechanisms) - Guidance for teams designing or operating update mechanisms for products with digital elements, published 4 November 2026. *Free; non-binding.*
- [ENISA Technical Advisory for Secure Use of Package Managers](https://www.enisa.europa.eu/publications/enisa-technical-advisory-for-secure-use-of-package-managers) - How developers can use package managers securely across the development lifecycle, published 10 March 2026. *Free; non-binding.*
- [ENISA — SME CRA Survey Report](https://www.enisa.europa.eu/publications/sme-cra-survey-report) - Report on how SMEs are preparing for CRA implementation, published 24 June 2026. *Free.*
- [ENISA — SME Cyber Resilience Maturity Assessment Model](https://www.enisa.europa.eu/publications/sme-cyber-resilience-maturity-assessment-model) - Self-assessment model for SMEs that references CRA requirements, published 13 July 2026. *Free.*
- [EU CSIRT Network](https://csirtsnetwork.eu/) - Coordinated incident response across member states; designated CSIRTs are recipients of Art. 14 reports.

---

## Product-Category Deep Dives (Webinars & Slides)

The following webinars and events were produced by the European Standardisation Organisations (CEN, CENELEC, ETSI) and the STAN4CRA and CYBERSTAND projects. YouTube recordings are linked directly. Slide decks up to March 2026 are mirrored locally in `presentations/`; later ones are linked at their source. Sessions on a single product standard are listed with that standard under [Standards & Standardisation](#standards--standardisation).

### CEN-CENELEC Horizontal Webinars

Sessions on the horizontal standards. Sessions on a single product standard (smartcards, security boxes, smart meter gateways, identity management, industrial components) are listed with that standard under [Vertical Standards (CEN and CENELEC)](#vertical-standards-cen-and-cenelec).

- [Webinar: Standards Supporting the Cyber Resilience Act](https://www.youtube.com/watch?v=KVr9zSZ0nUU) (CEN-CENELEC, 10 Mar 2025) - Overview of the CRA standardisation landscape covering horizontal and vertical standards under M/606. Good entry point. Slides: [`presentations/2025-03-10_webinar_cyberresilience_act.pdf`](presentations/2025-03-10_webinar_cyberresilience_act.pdf).
- **Workshop: Cyber Resilience Act and the Horizontal Standards** (CEN-CENELEC and Danish Standards, Copenhagen, 8 Apr 2025) - Workshop on the CRA horizontal standards. *Recording URL not available;* slides: [`presentations/2025-04-08_cyber-resilience-act-and-the-horizontal-standards-workshop.pdf`](presentations/2025-04-08_cyber-resilience-act-and-the-horizontal-standards-workshop.pdf).
- [CRA Workshop: Deep Dive on Vulnerability Handling](https://www.youtube.com/watch?v=o5bgzF8riRw) (CEN-CENELEC-ETSI, 22 Jul 2025) - Deep dive on Annex I Part II and prEN 40000-1-3 covering SBOM, CVD, security updates. Slides: [`presentations/cen-clc-jtc-13-wg-9_pt3_cra_workshop_2025-07-22.pdf`](presentations/cen-clc-jtc-13-wg-9_pt3_cra_workshop_2025-07-22.pdf).
- [Unlocking CRA Security Controls — Preparation for Implementation](https://www.youtube.com/watch?v=br_iYoo9uak) (CEN-CENELEC, 8 Sep 2025) - Practical steps manufacturers take to meet Annex I Part I (2) security controls. Slides: [`presentations/2025-09-08_webinar_unlocking_cra_security_controls_preparation_for_une_event.pdf`](presentations/2025-09-08_webinar_unlocking_cra_security_controls_preparation_for_une_event.pdf).
- [Deep Dive — Generic Security Requirements (prEN 40000-1-4)](https://www.youtube.com/watch?v=U0I4XVEje34) (CEN-CLC/JTC 13 WG 9, 5 Mar 2026) - The horizontal standard on generic security requirements applicable to every CRA product, and how it maps to the essential requirements. Slides: [`presentations/2026-03-05_cra_unlocked_deepdive_securitycontrols_cen-clc-jtc-13-wg-9_pt2.pdf`](presentations/2026-03-05_cra_unlocked_deepdive_securitycontrols_cen-clc-jtc-13-wg-9_pt2.pdf).

<details>
<summary>Product-specific sessions in date order, with descriptions (11)</summary>

- [CRA Standards Unlocked: Navigating Smartcards & Secure Elements](https://www.youtube.com/watch?v=zyVaaW0bNs4) (CEN/TC 224 WG 17, 25 Jul 2025) - Introductory webinar on the vertical standard for smartcards, similar devices, and secure elements (Annex IV critical products): scope, structure of the standard, use cases, risk assessment, and compliance evaluation principles. Slides: [webinar deck](presentations/2025-07-25_webinar_cra-standards-unlocked-navigating-smartcards-secure-element-compliance-under-cra.pdf) and [rapporteur's deck](presentations/2025-07-25_ivan_tc224wg17_cra_v41_webinar.pdf).
- [CRA Standards Unlocked: From EN IEC 62443 to CRA — OT Cybersecurity for Important Products Class I & II](https://www.youtube.com/watch?v=fClHoC_t44E) (CEN-CENELEC, 9 Sep 2025) - How an organisation already aligned with IEC 62443-4-1/4-2 can efficiently reach CRA compliance. Slides: [`presentations/2025-09-08_webinar_unlocking_cra_iec62443-series-for-cra.pdf`](presentations/2025-09-08_webinar_unlocking_cra_iec62443-series-for-cra.pdf).
- [CRA Standards Unlocked: Navigating Smartcards & Secure Elements — Deep Dive](https://www.youtube.com/watch?v=_C9HGqBT6qw) (CEN/TC 224 WG 17, 13 Oct 2025) - Deep dive on the smartcard and secure-element standard (vertical category 41b): risk assessment principles, a governmental ID use case, and CRA compliance evaluation principles. Slides: [`presentations/2025-10-13_webinar_cra-standards-unlocked-navigating-smartcards-secure-element-compliance-under-cra.pdf`](presentations/2025-10-13_webinar_cra-standards-unlocked-navigating-smartcards-secure-element-compliance-under-cra.pdf). Q&A: [report](presentations/q-a_report_webinar_cra_unlocked_deep_dive_2025-10-13.pdf).
- [CRA Standards Unlocked: Cybersecurity Requirements for Hardware Devices with Security Boxes](https://www.cencenelec.eu/news-events/events/2026/2026-01-08-cra-standards-unlocked/) (CEN/TC 224 WG 17, 8 Jan 2026) - Introductory webinar on the harmonised standard for hardware devices with security boxes (Annex IV critical product). *No recording published;* slides: [`presentations/cra-standards-unlocked-cybersecurity-requirements-for-hardware-devices-with-security-boxes.pdf`](presentations/cra-standards-unlocked-cybersecurity-requirements-for-hardware-devices-with-security-boxes.pdf). Q&A: [report](presentations/qa-report-0108.pdf).
- [CRA Standards Unlocked: Deep Dive Session on Hardware Devices with Security Boxes](https://www.youtube.com/watch?v=mprdi2RSoww) (CEN/TC 224 WG 17, 22 Jan 2026) - Deep dive on the draft standard for hardware devices with security boxes, including compliance criteria. Slides: [`presentations/cra-standards-unlocked_deep-dive_cybersecurity-requirements-for-hardware-devices-with-security-boxes.pdf`](presentations/cra-standards-unlocked_deep-dive_cybersecurity-requirements-for-hardware-devices-with-security-boxes.pdf).
- [Cybersecurity Requirements for Smart Meter Gateways](https://www.youtube.com/watch?v=z4aCSxbHdOU) (CEN-CLC/JTC 13 WG 6, 23 Feb 2026) - Annex IV critical-product requirements for SMGW. Slides: [`presentations/2026-02-23_cra-standards-unlocked-cybersecurity-requirements-for-smgw_final.pdf`](presentations/2026-02-23_cra-standards-unlocked-cybersecurity-requirements-for-smgw_final.pdf). Q&A: [report](presentations/q-a_report_webinar_cra_unlocked_smart_meter_gateways_2026-02-23.pdf).
- [Cybersecurity Requirements for Identity Management Systems](https://www.youtube.com/watch?v=mdldrP3Dq1M) (CEN/TC 224 WG 17, 25 Feb 2026) - Requirements for identity/privileged-access products (Annex III Class I). Slides: [`presentations/2026-02-25-webinar_cra-standards-unlocked-cybersecurity-requirements-for-identity-management-systems.pdf`](presentations/2026-02-25-webinar_cra-standards-unlocked-cybersecurity-requirements-for-identity-management-systems.pdf).
- [Deep Dive — Smart Meter Gateways (Part 1)](https://www.youtube.com/watch?v=oFdbyRgf7d4) (CEN-CLC/JTC 13 WG 6, 2 Mar 2026) - Technical implementation for smart-meter gateways. Slides: [`presentations/2026-03-02_deepdive_part1-smartmeter-gateways.pdf`](presentations/2026-03-02_deepdive_part1-smartmeter-gateways.pdf).
- [Deep Dive — Identity Management Systems](https://www.youtube.com/watch?v=sPnvxDujEVg) (CEN/TC 224 WG 17, 18 Mar 2026) - Deeper technical analysis paired with the 25 Feb webinar. Slides: [`presentations/2026-03-18_cra_unlocked_cybersecurity_requirements_deep-dive_tc224wg17_cra.pdf`](presentations/2026-03-18_cra_unlocked_cybersecurity_requirements_deep-dive_tc224wg17_cra.pdf).
- [CRA Standards Unlocked: Understanding ACS Technical Requirements and Compliance under EN IEC 62443](https://www.youtube.com/watch?v=95SaOfdWmHU) (CLC/TC 65X WG 3, 7 May 2026) - Webinar on the technical requirements for ACS components under the draft amendment EN IEC 62443-4-2/prAA. Slides: [PDF](https://www.cencenelec.eu/media/CEN-CENELEC/Events/Webinars/2026/2026-05-07_cra_unlocked_clc-tc65x-wg3-acs-technical-requirements.pdf).
- [CRA Standards Unlocked — Deep Dive Session: Technical Component Requirements for ACS](https://www.stan4cra.eu/event-details/cra-standards-unlocked-deep-dive-session-technical-component-requirements-for-acs) (CLC/TC 65X WG 3, 18 May 2026) - Deep dive on the technical component requirements in EN IEC 62443-4-2/prAA and how the OT vertical standards interact with EN IEC 62443-4-1 and 4-2. *No recording or slides published at the time of writing.*

</details>

### ETSI Vertical-Standard Deep Dives (STAN4CRA)

The deep-dive recording and slide deck for each ETSI EN 304-6xx standard are now listed with the standard, in the table under [Vertical Standards (ETSI EN 304-6xx series)](#vertical-standards-etsi-en-304-6xx-series).

<details>
<summary>All 13 deep-dive sessions with descriptions</summary>

Per-product-category deep dives produced by the STAN4CRA project for each ETSI EN 304-6xx draft.

- [Deep Dive — EN 304-617 Browsers](https://www.youtube.com/watch?v=RTYrnjoqzaw) (STAN4CRA / ETSI, 29 Jan 2026) - Standalone and embedded browsers. Slides: [`presentations/Browsers Deep Dive Session With Two Dans.pdf`](presentations/Browsers%20Deep%20Dive%20Session%20With%20Two%20Dans.pdf).
- [Deep Dive — EN 304-618 Password Managers](https://www.youtube.com/watch?v=IJC-70wlRHA) (STAN4CRA / ETSI, 19 Jan 2026) - Requirements for password manager products. Slides: [`presentations/Deep Dive Session on Password Managers.pdf`](presentations/Deep%20Dive%20Session%20on%20Password%20Managers.pdf).
- [Deep Dive — EN 304-619 Antivirus/Antimalware](https://www.youtube.com/watch?v=LEF9kcAkn5I) (STAN4CRA / ETSI, 29 Jan 2026) - Requirements for AV/anti-malware products. Slides: [`presentations/Cybersecurity requirements for software that searches for, removes, or quarantines malicious software. Deep Dive Session.pdf`](presentations/Cybersecurity%20requirements%20for%20software%20that%20searches%20for,%20removes,%20or%20quarantines%20malicious%20software.%20Deep%20Dive%20Session.pdf).
- [Deep Dive — EN 304-620 VPNs](https://www.youtube.com/watch?v=JXll0Qw0Yp4) (STAN4CRA / ETSI, 15 Jan 2026) - Virtual Private Network product requirements. Slides: [`presentations/Deep Dive Session on VPNs.pdf`](presentations/Deep%20Dive%20Session%20on%20VPNs.pdf).
- [Deep Dive — EN 304-622 SIEM](https://www.youtube.com/watch?v=3PKGpO0Fs-I) (STAN4CRA / ETSI, 26 Jan 2026) - Security Information and Event Management requirements. Slides: [`presentations/Cybersecurity requirements for security information and event management (SIEM) systems.pdf`](presentations/Cybersecurity%20requirements%20for%20security%20information%20and%20event%20management%20\(SIEM\)%20systems.pdf).
- [Deep Dive — EN 304-623 Boot Managers](https://www.youtube.com/watch?v=pVeg70coS5s) (STAN4CRA / ETSI, 19 Jan 2026) - Boot-manager requirements including UEFI. Slides: [`presentations/EN 304 623  Boot Managers Deep Dive Session.pdf`](presentations/EN%20304%20623%20%20Boot%20Managers%20Deep%20Dive%20Session.pdf).
- [Deep Dive — EN 304-624 PKI & Certificate Issuance](https://www.youtube.com/watch?v=Jq1D0VexKVc) (STAN4CRA / ETSI, 15 Jan 2026) - PKI and certificate-issuance software. Slides: [`presentations/Deep Dive Session on PKI and digital certificate issuance software.pdf`](presentations/Deep%20Dive%20Session%20on%20PKI%20and%20digital%20certificate%20issuance%20software.pdf).
- [Deep Dive — EN 304-621 Network Management Systems (NMS)](https://www.youtube.com/watch?v=Q8Pp3mk1Ne8) (STAN4CRA / ETSI, 29 Jan 2026) - Network-management product requirements. Slides: [`presentations/Deep Dive Session on Network Management Systems (NMS).pdf`](presentations/Deep%20Dive%20Session%20on%20Network%20Management%20Systems%20\(NMS\).pdf).
- [Deep Dive — EN 304-625 Physical/Virtual Network Interfaces](https://www.youtube.com/watch?v=SDeJE2Uf96k) (STAN4CRA / ETSI, 29 Jan 2026) - Network-interface product requirements. Slides: [`presentations/Deep Dive Session on Physical and Virtual Network Interfaces.pdf`](presentations/Deep%20Dive%20Session%20on%20Physical%20and%20Virtual%20Network%20Interfaces.pdf).
- [Deep Dive — EN 304-626 Operating Systems](https://www.youtube.com/watch?v=ByQSbsXCtdA) (STAN4CRA / ETSI, 26 Jan 2026) - CRA requirements for operating systems. Slides: [`presentations/Cybersecurity requirements for Operating Systems Deep Dive Session.pdf`](presentations/Cybersecurity%20requirements%20for%20Operating%20Systems%20Deep%20Dive%20Session.pdf).
- [Deep Dive — EN 304-627 Routers, Modems, Switches](https://www.youtube.com/watch?v=j5ND5vv8wZc) (STAN4CRA / ETSI, 17 Dec 2025) - Internet-facing routers, modems, switches. Slides: [`presentations/Cybersecurity requirements for routers, modems intended for the connection to the internet, and switches Deep Dive Session.pdf`](presentations/Cybersecurity%20requirements%20for%20routers,%20modems%20intended%20for%20the%20connection%20to%20the%20internet,%20and%20switches%20Deep%20Dive%20Session.pdf).
- [Deep Dive — EN 304-636 Firewalls, IDS/IPS](https://www.youtube.com/watch?v=XqSl61ud3PA) (STAN4CRA / ETSI, 22 Dec 2025) - Class II Important-product standard. Slides: [`presentations/Deep Dive Session on Firewalls.pdf`](presentations/Deep%20Dive%20Session%20on%20Firewalls.pdf).
- [Deep Dive — Consumer IoT Vertical Standards](https://www.youtube.com/watch?v=TyEIeUX2u-M) (STAN4CRA / ETSI, 9 Feb 2026) - Smart-home devices, connected toys, wearables. Slides: [`presentations/Deep dive session Consumer IoT Vertical Standards.pdf`](presentations/Deep%20dive%20session%20Consumer%20IoT%20Vertical%20Standards.pdf).

</details>

### CRA Standards Unlocked: EU Tour 2026

One-day events for SMEs, organised by CYBERSTAND and STAN4CRA with local hosts, where rapporteurs present the draft standards and gather feedback. Slide decks are on Zenodo; recordings are on the [CYBERSTAND YouTube channel](https://www.youtube.com/@CYBERSTANDEU).

| Date | City (event page) | Slides | Recording |
|---|---|---|---|
| 20 Jan 2026 | [Zagreb](https://cyberstand.eu/events/cra-standards-unlocked-eu-tour-zagreb) | [Zenodo](https://zenodo.org/records/18404090) | — |
| 24 Feb 2026 | [Turin](https://cyberstand.eu/events/cra-standards-unlocked-eu-tour-turin) | [Zenodo](https://zenodo.org/records/24678370) | — |
| 26 Mar 2026 | [Barcelona](https://cyberstand.eu/events/cra-standards-unlocked-eu-tour-barcelona) | [Zenodo](https://zenodo.org/records/19354193) | — |
| 27 Apr 2026 | [Paris](https://cyberstand.eu/events/cra-standards-unlocked-eu-tour-paris) | [Zenodo](https://zenodo.org/records/19855851) | [YouTube](https://www.youtube.com/watch?v=q8vshKpJXl8) |
| 4 May 2026 | [Stockholm](https://cyberstand.eu/events/cra-standards-unlocked-eu-tour-stockholm) | — | — |
| 21 May 2026 | [Malta](https://cyberstand.eu/events/cra-standards-unlocked-eu-tour-malta) | [Zenodo](https://zenodo.org/records/20378060) | — |
| 24 Jun 2026 | [Bucharest](https://cyberstand.eu/events/cra-standards-unlocked-eu-tour-bucharest) | [Zenodo](https://zenodo.org/records/21294116) | [part 1](https://www.youtube.com/watch?v=1QrNofefUPc) · [part 2](https://www.youtube.com/watch?v=_gepTPMRkRQ) |
| 17 Sep 2026 | [Lisbon](https://cyberstand.eu/events/cra-standards-unlocked-eu-tour-lisbon) | [Zenodo](https://zenodo.org/records/22876714) | [part 1](https://www.youtube.com/watch?v=pzubzcyK5jg) · [second video](https://www.youtube.com/watch?v=UWFou2gheqA) |
| 1 Oct 2026 | [The Hague](https://cyberstand.eu/events/cra-standards-unlocked-eu-tour-hague) | [Zenodo](https://zenodo.org/records/23259515) | [part 1](https://www.youtube.com/watch?v=kwfA3MqqJqE) · [part 2](https://www.youtube.com/watch?v=oqGMFkpLEz8) |
| 7 Oct 2026 | [Bonn](https://cyberstand.eu/events/cra-standards-unlocked-eu-tour-bonn) | [Zenodo](https://zenodo.org/records/23260142) | [part 1](https://www.youtube.com/watch?v=THA3CAAY4Xw) · [part 2](https://www.youtube.com/watch?v=WHMagI8LtNQ) |
| 24 Nov 2026 | [Sofia](https://cyberstand.eu/events/cra-standards-unlocked-eu-tour-sofia) | [Zenodo](https://zenodo.org/records/24679537) | [part 1](https://www.youtube.com/watch?v=xRQOQXmAqtI) · [part 2](https://www.youtube.com/watch?v=QXPUzYhGmXc) |
| 7 Dec 2026 | [Athens](https://cyberstand.eu/events/cra-standards-unlocked-eu-tour-athens) | [Zenodo](https://zenodo.org/records/25045149) | [part 1](https://www.youtube.com/watch?v=zxA_OwHYBu4) · [part 2](https://www.youtube.com/watch?v=KasqCgY6AFo) |

### Conferences & Other Events 2026

- [CRA for Manufacturing SMEs: From Compliance Requirements to Practical Solutions](https://cyberstand.eu/events/cra-manufacturing-smes-compliance-requirements-practical-solutions) (EIT Manufacturing and MANTRA with CYBERSTAND, 29 Jul 2026) - Webinar for manufacturing SMEs. Slides: [Zenodo](https://zenodo.org/records/21679820).
- [Conference: Building CRA Compliance through Horizontal Cybersecurity Standards](https://www.cencenelec.eu/news-events/events/2026/2026-09-21-building-cra-compliance-cyprus/) (CYS, Nicosia, 21 Sep 2026) - Hybrid conference on the horizontal CEN and CENELEC standards, organised by the Cyprus Organisation for Standardisation with the support of the Digital Security Authority.
- [Conference: Implementing the Cyber Resilience Act with Standards — Next Steps for Industry](https://www.cencenelec.eu/news-events/events/2026/2026-12-03-implementing-the-cyber-resilience-act-with-standards-next-steps-for-industry/) (Danish Standards, Copenhagen, 3 Dec 2026) - Hybrid conference on CRA requirements, standards under development, and conformity assessment.
- [AFNOR Workshop: Standardization at the Service of the EU Cyber Resilience Act](https://www.cencenelec.eu/news-events/events/2026/2026-12-09-standardization-at-the-service-of-the-eu-cyber-resilience-act/) (AFNOR, Paris, 9 Dec 2026) - Workshop on the CLC/TC 47X standards for microcontrollers, microprocessors, ASICs, FPGAs, and smartcard hardware.
- [Product Cybersecurity: Making CRA a Reality](https://www.enisa.europa.eu/events/product-cybersecurity-making-cra-a-reality) (ENISA and European Commission, Brussels, 11 Dec 2026) - Joint conference; the event page links the agenda, and the [keynote video](https://audiovisual.ec.europa.eu/en/media/video/I-299057) is on the Commission's audiovisual portal.

### Short Videos on Individual Standards

Short videos on individual CRA standards, published on the [CYBERSTAND YouTube channel](https://www.youtube.com/@CYBERSTANDEU) in late November and December 2026.

- **Horizontal:** [Vulnerability handling (prEN 40000-1-x)](https://www.youtube.com/watch?v=jzLPyJ1SApg)
- **ETSI:** [EN 304 617 Browsers](https://www.youtube.com/watch?v=HGmWViyErk0) · [EN 304 617 and EN 304 618 Browsers and password managers](https://www.youtube.com/watch?v=u28ncZlznlA) · [EN 304 619 Antivirus](https://www.youtube.com/watch?v=T8vIgLbMWDg) · [EN 304 620 VPNs](https://www.youtube.com/watch?v=eDmzea-042k) · [EN 304 622 SIEM](https://www.youtube.com/watch?v=mPVKEk1UtTI) · [EN 304 623 Boot managers](https://www.youtube.com/watch?v=KdQWT5BwYmQ) · [EN 304 624 PKI](https://www.youtube.com/watch?v=3RZPJIzJg88) · [EN 304 626 Operating systems](https://www.youtube.com/watch?v=J2jBaANBZD0) · [EN 304 627 Routers, modems, switches](https://www.youtube.com/watch?v=SzkXlb3hThU) · [EN 304 634 Wearables](https://www.youtube.com/watch?v=HCvMHm_kS7c) · [EN 304 635 Hypervisors and containers](https://www.youtube.com/watch?v=2OxVkhEitWY)
- **CEN and CENELEC:** [Identity management](https://www.youtube.com/watch?v=1s1jQNfoUGg) · [Security boxes](https://www.youtube.com/watch?v=Jd9E0V3DqyA) · [Smart meter gateways](https://www.youtube.com/watch?v=YFYwiTI3XQc) · [EN 50764 Smartcards and secure elements](https://www.youtube.com/watch?v=bHrXZlyZmig) · [prEN 18330 Smart cards](https://www.youtube.com/watch?v=6Rgxoaml5qY) · [EN IEC 62443-5 series, operational technology](https://www.youtube.com/watch?v=ZLCl3z8Lusw)

### Q&A and Workshop Reports

- [Smartcards & Secure Elements Deep Dive — Q&A Report (13 Oct 2025)](presentations/q-a_report_webinar_cra_unlocked_deep_dive_2025-10-13.pdf) - Questions raised during the 13 October 2025 deep dive.
- [Hardware Devices with Security Boxes Webinar — Q&A Report (8 Jan 2026)](presentations/qa-report-0108.pdf) - Questions from the 8 January 2026 webinar.
- [Smart Meter Gateways Webinar — Q&A Report (23 Feb 2026)](presentations/q-a_report_webinar_cra_unlocked_smart_meter_gateways_2026-02-23.pdf) - Questions from the SMGW webinar.

---

## Relationship to Other EU Regulation

The CRA does not sit in isolation. These neighbouring regimes carve out, pre-empt, or overlap with CRA obligations.

- [NIS2 Directive (EU) 2022/2555](https://eur-lex.europa.eu/eli/dir/2022/2555/oj) - Covers essential and important *entities*. CRA covers *products*. Many manufacturers fall under both. NIS2 incident reporting (Art. 23) and CRA Art. 14 reporting run in parallel.
- [Radio Equipment Directive 2014/53/EU & Delegated Regulation (EU) 2022/30](https://single-market-economy.ec.europa.eu/sectors/electrical-and-electronic-engineering-industries-eei/radio-equipment-directive-red_en) - RED cybersecurity requirements apply to in-scope radio equipment from 1 August 2025 until 10 December 2027, with the EN 18031 series as harmonised standards; [Delegated Regulation (EU) 2026/339](https://eur-lex.europa.eu/eli/reg_del/2026/339/oj) then repeals them in favour of the CRA.
- [Regulation (EU) 2024/1689 — AI Act](https://eur-lex.europa.eu/eli/reg/2024/1689/oj) - Under Art. 12 CRA, a product with digital elements that is also a high-risk AI system is deemed to meet the AI Act's cybersecurity requirement (Art. 15) when it fulfils the CRA essential requirements and shows this in its EU declaration of conformity; the AI Act's conformity assessment procedure then generally applies. [Regulation (EU) 2026/1744](https://eur-lex.europa.eu/eli/reg/2026/1744/oj) (Digital Omnibus on AI) added a matching Art. 42(3) to the AI Act.
- [Regulation (EU) 2023/1230 — Machinery Regulation](https://eur-lex.europa.eu/eli/reg/2023/1230/oj) - Cybersecurity of safety-related machinery components. CRA generally excludes items covered by sector-specific cybersecurity rules (Art. 2(2)).
- [Regulation (EU) 2017/745 — Medical Devices (MDR)](https://eur-lex.europa.eu/eli/reg/2017/745/oj) - Excluded from CRA scope (Art. 2(2)(a)); MDR cybersecurity applies.
- [Regulation (EU) 2019/2144 — Vehicle General Safety](https://eur-lex.europa.eu/eli/reg/2019/2144/oj) and [UN R155](https://unece.org/transport/documents/2021/03/standards/un-regulation-no-155-cyber-security-and-cyber-security) - Vehicle cybersecurity is out of CRA scope; UN R155 + WP.29 apply instead.
- [Regulation (EU) 2016/679 — GDPR](https://eur-lex.europa.eu/eli/reg/2016/679/oj) - Data-protection complement. Security-of-processing (Art. 32 GDPR) and CRA essential requirements interact for any product processing personal data.
- [Cybersecurity Act (EU) 2019/881](https://eur-lex.europa.eu/eli/reg/2019/881/oj) - Framework under which the EUCC scheme is established; referenced by CRA Art. 8 and Art. 27(8)-(9).

---

## EU CRA Cluster Projects

The [CYBERSTAND CRA Cluster](https://cyberstand.eu/cra-cluster) lists twelve EU-funded projects supporting CRA roll-out — from standards development to SME tooling. STAN4CRA, listed second below, is the European Standardisation Organisations' own project and is not part of that list.

- [CYBERSTAND](https://cyberstand.eu) - Cybersecurity Standardisation. Empowers European stakeholders to engage in CRA standards development. Selects 200+ experts with €1.5M funding for harmonised-standard working groups. Coordinates CEN/CENELEC/ETSI. *Primary gateway if you want to contribute to a standard.*
- [STAN4CRA](https://www.stan4cra.eu) - Standards for the Cyber Resilience Act. The ESO portal tracking all harmonised-standard development progress under M/606.
- [CRA-AI](https://cyberstand.eu/cra-cluster/cra-ai-cyber-resilience-act-and-artificial-intelligence) - AI-powered CRA compliance platform for product inventory, risk assessment, testing, documentation, vulnerability reporting. Focus on SME needs with training modules.
- [OCCTET](https://occtet.eu) - Open Source Compliance Comprehensive Tools and Resources. Open-source CRA tooling: FOSS SBOM generation, vulnerability tracking, and automated compliance for open-source components in digital products.
- [OSCRAT](https://oscrat.eu) - Open-Source Cyber Resilience Act Tools. The project presented its OSCRAT tool for CRA compliance at its final event on 11 September 2026.
- [CONFIRMATE](https://confirmate-project.eu) - Conformity assessment, metrics, compliance automation. Develops open-source tools on the Clouditor framework, penetration-testing methodology, multilingual training. Partners: Fraunhofer, CYEN, DNSC Romania.
- [CURIUM](https://curium-project.eu) - Cybersecurity resilience for IoT and microelectronics. Harmonised regulatory framework for ICT products under EUCSA and CRA; focus on certification of IoT and microelectronic components.
- [SECURE](https://www.secure4sme.eu) - €22M budget including €16M cascade funding for MSMEs. First open call January 2026 (€5M). Direct financial support, compliance tools, training for small businesses.
- [CRACoWi](https://www.cracowi.eu) - CRA Compliance Wizard. Step-by-step digital assistant guiding SMEs through secure design, lifecycle, and post-market compliance.
- [CYBERFORT](https://cyber-fort.eu) - Strengthening Cyber Defences of SMEs for CRA. Co-funded under Digital Europe Programme. Automated open-source compliance tools. Romania-Cyprus partnership coordinated by DNSC.
- [CRACY](https://cra-cy.eu) - CRA Made Easy. Consortium of 11 European cybersecurity technology providers. Belgium-Romania-Greece-Estonia partnership. Practical CRA tools for the supply chain.
- [TRUSTBOOST](https://www.trustboost.eu) - CyberBoost SaaS platform for real-time cybersecurity conformity and certification aligned with CRA, RED-DA, NIS2, CSA. Coordinated by NSAI (Ireland).
- [DETANGLE](https://detangleproject.eu/) - Untangling the Web of EU Cybersecurity Regulations. Project on the interplay of EU cybersecurity regulations; member of the CRA cluster.

---

## Books & Long-Form References

These books are **copyrighted**. Links go to publishers or neutral reference pages; no content is hosted here.

- [Designing Secure Software: A Guide for Developers](https://nostarch.com/designing-secure-software) by Loren Kohnfelder — The engineering handbook behind CRA essential requirements. Part I covers the conceptual foundation (Trust, Authenticate/Authorize/Audit "Gold Standard", mitigation, design patterns, cryptography); Part II integrates security into design and the 6-step Security Design Review process that notified bodies will examine under Art. 32(2)(a); Part III drills into concrete practices — the GotoFail and Heartbleed case studies, untrusted-input handling, web security, security testing — that eliminate the vulnerability classes Annex I Part I (2)(a) targets. *Essential reading for engineers.* *(No Starch Press, 2021)*
- [Practical Vulnerability Management](https://nostarch.com/practical-vulnerability-management) by Andrew Magnusson — Operational handbook for running a vulnerability-management programme — exactly the day-to-day practice CRA Annex I Part II demands. Covers component and CVE data collection, Cull-Rank triage, the five response types (patch, mitigation, systemic, accept, defence-in-depth with validation), and PSIRT stakeholder management. Part II builds a working system with free tools (Nmap, OpenVAS, cve-search, Metasploit). *The operational playbook for Annex I Part II (1)-(8).* *(No Starch Press, 2020)*
- [Threat Modeling Best Practices](https://www.packtpub.com/en-ca/product/threat-modeling-best-practices-9781805129196) by Derek Fisher — 322-page engineering-facing threat-modelling handbook covering STRIDE, DREAD, ISO 27005, NIST SP 800-30, FAIR, OCTAVE, RMF; cloud/supply-chain/IoT/AI threat modelling with formal adversary models (Dolev-Yao, Byzantine, honest-but-curious); building a threat-modelling practice (SMART, maturity models, CoE/CoP). Maps directly onto CRA Art. 13(2) risk-assessment obligation. *(Packt Publishing, 2025)*
- [NIST SP 800-30 Rev. 1 — Guide for Conducting Risk Assessments](https://csrc.nist.gov/pubs/sp/800/30/r1/final) by NIST — The most widely-adopted risk-assessment methodology: threat identification, vulnerability analysis, likelihood, impact, risk determination. CRA Art. 13(2) requires a risk assessment, Art. 13(3) requires it documented and updated; NIST SP 800-30 provides a defensible structured approach. *Free PDF from NIST.* *(NIST, 2012)*
- [OWASP Developer Guide v4](https://devguide.owasp.org/) — Broad free developer guide covering secure-design principles, threat modelling, implementation, testing, operations. Useful complement to Kohnfelder. *Free; OWASP.*
- [OWASP CycloneDX — Authoritative Guide to SBOM](https://cyclonedx.org/guides/OWASP_CycloneDX-Authoritative-Guide-to-SBOM-en.pdf) — Free deep guide to SBOM production and consumption; directly relevant to Annex I Part II (1). *Free; OWASP.*

---

## Academic & Research

- [ENISA Threat Landscape (annual)](https://www.enisa.europa.eu/publications/enisa-threat-landscape-2024) - Annual assessment of the EU threat landscape; useful context for CRA risk assessments under Art. 13(2).
- [Joint Research Centre — CRA Publications](https://joint-research-centre.ec.europa.eu/) - JRC publishes technical analysis supporting Commission CRA policy.
- [SBOM research — Fraunhofer AISEC](https://www.aisec.fraunhofer.de/en.html) - Academic research on SBOM tooling and verification; frequently cited in ENISA SBOM study.
- [CVE / CWE / CAPEC (MITRE)](https://cve.mitre.org/) - The vulnerability-identifier ecosystem that every CRA PSIRT operates within.
- [FIRST CVSS v4.0](https://www.first.org/cvss/v4-0/) - The severity-scoring framework referenced throughout CRA vulnerability management.

---

## Community, Portals & Further Reading

- [European Commission — Cyber Resilience Act page](https://digital-strategy.ec.europa.eu/en/policies/cyber-resilience-act) - The official landing page. Bookmark.
- [DG CNECT](https://digital-strategy.ec.europa.eu/en) - Directorate-General for Communications Networks, Content and Technology — Commission team responsible for CRA.
- [ENISA — Product Security](https://www.enisa.europa.eu/topics/product-security) - ENISA's hub for its CRA work, including the Single Reporting Platform, SME material, and publications.
- [CCC — Consumer Choice Centre CRA analysis](https://consumerchoicecenter.org/) - Consumer-facing CRA commentary.
- [Eurosmart](https://www.eurosmart.com/) - Industry association for the digital security industry; publishes CRA conformity-assessment briefings.
- [DIGITALEUROPE](https://www.digitaleurope.org/) - Industry-side advocacy and CRA position papers.
- [BSA | The Software Alliance](https://www.bsa.org/) - Software-industry CRA analysis.
- [Open Source Initiative (OSI) — CRA pages](https://opensource.org/) - OSI commentary on Art. 2 (open-source scope) and Art. 24 (open-source stewards).
- [Open Regulatory Compliance Working Group (ORC WG)](https://orcwg.org/cra/) - Eclipse Foundation-hosted working group in which open-source foundations collaborate on CRA compliance.
- [OpenSSF — EU Cyber Resilience Act resources](https://openssf.org/public-policy/eu-cyber-resilience-act/) - Open Source Security Foundation's CRA material for open-source maintainers, stewards, and manufacturers. *Free.*
- [OpenChain CRA Compliance Requirements & Checklist](https://github.com/OpenChain-Project/CRA-Compliance) - Community checklist of CRA requirements maintained by the OpenChain Project. *Free.*
- [Understanding the EU Cyber Resilience Act (LFEL1001)](https://training.linuxfoundation.org/express-learning/understanding-the-eu-cyber-resilience-act-cra-lfel1001/) - Linux Foundation express-learning course on the CRA. *Free.*
- [Cyber Resilience Act: a guide to the regulation (Cybersecurity Database)](https://www.cybersecuritydatabase.org/en/guides/cra/) - Free guide covering key dates, product categories, essential requirements, reporting obligations and follow-up acts, with links to the official texts. *Free.*
- [CRA Readiness Check (GitHub Action)](https://github.com/GerardD95/cra-readiness-action) - Free, dependency-free GitHub Action that scans a repository for indicative CRA signals (vulnerability disclosure policy, SBOM, dependency update automation, security scanning, support period) and prints a score and fix list; companion [browser gap check](https://gerardd95.github.io/cra-readiness-site/) runs a 22-question self-assessment locally. Indicative only, not a conformity assessment. *MIT.*

---

## Contributing

Contributions are welcome. Please:

1. Read [CONTRIBUTING.md](CONTRIBUTING.md) first. Tools go in [`TOOLS.md`](TOOLS.md), not in this file.
2. Only add **resources that are publicly available and relevant to the CRA** (regulation text, harmonised standards, official guidance, research, open-source tools, public webinars, books).
3. **Respect copyright:** link to the official catalogue page for paid standards and published books; do **not** submit PDF uploads of copyrighted material.
4. Follow the existing entry format: `- [Title](URL) - One or two factual sentences about the resource and its CRA relevance. *Paid/free/draft notes.*`
5. Keep descriptions factual, not promotional.
6. Open a pull request with a clear title (e.g., `add EN 304-624 deep-dive by STAN4CRA`).

---

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the maintainer has waived all copyright and related or neighbouring rights to this list. The curation and descriptions are released into the public domain via [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/).

The PDFs mirrored in `docs/eu/`, `presentations/`, and `Vertical_Standards/` retain the rights of their original authors. EU publications are reused under [Commission Decision 2011/833/EU](https://eur-lex.europa.eu/eli/dec/2011/833/oj); presentation slides are mirrored as released by CEN, CENELEC, ETSI, ENISA, and the STAN4CRA/CYBERSTAND projects; archived ETSI working drafts remain © ETSI. If you are the rights-holder of any mirrored material and wish it removed, please open an issue.

---

## Maintainer

- 💼 [LinkedIn — Jeans Koo](https://www.linkedin.com/in/jeans-koo/)

*For questions, corrections, or to contribute a resource, open an issue or pull request — see [CONTRIBUTING.md](CONTRIBUTING.md).*
