<div align="center">

# Propugn

### Vulnerability intelligence and security workbench for the people who defend, test and ship software

One platform · Five role-based workspaces · Grounded in trusted public sources

![Status](https://img.shields.io/badge/status-active%20development-0A47E8)
![Next.js](https://img.shields.io/badge/Next.js-15-000000?logo=nextdotjs)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Tests](https://img.shields.io/badge/tests-Vitest-6E9F18?logo=vitest&logoColor=white)

**Propugn is in active development. A live demo is available on request.**

![Propugn landing page](screenshots/landing.png)

</div>

---

## Table of Contents

- [The Problem](#the-problem)
- [The Solution](#the-solution)
- [Screenshots](#screenshots)
- [Core Platform](#core-platform)
- [Role-Based Workspaces](#role-based-workspaces)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Engineering Highlights](#engineering-highlights)
- [Security and Privacy by Design](#security-and-privacy-by-design)
- [Integrations](#integrations)
- [Responsible Use](#responsible-use)
- [Data Sources and Attribution](#data-sources-and-attribution)
- [Author](#author)

---

## The Problem

Security work is fragmented. A single vulnerability can look different across five advisory databases. Developers don't know whether a CVE actually affects their version. Bug bounty hunters lose track of scope. Red team activity gets mistaken for real attacks. SOC teams juggle raw logs, detections and threat intel in separate tools.

Most platforms try to serve everyone with the same screen, so they end up serving no one well.

## The Solution

Propugn combines **unified vulnerability intelligence** with **workflows built for specific security roles**. Each user picks a role, and Propugn shows the tools that role actually needs, all backed by the same verified data and an assistive AI layer.

Propugn is a **planning, intelligence, tracking and reporting platform**. It never runs attacks, scans or exploits against anyone's systems. Execution stays with the user, in their own authorised tools.

---

## Screenshots

<table>
  <tr>
    <td><img src="screenshots/cve-record.png" alt="Unified CVE record"/><br/><sub><b>Unified CVE record</b> with KEV, CVSS, affected ranges and evidence</sub></td>
    <td><img src="screenshots/explain-for-me.png" alt="Explain for me"/><br/><sub><b>Explain for me</b>: a role-aware AI explanation grounded in the record</sub></td>
  </tr>
  <tr>
    <td><img src="screenshots/developer-project.png" alt="Developer project scan"/><br/><sub><b>Developer</b>: a dependency scan with fix recommendations</sub></td>
    <td><img src="screenshots/bug-bounty-scope.png" alt="Scope Guardian"/><br/><sub><b>Bug Bounty</b>: Scope Guardian checks every target</sub></td>
  </tr>
  <tr>
    <td><img src="screenshots/redteam-oplog.png" alt="Red team operation log"/><br/><sub><b>Red Team</b>: a hash-chained operation log</sub></td>
    <td><img src="screenshots/soc-investigate.png" alt="SOC investigation"/><br/><sub><b>SOC</b>: log investigation with click-to-pivot</sub></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><img src="screenshots/soc-detections.png" alt="Sigma detections" width="60%"/><br/><sub><b>SOC</b>: Sigma detections with test-before-activate</sub></td>
  </tr>
</table>

---

## Core Platform

### Vulnerability Intelligence
- Unified CVE records that merge several trusted sources into one view
- CISA Known Exploited Vulnerabilities (KEV) flags on every record
- CVSS severity, CWE weaknesses, affected version ranges and full timelines
- Public exploit references (metadata only, nothing is ever downloaded or run)
- Advisory comparison: where the sources agree, differ or are missing data
- Automated daily data refresh

### Propugn AI
- **Explain for me:** a plain-language CVE explanation adapted to the user's role, with a priority level
- **Propugn Assistant:** a chat assistant grounded only in Propugn data, which drops identifiers it cannot verify
- Drafting help for fixes, findings and reports
- Sensitive values are masked before processing, and usage logs keep counts only
- An optional local model mode, where data never leaves the device
- Assistive by design: it drafts and suggests, and the user always decides
- Safety guardrails: it refuses exploit code, payloads, malware and attacks on systems the user doesn't own

### Team Workspaces
- Owner, Admin, Member and Viewer roles
- Time-limited invite links
- A command palette (Ctrl + K) for fast navigation
- Light and dark themes

---

## Role-Based Workspaces

<details open>
<summary><b>👨‍💻 Developer: ship secure code without slowing down</b></summary>

- Dependency scanning for npm and Python projects, with immutable scan snapshots
- "Why am I affected?" explanations for every finding
- Fix recommendations and one-click fix pull requests
- Pull request policy that can block new Critical, High or KEV issues, with justified exceptions
- CI/CD workflow security review (14 rules)
- OpenAPI contract analysis and breaking-change comparison
- JWT Inspector (local) and Security Headers Analyzer

</details>

<details>
<summary><b>🔬 Security Researcher: investigate with evidence, not guesswork</b></summary>

- A vulnerability workbench with provider evidence, references, weaknesses, a timeline and research notes
- Package exposure checks by exact version
- Advisory comparison across sources
- Batch triage of up to 50 identifiers, with CSV and JSON export
- Research collections with review status and Markdown export
- Search by CVE, GHSA, EDB-ID, package@version or keyword

</details>

<details>
<summary><b>🎯 Bug Bounty Hunter: stay in scope and write reports that get accepted</b></summary>

- **Scope Guardian:** server-side checks of every target against program scope, exclusions and scope age
- Recon import from popular open-source tools, with tool signals kept separate from confirmed findings
- Endpoint and API inventory, JavaScript analysis with secret masking, and an OWASP API Top 10 checklist
- HTTP Lab: request inspection with redaction, response diffing, and cookie, session and OAuth checks
- An access control testing matrix across test identities
- Findings with confidence levels, from initial signal to validated
- A report builder for HackerOne, Bugcrowd, Intigriti and VDP, with a readiness checklist and human-review attestation
- An encrypted local vault for confidential program data
- Learning Lab and Logic Lab for skill building

</details>

<details>
<summary><b>🛡️ Red Team Operator: authorised engagements with accountability built in</b></summary>

- Engagement setup with Rules of Engagement, scope, testing windows and client sign-off before activation
- Role-based approvals (lead, operator, observer, client approver) for high-risk steps
- An adversary emulation planner mapped to MITRE ATT&CK, with threat-actor playbooks and Navigator export
- An initial-access intelligence ranking for the client's tech stack
- A hash-chained, append-only operation log with one-click integrity verification
- A deconfliction desk with scoped, expiring keys so the blue team can verify activity
- A purple team scorecard, Sigma detection handoff and a cleanup ledger
- Final reports in Markdown, PDF and Word, frozen with a SHA-256 fingerprint

</details>

<details>
<summary><b>📊 SOC Analyst: from raw logs to tested detections</b></summary>

- Log ingestion across Windows and Sysmon, syslog, CEF, LEEF, CloudTrail, Zeek, Suricata, Okta, Entra, firewall CSV and more
- Preview and field remapping before import, plus optional pseudonymisation of usernames and emails
- Configurable retention
- A pipe-style query language with a time chart, field explorer and click-to-pivot
- An in-house Sigma detection engine with a draft, test and activate lifecycle
- A curated SigmaHQ rule library
- Token-secured HTTPS ingest for Fluent Bit and Vector, with rate limits
- A deconfliction check against authorised red team activity

</details>

---

## Architecture

```mermaid
flowchart LR
    subgraph Sources[Public Intelligence Sources]
        NVD[NVD]
        OSV[OSV]
        GHSA[GitHub Advisories]
        KEV[CISA KEV]
        EPSS[FIRST EPSS]
        EDB[Exploit-DB metadata]
    end

    Sources -->|Scheduled sync jobs| Intel[(Intelligence Store)]

    subgraph App[Propugn Web App]
        UI[Role-based UI]
        API[Server routes and actions]
        AI[Propugn AI layer]
        Guard[Scope and policy guards]
    end

    Intel --> API
    API <--> DB[(Application Database<br/>with row-level security)]
    UI <--> API
    API --> Guard
    API <--> AI

    GH[GitHub App] <--> API
    VSC[VS Code Extension] <--> API
    Ship[Fluent Bit / Vector] -->|HTTPS ingest| API
```

**Design decisions**
- **Two data stores:** a high-read intelligence store for millions of vulnerability records, kept apart from the transactional app database that holds user and workspace data.
- **Row-level security** isolates every workspace's data at the database layer, not only in the app code.
- **Guards on the server:** checks like scope validation and approval rules are enforced server-side, so the UI can't bypass them.
- **Grounded AI:** AI answers draw only on stored records, and unverifiable identifiers are removed before display.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 15 (App Router), React, TypeScript, Tailwind CSS |
| Backend | Next.js server actions and route handlers |
| Databases | PostgreSQL (row-level security), libSQL intelligence store |
| Auth | Email and password with verification, Google and GitHub OAuth |
| Data pipeline | Scheduled GitHub Actions sync jobs |
| Validation | Zod |
| Testing | Vitest |
| Integrations | GitHub App, VS Code Extension API |

---

## Engineering Highlights

- **Tamper-evident logging:** red team operation logs are hash-chained and append-only, so any change to a past entry breaks the chain and shows up in verification.
- **Custom Sigma engine:** detection rules are parsed and evaluated in-house, with a test-before-activate workflow that stops untested rules from going live.
- **Precise scope matching:** wildcard, CIDR and exclusion logic where exclusions always win, and `*.example.com` deliberately does not match the bare domain.
- **Multi-format log parsing:** a normaliser that handles more than ten log formats with field remapping and consistent pseudonymisation.
- **Advisory reconciliation:** records from several sources are compared field by field to show agreement, differences and gaps.
- **Privacy-first AI:** masking before processing, a local-model option, encrypted keys and count-only usage logs.
- **Role-based product design:** one codebase serving five distinct workflows through role-aware navigation and permissions.

---

## Security and Privacy by Design

- Workspace isolation enforced at the database layer
- Encrypted storage of credentials and API keys
- Sensitive data masking before any AI processing
- Local-only modes for confidential work
- Server-side rate limiting and CAPTCHA on sign-up
- Strict link and input sanitisation
- No offensive execution from Propugn's servers

---

## Integrations

| Integration | What it does |
|---|---|
| **GitHub App** | Connects repositories, rescans on push and adds dependency, workflow and API security checks to pull requests |
| **VS Code Extension** | Local workflow, API and secret checks, dependency matching, CVE search and AI fix suggestions inside the editor |
| **Log shippers** | Secure HTTPS ingest from Fluent Bit and Vector |

---

## Responsible Use

Propugn is built for **authorised security work only**. Use it only on systems you own or have explicit written permission to test, and always follow the rules of the program or engagement you are working on.

---

## Data Sources and Attribution

Propugn is built on the work of the open security community.

- **NVD:** This product uses the NVD API but is not endorsed or certified by the NVD.
- **OSV:** Open Source Vulnerabilities database, licensed under CC-BY 4.0.
- **GitHub Advisory Database**
- **CISA Known Exploited Vulnerabilities Catalog**
- **FIRST EPSS:** Exploit Prediction Scoring System by FIRST.
- **Exploit-DB:** metadata only, licensed under GPL-2.0.
- **MITRE ATT&CK®:** © The MITRE Corporation. Used under the ATT&CK terms of use.
- **SigmaHQ:** detection rules under the Detection Rule License (DRL) 1.1, with credit to each rule's author.

---

## Author

**Divyam Jangra**  
B.E. Computer Science (Cyber Security)

I designed and built Propugn end to end: the product design, frontend, backend, data pipeline, AI layer and integrations.

📧 **propugn.security@gmail.com**  
Open to feedback, demos and collaboration.

---

<div align="center">

© 2026 Propugn. All rights reserved. Source code is private. This repository is a public project overview.

</div>
