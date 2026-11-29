<div align="center">
  <h1>SOAR PLATFORM</h1>
  <h3>SECURITY ORCHESTRATION, AUTOMATION &amp; INCIDENT RESPONSE</h3>
  <p><strong>DESIGNED AND DEVELOPED FROM SCRATCH</strong></p>
  <p>Security Engineering · SIEM Integration · Threat Intelligence · Incident Response</p>
  <p>
    <img src="https://img.shields.io/badge/SECURITY_ENGINEERING-7C3AED?style=for-the-badge" alt="Security Engineering" />
    <img src="https://img.shields.io/badge/SIEM_%26_SOAR-6D28D9?style=for-the-badge" alt="SIEM and SOAR" />
    <img src="https://img.shields.io/badge/DEVSECOPS-4338CA?style=for-the-badge" alt="DevSecOps" />
  </p>
  <p><strong>Project Author &amp; Developer</strong></p>
  <h3>Lamhamedi-Cherradi Younes</h3>
  <p><em>Security Engineer · SIEM &amp; SOAR Engineering · DevSecOps · Systems Integration</em></p>
  <p>
    <img src="https://img.shields.io/badge/TheHive-F4B400?style=flat-square&amp;labelColor=242038" alt="TheHive" />
    <img src="https://img.shields.io/badge/Cortex-7C3AED?style=flat-square" alt="Cortex" />
    <img src="https://img.shields.io/badge/MISP-2563EB?style=flat-square" alt="MISP" />
    <img src="https://img.shields.io/badge/Wazuh-2563EB?style=flat-square" alt="Wazuh" />
    <img src="https://img.shields.io/badge/Django-092E20?style=flat-square&amp;logo=django" alt="Django" />
    <img src="https://img.shields.io/badge/NetworkX-475569?style=flat-square" alt="NetworkX" />
    <img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square" alt="AWS" />
  </p>
  <hr />
  <h2>FULL PROJECT VIDEO DEMONSTRATION</h2>
  <p>Explore the custom SOAR platform, detection and correlation, threat intelligence, TheHive case management, and authorized incident response.</p>
  <p><a href="https://www.youtube.com/watch?v=-YEg57C7JsY"><img src="https://img.shields.io/badge/WATCH_FULL_DEMONSTRATION-FF0000?style=for-the-badge&amp;logo=youtube&amp;logoColor=white" alt="Watch the full demonstration on YouTube" /></a></p>
  <p><strong>Direct video link:</strong> <a href="https://www.youtube.com/watch?v=-YEg57C7JsY">https://www.youtube.com/watch?v=-YEg57C7JsY</a></p>
  <p><em>End-of-Study Engineering Project · DXC Technology Morocco</em></p>
</div>

---

---

## 01 — Project Overview

I designed and developed a **Security Orchestration, Automation and Response (SOAR) platform from scratch**, integrating security event ingestion, detection and correlation, threat intelligence, AI-assisted investigation, case management and authorized incident response into a unified SOC workflow.

Developed as an end-of-study project (PFE) in collaboration with **DXC Technology Morocco**, the platform demonstrates end-to-end security operations in a controlled SOC environment across three threat domains: phishing, web application attacks and Active Directory threats.

The custom orchestration layer coordinates existing security technologies, including **TheHive, Cortex, MISP and Wazuh**. TheHive provides alert and case management; the custom platform implements correlation, enrichment coordination, analyst workflows and response automation. AI is a decision-support component, not the SOAR platform itself or the authority for containment.

---

## 02 — Engineering Contribution

| Domain | Implementation |
|---|---|
| Security architecture | Design of the detection-to-response workflow and integration boundaries |
| SIEM integration | Ingestion and filtering of security telemetry from multiple sources |
| Detection engineering | Source-based correlation, rolling windows and campaign analysis |
| SOAR engineering | Custom orchestration logic, workflow state and response actions |
| Threat intelligence | Observable enrichment and confirmed-indicator feedback through MISP |
| Incident management | TheHive alert and case lifecycle integration |
| Security analysis | Cortex analyzers, graph analytics and AI-assisted triage |
| Full-stack engineering | Django backend, authenticated REST APIs, analyst and supervisor dashboards |
| Real-time systems | ASGI and WebSocket-based event delivery |
| Cloud infrastructure & DevSecOps | AWS deployment, service integration and security-conscious configuration |
| Testing & validation | Controlled attack simulations, workflow testing and performance optimization |

---

## 03 — High-Level Architecture

```mermaid
flowchart TD
    subgraph SOURCES[Security telemetry]
        MAIL[Email capture service]
        WEB[Web attack logs]
        AD[Windows Security and Sysmon events]
        WAZ[Wazuh / log forwarding]
        AD --> WAZ
    end
    subgraph SOAR[Custom SOAR platform - Django / ASGI]
        P[Phishing collector]
        W[Web log collector]
        A[Authenticated AD ingestion API]
        C[Filtering and correlation]
        AI[AI-assisted analysis]
        E[Enrichment orchestration]
        F[Analyst workflow and response engine]
        P --> C
        W --> C
        A --> C
        C --> AI --> E --> F
    end
    MAIL --> P
    WEB --> W
    WAZ --> A
    E <-->|IOC lookup and feedback| MISP[MISP - Threat intelligence]
    E <-->|Analyzer jobs and results| COR[Cortex - Observable analysis]
    F <-->|Alerts and cases| HIVE[TheHive - Case management]
    F <-->|WebSocket events and analyst actions| UI[SOC analyst and supervisor dashboards]
    F -->|Authorized containment| FW[Host firewall]
    F -->|Authorized account actions| DC[Active Directory]
    classDef input fill:#DBEAFE,stroke:#2563EB,color:#172554
    classDef core fill:#EDE9FE,stroke:#7C3AED,color:#2E1065
    classDef integration fill:#CFFAFE,stroke:#0891B2,color:#164E63
    classDef response fill:#DCFCE7,stroke:#16A34A,color:#14532D
    classDef review fill:#FFEDD5,stroke:#EA580C,color:#7C2D12
    class MAIL,WEB,AD,WAZ input
    class P,W,A,C,AI,E,F core
    class MISP,COR,HIVE integration
    class FW,DC response
    class UI review
```

This is a conceptual reconstruction of the documented integrations, not a disclosure of private deployment topology. External analyzer enrichment is applied where relevant, particularly to phishing observables.

---

## 04 — Security Event Ingestion

| Module | Collection mechanism | Security context |
|---|---|---|
| Phishing | Poll email capture service and parse MIME messages | Headers, sender/recipient, SPF/DKIM, URLs and domains |
| Web security | Monitor inbound log directory and parse structured records | Web attack activity and source indicators |
| Active Directory | Authenticated REST endpoint receiving forwarded events | Authentication and account-management activity |

The ingestion layer filters telemetry according to each module's detection objectives. In the AD module, process and DNS telemetry outside the selected investigation scope is filtered before persistence. This is a workload-specific design choice, not a recommendation to discard these valuable event categories from a general-purpose SIEM.

---

## 05 — Detection & Correlation Engineering

The correlation engine groups related events by source indicator within rolling time windows. Once the relevant threshold is reached, a campaign summary is generated for further analysis. Increasing event counts trigger progressive re-analysis of ongoing campaigns.

```mermaid
flowchart LR
    A[Raw events] --> B[Parse and filter]
    B --> C[Group by source indicator]
    C --> D[Rolling time window]
    D --> E{Threshold reached?}
    E -->|No| D
    E -->|Yes| F[Campaign summary]
    F --> G[Threat analysis]
    G --> H[Create or update alert]
    H --> I[Progressive re-analysis]
    I --> G
    classDef input fill:#DBEAFE,stroke:#2563EB,color:#172554
    classDef core fill:#EDE9FE,stroke:#7C3AED,color:#2E1065
    classDef integration fill:#CFFAFE,stroke:#0891B2,color:#164E63
    classDef response fill:#DCFCE7,stroke:#16A34A,color:#14532D
    classDef review fill:#FFEDD5,stroke:#EA580C,color:#7C2D12
    class A,B,C,D input
    class E,F,G core
    class H integration
    class I response
```

Idempotent alerting ensures that re-analysis updates an existing campaign alert rather than repeatedly generating duplicate records in TheHive.

---

## 06 — AI-Assisted Threat Analysis

The LLM receives structured campaign data and generates four outputs: a threat summary including possible attacker intent, an estimated Cyber Kill Chain stage, potential next activity and a recommended action.

These assessments are advisory. Predictions are not verified facts, and sensitive response operations remain gated by analyst confirmation.

---

## 07 — Threat Intelligence & Observable Analysis

**MISP** provides observable lookups and supports a feedback loop in which confirmed malicious indicators can be added to the intelligence platform. **Cortex** coordinates analyzer jobs for relevant phishing observables, including reputation and sandbox analysis where supported.

```mermaid
flowchart TD
    A[Extract IPs, domains, URLs and email addresses] --> B[MISP lookup]
    A -->|Phishing observables| C[Cortex analyzer jobs]
    C --> D[Asynchronous results]
    B --> E[Consolidated investigation context]
    D --> E
    E --> F[Analyst validation]
    F --> G{Confirmed malicious?}
    G -->|Yes| H[Record confirmed indicator in MISP]
    G -->|No| I[No malicious-indicator publication]
    H -. Future enrichment .-> B
    classDef input fill:#DBEAFE,stroke:#2563EB,color:#172554
    classDef core fill:#EDE9FE,stroke:#7C3AED,color:#2E1065
    classDef integration fill:#CFFAFE,stroke:#0891B2,color:#164E63
    classDef response fill:#DCFCE7,stroke:#16A34A,color:#14532D
    classDef review fill:#FFEDD5,stroke:#EA580C,color:#7C2D12
    class A input
    class E,F,G core
    class B,C,D integration
    class H response
    class I review
```

External enrichment runs asynchronously so slow or temporarily unavailable services do not block the entire investigation workflow. Pending enrichment is surfaced to the analyst.

---

## 08 — TheHive Integration & Case Management

TheHive is the dedicated case-management component integrated with the custom SOAR engine. The platform coordinates alert creation, campaign updates, investigation context, observable registration, MITRE ATT&CK tagging and incident documentation.

```mermaid
sequenceDiagram
    participant S as Custom SOAR engine
    participant T as TheHive
    participant A as SOC analyst
    participant R as Response targets
    S->>S: Correlate and analyze security events
    S->>T: Create or update enriched alert
    S-->>A: Present investigation context
    A->>S: Claim investigation and submit verdict
    alt True positive
        A->>S: Authorize containment
        S->>R: Execute approved response
        R-->>S: Return action result
        S->>T: Promote to case and record remediation
        S->>T: Finalize incident documentation
    else False positive
        S->>S: Lock containment controls
        S->>T: Document verdict and close alert
    end
```

TheHive handles the case record; the custom SOAR application implements the orchestration and analyst-facing workflow. The diagram summarizes the logical lifecycle rather than prescribing an exact API call order for every module.

---

## 09 — Incident Response & Security Automation

| Threat domain | Response capability |
|---|---|
| Web application attacks | Authorized host-firewall IP blocking and internal blacklist updates |
| Active Directory threats | Authorized account disabling and session containment using PowerShell and WinRM |
| Phishing | Observable analysis, analyst verdict and incident case documentation |
| Cross-module | Case creation, remediation summaries and confirmed-indicator feedback where applicable |

The workflow requires analyst assignment and a true-positive verdict before containment becomes available. False-positive verdicts lock containment actions. The controlled environment demonstrates real response execution while preserving human decision-making and auditability.

---

## 10 — Graph-Based Security Analytics

The platform uses NetworkX to introduce relationship context into phishing and Active Directory investigations.

```mermaid
flowchart TD
    A[Graph-based analytics] --> P[Phishing]
    A --> D[Active Directory]
    A --> W[Web security]
    P --> P1[Directed sender-recipient relationship graph]
    P1 --> P2[Unexpected communication signal]
    D --> D1[BloodHound export]
    D1 --> D2[Privilege relationship graph]
    D2 --> D3[Shortest paths to Domain Admin]
    W --> W1[Fixed infrastructure topology]
    W1 --> W2[Observed attack-path visualization]
    P2 --> R[Investigation context]
    D3 --> R
    W2 --> R
    classDef input fill:#DBEAFE,stroke:#2563EB,color:#172554
    classDef core fill:#EDE9FE,stroke:#7C3AED,color:#2E1065
    classDef integration fill:#CFFAFE,stroke:#0891B2,color:#164E63
    classDef response fill:#DCFCE7,stroke:#16A34A,color:#14532D
    classDef review fill:#FFEDD5,stroke:#EA580C,color:#7C2D12
    class A,P,D,W input
    class P1,D1,D2,W1 core
    class P2,D3,W2 integration
    class R review
```

- **Phishing:** Expected communication relationships complement email authentication and content checks.
- **Active Directory:** BloodHound relationship exports, including GenericWrite, WriteOwner and DCSync-related privileges, are modeled as graph edges. Shortest-path analysis provides a baseline exposure signal based on proximity to Domain Admin.
- **Web security:** A fixed topology visualization illustrates the components associated with observed attacks; it is not a NetworkX-computed attack path.

Unexpected relationships and short privilege paths are investigation signals, not independent proof of compromise or exploitability.

---

## 11 — Full-Stack Architecture & Real-Time SOC Workspaces

```mermaid
flowchart LR
    subgraph UI[SOC interfaces]
        A[Analyst workspace]
        B[Supervisor workspace]
    end
    subgraph APP[Custom application]
        API[Authenticated REST APIs]
        WS[ASGI / WebSockets]
        CORE[Django orchestration logic]
        DATA[(Application data store)]
        API --> CORE
        CORE --> DATA
        CORE --> WS
    end
    A -->|Commands and queries| API
    B -->|Queries and management| API
    WS -->|Live events| A
    WS -->|Live events| B
    CORE <-->|Integrations| EXT[TheHive / MISP / Cortex]
    classDef input fill:#DBEAFE,stroke:#2563EB,color:#172554
    classDef core fill:#EDE9FE,stroke:#7C3AED,color:#2E1065
    classDef integration fill:#CFFAFE,stroke:#0891B2,color:#164E63
    classDef response fill:#DCFCE7,stroke:#16A34A,color:#14532D
    classDef review fill:#FFEDD5,stroke:#EA580C,color:#7C2D12
    class A,B input
    class API,WS,CORE core
    class DATA,EXT integration
```

| Analyst workspace | Supervisor workspace |
|---|---|
| Personal investigation queue | Cross-module operational overview |
| Campaign and alert details | Analyst workload and resolution metrics |
| AI and CTI enrichment | Unassigned investigations and reassignment |
| Assignment, verdict and containment | Audit trail and integrated-service health checks |
| Case documentation and closure | MTTR and operational KPIs |

WebSockets deliver time-sensitive events to connected dashboards. REST polling is reserved for slower-changing aggregate statistics.

---

## 12 — Cloud Infrastructure, Deployment & DevSecOps

The project includes deployment on **AWS**, application and service integration, infrastructure configuration, operational troubleshooting and validation of the integrated environment.

```mermaid
flowchart TD
    A[Application and integration development] --> B[Configuration and dependency preparation]
    B --> C[Functional and security workflow testing]
    C --> D[AWS deployment]
    D --> E[Service connectivity validation]
    E --> F[Operational health and response testing]
    F --> G[Optimization and corrective changes]
    G --> A
    classDef input fill:#DBEAFE,stroke:#2563EB,color:#172554
    classDef core fill:#EDE9FE,stroke:#7C3AED,color:#2E1065
    classDef integration fill:#CFFAFE,stroke:#0891B2,color:#164E63
    classDef response fill:#DCFCE7,stroke:#16A34A,color:#14532D
    classDef review fill:#FFEDD5,stroke:#EA580C,color:#7C2D12
    class A,B,C input
    class D,E core
    class F integration
    class G response
```

The diagram describes the engineering lifecycle rather than claiming a specific CI/CD pipeline or cloud network design. Private infrastructure details, service credentials and deployment configurations are excluded.

---

## 13 — Performance Engineering & Results

The project documentation reports approximately **90–96% reduction in mean time to respond (MTTR)** across individual threat modules compared with a manual investigation baseline in the controlled demonstration environment.

| Engineering decision | Reported result or purpose |
|---|---|
| Correlation, AI-assisted triage and one-click containment | Approximately 90–96% lower MTTR by module in project tests |
| API payload optimization | Approximately 90% payload reduction on selected busiest endpoints |
| WebSocket delivery | Timely delivery of security events without continuous polling |
| Idempotent campaign alerting | Reduced duplication in case management |
| Asynchronous enrichment | Reduced blocking from external service calls |
| Scope-specific ingestion filtering | Reduced irrelevant telemetry in the investigation pipeline |

These are project-reported results, not independently validated production benchmarks. The exact test sample sizes, timings and measurement conditions should accompany the figures when available.

---

## 14 — Testing & Demonstration

Controlled simulator scripts were used to exercise phishing, web application and Active Directory threat scenarios. The scripts are not included in this public repository.

The demonstration validates the complete workflow from event ingestion and correlation through enrichment, analyst verdict, authorized response and incident documentation.

[**Watch the full demonstration on YouTube**](https://www.youtube.com/watch?v=-YEg57C7JsY)

---

## 15 — Technology Stack

| Layer | Technologies |
|---|---|
| Custom SOAR application | Python, Django |
| Communication | REST APIs, ASGI, WebSockets |
| Security monitoring | Wazuh, Windows Security logs, Sysmon |
| Case management | TheHive |
| Observable analysis | Cortex |
| Threat intelligence | MISP |
| Graph analytics | NetworkX, BloodHound exports |
| AI-assisted analysis | LLM integration |
| Response automation | PowerShell, WinRM, host firewall integration |
| Cloud deployment | AWS |
| Security frameworks | MITRE ATT&CK, Cyber Kill Chain |

---

## 16 — Confidentiality & Repository Access

**PUBLIC PROJECT DOCUMENTATION — PRIVATE SOURCE CODE**

This repository presents the project's engineering approach and conceptual architecture. The proprietary application source code, private configurations, credentials, infrastructure details and internal operational information are intentionally excluded. Access to private resources is subject to applicable authorization and institutional agreements.

---

<div align="center">
  <h2>SOAR PLATFORM</h2>
  <p><strong>DETECT · CORRELATE · ENRICH · INVESTIGATE · RESPOND</strong></p>
  <p><em>Security Engineering · SIEM Integration · SOAR · Threat Intelligence · DevSecOps</em></p>
  <p><a href="https://www.youtube.com/watch?v=-YEg57C7JsY"><img src="https://img.shields.io/badge/WATCH_PROJECT_DEMO-7C3AED?style=for-the-badge&amp;logo=youtube&amp;logoColor=white" alt="Watch the project demonstration" /></a></p>
  <p><a href="https://www.youtube.com/watch?v=-YEg57C7JsY">https://www.youtube.com/watch?v=-YEg57C7JsY</a></p>
</div>
