<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0284c7,50:0ea5e9,100:38bdf8&height=210&section=header&text=InfraPulse&fontSize=64&fontColor=ffffff&fontAlignY=38&desc=Real-Time%20Infrastructure%20Telemetry%20%26%20Live%20Observability%20Suite&descAlignY=62&descSize=18" width="100%" />

<br/>

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=20&duration=2500&pause=1000&color=38BDF8&center=true&vCenter=true&width=720&height=42&lines=Python+Telemetry+Agent+%E2%80%A2+TypeScript+Ingestion+Engine+%E2%80%A2+React+Live+UI;End-to-End+System+Health+%26+Node+Observability+Platform" alt="Typing SVG" />
</a>

<br/><br/>

<p>
  <img src="https://img.shields.io/badge/ARCHITECTURE-MODULAR_MICROSERVICES-0ea5e9?style=for-the-badge&labelColor=0d1117" />
  <img src="https://img.shields.io/badge/TELEMETRY-PYTHON_AGENT-38bdf8?style=for-the-badge&labelColor=0d1117" />
  <img src="https://img.shields.io/badge/BACKEND-NODE.JS_%2B_TYPESCRIPT-10b981?style=for-the-badge&labelColor=0d1117" />
  <img src="https://img.shields.io/badge/DASHBOARD-REACT_%2B_VITE-6366f1?style=for-the-badge&labelColor=0d1117" />
</p>

<br/>

<img src="https://skillicons.dev/icons?i=py,ts,js,nodejs,react,vite,linux,docker&theme=dark" />

</div>

<br/>

---

## 🧩 Ecosystem Repositories

<table>
  <tr>
    <td width="33%" align="center" valign="top">
      <br/>
      <img src="https://skillicons.dev/icons?i=py&theme=dark" width="48" />
      <h3>Telemetry Agent</h3>
      <img src="https://img.shields.io/badge/Python_3-agent.py-0284c7?style=flat-square" />
      <br/><br/>
      <sub>Lightweight host daemon that captures live system telemetry and streams metrics upstream.</sub>
      <br/><br/>
      <a href="https://github.com/shamodhas/infrapulse-agent">
        <img src="https://img.shields.io/badge/Explore_Repository_%E2%86%97-0ea5e9?style=for-the-badge&labelColor=0d1117" />
      </a>
      <br/><br/>
    </td>
    <td width="33%" align="center" valign="top">
      <br/>
      <img src="https://skillicons.dev/icons?i=ts,nodejs&theme=dark" width="48" />
      <h3>Backend Engine</h3>
      <img src="https://img.shields.io/badge/TypeScript-server.ts-10b981?style=flat-square" />
      <br/><br/>
      <sub>High-throughput ingestion API that processes telemetry streams and serves live node state.</sub>
      <br/><br/>
      <a href="https://github.com/shamodhas/infrapulse-backend">
        <img src="https://img.shields.io/badge/Explore_Repository_%E2%86%97-10b981?style=for-the-badge&labelColor=0d1117" />
      </a>
      <br/><br/>
    </td>
    <td width="33%" align="center" valign="top">
      <br/>
      <img src="https://skillicons.dev/icons?i=react,vite&theme=dark" width="48" />
      <h3>Observability UI</h3>
      <img src="https://img.shields.io/badge/React_%2B_TS-App.tsx-6366f1?style=flat-square" />
      <br/><br/>
      <sub>Interactive monitoring dashboard built with React, TypeScript &amp; Vite for real-time visibility.</sub>
      <br/><br/>
      <a href="https://github.com/shamodhas/infrapulse-frontend">
        <img src="https://img.shields.io/badge/Explore_Repository_%E2%86%97-6366f1?style=for-the-badge&labelColor=0d1117" />
      </a>
      <br/><br/>
    </td>
  </tr>
</table>

---

## 🏗️ System Architecture & Data Pipeline

```text
  ┌───────────────────────────┐
  │     InfraPulse Agent      │   [ Host Telemetry Collection ]
  │    Python 3 • agent.py    │   CPU • Memory • System Metrics
  └─────────────┬─────────────┘
                │  Telemetry Stream / REST
                ▼
  ┌───────────────────────────┐
  │    InfraPulse Backend     │   [ Ingestion & State Engine ]
  │   Node.js • TypeScript    │   Metric Processing & API Gateway
  └─────────────┬─────────────┘
                │  Live Metrics Feed
                ▼
  ┌───────────────────────────┐
  │    InfraPulse Frontend    │   [ Real-Time Observability UI ]
  │  React • TypeScript • Vite│   Interactive Health Dashboard
  └───────────────────────────┘
```

---

## ✨ Key Capabilities

| Feature | Description |
| :--- | :--- |
| **📡 Lightweight Host Agent** | Minimal-footprint Python collector (`agent.py`) designed for continuous node telemetry streaming. |
| **⚡ Type-Safe Ingestion Core** | Strongly typed Node.js & TypeScript backend (`server.ts`) handling metric ingestion and state aggregation. |
| **📊 Live Observability Console** | Modern React + Vite dashboard (`App.tsx`) visualizing real-time host metrics and infrastructure status. |
| **🔌 Decoupled Architecture** | Independent repositories for agent, backend, and UI enable isolated scaling and deployment. |

---

## 🚀 Quick Start

```bash
# 1. Clone all InfraPulse microservices
git clone https://github.com/shamodhas/infrapulse-agent.git
git clone https://github.com/shamodhas/infrapulse-backend.git
git clone https://github.com/shamodhas/infrapulse-frontend.git

# 2. Run Backend Service
cd infrapulse-backend && npm install && npx ts-node server.ts

# 3. Run Telemetry Agent
cd ../infrapulse-agent && pip install -r requirements.txt && python agent.py

# 4. Run Frontend Dashboard
cd ../infrapulse-frontend && npm install && npm run dev
```

---

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0284c7,50:0ea5e9,100:38bdf8&height=90&section=footer" width="100%" />
  <sub>Architected &amp; built by <a href="https://shamodha.com"><b>Shamodha Sahan</b></a></sub>
</div>