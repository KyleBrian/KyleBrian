<div align="center">

<img src="./assets/keenan-profile-hero.svg" width="100%" alt="Keenan Ngugi — software, AI, automation and network systems"/>

<br/>

<a href="https://github.com/KyleBrian/tenvik-keyd"><img src="https://img.shields.io/badge/FLAGSHIP-TENVIK-06b6d4?style=for-the-badge&logo=serverless&logoColor=white" alt="Tenvik"/></a>
<a href="https://github.com/KyleBrian?tab=repositories"><img src="https://img.shields.io/badge/EXPLORE-REPOSITORIES-8b5cf6?style=for-the-badge&logo=github&logoColor=white" alt="Repositories"/></a>
<a href="https://github.com/KyleBrian/tenvik-keyd/releases"><img src="https://img.shields.io/badge/GET_BUILDS-22c55e?style=for-the-badge&logo=githubactions&logoColor=white" alt="Tenvik releases"/></a>

**ICT student · Independent software builder · Kenya**

*I build products that connect software, data, automation and real-world infrastructure.*

</div>

---

## ✦ A LITTLE ABOUT ME

I'm Keenan. I enjoy taking ideas from a rough concept to a working system: mapping the architecture, building the interface and backend, integrating services, solving the awkward edge cases, and shipping usable builds.

My main lanes are **product engineering**, **AI/ML experiments**, **trading automation**, and **network infrastructure**.

<div align="center">

| <img src="https://img.shields.io/badge/01-PRODUCT_ENGINEERING-06b6d4?style=flat-square" alt="Product engineering"/> | <img src="https://img.shields.io/badge/02-AI_%26_ML-8b5cf6?style=flat-square" alt="AI and ML"/> | <img src="https://img.shields.io/badge/03-AUTOMATION-f472b6?style=flat-square" alt="Automation"/> | <img src="https://img.shields.io/badge/04-NETWORK_SYSTEMS-22c55e?style=flat-square" alt="Network systems"/> |
|:--:|:--:|:--:|:--:|

</div>

## 🚀 FEATURED BUILD — TENVIK

### [Tenvik ISP Platform](https://github.com/KyleBrian/tenvik-keyd)

**A connected operations platform for internet service providers.**

Tenvik brings customer and subscriber management, service packages, recurring and prepaid billing, invoices, payment collection, M-Pesa integration, hotspot services, vouchers, support workflows, field work, and business reporting into one product.

<div align="center">
<img src="./assets/tenvik-network-architecture.svg" width="100%" alt="Tenvik network architecture: hosted platform, outbound HTTPS connector, local MikroTik RouterOS API and FreeRADIUS"/>
<sub><b>Network architecture:</b> the site connector initiates outbound HTTPS. RouterOS operations remain inside the ISP's local network; the hosted platform does not directly connect to private router addresses.</sub>
</div>

**What makes the network layer interesting**

- **Local discovery:** discovers MikroTik equipment on the operator's LAN.
- **Windows site connector:** runs as an installed service and maintains secure outbound communication with Tenvik.
- **RouterOS operations:** performs scoped local router operations through the RouterOS API.
- **FreeRADIUS:** supports PPP and hotspot subscriber authentication workflows.
- **Usage and sessions:** collects subscriber session snapshots and usage data for operational visibility.
- **Fair-use enforcement:** reconciles Tenvik-managed RouterOS simple queues against intended subscriber state.
- **Guided onboarding:** connects router adoption, connector enrolment, initial customer setup, and payments.

<div align="center">

| PLATFORM | RELEASE | DOWNLOAD |
|:--|:--:|:--|
| <img src="https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android"/> | `v1.0.9` | [APK](https://github.com/KyleBrian/tenvik-keyd/releases/download/android-v1.0.9/Tenvik-Android-v1.0.9.apk) |
| <img src="https://img.shields.io/badge/Windows-0078D4?style=flat-square&logo=windows&logoColor=white" alt="Windows"/> | `v1.0.9` | [Installer](https://github.com/KyleBrian/tenvik-keyd/releases/download/v1.0.9/Tenvik-Windows-x64-v1.0.9.exe) |
| <img src="https://img.shields.io/badge/macOS-111111?style=flat-square&logo=apple&logoColor=white" alt="macOS"/> | `v1.0.9` | [Universal DMG](https://github.com/KyleBrian/tenvik-keyd/releases/download/v1.0.9/Tenvik-macOS-universal-v1.0.9.dmg) |
| <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux"/> | `v1.0.9` | [AppImage](https://github.com/KyleBrian/tenvik-keyd/releases/download/v1.0.9/Tenvik-Linux-x64-v1.0.9.AppImage) |

[<img src="https://img.shields.io/badge/ALL_RELEASES-View_downloads-0f172a?style=for-the-badge&logo=github" alt="All releases"/>](https://github.com/KyleBrian/tenvik-keyd/releases)
[<img src="https://img.shields.io/badge/BUILD_PIPELINES-GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="Build workflows"/>](https://github.com/KyleBrian/tenvik-keyd/actions)

</div>

## 🧠 AI & MACHINE-LEARNING BUILDS

<div align="center">
<img src="./assets/project-showcase.svg" width="100%" alt="Colorful project showcase for Tenvik, DEZ and TROY, Health AI and FinWatch"/>
</div>

| PROJECT | WHAT IT EXPLORES |
|:--|:--|
| [**DEZ & TROY — ARC Prize 2025**](https://github.com/KyleBrian/arc-prize-2025) | Hybrid neural perception and symbolic reasoning, curriculum-driven progression, and generalisation to ARC-style tasks. |
| [**HealthRiskPredictor AI**](https://github.com/KyleBrian/HealthForecasting-with-Machine-learning) | Experimental health-risk classification with Random Forest, SVM and neural-network approaches, plus preprocessing and model evaluation. *Learning prototype, not a diagnostic tool.* |
| [**Machine Learning Chatbot**](https://github.com/KyleBrian/Chatbot-Machine-with-machine-learning) | Django + React application for uploading TXT, CSV or JSON datasets, training a Naive Bayes model, and querying it through a real-time interface. |

## 🧩 OTHER BUILDS & EXPERIMENTS

- **[FinWatch](https://github.com/KyleBrian/FinWatch)** — personal finance concept built around M-Pesa transaction imports, spending categories and budgeting.
- **MQL5 Expert Advisors** — independent trading-automation experiments covering CRT / Turtle Soup concepts and a separate Smart Money Concepts framework, with rule-based setup validation and risk controls.

## 🛠️ MY TOOLKIT

<div align="center">

<img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript"/>
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript"/>
<img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React"/>
<img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=next.js&logoColor=white" alt="Next.js"/>
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
<img src="https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white" alt="Django"/>
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL"/>
<img src="https://img.shields.io/badge/Electron-47848F?style=for-the-badge&logo=electron&logoColor=white" alt="Electron"/>
<img src="https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android"/>
<img src="https://img.shields.io/badge/MikroTik-293239?style=for-the-badge&logoColor=white" alt="MikroTik"/>
<img src="https://img.shields.io/badge/FreeRADIUS-7C3AED?style=for-the-badge&logoColor=white" alt="FreeRADIUS"/>
<img src="https://img.shields.io/badge/MQL5-2563EB?style=for-the-badge&logoColor=white" alt="MQL5"/>
<img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions"/>

</div>

## 🤝 LET'S CONNECT

<div align="center">

<a href="https://github.com/KyleBrian"><img src="https://img.shields.io/badge/GitHub-KyleBrian-181717?style=for-the-badge&logo=github" alt="GitHub profile"/></a>
<a href="https://github.com/KyleBrian/tenvik-keyd"><img src="https://img.shields.io/badge/Explore-Tenvik-0891b2?style=for-the-badge&logo=serverless&logoColor=white" alt="Tenvik repository"/></a>
<a href="https://github.com/KyleBrian?tab=repositories"><img src="https://img.shields.io/badge/More-Projects-7c3aed?style=for-the-badge&logo=github" alt="More projects"/></a>

<br/>

*Curious by nature. Serious about building. Always iterating.*

</div>
