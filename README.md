<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:090D1F,50:1E3A8A,100:06B6D4&height=210&section=header&text=CyTriage%20AI&fontSize=52&fontColor=FFFFFF&fontAlignY=38&desc=Autonomous%20Telecom%20%26%20Network%20Incident%20Triage%20Assistant&descAlignY=58&descSize=16" width="100%" alt="CyTriage AI Banner"/>

<p>
  <strong>An autonomous NOC/SOC incident triage engine featuring alert-storm deduplication, local FAISS RAG runbook retrieval with exact line citations, topological root-cause analysis, and automated Tier 3 escalation tickets.</strong>
</p>

<p>
  <img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/FastAPI-Backend-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI"/>
  <img src="https://img.shields.io/badge/Next.js-14%20TypeScript-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js"/>
  <img src="https://img.shields.io/badge/RAG-FAISS%20%2B%20Gemini-06B6D4?style=for-the-badge&logo=googlegemini&logoColor=white" alt="FAISS and Gemini"/>
</p>

<p>
  <a href="#-demo">Demo</a> &bull;
  <a href="#-overview">Overview</a> &bull;
  <a href="#-key-features">Features</a> &bull;
  <a href="#-architecture">Architecture</a> &bull;
  <a href="#-quick-start">Quick Start</a> &bull;
  <a href="#-project-structure">Structure</a>
</p>

</div>

---

## 🎥 Demo

<div align="center">
  <img src="cytriage_demo_video.webp" alt="CyTriage Network Assistant Demo Walkthrough" width="100%"/>
  <p>
    <a href="cytriage_demo_video.mp4">Watch full 2-minute MP4 walkthrough</a> &bull;
    <a href="nettriage_demo_video.mp4">Alternate MP4</a> &bull;
    <a href="https://github.com/Vrishinram/cytriage-ai/raw/master/cytriage_demo_video.mp4">Direct Download</a>
  </p>
</div>

---

## 🎯 Overview

**CyTriage Network Assistant** helps telecom NOC and SOC teams cut through cascading alert storms. It suppresses noisy maintenance telemetry, clusters correlated multi-vendor alerts into root-cause incidents, retrieves authoritative SOP runbooks with **exact line-range citations** (e.g., `RB-NET-BGP-001#L14-L35`), and synthesizes structured escalation tickets and post-mortem reports.

> [!NOTE]
> **Fail-safe offline fallback**: If `GEMINI_API_KEY` is omitted or offline, CyTriage automatically falls back to local vector indexing and deterministic triage — and escalates safely to a Tier 3 ticket whenever runbook confidence is below threshold.

---

## ✨ Key Features

| Feature | Capability |
| :--- | :--- |
| **Alert-Storm Prefilter** | Fingerprint deduplication &amp; maintenance-window noise suppression (`prefilter.py`) |
| **Multi-Vendor Demo Dataset** | 38 realistic alerts (`data/alerts_demo.json`) across Cisco IOS-XR, Arista EOS, Juniper Junos &amp; FreeRADIUS |
| **Local FAISS RAG Runbooks** | Chunked SOP retrieval using `gemini-embedding-001` (or local embeddings) + FAISS/NumPy |
| **Strict Evidence Citations** | Links every remediation step directly to an SOP runbook chunk &amp; line range |
| **Single-Command Launch** | `python app.py` serves both FastAPI backend and committed Next.js static build on port `8000` |

### Included Incident Classes &amp; Runbooks
- **P1 Critical** — Core BGP Peering Link Flap &amp; Optical Signal Loss (`RB-NET-BGP-001.md`)
- **P2 Major** — Aggregation Switch Stack Power Supply &amp; Thermal Fault (`RB-PWR-SW-002.md`)
- **P3 Medium** — 802.1X / RADIUS Gateway Auth Storm &amp; Failover (`RB-SEC-AUTH-003.md`)

---

## 🏗️ Architecture

```mermaid
flowchart LR
    AL["38 Multi-Vendor Telecom Alerts"] --> PRE["Prefilter (Dedup & Noise Suppression)"]
    PRE --> TRI["Triage Engine (Clustering & Topology)"]
    RB["SOP Runbooks (data/runbooks/*.md)"] --> VS["Local FAISS / NumPy Vector Store"]
    TRI <-->|"Strict Line Citations"| VS
    TRI --> ESC["Post-Mortem & Tier 3 Escalation Ticket"]
    ESC --> UI["Next.js Dashboard (localhost:8000)"]
```

---

## 🛠️ Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Backend** | Python, FastAPI, Uvicorn, Pydantic v2, NumPy, `faiss-cpu`, `google-genai` |
| **Frontend** | Next.js 14, React 18, TypeScript, Tailwind CSS, `lucide-react` (static export in `frontend/dist/`) |

---

## 🚀 Quick Start

```bash
# 1. Clone & install
git clone https://github.com/Vrishinram/cytriage-ai.git
cd cytriage-ai
pip install -r requirements.txt

# 2. (Optional) Set Gemini API Key
# macOS/Linux: export GEMINI_API_KEY="your-gemini-api-key"
# Windows PS:  $env:GEMINI_API_KEY="your-gemini-api-key"

# 3. Start unified backend + frontend (http://localhost:8000)
python app.py
```

---

## 📁 Project Structure

```text
cytriage-ai/
├── app.py                     # Root launcher (FastAPI + static frontend on :8000)
├── backend/app/
│   ├── api/endpoints.py       # /api/v1/incidents, /api/v1/runbooks, etc.
│   ├── models/schemas.py      # Pydantic domain schemas
│   └── services/              # prefilter, triage_engine, vector_store, escalation
├── data/
│   ├── alerts_demo.json       # 38 multi-vendor telecom alerts
│   └── runbooks/              # RB-NET-BGP-001, RB-PWR-SW-002, RB-SEC-AUTH-003
├── frontend/                  # Next.js 14 dashboard + committed dist/ build
├── cytriage_demo_video.*      # Demo walkthrough (MP4 & WebP)
└── requirements.txt
```

---

<div align="center">

<p><strong>Built with 📡 by Vrishin Ram K</strong></p>

<p>
  <a href="https://github.com/Vrishinram"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/></a>
  <a href="https://linkedin.com/in/vrishin-ram-k"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://portfolio-vrishinrams-projects.vercel.app"><img src="https://img.shields.io/badge/Portfolio-00D4AA?style=for-the-badge&logo=googlechrome&logoColor=black" alt="Portfolio"/></a>
</p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:090D1F,50:1E3A8A,100:06B6D4&height=90&section=footer" width="100%" alt="Footer Wave"/>

</div>
