<div align="center">

<img src="assets/breachx-banner.png" alt="BREACHX — Cyber Threat Intelligence System" width="100%" />

# BREACHX

### Cyber Threat Intelligence & Data Breach Simulation Platform

**Detect threats. Analyze risks. Protect data.**

![Version](https://img.shields.io/badge/Release-v1.0-00B8D9?style=for-the-badge)
![Mode](https://img.shields.io/badge/Mode-Defensive%20Lab-ED3855?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Web-253449?style=for-the-badge)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Dependencies](https://img.shields.io/badge/Dependencies-None-00B894?style=flat-square)

[Overview](#overview) · [Capabilities](#core-capabilities) · [Architecture](#system-architecture) · [Quick start](#quick-start) · [Gallery](#application-gallery) · [Roadmap](#development-roadmap)

</div>

---

## Overview

BREACHX is a standalone, browser-based cybersecurity laboratory that models the workflow of a Security Operations Center (SOC). It brings synthetic breach exposure checks, explainable phishing risk assessment, simulated security telemetry, incident triage and structured reporting into a single interactive workspace.

The project was motivated by the security implications of customer data breaches and targeted social engineering. Its objective is to demonstrate how analysts can move from a potential exposure signal to a documented incident response without accessing real leaked records or interacting with live targets.

> [!IMPORTANT]
> BREACHX v1.0 is a defensive training prototype. It uses synthetic data and deterministic heuristics, not a live threat intelligence feed, external AI model or production SIEM.

## Core capabilities

| Module | Technical capability | Analyst outcome |
| :--- | :--- | :--- |
| **SOC dashboard** | Aggregates session events, active incidents and severity counts | Monitor simulated security posture |
| **Email exposure** | Normalizes input and compares it to fictional exposure records | Demonstrate breach notification workflows |
| **Phishing analysis** | Weighted pattern matching over message and URL text | Explain risk indicators and prioritize investigation |
| **Attack simulation** | Generates predefined bulk-access, authentication and phishing events | Rehearse defensive triage safely |
| **Incident response** | Tracks incident IDs, severity and state transitions | Manage investigation and resolution |
| **Security reporting** | Exports incident CSV and complete session JSON | Preserve structured demo evidence |

## Threat analysis workflow

<img src="assets/threat-analysis-workflow.png" alt="Conceptual BREACHX workflow from demo data through analysis, risk classification, incident response and reporting" width="100%" />

1. **Ingest:** Load synthetic exposure records or provide sample message text.
2. **Analyze:** Evaluate local matches and configured phishing indicators.
3. **Classify:** Assign heuristic risk or scenario-defined severity.
4. **Respond:** Acknowledge and resolve generated incidents.
5. **Report:** Export structured event and incident records for review.

## System architecture

```mermaid
flowchart TD
    UI[Browser interface] --> EMAIL[Email exposure lookup]
    UI --> PHISH[Phishing heuristic engine]
    UI --> SIM[Synthetic event generator]
    EMAIL --> EVENTS[(In-memory event log)]
    PHISH --> EVENTS
    SIM --> EVENTS
    PHISH -->|High risk| INC[(Incident records)]
    SIM --> INC
    EVENTS --> SOC[SOC dashboard]
    INC --> SOC
    INC --> IR[Incident response controls]
    IR --> INC
    INC --> CSV[CSV export]
    INC --> JSON[JSON export]
    EVENTS --> JSON
```

The application uses a single HTML entry point with embedded CSS and JavaScript. Event and incident state is maintained in browser memory. DOM updates synchronize the dashboard, incident table and reporting summary. No backend, API key or package manager is required.

### Phishing risk engine

The engine applies transparent, case-insensitive rules to input text. Each matching rule contributes its weight once. The sum is capped at 100.

| Risk indicator | Weight |
| :--- | ---: |
| Urgency or pressure | 20 |
| Credential-related language | 25 |
| Account verification request | 15 |
| Unencrypted HTTP URL | 20 |
| IP address used as URL host | 20 |
| Unusual payment language | 20 |
| Recognized URL shortener | 15 |

`score = min(100, sum of matched rule weights)`

| Score | Classification | Application behavior |
| :--- | :--- | :--- |
| 0–29 | Low | Informational event |
| 30–59 | Medium | Medium-severity event |
| 60–100 | High | High-severity event and new open incident |

Scores are illustrative, not calibrated probabilities. A low score does not establish that a message is safe. The engine does not resolve, visit or fetch URLs.

### Incident lifecycle

```mermaid
stateDiagram-v2
    [*] --> Open: Alert generated
    Open --> Investigating: Acknowledge
    Investigating --> Resolved: Resolve
    Resolved --> [*]
```

The response playbook presents validation, containment, evidence preservation, scope investigation, recovery and documentation as analyst guidance. The application does not perform those actions against real systems.

### Data model and exports

| Record | Fields |
| :--- | :--- |
| Event | `time`, `title`, `category`, `severity` |
| Incident | `id`, `title`, `severity`, `status`, `time` |
| JSON report | `mode`, `generatedAt`, `events`, `incidents` |
| CSV report | `id`, `title`, `severity`, `status`, `time` |

Event and incident exports omit user-entered emails and message content. Reloading the page resets session state.

## Technology stack

| Layer | Implementation |
| :--- | :--- |
| Presentation | HTML5, CSS3, responsive dark interface |
| Application logic | Vanilla JavaScript |
| Detection | Local lookup and regular-expression heuristics |
| State | In-memory arrays and predefined fictional records |
| Reports | Browser Blob API, CSV and JSON |
| Deployment | Local browser or static web hosting |

## Quick start

**Requirements:** A modern browser such as Chrome, Edge or Firefox. No installation or API credentials are required.

### Run locally

Download the repository using **Code → Download ZIP**, extract it and open `index.html`.

Alternatively, if Python is installed, run a local static server from the extracted repository directory:

```bash
python -m http.server 8000
```

Open `http://localhost:8000` in your browser. The core application also works by opening the file directly.

### Guided demonstration

| Step | Test action | Expected result |
| :--- | :--- | :--- |
| 01 | Open the overview | Seven seeded events and two open incidents |
| 02 | Check `alex@example.test` | Fictional email, name and delivery-address exposure |
| 03 | Check `unknown@example.test` | No match in the demo dataset |
| 04 | Load the safe phishing sample and analyze | High heuristic risk, 80/100 |
| 05 | Generate a bulk-data-access simulation | Three synthetic events and one critical incident |
| 06 | Acknowledge, then resolve an open incident | Status advances and counters refresh |
| 07 | Export CSV and JSON | Local report downloads |

## Application gallery

The following captures show the existing v1.0 application with synthetic data. The banner, workflow artwork and poster are branding illustrations, not screenshots.

| SOC overview | Email exposure |
| :---: | :---: |
| <img src="images/01-dashboard.png" alt="SOC dashboard" width="100%" /> | <img src="images/02-email-exposure.png" alt="Email exposure checker" width="100%" /> |
| **Phishing assessment** | **Defensive simulation** |
| <img src="images/03-phishing-analysis.png" alt="Phishing assessment" width="100%" /> | <img src="images/04-attack-simulation.png" alt="Defensive event simulation" width="100%" /> |
| **Incident response** | **Security reports** |
| <img src="images/05-incident-response.png" alt="Incident response" width="100%" /> | <img src="images/06-security-reports.png" alt="Security reporting" width="100%" /> |

## Repository structure

```text
BREACHX-Threat-Intelligence-System/
├── index.html                       # Standalone web application
├── README.md                        # Technical documentation
├── assets/
│   ├── breachx-banner.png           # Repository hero artwork
│   ├── breachx-project-poster.png   # Project showcase poster
│   └── threat-analysis-workflow.png # Conceptual workflow artwork
└── images/
    ├── 01-dashboard.png
    ├── 02-email-exposure.png
    ├── 03-phishing-analysis.png
    ├── 04-attack-simulation.png
    ├── 05-incident-response.png
    └── 06-security-reports.png
```

## Security, privacy and scope

- All operational data is fictional; no real breach datasets are bundled.
- Core analysis is local. The application does not scan external networks, submit credentials or visit analyzed URLs.
- The demo has no persistent storage, authentication, backend or live security telemetry.
- Report exports are training artifacts, not forensic evidence from a real investigation.
- The existing application includes an illustrative DoorDash case-study reference; its dates and figures have not been independently verified here.
- For a real exposure check, use a trusted breach notification service directly. A negative demo match is not proof of safety.

## Development roadmap

| Status | Capability |
| :--- | :--- |
| Implemented | Local demo dashboard, synthetic event generator, exposure lookup, phishing heuristics, incident lifecycle, report exports |
| Planned | Backend API with persistent storage and secure analyst authentication |
| Planned | Authorized threat intelligence feeds and indicator enrichment |
| Planned | AI-assisted classification and explainable incident summaries |
| Planned | MITRE ATT&CK mapping, live telemetry ingestion and SIEM interoperability |
| Planned | Automated tests, audit trails and production security hardening |

## Project showcase

<img src="assets/breachx-project-poster.png" alt="BREACHX project branding and defensive workflow poster" width="100%" />

## Author

**Davinder Singh** — Project developer

[GitHub profile](https://github.com/thedavinder01)

## Responsible use

BREACHX is intended for cybersecurity education, authorized defensive exercises and portfolio demonstrations. It is an independent project, not affiliated with DoorDash or any threat intelligence provider. No license has been specified for this repository; add a license of your choice before distributing it under open-source terms.

---

<div align="center">

**BREACHX v1.0** · Built for defensive cybersecurity education

Detect threats. Analyze risks. Protect data.

</div>
