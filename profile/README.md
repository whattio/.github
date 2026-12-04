# whatt.io — Free & Open-Source Ecosystem for Digital Product Passports, Asgaard & Zero-IP Sovereignty

> **We are publishing a broad, growing suite of free and open-source tools, validators, and web apps for everyday Digital Product Passports (EU ESPR, CIRPASS-2, REACH/SVHC, CRMA, GS1 Digital Link, EPCIS 2.0 & PCM)** — free to use hosted at [whattio.app](https://whattio.app), free to self-host with Docker, and open source right here on GitHub.
>
> Alongside our open DPP tools, **Asgaard** is our Sovereign Agentic OS & MCP Fabric, **Citadel** is our 0-Port Linux Security Fabric, **BIFROST** (*Zero-IP Ghost Browser · Powered by Reticulum*) closes the last-meter browser leak, and **IronPass** nails hardware identity and GS1 EPCIS 2.0 ledgers into iron.

---

### Free & Open-Source DPP Tools First
Whether you are a manufacturer preparing for **EU ESPR (Regulation (EU) 2024/1781)**, a sustainability engineer screening **Substances of Concern (REACH / SVHC / RoHS)** and **Critical Raw Materials (CRMA)**, or a developer building **CIRPASS-2 JSON-LD** and **GS1 Digital Link / EPCIS 2.0** pipelines, our goal is to give the entire industry **practical, free, open-source DPP apps and tools** you can run in minutes—with zero lock-in and native `/api/mcp` support for AI agents.

### About whatt.io
**whatt.io** is a sovereign European deep-tech company building **Asgaard**, the Sovereign Agentic OS for Digital Product Passports (DPP), Product Content Management, and circular industrial intelligence.

As an active participant in the European Union's **CIRPASS-2** initiative, whatt.io aligns product data infrastructure directly with emerging EU ESPR, EN 18219/18220, GS1 Digital Link, EPCIS 2.0, Substances of Concern (SoC), and Critical Raw Materials (CRMA) mandates.

Moving beyond passive cloud registries, whatt.io unites autonomous AI agent orchestration, verifiable cryptographic NFC authentication, blockchain anchoring (Polygon), and full-spectrum sovereign deployment — spanning enterprise SaaS, customer-owned databases, local AI clusters, and embodied edge hardware.

Through its integrated innovation and autonomous production labs, whatt.io bridges software intelligence with physical manufacturing, embedding verifiable digital identities directly into real-world products at the point of creation. Our mission is to replace opaque supply chains and disposable manufacturing with sovereign, verifiable product intelligence — extending product lifecycles, protecting intellectual property, and turning regulatory compliance into a lasting competitive advantage.

We build **open-core** so CISOs, security teams, and EU regulators can inspect every line of our compliance engines, wire transport, and browser—while enterprises partner with **whatt.io** for turnkey sovereign appliances, 15-year ESPR passport registries, hardware NFC silicon provisioning, and **Asgaard Enterprise**.
---

### Core Focus Areas
- **Digital Product Passports (DPP):** EU ESPR (Regulation (EU) 2024/1781), CIRPASS-2 JSON-LD, GS1 Digital Link, GS1 EPCIS 2.0, Substances of Concern (SoC), and Critical Raw Materials (CRM) compliance tooling.
- **Zero-IP Sovereign Networking (Reticulum + BIFROST):** Closing *"The Last-Meter Leak"* in CIRPASS-2 & EU ESPR — end-to-end encrypted **512-bit Curve25519 (X25519 + Ed25519)** links across untrusted Fiber, Starlink, 5G & Sub-GHz LoRa with **0 open server ports, 0 local HTTP sockets, 0 DNS, and 0 cookies**.
- **Product Content Management (PCM):** Sovereign, AI-ready product data harvesting, structured BOM & specification management, 3D/visual pipelines, and verifiable integrity proofs.
- **Native MCP Everywhere:** Every app we ship exposes a clean HTTP JSON-RPC `/api/mcp` endpoint so it runs completely standalone today—or snaps straight into **Asgaard Agentic OS** and your own AI agent workflows.

---

### Sovereign Zero-IP Architecture: Reticulum, Citadel, BIFROST & IronPass

> **“Verifiable Credentials protect the passport. Chrome leaks the mission.”**

Standard HTTPS browsers expose DNS queries, IP addresses, TLS SNI hostnames, cookies, and public server ports (`:443`)—revealing pattern-of-life metadata even when DPP payloads are signed. Our 4-pillar architecture eliminates that last-meter leak while staying **100% compatible with EU ESPR & GS1 EPCIS 2.0**:

| Pillar | Role | What It Does |
| :--- | :--- | :--- |
| **ASGAARD** | Sovereign Agentic AI OS | Orchestrated by **Heimdall**, forged by **Andvari, Brokk & Sindri**, housing **Sessrumnir** & **Gladsheim** spatial vaults. |
| **CITADEL** | 0-Port Linux Security Fabric | Turns any hardened Debian/Ubuntu Linux server (micro-server to multi-GPU AI cluster) into an invisible 0-port Reticulum fortress (`nftables` DROP inbound). |
| **BIFROST** | *Zero-IP Ghost Browser · Powered by Reticulum* | 5 MB clean-room Rust browser (`bifrost://` & `ironpass://`) with **0 local HTTP ports, 0 DNS, 0 cookies**, RAM-only incognito sessions, local Rust Ed25519 verification, and optional local NPU/LLM AI omnibox. |
| **IRONPASS** | Hardware Identity & **IronPass Ledger** | Hybrid `#ip=` NFC (NXP NTAG 424 DNA) & QR tags: consumers get a zero-app public EU ESPR tap; authorized operators cross **BIFROST** to verify the classified BOM & hash-chained GS1 EPCIS 2.0 **IronPass Ledger** in ~30 ms. |

*Protocol Attribution & Engineering Scope:* `citadel-rns-rs` and `bifrost` are **experimental application-layer HTTP/DPP tunneling and Ghost Browser developer previews (`v0.1.0-preview`)** built on top of the MIT Rust `Reticulum-rs` library—**not** a full Reticulum protocol implementation. Full credit belongs to Danish engineer **Mark Qvist** ([reticulum.network](https://reticulum.network)), who dedicated the Reticulum Protocol to the public domain in 2016 and maintains the authoritative Python Reference Implementation ([markqvist/Reticulum](https://github.com/markqvist/Reticulum)). Ongoing engineering work includes formal wire-level interoperability testing against the official Python `RNS` reference node and evaluating community-recognized **Quad4 `Reticulum-Go`** as an optional transport backend. All public `whatt.io` repositories are strictly defensive and civilian (EU ESPR / CIRPASS-2, industrial resilience, and sovereign privacy — never weaponized).

---

### Three Ways We Offer Software for Free

| Tier | Where | What You Get |
| :--- | :--- | :--- |
| **Free Web App (Hosted)** | [whattio.app](https://whattio.app) | Instant browser access on our infrastructure—zero setup. |
| **Free Self-Hosted (Docker / Linux)** | `docker compose up` / `.deb` | Run locally, 0-port over Reticulum, or air-gapped on hardware you own. |
| **Open Source Code (GitHub)** | This organization (**AGPLv3** / **MIT** wire stack) | Audit, fork, modify, and extend via native `/api/mcp` tools & clean-room Rust. |

---

### Sovereign Zero-IP & Reticulum Stack

| Repository | License | Description |
| :--- | :--- | :--- |
| [`citadel-rns-rs`](https://github.com/whattio/citadel-rns-rs) | **MIT** | Clean-room MIT Rust Reticulum HTTP-over-Reticulum vault daemon, `FastTcp` (`TCP_NODELAY` + $O(1)$ HDLC), and in-process client library. |
| [`bifrost`](https://github.com/whattio/bifrost) | **AGPLv3 + Commercial** | **BIFROST — The Reticulum Ghost Browser** (`bifrost://` & `ironpass://`): 0-port Rust browser, local Ed25519 + GS1 EPCIS 2.0 IronPass Ledger verifier, built-in offline showcase & Ubuntu `.deb` installer. |
| [`bifrost-mesh-map`](https://github.com/whattio/bifrost-mesh-map) | **AGPLv3 + Commercial** | **Bifrost Mesh Map** ([mesh.whattio.me](https://mesh.whattio.me)): Unified RF operations map (~99k live RNS, MeshCore & Meshtastic nodes), A→B LoRa link budget calculator, global spectrum HUD, interactive Radio Field Guide & native `/api/mcp` server. |

---

### Wave 1 Open-Source Apps

| Repository | Focus Area | Description |
| :--- | :--- | :--- |
| `soc-shield` | DPP / Compliance | Substances of Concern (REACH / SVHC / RoHS) BOM screening & MCP tool server. |
| `crm-database` | DPP / Compliance | EU Critical Raw Materials (CRMA) lookup & BOM dependency risk analyzer. |
| `dpp-playground` | DPP / Standards | Interactive CIRPASS-2 JSON-LD, GS1 Digital Link & ESPR validator sandbox. |
| `andvaris-forge` | PCM / Ingestion | Structured product content harvester for specs, datasheets, and BOMs. |
| `dpp-explorer` | DPP / PCM | Visual browser, graph inspector, and SHA-256 verifier for Digital Product Passports. |
| `asgaard-ai-vision` | PCM / Edge AI | Local GPU/NPU visual product inspection & media analysis over MCP. |

---

### Sovereign Enterprise & Commercial Licensing
Application repositories in this organization are dual-licensed under **GNU AGPLv3** + **Commercial License** (see [`COMMERCIAL-LICENSE.md`](../COMMERCIAL-LICENSE.md)) for proprietary embedding, OEM distribution, live EU regulatory feeds, 15-year ESPR passport hosting, turnkey **Citadel** Linux appliances, **IronPass NTAG 424 DNA** hardware provisioning, and full **Asgaard Agentic OS** orchestration.

- 🧭 **Interactive Live DPP Discovery Portal:** [discover.whattio.com](https://discover.whattio.com/#/)
- 🛡️ **Citadel, BIFROST & IronPass:** [citadel.ironpass.tech](https://citadel.ironpass.tech)
- 🌐 **Asgaard Agentic OS:** [asgaard.whattio.me](https://asgaard.whattio.me)
- 🚀 **Free Hosted Web Apps:** [whattio.app](https://whattio.app)
- 💼 **Commercial & Enterprise Inquiries:** [whatt.io](https://whatt.io) · `info@whatt.io`
