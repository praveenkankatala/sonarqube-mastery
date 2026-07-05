# SonarQube Mastery Manual
### From Local Setup to Enterprise CI/CD — A Hands-On, Production-Grade Guide

> **Scope & versions used in this manual (verify against your instance):**
> - **SonarQube Server / Community Build** — the free tier is now branded **"SonarQube Community Build"** (formerly "Community Edition"). Commercial LTA line: **2026.1**. **The latest Community Build now requires Java 21 to run the server** (Java 17 is deprecated and being dropped). Match the Java version to *your* installed release.
> - **SonarScanner CLI** — current **8.0.1** (embeds its own **Java 21** JRE). From version **6.0+ the scanner ships its own JRE**, so you no longer need Java pre-installed just to run the CLI.
> - **Docker image tags:** `sonarqube:community` (Community Build), `sonarqube:2026.1-community` (pinned).
>
> **The single most important licensing caveat, stated up front:** **Branch analysis and Pull Request decoration are NOT available in the free Community Build.** They require **Developer Edition or higher**. Module 5 covers both the paid path and the community workaround. Do not design a PR-gating workflow on the free tier expecting native decoration.

---

# Module 1: The Foundation & Local Setup

## 1.1 The Core Vocabulary (Plain English)

SonarQube is an automated senior code reviewer. It reads your code, compares it against a rulebook, and files a ticket for every violation. Everything it reports collapses into a handful of concepts.

| Term | Plain-English meaning | Concrete example |
|------|----------------------|------------------|
| **Bug** | Code that is objectively broken and will misbehave at runtime. | A `NullPointerException` waiting to happen; dividing by a variable that can be zero. |
| **Vulnerability** | Code that runs fine but leaves a security hole open. | A hardcoded DB password; an IAM policy with `"Action": "*"`. |
| **Security Hotspot** | Security-*sensitive* code that may or may not be dangerous — needs a human to judge the context. | Opening an HTTP (not HTTPS) port. Fine internally, dangerous public-facing. |
| **Code Smell** | Works and is secure, but is messy, confusing, or expensive to maintain. | A 500-line function; deeply nested `if` blocks; dead code. |
| **Technical Debt** | The *estimated time* to fix all the Code Smells (Maintainability issues). Expressed in minutes/hours/days. | "It will take 5h 20m to clean up this module." |
| **Quality Profile** | The **rulebook** — the set of rules turned ON for a given language. *Defines what counts as a mistake.* | "Passwords must not appear in source." |
| **Quality Gate** | The **pass/fail grade** applied to a scan's results. *Decides whether code is allowed through.* | "Fail if there is even 1 new bug or coverage < 80%." |

**Keep these two straight — they are the most-confused pair in the tool:**
- **Quality Profile = the exam questions** (what is wrong).
- **Quality Gate = the passing score** (how much wrong is too much).

### A note on "MQR Mode" vs "Standard Experience"
Recent SonarQube versions ship two ways of categorizing findings:
- **Standard Experience** — the classic **Bug / Vulnerability / Code Smell** triad. Familiar, still fully supported.
- **Multi-Quality Rule (MQR) Mode** — each issue is scored by the **software qualities** it harms (Security, Reliability, Maintainability) with severities per quality. A single rule can be "High impact on Security, Low on Maintainability."

You switch this under **Administration → Configuration → General Settings → Mode**. This manual uses **Standard Experience** terminology because it maps cleanly to most existing pipelines and dashboards, and notes MQR differences where relevant.

---

## 1.2 Local Setup with Docker Compose (Production-Shaped)

Running the bundled H2 database is fine for a 5-minute demo and **unsupported for anything else** — it cannot be upgraded and loses data. We set up **PostgreSQL** from the start so your local instance behaves like a real one.

### Step 1 — Fix the host kernel settings (the #1 "container won't start" cause)
SonarQube embeds Elasticsearch, which refuses to boot without enough memory map areas and file handles. On the **Docker host** (Linux, WSL2, or the EC2 box):

```bash
# Apply immediately
sudo sysctl -w vm.max_map_count=524288
sudo sysctl -w fs.file-max=131072

# Persist across reboots
echo "vm.max_map_count=524288" | sudo tee -a /etc/sysctl.conf
echo "fs.file-max=131072"      | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```

> On **Docker Desktop (Mac/Windows)** the value is applied inside the Linux VM; if the container dies with an Elasticsearch bootstrap error, this is almost always why.

### Step 2 — `docker-compose.yml`

```yaml
# docker-compose.yml
# SonarQube Community Build + PostgreSQL — local, persistent, upgrade-safe.
services:
  sonarqube:
    image: sonarqube:community          # pin to sonarqube:2026.1-community for reproducibility
    container_name: sonarqube
    depends_on:
      db:
        condition: service_healthy
    ports:
      - "9000:9000"
    environment:
      SONAR_JDBC_URL: jdbc:postgresql://db:5432/sonar
      SONAR_JDBC_USERNAME: sonar
      SONAR_JDBC_PASSWORD: sonar_local_pw
      # JVM sizing for the three internal processes (web / compute engine / search).
      # Bump the CE heap first when you hit OOM on big repos (see Module 6).
      SONAR_WEB_JAVAOPTS: "-Xmx512m -Xms128m"
      SONAR_CE_JAVAOPTS: "-Xmx1g -Xms256m"
      SONAR_SEARCH_JAVAOPTS: "-Xmx1g -Xms1g"
    ulimits:
      nofile:
        soft: 131072
        hard: 131072
      nproc:
        soft: 8192
        hard: 8192
    volumes:
      - sonarqube_data:/opt/sonarqube/data          # analysis data, ES indexes
      - sonarqube_extensions:/opt/sonarqube/extensions  # plugins
      - sonarqube_logs:/opt/sonarqube/logs
    restart: unless-stopped

  db:
    image: postgres:16
    container_name: sonarqube_db
    environment:
      POSTGRES_USER: sonar
      POSTGRES_PASSWORD: sonar_local_pw
      POSTGRES_DB: sonar
    volumes:
      - postgresql_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U sonar -d sonar"]
      interval: 10s
      timeout: 5s
      retries: 10
    restart: unless-stopped

volumes:
  sonarqube_data:
  sonarqube_extensions:
  sonarqube_logs:
  postgresql_data:
```

### Step 3 — Bring it up and log in

```bash
docker compose up -d
docker compose logs -f sonarqube   # wait for: "SonarQube is operational"
```

Then:
1. Open `http://localhost:9000`
2. Log in with **`admin` / `admin`** — you are forced to change the password immediately. **Do it and record it.**
3. Confirm health: **Administration → System** should show all green.

> **Never expose port 9000 to the internet with default creds.** In the cloud, put it behind a load balancer + auth, restrict the security group, and set the Server Base URL (Module 2).

---

## 1.3 Creating a Project: Manual Provisioning vs Automatic First-Scan

There are two ways a project comes into existence. They are not interchangeable in every org — the choice is a governance decision.

| Method | How it happens | Best for | Risk |
|--------|---------------|----------|------|
| **Manual provisioning** | An admin clicks **Create Project → Local**, sets the **name + project key**, then generates a token *before any code is scanned*. | Regulated / controlled environments where admins gate what enters SonarQube. | Slower; developers wait on admins. |
| **Automatic (first-scan)** | The pipeline runs a scan with a **new `sonar.projectKey`**. SonarQube sees an unknown key and creates the project on the fly. | Fast-moving DevOps teams spinning up microservices constantly. | Typos in the key silently create duplicate/orphan projects. |

To toggle which is allowed globally: **Administration → Configuration → General Settings → Analysis Scope / Projects**, and control who can create projects via **Global Permissions → "Create Projects"** (Module 2).

### Generating an analysis token (do this once per project or per CI system)
**My Account (top-right avatar) → Security → Generate Token.** Choose:
- **Project Analysis Token** — scoped to one project. Best default for CI.
- **Global Analysis Token** — can scan any project. Convenient, broader blast radius.
- **User Token** — inherits your permissions. Avoid for automation.

Copy it immediately; SonarQube never shows it again. Store it in your CI secret store (Jenkins Credentials, AWS Secrets Manager), **never in the repo**.

---

## 1.4 Running the Scanner: Three Real Scenarios

**Install the CLI once.** From version 6.0+ the zip bundles its own JRE, so no separate Java install is needed just to scan:

```bash
cd /opt
# Use the current version string from the SonarSource releases page.
wget https://binaries.sonarsource.com/Distribution/sonar-scanner-cli/sonar-scanner-cli-8.0.1.4884-linux-x64.zip
unzip sonar-scanner-cli-8.0.1.4884-linux-x64.zip
export PATH="$PATH:/opt/sonar-scanner-8.0.1.4884-linux-x64/bin"
sonar-scanner -v   # verify
```

Two universal rules before the scenarios:
1. **Pick the right scanner for the build system.** Use the **generic CLI** only when there is no dedicated scanner. For **Maven/Gradle/.NET, use the dedicated scanner** — the CLI produces inferior analysis for those (it can't see the compiled bytecode/build graph).
2. **Prefer a `sonar-project.properties` file in the repo root** over long command lines. CLI `-D` flags override the file, which overrides server/project settings.

---

### Scenario A — Plain Frontend (JavaScript / TypeScript)

`sonar-project.properties` in the repo root:

```properties
sonar.projectKey=frontend-dashboard
sonar.projectName=Frontend Dashboard
sonar.sources=src
sonar.tests=src
sonar.test.inclusions=**/*.test.js,**/*.test.ts,**/*.spec.ts
sonar.sourceEncoding=UTF-8

# Never scan dependencies or build output — huge, noisy, not yours.
sonar.exclusions=**/node_modules/**,**/dist/**,**/build/**,**/coverage/**,**/*.min.js

# Feed test coverage produced by Jest/Vitest (LCOV format).
sonar.javascript.lcov.reportPaths=coverage/lcov.info
```

Run:

```bash
# 1) Produce coverage first (coverage is generated by your test runner, NOT by SonarQube)
npm ci
npm test -- --coverage        # emits coverage/lcov.info

# 2) Scan (token + URL via env vars keeps them off the command line / shell history)
export SONAR_TOKEN="squ_xxxxxxxxxxxxxxxx"
export SONAR_HOST_URL="http://localhost:9000"
sonar-scanner
```

> **Coverage gotcha:** SonarQube *does not run your tests*. It only **reads a coverage report your test runner already produced**. No LCOV file → 0% coverage → Quality Gate fails on the coverage condition. This trips up almost everyone once.

---

### Scenario B — Backend (Java/Maven — the correct dedicated path; Python alt below)

**Java with Maven: do NOT use the generic CLI.** Use the Maven scanner so SonarQube sees compiled classes and the dependency graph.

`pom.xml` needs the plugin (or invoke it inline) plus JaCoCo for coverage:

```xml
<!-- pom.xml (excerpts) -->
<properties>
  <sonar.projectKey>billing-api</sonar.projectKey>
  <sonar.coverage.jacoco.xmlReportPaths>
    ${project.build.directory}/site/jacoco/jacoco.xml
  </sonar.coverage.jacoco.xmlReportPaths>
</properties>

<build>
  <plugins>
    <plugin>
      <groupId>org.jacoco</groupId>
      <artifactId>jacoco-maven-plugin</artifactId>
      <version>0.8.12</version>
      <executions>
        <execution><goals><goal>prepare-agent</goal></goals></execution>
        <execution><id>report</id><phase>test</phase><goals><goal>report</goal></goals></execution>
      </executions>
    </plugin>
  </plugins>
</build>
```

Run:

```bash
export SONAR_TOKEN="squ_xxxxxxxxxxxxxxxx"
# 'verify' compiles + runs tests + produces JaCoCo XML, THEN sonar sees real bytecode.
mvn -B clean verify org.sonarsource.scanner.maven:sonar-maven-plugin:sonar \
  -Dsonar.host.url=http://localhost:9000
```

**Python alternative (generic CLI is correct here — Python isn't compiled):**

```properties
# sonar-project.properties
sonar.projectKey=payments-worker
sonar.sources=app
sonar.tests=tests
sonar.python.version=3.11
sonar.python.coverage.reportPaths=coverage.xml
sonar.exclusions=**/venv/**,**/.venv/**,**/migrations/**,**/__pycache__/**
```

```bash
pip install coverage pytest
coverage run -m pytest
coverage xml            # emits coverage.xml consumed above
export SONAR_TOKEN="squ_xxxx" SONAR_HOST_URL="http://localhost:9000"
sonar-scanner
```

---

### Scenario C — Infrastructure as Code (Terraform + Ansible in one repo)

SonarQube ships analyzers for **Terraform, CloudFormation, Kubernetes/Helm, Docker, and Ansible-flavored YAML**. IaC scanning is where a DevOps engineer gets the most value — it catches public S3 buckets, wildcard IAM, root containers, and plaintext secrets.

```properties
# sonar-project.properties
sonar.projectKey=platform-iac
sonar.projectName=Platform IaC
sonar.sources=.
sonar.sourceEncoding=UTF-8

# Keep provider caches, state, and vendored modules out of the scan.
sonar.exclusions=**/.terraform/**,**/*.tfstate,**/*.tfstate.backup,**/.terragrunt-cache/**

# Ansible/K8s/CFN are detected from YAML content, but you can scope tests/vars out:
sonar.exclusions=**/.terraform/**,**/*.tfstate*,**/molecule/**,**/group_vars/vault*.yml
```

```bash
export SONAR_TOKEN="squ_xxxx" SONAR_HOST_URL="http://localhost:9000"
sonar-scanner
```

Representative findings you'll see on IaC:
- **Terraform:** `S3 buckets should not be publicly accessible`, `IAM policies should not allow wildcard "*"`, `EBS/RDS storage should be encrypted`.
- **Ansible/K8s YAML:** containers running as root, missing resource limits, `no_log` not set on secret-handling tasks.

Each finding comes with **Noncompliant** and **Compliant** code samples — the corrected Terraform/YAML is shown inline.

---

# Module 2: The Administration Control Room

Everything here lives under **Administration** (visible only to users with the *Administer System* permission).

## 2.1 The Settings Hierarchy — Who Wins a Conflict

SonarQube resolves conflicting settings by **specificity**. More specific always overrides more general:

```
Global General Settings   (lowest priority — the company default)
        ▼ overridden by
Project Settings          (per-project override in that project's Administration)
        ▼ overridden by
Scanner / CLI parameters  (highest — -Dsonar.* on the command line or properties file)
```

**Practical consequence:** if a developer swears their exclusion isn't working, check the order. A `-Dsonar.exclusions` on the scanner command silently beats the tidy global rule an admin set months ago.

| Layer | Set where | Example |
|-------|-----------|---------|
| **Global** | Administration → Configuration → General Settings | Company-wide New Code = "30 days"; global exclusion of `**/node_modules/**`. |
| **Project** | *Project* → Administration → General Settings | This banking app uses a stricter Quality Gate + extra security profile. |
| **Scanner** | `sonar-project.properties` or `-D` flags | One-off exclusion of a generated file for a single run. |

---

## 2.2 Analysis Scope — Exclusions Done Right

**Administration → Configuration → Analysis Scope** (global) or the same menu inside a project (project-level). This controls what the scanner even looks at. Getting it right does three things: speeds up scans, removes noise, and stops third-party code from tanking your score.

### The exclusion knobs you actually use

| Property | Effect | Typical value |
|----------|--------|--------------|
| `sonar.exclusions` | Completely ignore matching files for **all** analysis. | `**/node_modules/**,**/dist/**,**/*.min.js,**/vendor/**` |
| `sonar.coverage.exclusions` | Keep files in analysis but **don't count them against coverage** (e.g., config, DTOs, generated). | `**/config/**,**/*Dto.java,**/migrations/**` |
| `sonar.cpd.exclusions` | Exempt files from **duplication** detection (e.g., generated clients that legitimately repeat). | `**/generated/**` |
| `sonar.test.exclusions` | Files to treat as **not** test code. | `**/*IT.java` |
| `sonar.inclusions` | *Only* scan these (whitelist instead of blacklist). | `src/main/**` |

### Global vs project-level, in practice
- **Global exclusions** (set once in the UI) apply to every project so developers don't have to remember to exclude `node_modules` in each repo. Good for universal junk: dependency folders, build output, logs, minified assets.
- **Project exclusions** handle the app-specific stuff: one legacy module you're not ready to grade, an auto-generated gRPC client, a vendored SDK.

> **Pattern syntax:** `*` = anything except `/`, `**` = anything including `/`, `?` = one char. Paths are relative to `sonar.sources`. Test your globs — an over-broad `**/test/**` can accidentally exclude real source folders named `test`.

**Worked example — exclude third-party libs, binaries, and generated code globally:**
```
sonar.exclusions=**/node_modules/**,**/vendor/**,**/dist/**,**/build/**,**/*.min.js,**/*.dll,**/*.jar,**/generated/**,**/*.pb.go
```

---

## 2.3 User Access Management

Four building blocks, from individual to automated.

### Users
**Administration → Security → Users.** Create/deactivate local accounts, reset tokens, revoke sessions. In enterprise you rarely create users by hand — they arrive via **SSO/LDAP** (configured under **Authentication**), and SonarQube auto-provisions the account on first login.

### Groups
**Administration → Security → Groups.** Never assign permissions to individuals — assign to **groups** (e.g., `platform-devops`, `frontend-team`, `security-auditors`). Two special built-ins:
- **`sonar-administrators`** — full control. Guard membership jealously.
- **`sonar-users`** — every authenticated user is implicitly a member.

When SSO groups are mapped, membership syncs automatically from your IdP.

### Global Permissions
**Administration → Security → Global Permissions.** Server-wide powers, not tied to any project. Grant to **groups**, not people:

| Permission | Grants the ability to… | Give it to |
|-----------|------------------------|-----------|
| **Administer System** | Full control of the instance. | `sonar-administrators` only. |
| **Administer Quality Profiles** | Edit/activate/deactivate rules. | A small "quality guild" group. |
| **Administer Quality Gates** | Create/edit gates and conditions. | Same guild / lead engineers. |
| **Create Projects** | Provision new projects (and enables first-scan auto-create for that user). | CI service account + team leads. |
| **Execute Analysis** | Push scan results to the server. | **The CI service account.** This is the one your pipeline token needs. |

### Permission Templates — automate access on project creation
**Administration → Security → Permission Templates.** This is the piece that makes onboarding painless. A template is a **blueprint of project-level permissions** applied automatically whenever a matching project is created.

**Project-level permissions** (distinct from global): *Browse*, *See Source Code*, *Administer Issues*, *Administer Security Hotspots*, *Administer* (the project), *Execute Analysis*.

**Scenario — auto-grant the right teams when `payments-*` projects appear:**
1. Create a template named **"Payments Team Template"**.
2. Set a **Project Key Pattern** (regex): `payments-.*`
3. In the template, grant:
   - `payments-devs` → *Browse*, *See Source Code*, *Administer Issues*
   - `security-auditors` → *Administer Security Hotspots*
   - `ci-service-account` → *Execute Analysis*
4. Optionally mark it the **Default template** so anything not matching a specific pattern still gets sane defaults.

Now, the instant a pipeline first-scans `payments-ledger`, SonarQube creates the project **and** wires up all three groups with zero admin clicks. This is how you scale to hundreds of repos.

> **Ordering note:** templates are matched by key pattern; the **most specific matching template** wins, falling back to the default. Keep patterns non-overlapping to avoid surprises.

---

## 2.4 Housekeeping — Stop the Database From Bloating

**Administration → Configuration → General Settings → Housekeeping.** SonarQube stores a *snapshot* for every analysis. On an active monorepo scanning 50×/day, the DB and Elasticsearch indexes balloon within weeks. Housekeeping is the janitor.

### What you tune

| Setting | What it does | Sensible default |
|---------|-------------|------------------|
| **Delete all analyses after** | Purge *all* snapshot history older than N. | 260 weeks (5 yrs) — lower for busy instances. |
| **Keep only one analysis per day after** | Collapse same-day scans to one after N days. | 24 hours. |
| **Keep only one analysis per week after** | Thin to weekly after N weeks. | 4 weeks. |
| **Keep only one analysis per month after** | Thin to monthly after N weeks. | 52 weeks. |
| **Delete inactive branches after** | Remove stale feature branches (their analysis data). | 30 days. |
| **Delete inactive Pull Requests after** | Remove merged/closed PR analysis data. | 30 days. |
| **Delete closed issues after** | Prune resolved/closed issues. | 30 days. |

> **Branch/PR cleanup only matters if you have Developer Edition+** (only that tier stores multiple branches). On Community Build you effectively have one branch, so the branch knobs are moot — focus on snapshot thinning.

### Background Tasks — the processing queue (and where scans "disappear")
**Administration → Projects → Background Tasks.** When a scanner finishes uploading, results are **not** instantly on the dashboard. The raw report goes to the **Compute Engine (CE)**, which processes it into the DB. This page is that queue.

Use it when a developer says *"my scan ran but the dashboard didn't update"*:
1. Filter by their project. Look at the latest task status:
   - **Success** → done; hard-refresh their browser.
   - **Pending / In Progress** → CE is backed up (too few CE workers or a huge report). It'll clear.
   - **Failed** → click the row → **Show Details / Logs / Scanner Context**. The stack trace tells you why.
2. Most common failure: **`OutOfMemoryError` in the Compute Engine** on a massive report — fix in Module 6.
3. **Cancel** stuck tasks here if the queue is jammed. Increase CE workers under **Administration → Background Tasks → number of workers** (paid tiers allow more).

---

# Module 3: Quality Profiles & Quality Gates (The Core Logic)

## 3.1 Quality Profiles Deep Dive

**Administration → Quality Profiles.** A profile is a **per-language rulebook** — the set of rules active when the scanner analyzes that language. You get one profile per language per project. Change the profile and you change *what counts as a finding*.

### The default: "Sonar way"
Every language ships with a **"Sonar way"** profile, curated by SonarSource:
- Contains the rules that are broadly agreed to be good practice.
- Deliberately leaves out hyper-specific/controversial rules to avoid false-alarm fatigue.
- **Read-only.** You cannot edit it, and it **auto-updates** when you upgrade SonarQube (you get new rules for free).

That last point is the crux of the copy-vs-inherit decision below.

### Copy vs Inherit — and why Inherit wins

| Approach | What it produces | Upgrade behavior | Use when |
|----------|-----------------|------------------|----------|
| **Copy** | A frozen, fully independent snapshot of "Sonar way" you can edit freely. | **Does NOT** receive new rules when SonarQube upgrades — it's frozen in time. | You want total control and will curate rules manually forever. |
| **Extend / Inherit** *(recommended)* | A **child** profile that inherits every rule from a parent. You only add overrides on top. | **DOES** inherit the parent's future changes; your overrides sit on top. | Almost always. You get SonarSource's ongoing improvements *plus* your tweaks. |

### Walkthrough — build an inherited custom profile ("Banking Java — Strict")
1. **Administration → Quality Profiles → Java** row → **⋮ → Extend**. Name it **"Banking Java — Strict"**. It now inherits everything from "Sonar way (Java)".
2. Open the new profile. You'll see it's marked as a child of Sonar way, inheriting N rules.
3. **Add extra security rules** the default omits: click **Activate More Rules**, filter `Tag: security` / `owasp`, select the paranoid ones, **Activate → in this profile**. These become *your* additions on top of the inherited set.
4. **Override a specific rule's severity** without breaking inheritance: find the rule, click it, **Change Severity** (e.g., bump a hardcoded-secret rule to *Blocker*). The override is flagged; everything else keeps flowing from the parent.
5. **Assign it to projects:** either set it as the **Default** for Java (applies to all Java projects) *or* attach it per project via **Project → Administration → Quality Profiles → Java → your profile**.

Result: when you upgrade SonarQube next quarter and Sonar way gains 40 new Java rules, "Banking Java — Strict" inherits all 40 automatically, and still keeps your security additions and severity overrides.

## 3.2 Handling Noisy Rules (False Alarms)

A rule that constantly flags a pattern your team deliberately uses will train developers to ignore SonarQube entirely. Fix the rule, not the developers. In your **custom (child) profile**:

- **Downgrade severity** — Rule → **Change Severity** → e.g., *Major → Info*. It still shows up but stops failing the Quality Gate (gates key off severity/counts). Use when the rule has *some* value.
- **Deactivate** — Rule → **Deactivate** (in this profile). The scanner stops looking for it entirely. Use when the rule is simply wrong for your stack.

> You can only downgrade/deactivate in a profile you own (a copy or an extend). "Sonar way" itself is untouchable — which is exactly why you made a child profile.

**Decision guide:** *Is the rule ever useful here?* Yes but low-priority → downgrade. Never useful → deactivate. It's right and the code is wrong → leave it and fix the code (or mark individual findings *Won't Fix*, Module 4).

## 3.3 Quality Gates Deep Dive

**Administration → Quality Gates.** A gate is the **bouncer**: it reads a scan's metrics and returns **Passed** or **Failed**. A gate is a list of **Conditions**; break *one* condition and the whole gate fails.

Each condition = **Metric + Operator + Threshold**, e.g., *Coverage on New Code is less than 80%*.

### "Clean as You Code" — the philosophy that makes gates usable
Point a "zero bugs" gate at a 10-year-old app and it finds 5,000 bugs; developers are frozen, unable to ship until they fix a decade of debt. SonarQube's answer: **gate on New Code only.**
- **New Code** = code added/changed in this branch or in the last N days (definition set in Module 2.4 / below).
- The rule becomes: *don't add new problems.* The past is grandfathered; as you touch old files you clean them incrementally, and overall health rises organically.
- This is why the dashboard defaults to the **New Code** tab and why the default gate conditions are almost all "on New Code."

### The default "Sonar way" gate (Standard Experience)
Fails your New Code if any hold:

| Metric | Condition | Meaning |
|--------|-----------|---------|
| New Bugs | > 0 | No new bugs. |
| New Vulnerabilities | > 0 | No new security holes. |
| New Security Hotspots Reviewed | < 100% | Every new hotspot must be human-reviewed. |
| New Code Smells / Maintainability Rating | worse than A | No new unmaintainable code. |
| Coverage on New Code | < 80% | New code must be 80%+ test-covered. |
| Duplicated Lines on New Code | > 3% | Don't copy-paste. |

> In **MQR mode**, the same intent is expressed via ratings on **Security / Reliability / Maintainability** impacts instead of Bug/Vuln/Smell counts. The thresholds below map to whichever mode you run.

### A strict, production-ready gate you can build today
**Create a gate ("Enterprise — Strict"), add these conditions, assign it as the org default.** All conditions are **On New Code** unless noted:

| # | Metric | Operator | Threshold | Rationale |
|---|--------|----------|-----------|-----------|
| 1 | New Bugs | is greater than | **0** | Zero tolerance for new runtime defects. |
| 2 | New Vulnerabilities | is greater than | **0** | Zero tolerance for new security holes. |
| 3 | New Security Hotspots Reviewed | is less than | **100%** | Force human sign-off on every sensitive change. |
| 4 | Coverage on New Code | is less than | **80%** | Enforce meaningful test coverage on changes. |
| 5 | Duplicated Lines (%) on New Code | is greater than | **3%** | Prevent copy-paste sprawl. |
| 6 | Maintainability Rating on New Code | is worse than | **A** | Keep new code clean. |
| 7 | Reliability Rating on New Code | is worse than | **A** | Reinforces #1 at the rating level. |
| 8 | Security Rating on New Code | is worse than | **A** | Reinforces #2 at the rating level. |
| 9 *(optional, overall)* | Overall Security Rating | is worse than | **A** | Hard stop on *any* known vuln in the whole app — use only when the codebase is already clean. |

**Assign it:** Quality Gate → **⋮ → Set as Default** (applies everywhere), or per project under **Project → Administration → Quality Gate**. Give a payment service the strict gate; give an internal throwaway tool a relaxed one.

### Defining "New Code"
**Administration → Configuration → General Settings → New Code** (global) or per project:
- **Previous version** — anything changed since the last `sonar.projectVersion` bump. Best for versioned releases (v1.1, v1.2).
- **Number of days** (e.g., 30) — rolling window. Best for continuous delivery.
- **Reference branch** — diff against `main`. Best for feature-branch/PR workflows (Developer Edition+).

---

# Module 4: Managing Real-Time Issues & SCM Integration

## 4.1 The Issue Lifecycle

An Issue is the **ticket** filed when your code matches an active rule. It moves through statuses:

| Status | Plain English | Set by |
|--------|--------------|--------|
| **Open** | Scanner just found it; nobody's touched it. | Scanner (automatic). |
| **Confirmed** | A human reviewed it and agreed it's real: "yes, fix this." | Developer (manual). |
| **Resolved** | Marked handled — via a fix, or a deliberate *False Positive* / *Won't Fix*. | Developer (manual) or scanner (on fix). |
| **Reopened** | Was Resolved, but a later scan found it's still there. | Scanner (automatic). |
| **Closed** | Scanner confirmed the offending code is gone. | Scanner (automatic). |

Flow: `Open → (Confirmed) → Resolved → Closed`, with `Reopened` as the boomerang when a claimed fix didn't actually remove the code.

## 4.2 Triaging: Fixed vs False Positive vs Won't Fix

When staring at an Open issue you have three honest outcomes:

| Resolution | When to use | Effect on Quality Gate | Permission |
|-----------|-------------|------------------------|-----------|
| **Fixed** (just fix the code) | The finding is correct and worth fixing. | Next scan sees the code gone → auto **Closed**; gate clears. | Any developer (it's a code change). |
| **False Positive** | The scanner is *wrong* — e.g., it flagged a dummy password in a test fixture as a real secret. | Issue excluded from the gate; scanner stops re-raising it on that line. | Requires **Administer Issues** on the project. |
| **Won't Fix / Accepted** | The scanner is *right* but you consciously accept the debt — e.g., a smelly function in a module being deleted next sprint. | Issue excluded from the gate; recorded as accepted technical debt. | Requires **Administer Issues**. |

> **Why the permission gate matters:** without it, any developer could mark all their own bugs "False Positive" to force a green gate. Restrict *Administer Issues* to leads/reviewers so triage is deliberate and auditable. Every resolution is logged with who/when.

**To triage in the UI:** Issues tab → click the issue → use the status/transition buttons (**Confirm**, **Resolve as False Positive**, **Resolve as Won't Fix**), optionally assign an owner and leave a comment explaining *why* (do this — future-you will thank you).

**Suppressing in code** (alternative to UI triage) — narrowly, with justification:
```java
@SuppressWarnings("java:S2068")   // reviewed: value below is a test-only placeholder
String testPw = "dummy";
```
```python
password = get_secret()  # NOSONAR - retrieved from vault, not hardcoded
```
Use `// NOSONAR` sparingly; blanket suppression defeats the tool.

## 4.3 Security Hotspots vs Vulnerabilities

These are deliberately different workflows:

| | **Vulnerability** | **Security Hotspot** |
|---|-------------------|----------------------|
| Certainty | SonarQube is confident it's exploitable. | Security-*sensitive*, but correctness depends on context it can't see. |
| Example | SQL built by string concatenation → injection. | An open HTTP port (fine internally, dangerous public-facing). |
| Resolution | Fix the code. | A human **reviews** and marks it **Safe** or **To Fix / Acknowledged**. |
| Gate impact | Counts directly against the gate. | Gate requires **100% Reviewed**, not 100% fixed. |

**Reviewing a hotspot:** *Security Hotspots* tab → select it → read the **"What's the risk / Assess the risk / How to fix"** tabs → decide:
- **Safe** — the context makes it harmless (documented reason required).
- **To Fix (Acknowledged)** — genuinely risky; turns into work.

The point: hotspots force a *human judgment* rather than a blind auto-fail, which is exactly right for context-dependent security.

## 4.4 SCM Integration — the "Blame" Feature & Auto-Assignment

SonarQube reads your **Git history** during analysis (SCM integration is on by default; controlled under **General Settings → SCM**). This unlocks:

1. **Automatic issue assignment** — SonarQube runs `git blame` on the offending line, identifies the author, matches their commit email to a SonarQube user, and **assigns the issue to them** automatically. No manual triage routing.
2. **New Code accuracy** — blame dates let SonarQube know exactly which lines are "new," powering "Clean as You Code."
3. **PR annotations** (paid tiers) — comments appear on the exact changed lines.

**Requirements & gotchas:**
- The scan must run against a **real `.git` checkout** with full history — a **shallow clone (`--depth=1`) breaks blame** and mis-dates New Code. In CI, fetch full history for the scanned commit.
- Author emails in Git must match user emails in SonarQube (via SSO/LDAP) for auto-assignment to land on the right person.
- **Default Assignee** (General Settings → Issues): when blame can't resolve an author (e.g., code imported from a zip with no history), the issue routes to this fallback person — usually a lead or DevOps engineer — instead of vanishing.

---

# Module 5: Enterprise CI/CD Pipeline Automation

## 5.1 Architectural Flow of a Pipeline Scan

```
┌──────────────┐   1. checkout    ┌─────────────────────────────┐
│  Git / SCM   │ ───────────────► │       CI Agent / Runner      │
└──────────────┘                  │  (Jenkins node / CodeBuild)  │
                                   │                              │
                                   │  2. build + tests + coverage │
                                   │  3. run SonarScanner ────────┼──► 4. upload report
                                   └─────────────────────────────┘        │
                                                                          ▼
                                                          ┌───────────────────────────┐
                                                          │       SonarQube Server     │
                                                          │  Compute Engine processes  │
                                                          │  report → computes gate    │
                                                          └───────────────────────────┘
                                                                          │
              6. pipeline reads verdict  ◄─── 5. WEBHOOK (or API poll) ───┘
                     │
          Pass → continue/deploy   |   Fail → break the build
```

Key mechanics:
- The scanner uploads a report and returns quickly; **gate computation is asynchronous** on the server's Compute Engine.
- The scanner drops a receipt at `.scannerwork/report-task.txt` containing the **`ceTaskId`** and **`ceTaskUrl`** — this is how the pipeline later asks "is my task done, and did it pass?"
- Two ways for the pipeline to learn the verdict:
  - **Webhook (preferred, event-driven):** SonarQube POSTs the result to the CI server when the CE task finishes. Jenkins' `waitForQualityGate` relies on this.
  - **API polling:** the pipeline polls `api/ce/task?id=<ceTaskId>` until done, then reads `api/qualitygates/project_status`. Used where webhooks aren't available (typical for CodeBuild).

## 5.2 Jenkins — Complete Declarative Pipeline

**One-time Jenkins admin setup:**
1. **Manage Jenkins → Plugins →** install **SonarQube Scanner**.
2. **Manage Jenkins → System → SonarQube servers →** add server: name it `My-SonarQube-Server`, URL, and a **Secret Text credential** holding the analysis token.
3. **Manage Jenkins → Tools → SonarQube Scanner installations →** add one named `SonarScanner`.
4. **Critical for `waitForQualityGate`:** in **SonarQube → Administration → Configuration → Webhooks**, add a webhook pointing to `http://<jenkins-url>/sonarqube-webhook/`. Without this, `waitForQualityGate` hangs until timeout.

```groovy
// Jenkinsfile — breaks the build if the Quality Gate fails
pipeline {
    agent any

    tools {
        // Optional: pull JDK/Node here if your build needs them
    }

    environment {
        // Must match the tool name in Manage Jenkins → Tools
        SCANNER_HOME = tool 'SonarScanner'
    }

    stages {
        stage('Checkout') {
            steps {
                // Full history so SCM blame + New Code work (no shallow clone)
                checkout scm
            }
        }

        stage('Build & Test') {
            steps {
                // Example for a Node app; produce coverage BEFORE scanning
                sh 'npm ci'
                sh 'npm test -- --coverage'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                // withSonarQubeEnv injects SONAR_HOST_URL + auth token from the
                // server config named below, and writes report-task.txt.
                withSonarQubeEnv('My-SonarQube-Server') {
                    sh """
                        ${SCANNER_HOME}/bin/sonar-scanner \
                          -Dsonar.projectKey=frontend-dashboard \
                          -Dsonar.sources=src \
                          -Dsonar.javascript.lcov.reportPaths=coverage/lcov.info
                    """
                }
            }
        }

        stage('Quality Gate') {
            steps {
                // Pauses the pipeline and waits for SonarQube's webhook callback.
                // abortPipeline:true => a FAILED gate throws and fails the build.
                timeout(time: 10, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Deploy') {
            steps {
                echo 'Gate passed — deploying.'
                // ...deployment steps only run if the gate was green...
            }
        }
    }

    post {
        failure {
            echo 'Build failed — likely a Quality Gate breach. Check SonarQube dashboard.'
        }
    }
}
```

## 5.3 AWS CodeBuild — Full `buildspec.yml` with Secrets Manager & Gate Check

CodeBuild runs a fresh container each time and has **no `waitForQualityGate` equivalent**, so we (a) pull secrets from Secrets Manager, (b) cache the scanner, (c) scan, then (d) **poll the API ourselves** and fail the build on a red gate.

**Prereqs:**
- Store `SONAR_TOKEN` and `SONAR_HOST_URL` in **AWS Secrets Manager** (one secret with two keys, e.g. `sonar/ci`).
- Give the CodeBuild **service role** `secretsmanager:GetSecretValue` on that secret.
- Ensure CodeBuild can reach the SonarQube server (VPC config / SG if it's private).

```yaml
version: 0.2

env:
  variables:
    SCANNER_VERSION: "8.0.1.4884"        # bump to the current CLI release
  secrets-manager:
    # Pull creds securely — never hardcode. Format: <secret-name>:<json-key>
    SONAR_TOKEN: "sonar/ci:SONAR_TOKEN"
    SONAR_HOST_URL: "sonar/ci:SONAR_HOST_URL"

# Cache the downloaded scanner + its analyzers between builds for speed.
cache:
  paths:
    - '/root/.sonar/cache/**/*'
    - 'sonar-scanner-cli-cache/**/*'

phases:
  install:
    runtime-versions:
      java: corretto17        # only needed if the scanner zip you pick lacks a bundled JRE
    commands:
      - echo "Preparing SonarScanner ${SCANNER_VERSION}..."
      - |
        if [ ! -d "sonar-scanner-cli-cache/sonar-scanner-${SCANNER_VERSION}-linux-x64" ]; then
          echo "Cache miss — downloading scanner..."
          mkdir -p sonar-scanner-cli-cache
          wget -q "https://binaries.sonarsource.com/Distribution/sonar-scanner-cli/sonar-scanner-cli-${SCANNER_VERSION}-linux-x64.zip"
          unzip -q "sonar-scanner-cli-${SCANNER_VERSION}-linux-x64.zip" -d sonar-scanner-cli-cache
        else
          echo "Cache hit — reusing scanner."
        fi
      - export PATH="$PATH:$(pwd)/sonar-scanner-cli-cache/sonar-scanner-${SCANNER_VERSION}-linux-x64/bin"

  pre_build:
    commands:
      # Produce coverage BEFORE the scan (example: Python)
      - pip install -q coverage pytest
      - coverage run -m pytest || true
      - coverage xml || true

  build:
    commands:
      - echo "Running SonarScanner..."
      # Scanner auto-reads SONAR_TOKEN + SONAR_HOST_URL from the env.
      - |
        sonar-scanner \
          -Dsonar.projectKey=payments-worker \
          -Dsonar.sources=app \
          -Dsonar.python.coverage.reportPaths=coverage.xml

  post_build:
    commands:
      - echo "Checking the Quality Gate via API..."
      - |
        # 1) Read the CE task id from the scanner receipt
        CE_TASK_ID=$(grep '^ceTaskId=' .scannerwork/report-task.txt | cut -d'=' -f2)
        echo "CE task: ${CE_TASK_ID}"

        # 2) Poll the Compute Engine until the report is processed
        for i in $(seq 1 30); do
          CE_STATUS=$(curl -s -u "${SONAR_TOKEN}:" \
            "${SONAR_HOST_URL}/api/ce/task?id=${CE_TASK_ID}" \
            | python3 -c "import sys,json;print(json.load(sys.stdin)['task']['status'])")
          echo "CE status: ${CE_STATUS}"
          [ "${CE_STATUS}" = "SUCCESS" ] && break
          [ "${CE_STATUS}" = "FAILED" ]  && { echo "CE task FAILED"; exit 1; }
          sleep 5
        done

        # 3) Read the gate verdict for this analysis
        GATE=$(curl -s -u "${SONAR_TOKEN}:" \
          "${SONAR_HOST_URL}/api/qualitygates/project_status?analysisId=$(
            curl -s -u "${SONAR_TOKEN}:" "${SONAR_HOST_URL}/api/ce/task?id=${CE_TASK_ID}" \
            | python3 -c "import sys,json;print(json.load(sys.stdin)['task']['analysisId'])"
          )" | python3 -c "import sys,json;print(json.load(sys.stdin)['projectStatus']['status'])")

        echo "Quality Gate: ${GATE}"
        # 4) Break the build on a red gate — blocks the deploy stage downstream
        if [ "${GATE}" != "OK" ]; then
          echo "❌ Quality Gate FAILED — failing the build."
          exit 1
        fi
        echo "✅ Quality Gate passed."
```

> **Auth note:** `curl -u "${SONAR_TOKEN}:"` sends the token as the username with an empty password — SonarQube's standard token auth over Basic. Keep the trailing colon.

## 5.4 Pull Request Analysis & Decoration

**The licensing reality (repeat, because it bites people):** native **branch analysis and PR decoration require Developer Edition or higher.** The free **Community Build does not** do it out of the box.

**How it works on Developer Edition+:**
1. **Administration → Configuration → DevOps Platform Integrations** — connect your GitHub/GitLab/Bitbucket/Azure DevOps org (app or token).
2. The CI passes PR context so SonarQube analyzes only the diff:
   ```bash
   sonar-scanner \
     -Dsonar.pullrequest.key=42 \
     -Dsonar.pullrequest.branch=feature/new-checkout \
     -Dsonar.pullrequest.base=main
   ```
   (Most CI-native integrations set these automatically.)
3. **Decoration:** SonarQube posts a summary + inline comments on the PR and sets a **commit status check**. Configure the branch protection rule to **require the SonarQube check to pass** — now a red gate literally disables the merge button.

**Community Build options for PR-style gating:**
- **The community branch plugin** (`mc1arke/sonarqube-community-branch-plugin`) — a popular **third-party, unofficial** plugin that adds branch/PR support. Unsupported by SonarSource; you accept upgrade-compatibility risk.
- **DIY status check** — run a full scan on the PR head, poll the gate via the API (as in 5.3), and have the CI publish a required pass/fail status back to GitHub. No inline comments, but it blocks bad merges.

---

# Module 6: Real-World Troubleshooting & Edge Cases

## 6.1 Troubleshooting Matrix

| Symptom | Likely root cause | Fix |
|---------|-------------------|-----|
| Container won't start; logs mention Elasticsearch bootstrap / `max virtual memory areas` | Host `vm.max_map_count` too low. | `sudo sysctl -w vm.max_map_count=524288` + persist in `/etc/sysctl.conf` (Module 1.2). |
| Background Task **FAILED** with `OutOfMemoryError` on a big repo | Compute Engine heap too small. | Raise CE heap (6.2). |
| Scanner fails: `Please install Java 17...` / wrong Java on PATH | Old scanner (<6.0) needs external JRE, or PATH points at Java 8. | Use scanner **6.0+** (bundled JRE) or fix `JAVA_HOME`/`SONAR_SCANNER_JAVA_OPTS` (6.3). |
| Email/GitHub links point to `localhost:9000` | **Server Base URL** unset. | Set it (6.4). |
| Coverage shows 0% | No coverage report, or wrong `reportPaths`. | Generate LCOV/JaCoCo/coverage.xml *before* scanning; point the property at the real file (Module 1.4). |
| New Code / blame wrong; everything looks "new" | **Shallow clone** in CI. | Fetch full history for the scanned commit (Module 4.4). |
| `waitForQualityGate` hangs then times out | No SonarQube→Jenkins **webhook**. | Add the `.../sonarqube-webhook/` webhook (Module 5.2). |
| Duplicate/orphan projects appearing | Typo'd `sonar.projectKey` in CI. | Pin the key; restrict first-scan auto-create (Module 1.3). |

## 6.2 Compute Engine OOM on Massive Repositories

Symptom: **Administration → Projects → Background Tasks** shows the task **FAILED**; details log an `OutOfMemoryError` (Java heap space / GC overhead). The CE is the process that turns the raw report into dashboard data; on multi-million-line repos it needs more heap.

**Fix — raise CE heap** (docker-compose env or `sonar.properties`):
```yaml
environment:
  SONAR_CE_JAVAOPTS: "-Xmx4g -Xms1g"   # start here for large repos; go higher if it recurs
```
Or in `$SONARQUBE_HOME/conf/sonar.properties`:
```properties
sonar.ce.javaOpts=-Xmx4g -Xms1g
```
Related knobs when the *whole* instance is starved:
```properties
sonar.web.javaOpts=-Xmx1g -Xms512m
sonar.search.javaOpts=-Xmx2g -Xms2g   # Elasticsearch; -Xmx and -Xms MUST match
```
Complementary moves: exclude generated/vendored code so the report is smaller (Module 2.2); ensure the host actually has the RAM (sum of web+CE+search heaps + OS headroom); tighten Housekeeping so the DB/indexes stay lean (Module 2.4). Restart SonarQube after changing JVM opts.

> **Search heap rule:** for the Elasticsearch process, `-Xms` and `-Xmx` must be **equal**, and don't exceed ~50% of available RAM or ~26–30g.

## 6.3 Scanner Missing Java Runtime / Wrong Java Path

Two flavors:

**(a) Old scanner needs external Java.** Scanners **< 6.0** don't bundle a JRE and require Java 17 on the PATH. Cheapest fix: **upgrade to CLI 6.0+ (current 8.0.1, bundles Java 21)** — then the build agent needs no Java at all just to scan.

**(b) Right scanner, wrong Java picked up.** The agent has multiple JDKs and the scanner grabs Java 8. Point it explicitly:
```bash
# Force the scanner onto a specific JRE (v6.0+ uses this to override the bundled one)
export SONAR_SCANNER_JAVA_OPTS=""            # extra JVM args for the scanner
export JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
export PATH="$JAVA_HOME/bin:$PATH"
sonar-scanner -v    # confirm the Java version in the banner
```
In CI, pin the runtime (e.g., CodeBuild `runtime-versions: java: corretto17`, or a Jenkins `tools { jdk 'jdk17' }` block). **Note:** the *analysis* of Java bytecode still needs a JDK matching your build target — that's separate from the JRE that runs the scanner itself.

## 6.4 Broken Links in Emails / GitHub Comments (Server Base URL)

Symptom: quality-gate emails and PR comments contain links to `http://localhost:9000/...` that nobody outside the box can open; the "Forgot password" flow also breaks.

Root cause: SonarQube doesn't know its own public address, so it defaults to `localhost:9000` when composing outbound links.

**Fix:** **Administration → Configuration → General Settings → General → Server Base URL** → set the real public URL, e.g. `https://sonarqube.mycompany.com` (include `https`, no trailing slash). Save. New notifications now link correctly. While you're there, verify **Email/SMTP** settings so notifications actually send (Module 2 referenced this under Email Notification).

---

## Appendix A — One-Page Command Cheat Sheet

```bash
# --- Start local stack ---
sudo sysctl -w vm.max_map_count=524288 && sudo sysctl -w fs.file-max=131072
docker compose up -d
docker compose logs -f sonarqube        # wait for "operational"

# --- Auth for scans (keep off the CLI/shell history) ---
export SONAR_TOKEN="squ_xxxxxxxx"
export SONAR_HOST_URL="http://localhost:9000"

# --- Frontend (JS/TS): coverage then scan ---
npm ci && npm test -- --coverage
sonar-scanner -Dsonar.projectKey=frontend-dashboard \
  -Dsonar.sources=src -Dsonar.javascript.lcov.reportPaths=coverage/lcov.info

# --- Java (Maven, dedicated scanner) ---
mvn -B clean verify org.sonarsource.scanner.maven:sonar-maven-plugin:sonar \
  -Dsonar.host.url="$SONAR_HOST_URL"

# --- Python (generic CLI) ---
coverage run -m pytest && coverage xml
sonar-scanner -Dsonar.projectKey=payments-worker \
  -Dsonar.sources=app -Dsonar.python.coverage.reportPaths=coverage.xml

# --- IaC (Terraform + Ansible) ---
sonar-scanner -Dsonar.projectKey=platform-iac -Dsonar.sources=. \
  -Dsonar.exclusions='**/.terraform/**,**/*.tfstate*'

# --- Check a gate from a script (CE poll + verdict) ---
CE_TASK_ID=$(grep '^ceTaskId=' .scannerwork/report-task.txt | cut -d= -f2)
curl -s -u "$SONAR_TOKEN:" "$SONAR_HOST_URL/api/ce/task?id=$CE_TASK_ID"
```

## Appendix B — Quick Reference: Profile vs Gate vs Rule vs Issue

| Concept | One-liner | Lives under |
|---------|-----------|-------------|
| **Rule** | A single pattern the scanner looks for. | Quality Profiles (activated within one). |
| **Quality Profile** | The set of active rules for a language (the rulebook). | Administration → Quality Profiles. |
| **Issue** | A ticket created when code matches an active rule. | Project → Issues. |
| **Quality Gate** | Pass/fail conditions applied to a scan's metrics. | Administration → Quality Gates. |
| **Security Hotspot** | Context-dependent security finding needing human review. | Project → Security Hotspots. |

---

*End of manual. Verify version-specific paths against your instance — SonarQube's UI labels shift slightly between the LTA releases, but the concepts and workflows above are stable.*
