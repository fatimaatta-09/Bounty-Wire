
<div align="center">

<pre>
██████╗  ██████╗ ██╗   ██╗███╗   ██╗████████╗██╗   ██╗██╗    ██╗██╗██████╗ ███████╗
██╔══██╗██╔═══██╗██║   ██║████╗  ██║╚══██╔══╝╚██╗ ██╔╝██║    ██║██║██╔══██╗██╔════╝
██████╔╝██║   ██║██║   ██║██╔██╗ ██║   ██║    ╚████╔╝ ██║ █╗ ██║██║██████╔╝█████╗  
██╔══██╗██║   ██║██║   ██║██║╚██╗██║   ██║     ╚██╔╝  ██║███╗██║██║██╔══██╗██╔══╝  
██████╔╝╚██████╔╝╚██████╔╝██║ ╚████║   ██║      ██║   ╚███╔███╔╝██║██║  ██║███████╗
╚═════╝  ╚═════╝  ╚═════╝ ╚═╝  ╚═══╝   ╚═╝      ╚═╝    ╚══╝╚══╝ ╚═╝╚═╝  ╚═╝╚══════╝
</pre>

**A High-Performance Vulnerability Coordination & Bug Bounty Platform.**

[![Frontend](https://img.shields.io/badge/Frontend-React%20%7C%20Vite-61DAFB?style=for-the-badge&logo=react&logoColor=black)](#)
[![Backend](https://img.shields.io/badge/Backend-FastAPI%20%7C%20Python-009688?style=for-the-badge&logo=fastapi&logoColor=white)](#)
[![Database](https://img.shields.io/badge/Database-PostgreSQL-336791?style=for-the-badge&logo=postgresql&logoColor=white)](#)
[![Deployment](https://img.shields.io/badge/Deployment-Vercel%20%7C%20Render-000000?style=for-the-badge&logo=vercel&logoColor=white)](#)

</div>

---

## 📖 Table of Contents
- [Overview](#-overview)
- [Core Features](#-core-features)
- [System Architecture](#-system-architecture)
- [Team Workflow](#-team-workflow)
- [Local Deployment](#-local-deployment)
- [Production Deployment](#-production-deployment)

---

## 🎯 Overview

**BountyWire** is a decoupled, modern web application built to connect independent security researchers with target organizations. It provides a secure environment to host vulnerability programs, submit Proof-of-Concept (PoC) reports, and manage the triage lifecycle. 

Designed with a strict "terminal-inspired" aesthetic, the platform strips away visual bloat to prioritize raw data throughput, low-latency interactions, and operational efficiency.

---

## ✨ Core Features

* **🔒 Encrypted Triage Pipeline:** Seamlessly track vulnerability reports as they move from `Pending` ➔ `Triaged` ➔ `Resolved` ➔ `Rewarded`.
* **💰 Dynamic Reward Engine:** Automated bounty tiering aligned with standard CVSS (Common Vulnerability Scoring System) severity metrics.
* **🛡️ Role-Based Access Control (RBAC):** Cryptographic isolation between three user personas: Researchers (Hackers), Organizations (Company Triage), and System Administrators.
* **⚡ Decoupled Architecture:** Strict separation between the client UI and the REST API to ensure scalability and ease of deployment.

---

## 🏗️ System Architecture

To ensure parallel development across our three-person team, the repository is flattened into two core environments. 

<details>
<summary><b>Click to expand Repository Tree</b></summary>

```text
bounty-wire/
│
├── frontend/                  # Deployed on Vercel
│   ├── src/                   # React components, pages, and API hooks
│   ├── package.json           # Node dependencies
│   └── vite.config.ts         # Vite build settings
│
└── backend/                   # Deployed on Render/Railway
    ├── main.py                # FastAPI Application entry point
    ├── database.py            # PostgreSQL connection logic
    ├── models.py              # Database schemas
    └── routes.py              # API endpoint definitions
