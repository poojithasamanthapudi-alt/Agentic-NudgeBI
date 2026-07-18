Markdown
# 🏆 Agent Inventory Hero (NudgeBI)

> **Live Deployment:** [agent-inventory-hero.lovable.app](https://agent-inventory-hero.lovable.app/)

Agent Inventory Hero is a proactive, autonomous restaurant operating system designed to rescue hospitality operators from data fragmentation and dashboard fatigue. By unifying isolated POS, inventory, and labor tracking data, the platform shifts management from a reactive cycle into a real-time, voice-enabled autonomous execution engine.

---

## 🚀 Core Architecture & Features

### 1. The Proactive "Nudge Feed"
*   **Urgency-Based Workflow:** Replaces passive charts with a real-time actionable stream of color-coded operational updates (Critical Red, Warning Yellow, Info Blue, Good Green).
*   **Financial Threat Badges:** Background models dynamically compute real-time revenue vulnerabilities (e.g., `⚠️ $2,100 revenue threat`) to allow managers to instantly prioritize tasks.

### 2. Smart Procurement Matrix & Cost Guard
*   **Inflation Audit Layer:** Automatically tracks monthly wholesale pricing fluctuations and flags unexpected spikes (e.g., `+9.2% Supplier Price Increase`).
*   **Dynamic Volume Discount Engine:** Automatically surfaces hidden wholesale price breaks and compares alternative vendor structures across three distinct pillars: **Best Value, Fastest Speed, and Premium Quality**.
*   **Automated Order Routing:** One-tap execution triggers webhooks that immediately dispatch orders to optimized, cost-saving local distribution endpoints.

### 3. Multi-Branch "Chrome-Style" Teleportation
*   **Zero-Reload State Switching:** Allows regional managers to instantly transition between branch databases (Downtown HQ, Beachside Café, Uptown Express) within a unified client workspace.
*   **Inter-Branch "Robin Hood" Stock Sharing:** If a primary supplier is unavailable, the system cross-references nearby inventory layers to recommend zero-cost stock transfers rather than costly spot-market reorders.

### 4. Hands-Free Voice Commands & Living UI
*   **Speech-to-Text Integration:** Leverages the native Web Speech API to provide hands-free floor management while handling active kitchen environments.
*   **Dynamic Chart Streaming:** Processes complex queries using a **Gemini 1.5** orchestration layer, dynamically rendering interactive responsive analytics components inside chat interface windows.
*   **Auditory Alert Pipelines:** Utilizes synthetic text-to-speech loops to read high-priority structural notifications straight into a manager's headset.

---

## 🛠️ The Tech Stack

┌────────────────────────┐      ┌────────────────────────┐      ┌────────────────────────┐
│     FRONTEND (UI)      │      │    MIDDLEWARE (GLUE)   │      │     BACKEND (DATA)     │
│   Lovable / Vite UI    │ ───> │        Make.com        │ ───> │   Airtable Relational  │
└────────────────────────┘      └────────────────────────┘      └────────────────────────┘
│                               │                               │
▼                               ▼                               ▼
[Web Speech API]              [Gemini 1.5 Orchestrator]        [Dynamic Data Layers]


*   **Frontend Engine:** Lovable client deployment running a highly responsive, mobile-first Tailwind design system.
*   **Automation Router:** Make.com cross-API pipeline handling relational synchronizations and order webhooks.
*   **Data Layout:** Airtable robust cloud structures executing simulated point-of-sale, roster, and material components.
*   **Intelligence Layer:** Gemini 1.5 models handling deep semantic parsing, text summarizes, and streaming response actions.

---

## 📂 Repository Structure

```bash
├── src/
│   ├── components/       # UI Components (NudgeFeed, MatrixDrawer, VoiceChat)
│   ├── context/          # Multi-branch active state management
│   ├── hooks/            # Web Speech API hooks & chart compilers
│   ├── styles/           # Tailwind system assets
│   └── App.jsx           # Main application shell
├── public/               # Core static visual elements
├── package.json          # System dependencies
└── README.md             # Project documentation
