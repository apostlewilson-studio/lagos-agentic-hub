# Lagos Agentic Market Hub

**A portable, browser-executed multi-agent vendor discovery and instant quote network built on the Open Agentic Web MVP Specification (Profile 0.3).**

- **Live Demo:** https://lagos-agentic-hub.vercel.app/
- **Author:** Wilson Apostle Atagana (Lagos, Nigeria)
- **Specification:** Worldwide Agentic Web MVP Profile 0.3 (Cognizant AI Lab)

---

## Overview

Small businesses across Lagos—from Ikeja computer dealers to Yaba solar installers, Lekki dispatch riders, and Surulere tailors—rely on fragmented chats for pricing and availability. **Lagos Agentic Market Hub** brings local commerce onto the Open Agentic Web so both human visitors and external browser agents can discover grounded local vendors and generate instant Naira quotes without a centralized backend server.

## Architecture & Conformance (MVP Profile 0.3)

This project runs 100% statically in the browser via standard HTTPS hosting, ES modules, JSON Schema, and CORS headers:

1. **`agent-manifest.json`** — Public machine-readable site index declaring the `lagos_market` agent network, `front_man` coordinator (`market_coordinator`), and open peer origin policy.
2. **`lagos_market.network.json`** — Data-only multi-agent graph defining two cooperating agents:
   - **`market_coordinator` (Front Agent):** Parses user shopping or logistics requests, executes the local `website_get_vendors` catalog lookup action, and delegates pricing/ETA estimation.
   - **`vendor_advisor` (Specialist Agent):** Evaluates grounded Lagos vendor options, compares NGN prices, and estimates neighborhood delivery windows.
3. **`links.json`** — Peer-link metadata registry ready for cross-origin agent delegation.
4. **`vercel.json`** — Configures `Access-Control-Allow-Origin: *` headers on all `.json` artifacts so peer agent websites and test runners can fetch them across origins.
5. **`index.html`** — Single-page interactive console supporting:
   - **Bring-Your-Own-Key (BYOK):** Visitors can plug in any OpenAI-compatible router URL, model name, and API key (stored strictly in local `localStorage` with one-click removal).
   - **Built-In Deterministic Fallback:** Allows immediate multi-agent testing with zero API key required.

## Repository Structure

```text
lagos-agentic-hub/
├── index.html                 # Interactive UI, BYOK settings & browser agent runtime
├── agent-manifest.json        # Open Agentic Web site manifest (v0.3)
├── lagos_market.network.json  # Multi-agent network definition (market_coordinator -> vendor_advisor)
├── links.json                 # Peer network link metadata
├── vercel.json                # CORS headers configuration for cross-origin agent discovery
└── README.md                  # Project documentation
```

## Quick Test Guide

1. Visit **https://lagos-agentic-hub.vercel.app/**.
2. Verify that the runtime console logs: `[Runtime] Loaded & validated manifest "Lagos Agentic Market Hub" -> front_man: market_coordinator`.
3. Ask a question such as `"Find a solar inverter in Yaba"` or `"Need a dispatch rider in Lekki"` to inspect the multi-agent execution trace.
4. *(Optional)* Enter an OpenAI-compatible API key in Section 2 to run live LLM inference directly from your browser.
