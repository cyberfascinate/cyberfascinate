<div align="center">

# KASHISH KANOJIA
### **Founder & CEO, IDevSec** · **Creator, Creduent Open Protocol** · **Project Leader, OWASP OATA** · **Leader, 0x0 PIR4T3S**

> *"Even Dead, I'm The Hero"*

[Executive Portfolio](https://cyberfascinate.idevsec.com) │ [IDevSec](https://idevsec.com) │ [Creduent Open Protocol](https://creduent.idevsec.com) │ [OWASP OATA](https://owasp.org/projects/agentic-threat-auditor) │ [0x0 PIR4T3S](https://0x0pirates.com) │ [ORCID](https://orcid.org/0009-0002-3978-9363) │ [Keybase](https://keybase.io/cyberfascinate) │ [LinkedIn](https://linkedin.com/in/cyberfascinate) │ [Twitter](https://x.com/cyberfascinate)

<p align="center">
  <img src="https://img.shields.io/badge/IDENTIFIER-@cyberfascinate-050508?style=for-the-badge&logo=github&logoColor=10B981" />
  <img src="https://img.shields.io/badge/STATUS-ACTIVE-050508?style=for-the-badge&logo=statuspage&logoColor=10B981" />
  <img src="https://img.shields.io/badge/LOCATION-NEW_DELHI,_INDIA-050508?style=for-the-badge&logo=googlemaps&logoColor=38BDF8" />
  <a href="https://www.iana.org/assignments/uri-schemes/prov/creduent"><img src="https://img.shields.io/badge/IANA_URI-creduent%3A%2F%2F_(CRI_1045)-050508?style=for-the-badge&logo=iana&logoColor=10B981" /></a>
  <a href="https://www.iana.org/assignments/enterprise-numbers/"><img src="https://img.shields.io/badge/IANA_PEN-67911-050508?style=for-the-badge&logoColor=38BDF8" /></a>
</p>

---

</div>

## ABOUT ME & WHAT I DO

Hi, I am **Kashish Kanojia** (known online as **`CyberFascinate`**). I am a Cybersecurity Architect, Founder & CEO of **IDevSec**, Creator of the **Creduent Open Protocol**, Project Leader of **OWASP OATA**, and Founder of **0x0 PIR4T3S**.

* **Building**: [IDevSec](https://idevsec.com) (Trust Infrastructure for Autonomous AI Agents), [Creduent Open Protocol](https://creduent.idevsec.com) (IANA-registered `creduent://` agent identity, DNSSEC binding, delegation tokens, and runtime Sandbox Guard), and [OWASP Agentic Threat Auditor (OATA)](https://github.com/OWASP/Agentic-Threat-Auditor) (OWASP Incubator dynamic red-teaming & Excessive Agency `LLM08` auditing toolkit).
* **Researching**: Agentic AI security, zero-trust identity, and post-quantum cryptography.
* **Leading**: [0x0 PIR4T3S](https://0x0pirates.com) (emerging-tech & cybersecurity research organization: open labs, hardware security testbeds, fellowships, and flagship summits including **BIT-SEC-CON** & **CYL10R**).

---

## CREDUENT OPEN PROTOCOL & STANDARDS

* **IANA & IETF**: Registered [`creduent://` (CRI Scheme 1045)](https://www.iana.org/assignments/uri-schemes/prov/creduent) (`#1497681`), [**IANA PEN `67911`**](https://www.iana.org/assignments/enterprise-numbers/), and author of [`draft-kanojia-creduent-agent-uri-02`](https://datatracker.ietf.org/doc/draft-kanojia-creduent-agent-uri/).
* **Upstream & Registries**: [Domain-Connect/Templates (`#3101`)](https://github.com/Domain-Connect/Templates/pull/3101), [SchemaStore (`#6746`)](https://github.com/SchemaStore/schemastore/pull/6746), [Official MCP Registry](https://registry.modelcontextprotocol.io) (`io.github.idevsec/creduent`), [OpenSSF Best Practices (`#17202`)](https://www.bestpractices.dev/projects/17202), and [Zenodo DOI (`10.5281/zenodo.24595529`)](https://doi.org/10.5281/zenodo.24595529).
* **Core Stack (`CREDUENT-001` – `013`)**: Ed25519 + RFC 8785 JCS · DNSSEC (`_creduent`) · Prompt & Tool Integrity (`APH`, `tool_schema_hash`) · Delegation Tokens (`CDT` + PoP) · StatusList Revocation (`CREDUENT-010`) · W3C VC v2 (`CREDUENT-011`) · Least-Disclosure Discovery (`CREDUENT-012`) · Ephemeral Pointers (`CREDUENT-013`) · Root-and-Node Federation (`CREDUENT-005`) · Sandbox Guard.

### 10-Second Quickstart

```bash
pip install creduent
npm i @idevsec/creduent
cargo add creduent
docker pull ghcr.io/idevsec/creduent-node:2.8.0
```

### Shipped Ecosystem

| Component | Repository | Package / Registry | Focus |
| :--- | :--- | :--- | :--- |
| **Core Specs & Node** | [Idevsec/creduent](https://github.com/Idevsec/creduent) | `ghcr.io/idevsec/creduent-node` · `idevsec/creduent-node` | `CREDUENT-001`–`013`, Schemas, Apache 2.0 Enterprise Node |
| **Python SDK** | [idevsec/creduent-python](https://github.com/idevsec/creduent-python) | `pip install creduent` | Signing, Verification, CDT/PoP, StatusList, VC v2, Sandbox Guard |
| **JS / TS SDK** | [idevsec/creduent-js](https://github.com/idevsec/creduent-js) | `npm i @idevsec/creduent` | Zero-dependency WebCrypto Ed25519 + JCS (Node, Edge, Workers) |
| **Rust SDK** | [idevsec/creduent-rs](https://github.com/idevsec/creduent-rs) | `cargo add creduent` | High-performance core, `rig` / `rmcp` / `tower`, Sandbox Guard |
| **CLI** | [idevsec/creduent-cli](https://github.com/idevsec/creduent-cli) | `creduent` | `creduent audit`, Domain Connect (`creduent dns`), key & attestation ops |

---

## ARCHITECTURAL THESIS

> **Core Thesis:** Autonomous agency without verifiable identity and reversibility boundaries poses systemic infrastructure risk. The decision-rights gate must exist outside the agent's LLM context window, governed by Ed25519 steward signatures and immutable attestation.

```rust
// Creduent Protocol Architectural Floor: Three Core Primitives
manifest.steward_sig    = ed25519::verify(steward_pubkey, payload);  // Cryptographic proof of agent origin
deterministic.gate      = outside_context_loop();                    // Policy gate un-bypassing by prompt injection
action_reversibility    = classify(read, soft_write, irreversible);  // Worst-case action class governs execution
```

---

## RESPONSIBLE VULNERABILITY DISCLOSURES

Recognized for responsible vulnerability disclosures across 20+ global organizations and federal agencies:

* **United States Department of Defense (DoD)**: Vulnerability Disclosure Program Recognition (via HackerOne)
* **National Aeronautics and Space Administration (NASA)**: Vulnerability Disclosure Acknowledgement (via Bugcrowd)
* **NCIIPC (National Critical Information Infrastructure Protection Centre, India)**: Vulnerability Disclosure Acknowledgement
* **U.S. Department of Labor**: Security Vulnerability Disclosure Hall of Fame
* **Air Canada**: Security Vulnerability Disclosure Hall of Fame
* **U.S. Department of Veterans Affairs**: Security Vulnerability Disclosure Hall of Fame

---

## PROFESSIONAL CERTIFICATIONS

* **Microsoft Certified: Cybersecurity Architect Expert**
* **Microsoft Certified: Security Operations Analyst Associate**
* **GitHub Advanced Security**
* **Oracle Cloud Infrastructure 2025 Certified Associate**

---

## COMMUNITY GOVERNANCE & TECHNICAL LEADERSHIP

* **0x0 PIR4T3S**: Founder & Research Leader ([0x0pirates.com](https://0x0pirates.com) · [BIT-SEC-CON](https://0x0pirates.com/initiatives/bit-sec-con))
* **OWASP® Foundation**: Project Leader ([Agentic Threat Auditor / OATA](https://owasp.org/projects/agentic-threat-auditor)), Chapter Lead & Advisor
* **W3C Community Groups**: Member, Agent Identity CG (`w3c-cg/agent-identity`) & Credentials CG (`w3c-ccg`)
* **DEF CON Groups (DCG-91124 Gurugram)**: Founder & POC
* **BSides Noida**: Co-Founder & Lead
* **openSUSE Project**: Organizing Team Member (openSUSE Asia Summit 2025)
* **Global Cybersecurity Association (GCA)**: Committee Member

---

## GET IN TOUCH

* **Personal Portfolio**: [https://cyberfascinate.idevsec.com](https://cyberfascinate.idevsec.com)
* **Keybase**: [https://keybase.io/cyberfascinate](https://keybase.io/cyberfascinate)
* **ORCID**: [0009-0002-3978-9363](https://orcid.org/0009-0002-3978-9363)
* **Direct Email**: [kashish@idevsec.com](mailto:kashish@idevsec.com)
* **PGP Fingerprint**: `12ED 0511 A23A 9648 03D0 FA7C 8545 1D10 610C 502E`
* **Executive Briefing**: [https://www.idevsec.com/briefing?host=founder](https://www.idevsec.com/briefing?host=founder)

---

<div align="center">

```
[ IDEVSEC TRUST INFRASTRUCTURE • CREDUENT PROTOCOL ARCHITECTURE • VERIFIED OPERATIONAL ]
```

</div>
