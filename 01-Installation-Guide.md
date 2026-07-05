# 🧩 SonarQube Installation Guide

> How to stand up a SonarQube server three ways — a quick Docker eval, a production-shaped Docker Compose stack, and a full **manual install on an EC2 / Linux VM**. Includes the corrections needed to make older guides actually work on current versions.

---

## ⚠️ Read This First — What Changed vs. Older Guides

Many older tutorials (including common EC2 walkthroughs) are now broken because SonarQube's requirements moved:

| Old (broken) instruction | Correct today | Why |
|--------------------------|---------------|-----|
| `Java 11` | **Java 21** (Java 17 deprecated, being dropped) | The latest **Community Build requires Java 21** to run the server. |
| Download `sonarqube-developer-8.9.x.zip` | Current **Community Build** zip (see below) | 8.9 is years out of date; the URL/edition were also wrong for a free install. |
| Run with the embedded **H2** database | **PostgreSQL** for anything real | H2 is **evaluation-only** and cannot be upgraded — you *will* lose data. |
| (nothing about kernel limits) | Set `vm.max_map_count` + ulimits | Embedded Elasticsearch refuses to boot otherwise. |
| Start with `./sonar.sh start` and walk away | Fine to test, but use a **systemd service** for production | Survives reboots, restarts on failure. |

**Correct that stays correct:** SonarQube **must not run as root** on Linux — always use a dedicated `sonar` user. Port **9000** must be open in the Security Group.

---

## 📋 Host Requirements

| Resource | Minimum (test) | Recommended (real use) |
|----------|----------------|------------------------|
| Instance | t2.small (2 GB RAM) | **t3.medium (2 vCPU / 4 GB RAM)** or larger |
| Disk (EBS) | 10 GB | **30 GB+** (SSD/gp3) — indexes + DB grow |
| Java | Java 21 | **Amazon Corretto 21** |
| OS | Amazon Linux 2023 / Ubuntu 22.04+ | same |
| Database | H2 (eval only) | **PostgreSQL 13+** |

---

# Method 1 — Quick Docker Eval (fastest, throwaway)

For a 5-minute "does it run" test. Uses the embedded H2 DB (data is disposable).

```bash
docker run -d --name sonarqube \
  -e SONAR_ES_BOOTSTRAP_CHECKS_DISABLE=true \
  -p 9000:9000 \
  sonarqube:community
```

Open `http://localhost:9000` → log in `admin` / `admin` → change password when prompted.

> `SONAR_ES_BOOTSTRAP_CHECKS_DISABLE=true` lets Elasticsearch start without the host kernel tuning — acceptable for a local test, **never for production**.

---

# Method 2 — Docker Compose (production-shaped, recommended)

The full `docker-compose.yml` with **PostgreSQL**, persistent volumes, JVM sizing, and ulimits is documented in the main manual → **[Complete Guide → Module 1.2](./03-Complete-Guide.md#12-local-setup-with-docker-compose-production-shaped)**. Use this for any instance you intend to keep.

Before starting it, apply the host kernel setting once:

```bash
sudo sysctl -w vm.max_map_count=524288
echo "vm.max_map_count=524288" | sudo tee -a /etc/sysctl.conf
```

---

# Method 3 — Manual Install on an EC2 / Linux VM

This is the corrected version of the classic "install SonarQube on EC2" flow. Commands assume **Amazon Linux 2023**; Ubuntu equivalents are noted.

## Step 1 — Install Java 21

```bash
# Amazon Linux 2023
sudo dnf install -y java-21-amazon-corretto-devel

# Ubuntu 22.04+
# sudo apt-get update && sudo apt-get install -y openjdk-21-jdk

java -version   # confirm it prints 21.x
```

## Step 2 — Tune the kernel (Elasticsearch bootstrap requirements)

```bash
# Apply now
sudo sysctl -w vm.max_map_count=524288
sudo sysctl -w fs.file-max=131072

# Persist across reboots
sudo tee -a /etc/sysctl.conf >/dev/null <<'EOF'
vm.max_map_count=524288
fs.file-max=131072
EOF
sudo sysctl -p
```

Set open-file and process limits for the sonar user:

```bash
sudo tee /etc/security/limits.d/99-sonarqube.conf >/dev/null <<'EOF'
sonar   -   nofile   131072
sonar   -   nproc    8192
EOF
```

## Step 3 — Install & configure PostgreSQL (skip only for a throwaway H2 test)

```bash
# Amazon Linux 2023
sudo dnf install -y postgresql15-server postgresql15
sudo /usr/bin/postgresql-setup --initdb
sudo systemctl enable --now postgresql

# Create the database and user
sudo -u postgres psql <<'EOF'
CREATE USER sonar WITH ENCRYPTED PASSWORD 'StrongPasswordHere';
CREATE DATABASE sonarqube OWNER sonar;
GRANT ALL PRIVILEGES ON DATABASE sonarqube TO sonar;
EOF
```

> Then enable password auth for local connections in `pg_hba.conf` (set method to `md5`/`scram-sha-256`) and `systemctl restart postgresql` if needed.

## Step 4 — Download & extract SonarQube Community Build

```bash
cd /opt
# Use the CURRENT Community Build version — verify the latest at
# https://www.sonarsource.com/products/sonarqube/downloads/  (or the docs)
sudo wget https://binaries.sonarsource.com/Distribution/sonarqube/sonarqube-26.6.0.123539.zip
sudo dnf install -y unzip
sudo unzip sonarqube-26.6.0.123539.zip
sudo mv sonarqube-26.6.0.123539 sonarqube   # normalize the folder name
```

> The exact version string changes often. If the URL 404s, grab the latest zip link from the official download page and swap the version in. **Do not** use the old `CommercialDistribution/sonarqube-developer-8.9.x` URL — that's the paid edition and years stale.

## Step 5 — Create the `sonar` user and hand over ownership

SonarQube refuses to run as root. Create a dedicated, non-login system user:

```bash
sudo useradd -r -s /bin/false sonar
sudo chown -R sonar:sonar /opt/sonarqube
```

## Step 6 — Point SonarQube at PostgreSQL

Edit `/opt/sonarqube/conf/sonar.properties` and uncomment/set:

```properties
sonar.jdbc.username=sonar
sonar.jdbc.password=StrongPasswordHere
sonar.jdbc.url=jdbc:postgresql://localhost:5432/sonarqube

# Bind so it's reachable; keep 9000 unless you have a conflict
sonar.web.host=0.0.0.0
sonar.web.port=9000
```

## Step 7 — Start it (interactive test first)

```bash
sudo su - sonar -s /bin/bash
cd /opt/sonarqube/bin/linux-x86-64
./sonar.sh console        # runs in foreground; watch for "SonarQube is operational"
# Ctrl+C to stop once you've confirmed it starts, then set up the service below
```

## Step 8 — Run as a systemd service (production)

Create `/etc/systemd/system/sonarqube.service`:

```ini
[Unit]
Description=SonarQube service
After=syslog.target network.target postgresql.service

[Service]
Type=forking
ExecStart=/opt/sonarqube/bin/linux-x86-64/sonar.sh start
ExecStop=/opt/sonarqube/bin/linux-x86-64/sonar.sh stop
User=sonar
Group=sonar
Restart=always
LimitNOFILE=131072
LimitNPROC=8192

[Install]
WantedBy=multi-user.target
```

Enable and start:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now sonarqube
sudo systemctl status sonarqube
```

## Step 9 — Open the firewall / Security Group

In the **EC2 Security Group**, add an inbound rule: **TCP 9000** from your IP/CIDR (avoid `0.0.0.0/0` in anything real — put it behind an ALB + auth instead).

## Step 10 — First login & Server Base URL

1. Browse to `http://<Public-IP>:9000`.
2. Log in `admin` / `admin` → change the password immediately.
3. **Administration → Configuration → General Settings → General → Server Base URL** → set the public URL (e.g., `http://<Public-IP>:9000` or your domain). Skipping this breaks links in emails and PR comments (see Complete Guide → Module 6.4).

---

## 🔧 Manual-Install Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| `Process exited... can not run elasticsearch as root` | Started as root. | Run as the `sonar` user / via the systemd unit above. |
| `max virtual memory areas vm.max_map_count [65530] is too low` | Kernel limit not set. | Step 2 — set `vm.max_map_count=524288`. |
| `SonarQube requires Java 17+` / wrong Java | Java 11 or missing. | Install **Corretto 21** (Step 1); ensure it's the default `java`. |
| Web UI never comes up | DB unreachable / wrong creds. | Check `/opt/sonarqube/logs/web.log` and `es.log`; verify `sonar.jdbc.*`. |
| Starts then dies after a while | Out-of-memory (small instance). | Use ≥ 4 GB RAM; tune heaps (Complete Guide → Module 6.2). |

**Log locations:** `/opt/sonarqube/logs/` → `sonar.log`, `web.log`, `ce.log`, `es.log`. Always read `es.log` first for startup failures.

---

📖 Once the server is up, continue with **[02 – Practical Concepts Guide](./02-Practical-Concepts-Guide.md)** to run your first scan, then the **[03 – Complete Guide](./03-Complete-Guide.md)** for administration, quality gates, and CI/CD.
