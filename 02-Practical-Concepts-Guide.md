# 🎓 SonarQube Practical Concepts & Dashboard Walkthrough

> A plain-English, hands-on companion: run your first scan, read the dashboard, and understand Quality Profiles, Quality Gates, Technical Debt, Projects, Rules, and Issues. Written for beginners; corrected for current SonarQube versions.

Think of SonarQube as an **automated senior code reviewer**. Just as a spell-checker flags typos in a document, SonarQube flags **bugs, security holes, and messy logic** in your code — and explains how to fix each one.

---

## 1. The Core Vocabulary

| Term | Plain English | Example |
|------|---------------|---------|
| **Bug** | Code that is broken and will error at runtime. | Dividing a number by zero. |
| **Vulnerability** | Works, but leaves a door open for attackers. | Hardcoding a DB password in a file. |
| **Security Hotspot** | Security-*sensitive* code that a human must judge in context. | Opening an HTTP (not HTTPS) port. |
| **Code Smell** | Works and is secure, but messy and hard to maintain. | A single 500-line function. |
| **Technical Debt** | Estimated *time* to clean up all the Code Smells. | "≈ 5h 20m to fix." |
| **Quality Profile** | The **rulebook** — what counts as a mistake. | "Passwords must not be visible in code." |
| **Quality Gate** | The **pass/fail grade** for a scan. | "Fail if there's even 1 new bug." |

**The two most-confused terms:** the **Profile** finds the issues (the exam questions); the **Gate** decides if there are too many (the passing score).

---

## 2. How the System Works — Two Pieces

- **The Server (the brains):** the web dashboard where you view reports, graphs, and issues.
- **The Scanner (the eyes):** a small tool run on your laptop or in your CI pipeline that reads your code and sends results to the Server.

---

## 3. Your First Scan (Local)

> **Prerequisite:** a running SonarQube server. See **[01 – Installation Guide](./01-Installation-Guide.md)**. To run a scan you need the **SonarScanner CLI** — from version 6.0+ it **bundles its own Java**, so you don't need a separate JRE just to scan.

### Step 1 — Log into the dashboard
Open `http://localhost:9000` (or your server URL). First login is `admin` / `admin`; you'll be forced to change the password.

### Step 2 — Create a project & generate a token
1. **Create Project → Local**. Give it a name and a **Project Key** (e.g., `my-first-app`).
2. SonarQube generates a **token** — copy and save it. It's a secure password that lets your scanner send data. **Never commit it to the repo.**

### Step 3 — Install the SonarScanner CLI

```bash
cd /opt
wget https://binaries.sonarsource.com/Distribution/sonar-scanner-cli/sonar-scanner-cli-8.0.1.4884-linux-x64.zip
unzip sonar-scanner-cli-8.0.1.4884-linux-x64.zip
export PATH="$PATH:/opt/sonar-scanner-8.0.1.4884-linux-x64/bin"
sonar-scanner -v   # verify (version string changes — grab the latest from the docs)
```

### Step 4 — Run the scan from your project folder

```bash
export SONAR_TOKEN="paste_your_token_here"
export SONAR_HOST_URL="http://localhost:9000"

sonar-scanner \
  -Dsonar.projectKey=my-first-app \
  -Dsonar.sources=.
```

Press Enter — the scanner reads your code and uploads the report. (For Maven/Gradle/.NET projects, use the **dedicated scanner** instead of the generic CLI — see the Complete Guide.)

### Step 5 — Read the results
Return to the dashboard. The key philosophy is **"Clean as You Code"**: don't try to fix five years of old issues — just make sure the **New Code** you write today is clean. If the Quality Gate says **Passed** (green), you're good. If **Failed** (red), click into the issues to see the exact lines and fixes.

---

## 4. The Dashboard — A Guided Tour

### 4.1 New Code vs. Overall Code
The dashboard splits into two tabs:
- **New Code** (default) — metrics for recently added/changed code. **Spend ~95% of your time here.**
- **Overall Code** — the whole app's historical health, including legacy code.

### 4.2 The Quality Gate status
A big **Passed** (green) or **Failed** (red) banner at the top — the final verdict. If failed, the exact failing conditions are listed underneath.

### 4.3 The metric cards (A–E ratings)

| Card | Question it answers | Measures |
|------|---------------------|----------|
| **Reliability** | Will this crash? | Number of **Bugs** (A = zero bugs). |
| **Security** | Can this be hacked? | **Vulnerabilities** + **Security Hotspots**. |
| **Maintainability** | Is this a nightmare to read? | **Code Smells** + **Technical Debt** time. |
| **Coverage** | Is this tested? | % of code covered by automated tests. |
| **Duplications** | Too much copy-paste? | % of duplicated lines. |

### 4.4 Drill-down (the magic feature)
The dashboard is interactive. Click the number next to **Bugs** and SonarQube jumps to the Issues tab, opens the exact file, highlights the exact line, explains *why* it's a problem, and shows how to fix it.

### 4.5 A daily developer workflow
1. **Check the Gate** — top of the dashboard: Passed or Failed?
2. **Identify the failure** — read the red text (e.g., "Reliability rating worse than A").
3. **Click the numbers** — drill into the offending code.
4. **Read the advice** — "Why is this an issue?" explains it with fix examples.
5. **Fix & rescan** — push the change; the dashboard updates to green.

---

## 5. How Technical Debt Time Is Calculated

That "2h 30m to fix" estimate isn't a guess — it's arithmetic.

**Step 1 — Every rule has a remediation cost.** SonarSource assigns each rule an estimated fix time:
- "Remove this unused variable" → 5 min
- "Add missing unit test" → 15 min
- "Reduce this method's complexity" → 1 hour

**Step 2 — Sum the violations.** The scanner tallies each violation × its cost:
- 10 unused variables × 5 min = 50 min
- 4 complex methods × 60 min = 240 min
- 2 hardcoded IPs × 15 min = 30 min
- **Total = 320 min → displayed as "5h 20m."**

**Step 3 — Convert debt into an A–E grade (Technical Debt Ratio).** A 10-hour debt is terrible for a 100-line script but fine for a million-line app, so SonarQube compares debt against the cost to *write* the code (default: ~30 min per line):

```
TDR = Technical Debt Time ÷ (Lines of Code × 30 min)
```

| Maintainability Grade | TDR | Meaning |
|-----------------------|-----|---------|
| **A** | ≤ 5% | Very clean. |
| **B** | 6–10% | Minor cleanup needed. |
| **C** | 11–20% | Getting messy. |
| **D** | 21–50% | High risk, expensive to change. |
| **E** | > 50% | Critical — may be faster to rewrite. |

---

## 6. Quality Profiles (the rulebook)

A profile is a **per-language** list of active rules. You get one profile per language.

- **"Sonar way"** — the built-in default profile for each language, curated by SonarSource. It's **read-only** and **auto-updates** on upgrade.
- **Custom profiles** — since you can't edit "Sonar way," you create your own by either:
  - **Copying** — a frozen snapshot you edit freely (doesn't get future rule updates).
  - **Inheriting / Extending** (recommended) — a child that inherits everything from "Sonar way" *and* future updates, while letting you override specific rules.

Once created, assign a profile as the default for a language or attach it to specific projects. Full walkthrough in the **[Complete Guide → Module 3](./03-Complete-Guide.md#module-3-quality-profiles--quality-gates-the-core-logic)**.

---

## 7. Quality Gates (the passing grade)

A gate is a set of **Conditions** (Metric + Operator + Threshold). Break one and the whole gate fails.

The default **"Sonar way"** gate focuses on **New Code** and fails if:

| Metric | Threshold |
|--------|-----------|
| New Bugs | > 0 |
| New Vulnerabilities | > 0 |
| New Security Hotspots Reviewed | < 100% |
| New Code Smells / Maintainability | worse than A |
| Coverage on New Code | < 80% |
| Duplicated Lines on New Code | > 3% |

In a CI/CD pipeline, a **Fail** halts the pipeline and blocks the deployment — an automated safety net. A production-ready strict gate table is in the **[Complete Guide → Module 3.3](./03-Complete-Guide.md#33-quality-gates-deep-dive)**.

---

## 8. Projects

A **Project** is the filing cabinet for one application — its dashboard, history, rules, and reports.

- **Golden rule:** **1 Git repository = 1 SonarQube Project.**
- **Project Key** — a unique string (e.g., `billing-api`) that permanently identifies it. Change it in your pipeline and SonarQube thinks it's a brand-new app, losing history.
- **Created two ways:** *manually* (admin clicks Create Project first) or *automatically* (first scan with a new key creates it on the fly).
- **Per-project overrides:** you can assign a stricter Quality Gate/Profile or extra exclusions to one project.

---

## 9. Rules

Rules are the individual laws in the rulebook. Each has:

| Component | Example |
|-----------|---------|
| **Type** | Bug, Vulnerability, or Code Smell |
| **Severity** | Blocker, Critical, Major, Minor, Info |
| **Tags** | `security`, `performance`, `convention` |
| **Remediation** | 15 min |

Every rule ships with **Noncompliant** (bad) and **Compliant** (good) code examples — including **Infrastructure as Code** (e.g., a Terraform rule for public S3 buckets shows the insecure config and the corrected private one).

**Severity ladder:** Blocker (fix now) → Critical (fix before release) → Major (fix soon) → Minor (nice to fix) → Info (just a notice).

Noisy rule? In a **custom** profile you can **downgrade its severity** or **deactivate** it entirely (you can't touch "Sonar way").

---

## 10. Issues

An **Issue** is the ticket created when your code matches an active rule. It contains the exact file+line, type/severity, the Git author (auto-assigned via blame), a rule explanation, and a fix-time estimate.

### Lifecycle
`Open → (Confirmed) → Resolved → Closed` — with **Reopened** if a "fix" didn't actually remove the code.

### How to resolve an issue

| Resolution | When | Effect |
|-----------|------|--------|
| **Fixed** | The finding is correct and worth fixing. | Change code → next scan auto-**Closes** it. |
| **False Positive** | The scanner is wrong (e.g., a dummy test password). | Excluded from the gate; scanner stops flagging that line. |
| **Won't Fix / Accepted** | Scanner is right, but you accept the debt. | Excluded from the gate; recorded as accepted debt. |

> Marking **False Positive** / **Won't Fix** requires special permission — so developers can't hide their own bugs to force a green gate.

### Security Hotspots vs. standard Issues
Standard issues are objectively wrong. **Security Hotspots** are context-dependent — SonarQube can't tell if that open HTTP port is a harmless internal test or a public-facing risk. A human must **review** each and mark it **Safe** or **To Fix**. The Quality Gate requires **100% of hotspots reviewed**, not fixed.

---

## 11. Administration Essentials (Quick Orientation)

**Administration → Configuration → General Settings** is the global control room. The most important first settings:

| Setting | Why it matters |
|---------|----------------|
| **Server Base URL** | Set to your real public address, or email/PR links break (point to `localhost`). |
| **Security → Force user authentication** | Otherwise anyone on the network can read your code. |
| **New Code** | Defines what "New Code" means company-wide (e.g., last 30 days). |
| **Analysis Scope (Exclusions)** | Ignore `node_modules`, `dist`, generated files globally. |
| **Housekeeping** | Auto-delete old snapshots so the database doesn't bloat. |

Deeper coverage — permissions, permission templates, background tasks — is in the **[Complete Guide → Module 2](./03-Complete-Guide.md#module-2-the-administration-control-room)**.

---

## ⚠️ Important Edition Note

Native **branch analysis** and **Pull Request decoration** (posting pass/fail checks onto GitHub/GitLab PRs) require **Developer Edition or higher** — they are **not** in the free Community Build. Plan accordingly; workarounds are in the **[Complete Guide → Module 5.4](./03-Complete-Guide.md#54-pull-request-analysis--decoration)**.

---

➡️ **Next:** the **[03 – Complete Guide](./03-Complete-Guide.md)** takes every topic above to enterprise depth — administration, custom profiles/gates, issue triage, and full **Jenkins + AWS CodeBuild** pipeline automation.
