<div align="center">

<img src="./assets/keenan-profile-hero.svg" alt="Keenan Ngugi — software, AI, automation and network systems" width="100%"/>

<p>
  <a href="https://github.com/KyleBrian/tenvik-keyd">TENVIK SOURCE</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/KyleBrian/tenvik-keyd/releases/tag/android-v1.0.9">ANDROID APK</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/KyleBrian/tenvik-keyd/releases/tag/v1.0.9">DESKTOP BUILDS</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/KyleBrian?tab=repositories">ALL REPOSITORIES</a>
</p>

</div>

---

## 01 / WHAT I BUILD

I'm Keenan — an ICT student and independent software builder interested in systems that connect software to real-world operations.

My work moves across **product engineering, AI experiments, automation, and network infrastructure**. I enjoy taking a system beyond the interface: designing the data model, connecting services, handling edge cases, packaging clients, and getting releases into people's hands.

## 02 / FLAGSHIP BUILD — TENVIK

### [Tenvik ISP Platform](https://github.com/KyleBrian/tenvik-keyd)

**One connected workspace for running an internet service provider.**

Tenvik brings ISP operations together: customer and subscriber records, service packages, recurring and prepaid billing, invoices, payment collection, M-Pesa integration, hotspot services, vouchers, support workflows, field work, and business reporting.

The network side is a major part of the build—not an afterthought:

- **Router discovery:** a local site collector discovers MikroTik equipment on the operator's LAN.
- **Windows site connector:** an installed Windows service maintains outbound HTTPS communication with Tenvik and performs the narrowly scoped local RouterOS operations.
- **RADIUS integration:** provisions the network-side settings used for PPP and hotspot subscriber authentication.
- **Usage and sessions:** collects bounded subscriber session snapshots and usage data for operational visibility.
- **Fair-use enforcement:** reconciles Tenvik-owned RouterOS simple queues against the intended subscriber state.
- **Guided onboarding:** brings router adoption, connector enrolment, first customer setup, and payments into one setup flow.

The product is shipped across more than one form factor:

| Build | Latest published version | Action |
| --- | --- | --- |
| Android | `v1.0.9` | [Download APK](https://github.com/KyleBrian/tenvik-keyd/releases/download/android-v1.0.9/Tenvik-Android-v1.0.9.apk) · [Release files](https://github.com/KyleBrian/tenvik-keyd/releases/tag/android-v1.0.9) |
| Windows | `v1.0.9` | [Download installer](https://github.com/KyleBrian/tenvik-keyd/releases/download/v1.0.9/Tenvik-Windows-x64-v1.0.9.exe) |
| macOS | `v1.0.9` | [Download universal DMG](https://github.com/KyleBrian/tenvik-keyd/releases/download/v1.0.9/Tenvik-macOS-universal-v1.0.9.dmg) |
| Linux | `v1.0.9` | [Download AppImage](https://github.com/KyleBrian/tenvik-keyd/releases/download/v1.0.9/Tenvik-Linux-x64-v1.0.9.AppImage) |

[**View all Tenvik releases and checksums →**](https://github.com/KyleBrian/tenvik-keyd/releases)
&nbsp;·&nbsp;
[View build workflows](https://github.com/KyleBrian/tenvik-keyd/actions)

### How the network architecture fits together

<pre>
ISP team / Android / Desktop
             |
             v
       TENVIK PLATFORM
             ^
             | outbound HTTPS
             v
   WINDOWS SITE CONNECTOR
             |
             | local RouterOS API
             v
       MIKROTIK ROUTER

Tenvik also coordinates subscriber authentication through FreeRADIUS.
</pre>

<sub>RouterOS access stays on the operator's local network. The connector initiates outbound HTTPS to the hosted platform; the cloud does not directly dial private router addresses.</sub>

## 03 / AI & MACHINE-LEARNING BUILDS

### [DEZ & TROY — ARC Prize 2025](https://github.com/KyleBrian/arc-prize-2025)

A research submission exploring a **hybrid AI architecture** that combines neural perception with symbolic reasoning. The work focuses on curriculum-driven task progression, human-like learning ideas, and generalisation to unfamiliar ARC-style problems.

[Explore the submission and architecture](https://github.com/KyleBrian/arc-prize-2025)

### [HealthRiskPredictor AI](https://github.com/KyleBrian/HealthForecasting-with-Machine-learning)

An experimental machine-learning project exploring health-risk classification with Random Forest, Support Vector Machines, and neural-network approaches, alongside dataset preprocessing and model evaluation.

<sub>Research/learning prototype only — not a medical diagnostic tool.</sub>

### [Machine Learning Chatbot](https://github.com/KyleBrian/Chatbot-Machine-with-machine-learning)

A Django + React chatbot that lets users upload TXT, CSV, or JSON datasets, train a Naive Bayes model, and query the trained model through a real-time interface.

## 04 / OTHER PRODUCT EXPERIMENTS

- **[FinWatch](https://github.com/KyleBrian/FinWatch)** — a personal finance app concept centred on M-Pesa transaction imports, expenditure categories, and budgeting.
- **[Explore all repositories](https://github.com/KyleBrian?tab=repositories)** — more experiments, prototypes, and learning projects.

## 05 / TRADING-AUTOMATION EXPERIMENTS

I also develop and test **MQL5 Expert Advisors**, including CRT / Turtle Soup concepts and a separate Smart Money Concepts framework. This work explores rule-based market structure, setup validation, risk controls, and execution automation.

## 06 / ENGINEERING TOOLKIT

| Area | Technologies and systems |
| --- | --- |
| Product & web | TypeScript, JavaScript, React, Next.js, Django |
| Data & services | PostgreSQL, Prisma, REST APIs, WebSockets |
| Desktop & mobile | Electron, Capacitor, Android |
| Network systems | MikroTik RouterOS API, FreeRADIUS, Windows Services |
| AI & data science | Python, scikit-learn, Naive Bayes, model evaluation |
| Delivery | Git, GitHub Actions, automated builds and release pipelines |

## 07 / CONNECT

I'm interested in building useful software, solving infrastructure problems, and collaborating on ambitious technical projects.

- **GitHub:** [@KyleBrian](https://github.com/KyleBrian)
- **Current flagship:** [Tenvik ISP](https://github.com/KyleBrian/tenvik-keyd)
- **Projects:** [Browse my repositories](https://github.com/KyleBrian?tab=repositories)

<div align="center">

---

<sub>BUILDING SYSTEMS · SHIPPING PRODUCTS · LEARNING IN PUBLIC</sub>

</div>
