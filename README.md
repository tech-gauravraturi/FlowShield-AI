# FlowShield AI

An automated SecOps agent designed to parse, simulate threat vectors, and audit logic vulnerabilities (credential exposures, plain-text tokens, insecure webhooks) inside enterprise workflow configurations.

Built for the **Microsoft Agents League Hackathon — Reasoning Agents Track**.

---

## 🎯 The Core Problem

Enterprise automation setups (n8n pipelines, custom webhooks, third-party connectors) process highly sensitive pipeline flows. However, they frequently suffer from:
1. **Credential Leaks:** Raw API keys and passwords hardcoded inside configurations.
2. **Data Governance Breaches:** Blind execution of external webhooks over insecure HTTP channels.
3. **Scale Failure:** Manual security auditing of complex, multi-node JSON structures slows down deployment pipelines.

## 🛠️ What it Does & How it Was Built

FlowShield AI intercepts JSON blueprint arrays and performs a multi-stage automated threat evaluation inside a sandboxed state. 

### Core Tech Stack:
* **Frontend Workspace:** Streamlit (Configured with single-file dynamic state management to manage dashboard and reporting viewports without routing lags).
* **Intelligence Layer:** Integrated with **Microsoft Foundry IQ** context parameters. The system queries internal corporate access tokens and security schemas through Foundry IQ to ground evaluations and avoid LLM hallucinations.
* **Reasoning Brain:** Llama-3.1-8b via the Groq Cloud API, configured with custom adversarial system roles to stress-test ingested structures.

---

## 🎛️ Key Features (Current Prototype)

* **3D Matrix Workspace Dashboard:** Immersive, high-performance monitoring interface for security engineers.
* **Live Ingestion & Telemetry Simulator:** Streams a real-time log terminal tracking multi-step verification states (Sanitization -> Foundry IQ verification -> Adversarial payload run).
* **Dynamic Risk Score Matrix:** Instantly evaluates threat severity factors (0-10 index ratings).
* **Portable Remediation Exports:** Direct download of standardized Markdown (`.md`) reports containing code-hardening fixes.

---

## 🔮 Future Roadmap (Scaling Past the Prototype)

Since this is an agile prototype, the core framework has been built modularly to scale into an enterprise production tool:

* **Automated Patching Node:** Moving from just reporting bugs to writing secure, sanitized versions of the JSON files automatically.
* **Local Persistence Layer:** Replacing volatile session cache with an encrypted local SQLite/PostgreSQL database to store historical scan analytics.
* **Dynamic Target Webhooks:** Integrating outbound alerts to Slack, Discord, or Microsoft Teams platforms whenever an active pipeline breach is detected.
* **CI/CD Plugin Framework:** Packaging the agent as a GitHub Action or GitLab Runner to block unsafe workflow pushes before production deployment.

---

## 🏁 Quickstart Deployment

### 1. Requirements
Ensure your Python virtual environment is active before running the initialization pipeline.
```bash
pip install streamlit openai python-dotenv
