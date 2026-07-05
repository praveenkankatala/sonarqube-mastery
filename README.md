# 🛡️ SonarQube Mastery — From Install to Enterprise CI/CD

> A complete, hands-on learning path for SonarQube — from installing the server (Docker or EC2) to running your first scan, all the way to breaking a CI/CD pipeline on a failed Quality Gate. Zero fluff, all practical, corrected for current versions.

![SonarQube](https://img.shields.io/badge/SonarQube-Community%20%E2%86%92%20Enterprise-4E9BCD?logo=sonarqube&logoColor=white)
![DevOps](https://img.shields.io/badge/Focus-DevOps%20%7C%20CI%2FCD-blue)
![Docker](https://img.shields.io/badge/Setup-Docker%20%7C%20EC2-2496ED?logo=docker&logoColor=white)
![Jenkins](https://img.shields.io/badge/Pipeline-Jenkins-D24939?logo=jenkins&logoColor=white)
![AWS](https://img.shields.io/badge/Pipeline-AWS%20CodeBuild-FF9900?logo=amazonaws&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)

---

## 📖 About

SonarQube is an automated senior code reviewer — it scans your code and flags **bugs**, **security vulnerabilities**, and **maintainability problems** before they reach production. This repo is a **complete training set** written for engineers who want to *use* SonarQube in the real world, not just read theory.

Every concept comes with copy-pasteable commands, real config files (`docker-compose.yml`, `Jenkinsfile`, `buildspec.yml`, systemd units), comparison tables, and the real-world gotchas that trip people up.

---

## 🗺️ Start Here — Which File Do I Read?

Read them in order — each builds on the last.

| Order | File | What it covers | Read it when… |
|-------|------|----------------|---------------|
| **1** | 📦 **[01 – Installation Guide](./01-Installation-Guide.md)** | Stand up the server: quick Docker eval, production Docker Compose, and a full **manual EC2 install** (Java 21, PostgreSQL, kernel tuning, systemd). | You need a running SonarQube server. |
| **2** | 🎓 **[02 – Practical Concepts Guide](./02-Practical-Concepts-Guide.md)** | Plain-English concepts + your **first scan**, a **dashboard tour**, Technical Debt math, and how Profiles/Gates/Rules/Issues work. | You're new to SonarQube and want the mental model. |
| **3** | 📚 **[03 – Complete Guide](./03-Complete-Guide.md)** | The enterprise deep-dive: 6 modules from admin & permissions to custom gates, issue triage, and full **Jenkins + AWS CodeBuild** automation. | You're wiring SonarQube into real pipelines at scale. |

---

## 📚 What's Inside the Complete Guide (6 Modules)

| # | Module | Highlights |
|---|--------|-----------|
| **1** | The Foundation & Local Setup | Core vocabulary; production `docker-compose.yml`; scanner commands for **Frontend (JS/TS)**, **Backend (Java/Python)**, and **IaC (Terraform + Ansible)**. |
| **2** | The Administration Control Room | Settings hierarchy; Analysis Scope & exclusions; Users/Groups/**Permission Templates** (auto-grant team access); Housekeeping & Background Tasks. |
| **3** | Quality Profiles & Quality Gates | "Sonar way"; **Inherit vs. Copy** profiles; taming noisy rules; "Clean as You Code"; a **production-ready strict gate table**. |
| **4** | Issues & SCM Integration | Issue lifecycle; **Fixed vs. False Positive vs. Won't Fix**; **Security Hotspots**; Git "blame" auto-assignment. |
| **5** | Enterprise CI/CD Automation | Scanner↔server architecture; full **Jenkins** pipeline (`withSonarQubeEnv` + `waitForQualityGate`); full **AWS CodeBuild** `buildspec.yml` (Secrets Manager + gate polling); **PR analysis & decoration**. |
| **6** | Real-World Troubleshooting | Compute Engine **OOM**, **missing Java runtime**, **broken email links** (Server Base URL). |

---

## ⚡ 60-Second Quick Start (Docker)

```bash
# 1. Kernel setting Elasticsearch needs (the #1 startup failure)
sudo sysctl -w vm.max_map_count=524288

# 2. Quick eval container
docker run -d --name sonarqube -e SONAR_ES_BOOTSTRAP_CHECKS_DISABLE=true -p 9000:9000 sonarqube:community

# 3. Open http://localhost:9000  (login: admin / admin — you'll change it)
```

Full production setup (PostgreSQL, volumes, JVM sizing) → **[Installation Guide](./01-Installation-Guide.md)**.

---

## 🔑 Key Concepts at a Glance

| Term | Plain English |
|------|--------------|
| **Bug** | Objectively broken code that misbehaves at runtime. |
| **Vulnerability** | Runs fine but leaves a security hole open. |
| **Security Hotspot** | Security-*sensitive* code needing human review. |
| **Code Smell** | Works and is secure, but messy and costly to maintain. |
| **Technical Debt** | Estimated *time* to clean up maintainability issues. |
| **Quality Profile** | The rulebook — what counts as a mistake. |
| **Quality Gate** | The pass/fail grade — how much wrong is too much. |

---

## ⚠️ Version & Edition Notes (Please Read)

- **Java:** the latest **Community Build requires Java 21** to run the server (Java 17 is deprecated). Older "install with Java 11" guides are broken — this repo is corrected.
- **Database:** the embedded **H2 DB is evaluation-only** and can't be upgraded. Use **PostgreSQL** for anything you intend to keep.
- **Branches & PR decoration** require **Developer Edition or higher** — **not** in the free Community Build. Workarounds are covered in Module 5.4.

---

## 📁 Repository Structure

```
.
├── README.md                        # You are here — the map
├── 01-Installation-Guide.md         # Server install: Docker + manual EC2 (corrected)
├── 02-Practical-Concepts-Guide.md   # First scan, dashboard tour, plain-English concepts
├── 03-Complete-Guide.md             # The 6-module enterprise deep-dive
└── LICENSE                          # MIT
```

---

## 🤝 Contributing

Spotted an error or have a real-world gotcha to add? Open an issue or PR — corrections and extra pipeline examples are welcome.

## 📜 License

Released under the [MIT License](./LICENSE) — free to use, share, and adapt.

---

⭐ *If this helped you, consider starring the repo.*
