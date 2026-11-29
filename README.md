<!--
  Profile README for github.com/0xUrahara
  Publish this file in a public repository named exactly: 0xUrahara
-->

<div align="center">
  <h1>0xUrahara</h1>
  <p><strong>Independent Security Researcher</strong></p>
  <p>Web Application Security &nbsp;·&nbsp; Bug Bounty &nbsp;·&nbsp; Offensive Tooling</p>
  <p>
    <a href="https://0xurahara.com">Website</a>
    &nbsp;·&nbsp;
    <a href="https://github.com/0xUrahara">GitHub</a>
    &nbsp;·&nbsp;
    <a href="https://x.com/0xUraharaSR">X</a>
  </p>
  <p>
    <img src="https://img.shields.io/badge/Focus-Web%20Application%20Security-2f855a?style=flat-square" alt="Focus: Web Application Security" />
    <img src="https://img.shields.io/badge/Practice-Bug%20Bounty-2f855a?style=flat-square" alt="Practice: Bug Bounty" />
    <img src="https://img.shields.io/badge/Tooling-Go-2f855a?style=flat-square" alt="Tooling: Go" />
  </p>
</div>

---

## About

I'm Mehrdad (`0xUrahara`), an independent security researcher focused on **web application security, bug bounty hunting, and offensive tooling**.

I approach application security from an engineer's perspective: understand how a system is designed, map its workflows and data flows, identify trust boundaries, and test the assumptions that connect its components.

Before focusing on AppSec, I spent 3+ years working across full-stack and blockchain development, including decentralized applications, Solidity/EVM systems, and REST APIs. That background helps me reason about application behavior, business logic, API contracts, state transitions, and implementation details—not just individual endpoints.

I document technical work, build tools when they help answer a research question, and follow responsible-disclosure practices.

## Research Focus

- **Web application security** — application mapping, attack-surface analysis, business logic, and security boundary testing.
- **Authentication & authorization** — OAuth flows, session management, identity transitions, and access-control assumptions.
- **API security** — request/response behavior, object-level authorization, data exposure, and trust between services.
- **Browser & client-side security** — JavaScript analysis, SPA behavior, DOM-based attack surfaces, and client/server boundaries.
- **Web3 & smart contracts** — Solidity, EVM behavior, and application-level risks in decentralized systems.

## Research Approach

My working process is built around understanding the application before testing isolated inputs:

1. **Map** the application, its features, roles, entry points, and dependencies.
2. **Trace** identities, data flows, state changes, and security-sensitive operations.
3. **Model** trust boundaries and assumptions between browser, API, backend, and third-party services.
4. **Form hypotheses** based on observed behavior and plausible failure modes.
5. **Validate** the hypothesis with controlled, reproducible tests in authorized scope.
6. **Document** the root cause, attack path, impact, and evidence clearly.

## Selected Work

### Security Research & Tooling

- **HTTP/2 single-packet attack implementation (Go)** — implementation work exploring the technique and its protocol-level behavior.
- **Recon and testing workflows** — building a focused toolkit around asset discovery, endpoint collection, JavaScript analysis, and repeatable testing.
- **Research infrastructure** — self-hosted testing services, including a private Interactsh deployment for out-of-band interaction testing.

### Software Engineering Projects

These projects represent my engineering background and are separate from vulnerability findings:

- **[myDex](https://github.com/0xUrahara/myDex)** — an EVM-compatible decentralized exchange built with Solidity, Hardhat, and React.
- **[REST-Api-With-Golang](https://github.com/0xUrahara/REST-Api-With-Golang)** — a Go REST API implementation.

## Technical Stack

| Area | Technologies |
|---|---|
| Languages | Go, JavaScript, Solidity, Python |
| Web & application engineering | React, REST APIs, Hardhat, EVM |
| Security testing | Burp Suite, Caido, Nuclei |
| Recon & analysis | subfinder, dnsx, httpx, katana, gau |
| Environment | Linux, Docker, self-hosted testing infrastructure |

## Writing

- [Setting Up a Private Interactsh Server](https://0xurahara.com/blog/interactsh-setup/) — deploying an out-of-band interaction server with Docker, DNS delegation, and TLS.
- [Personal website & portfolio](https://0xurahara.com) — project notes, technical writing, and contact information.

## Contact & Disclosure

For research-related contact, use the links on my [website](https://0xurahara.com). The site also publishes my public PGP key and fingerprint for encrypted communication.

I only test systems I am authorized to assess. I publish findings when disclosure is permitted and avoid sharing private program information or unremediated details without authorization.

---

<div align="center">
  <sub>Understand the system. Trace the boundary. Test the assumption.</sub>
</div>
