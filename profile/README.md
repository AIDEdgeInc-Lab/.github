<h1 align="center">AID Edge Inc. — Velorona</h1>
<p align="center"><i>Degradation Intelligence for microwave and wireless links, and the engineering tools behind it. Canada.</i></p>

<p align="center">
<img src="AEI-Lab-Image1.png" alt="AID Edge Inc. Logo" height="400"/>
</p>

---

## ✦ Products

| Product | What it is | Access |
|---|---|---|
| [**Velorona for QGIS**](https://plugins.qgis.org/plugins/velorona/) | Desktop plugin: path clearance, rain-fade exposure and satellite geometry inside QGIS, with every input labelled. Source and install guide: [velorona-qgis-plugin](https://github.com/AIDEdgeInc-Lab/velorona-qgis-plugin) | Free, open source |
| [**Velorona Map**](https://map.velorona.ai/) | Microwave link analysis in the browser: terrain, rain along the path and labelled evidence. Pro adds saved history, comparison and PDF reports | Free account; Pro subscription |
| [**Velorona.ai**](https://velorona.ai/) | Degradation Intelligence for operators, evaluated in a read-only pilot on approved historical telemetry | Enterprise pilot |
| [**AEI SDK**](https://aidedgeinc.com/tools/) | Open Python libraries for link engineering, used by Velorona Map and Velorona for QGIS | Free, Apache-2.0 |
| [**AID Edge Research Lab**](https://researchlab.aidedgeinc.com/) | Published methods, simulation studies and corrections | Open |

---

## ✦ Mission

Velorona helps telecom and critical-infrastructure operators detect early network degradation before customer impact, SLA exposure, or escalation.

---

## ✦ Current Focus

Velorona's active validation focus is **microwave link degradation**, using controlled testbed data to observe how link behavior changes under baseline and degraded conditions.

- **Microwave** — current validation focus
- **Wireless** — near-term operational relevance
- **Transport** — backhaul and packet-path degradation patterns
- **Satellite / NTN** — future scope
- **Edge Deployment** — designed for read-only sidecar and shadow-mode operation

---

## ✦ Deployment Principles (Velorona.ai)

- Read-only
- Out-of-band
- No control-plane changes
- No DPI
- No PII
- Shadow-mode first
- Operator decision support

---

## ✦ AEI SDK libraries

| Library | Purpose |
|---|---|
| [aei-link-clearance](https://github.com/AIDEdgeInc-Lab/aei-link-clearance) | Batch terrain clearance for microwave links |
| [aei-microwave-link-exposure](https://github.com/AIDEdgeInc-Lab/aei-microwave-link-exposure) | Rain-fade exposure with ITU-R methods |
| [aei-geo-features](https://github.com/AIDEdgeInc-Lab/aei-geo-features) | Coordinate validation, distance and jitter checks |
| [aei-3gpp-kpi-validator](https://github.com/AIDEdgeInc-Lab/aei-3gpp-kpi-validator) | 3GPP KPI validation (RSRP, RSRQ, SINR) |
| [aei-workflow-runner](https://github.com/AIDEdgeInc-Lab/aei-workflow-runner) | Local link-analysis workflows with run history |
| [aei-history-contract](https://github.com/AIDEdgeInc-Lab/aei-history-contract) | Local analysis-history schema and change rules |

Versions and install notes: [aidedgeinc.com/tools](https://aidedgeinc.com/tools/).

---

## ✦ Video tutorials

| Series | Start with |
|---|---|
| [Velorona for QGIS](https://www.youtube.com/playlist?list=PLSGSLLnnTa10) | [Microwave link analysis from public data](https://www.youtube.com/watch?v=DhsqkmHQlRk) |
| [Velorona Map](https://www.youtube.com/playlist?list=PLAMN04sn1iZk) | [From infrastructure to evidence](https://www.youtube.com/watch?v=TBo8epjp5Z0) |
| [AEI SDK](https://www.youtube.com/playlist?list=PLafyZNzG5xdQ) | [Rain fade analysis in Python](https://www.youtube.com/watch?v=cy4tMi2ZGcQ) |

[All videos on YouTube](https://www.youtube.com/@VeloronaByAIDEdgeInc) · [Getting started guide](https://map.velorona.ai/guide)

---

## ✦ Research

- [The Pre-Escalation Window](https://github.com/AIDEdgeInc-Lab/pre-escalation-window-paper): simulation study, method and corrections ([site](https://researchlab.aidedgeinc.com/))

---

## ✦ Public resources

<p align="center"><i>Public resources provide high-level product, domain, and validation context without exposing private implementation, field data, partner material, or internal notebooks.</i></p>

<p align="center">
  <a href="https://github.com/AIDEdgeInc-Lab/velorona-overview"><img src="https://img.shields.io/badge/-Velorona%20Overview-B3D9F2?style=flat-square" alt="Velorona Overview"></a>
  <a href="https://github.com/AIDEdgeInc-Lab/velorona-overview/tree/main/domains/microwave.md"><img src="https://img.shields.io/badge/-Microwave%20Overview-C8F2E0?style=flat-square" alt="Microwave Overview"></a>
  <a href="https://github.com/AIDEdgeInc-Lab/velorona-overview/tree/main/domains/wireless.md"><img src="https://img.shields.io/badge/-Wireless%20Overview-F7CFE3?style=flat-square" alt="Wireless Overview"></a>
  <a href="https://github.com/AIDEdgeInc-Lab/velorona-overview/tree/main/domains/transport.md"><img src="https://img.shields.io/badge/-Transport%20Overview-F2E0B3?style=flat-square" alt="Transport Overview"></a>
  <a href="https://github.com/AIDEdgeInc-Lab/velorona-overview/tree/main/domains/satellite-ntn.md"><img src="https://img.shields.io/badge/-Satellite%20%2F%20NTN%20Overview-DED6F2?style=flat-square" alt="Satellite / NTN Overview"></a>
  <a href="https://github.com/AIDEdgeInc-Lab/velorona-overview/tree/main/docs/technical-notes.md"><img src="https://img.shields.io/badge/-Technical%20Notes-E0E0E0?style=flat-square" alt="Technical Notes"></a>
</p>

Sensitive repositories remain private by default to protect testbed data, implementation details, and future partner material.

---

## ✦ Contact

- 📧 **Email**: [sara@aidedgeinc.com](mailto:sara@aidedgeinc.com)
- 🌐 **Website**: [aidedgeinc.com](https://aidedgeinc.com/)
- ⚡ **Velorona**: [velorona.ai](https://velorona.ai/)
- 💼 **LinkedIn**: [AID Edge Inc.](https://www.linkedin.com/company/aid-edge-inc/) · [Velorona.ai](https://www.linkedin.com/company/velorona-ai/)
- 🔐 **Security**: [aidedgeinc.com/security](https://aidedgeinc.com/security/) and each library's `SECURITY.md`

---

<p align="center">
  <img src="https://img.shields.io/badge/©%202026%20AID%20Edge%20Inc.%20All%20Rights%20Reserved-E8E8E8?style=for-the-badge" alt="© 2026 AID Edge Inc. - All Rights Reserved">
</p>
