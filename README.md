# **Zabbix & MySQL Stability Hardening Guide** 
### *Resolving Unattended-Upgrades and Agent Port Conflicts*


## 🏷️ **Badges**
![Ubuntu 22.04](https://img.shields.io/badge/OS-Ubuntu_22.04-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![MySQL](https://img.shields.io/badge/Database-MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Zabbix](https://img.shields.io/badge/Monitoring-Zabbix-D40000?style=for-the-badge&logo=zabbix&logoColor=white)
![systemd](https://img.shields.io/badge/Init-systemd-black?style=for-the-badge&logo=linux&logoColor=white)
![Reliability Engineering](https://img.shields.io/badge/Category-Reliability_Engineering-008080?style=for-the-badge)


# 📘 **Table of Contents**

* [Overview](#overview)
* [Symptoms](#symptoms)
* [Root Cause](#root-cause)
* [Architecture Overview](#architecture-overview)
* [System Diagram](#system-diagram)
* [Hardening Steps](#hardening-steps)
* [Monitoring](#monitoring)
* [Conclusion](#conclusion)

---

# 🧭 **Overview**

Single-node Zabbix architectures (where Zabbix Server, MySQL, and Zabbix Agent share the same host) are susceptible to cascading failures caused by background OS updates.

This guide provides a **service hardening strategy** to untangle zombie monitoring processes, eliminate legacy port conflicts, and ensure your monitoring stack is self-healing and resilient to automated system patching.

This is ideal for:

* Systems Administrators
* Site Reliability Engineers
* DevOps portfolios
* Monolithic monitoring deployments

---

# 🚨 **Symptoms**

Common signs of this specific failure loop:

* Zabbix web dashboard goes completely dark (database connection error).
* `systemctl status mysql` shows it is inactive with a clean exit: `status=0/SUCCESS`.
* `systemctl status zabbix-server` shows it hanging in a `deactivating (stop-sigterm)` state.
* `systemctl status zabbix-agent2` shows an infinite `activating (auto-restart)` loop.
* Log logs show `cannot initialize PID file: Is this process already running?`

---

# 🧠 **Root Cause**

After removing service-specific filters and analyzing raw `journalctl` system history:

* The OS initiated an automated security patch via `apt.systemd.daily` (`unattended-upgrades`).
* The upgrade script attempted to restart Apache, Zabbix Server, and MySQL to apply new dynamically linked libraries.
* The server had both legacy `zabbix-agent` and modern `zabbix-agent2` installed simultaneously. Both attempted to bind to port `10050` during the restart cycle.
* This port collision caused `zabbix-agent2` to crash, which in turn caused the automated upgrade script to hang indefinitely.
* MySQL and Zabbix Server were successfully stopped, but the hung script never issued the `start` commands.

**Conclusion:** Your database did not crash or OOM. The **OS upgrade process** tripped over a local port conflict, gracefully shutting down your database and abandoning it in an offline state.

---

# 🏗️ **Architecture Overview**

This hardening strategy introduces:

* **Zombie Process Purge** → Clears dead locks to allow a cold start.
* **Unified Agent Layer** → Removes legacy agent conflicts on port 10050.
* **Patch Management Control** → Prevents OS scripts from guessing when to restart databases.
* **Systemd Auto-Recovery** → Forces critical services back online if interrupted.

Together, these components create a **self-healing monitoring node** that survives background OS patching and temporary service drops.

---

# 🖼️ **System Diagram**

```text
                         ┌──────────────────────────────┐
                         │      Ubuntu 22.04 Host       │
                         │   (Background OS Patching)   │
                         └───────────────┬──────────────┘
                                         │
                                         ▼
                         ┌────────────────────────┐
                         │ unattended-upgrades    │
                         │ (Attempts full restart)│
                         └──────────────┬─────────┘
                                        │
           ┌────────────────────────────┼────────────────────────────┐
           ▼                            ▼                            ▼
    ┌──────────────┐             ┌────────────────┐           ┌──────────────────┐
    │ MySQL Server │             │ Zabbix Server  │           │ Zabbix Agents    │
    │ (Graceful    │             │ (Hung state)   │           │ (Port 10050 Lock)│
    │  Shutdown)   │             │                │           │                  │
    └──────────────┘             └────────────────┘           └──────────────────┘
           │                            │                            │
           └──────────────┬─────────────┴──────────────┬─────────────┘
                          ▼                            ▼
                 ┌────────────────┐          ┌──────────────────────┐
                 │ Systemd Auto-  │          │ Unified Agent Layer  │
                 │ Recovery Rules │          │ (zabbix-agent2 only) │
                 └────────────────┘          └──────────────────────┘
                          │                            │
                          ▼                            ▼
                 ┌──────────────────────────────────────────┐
                 │          Self-Healing Zabbix Stack       │
                 │   (Resilient to Patching & Port Clashes) │
                 └──────────────────────────────────────────┘

```

---

# 🔧 **Hardening Steps**

## **1. Purge Zombie Processes & Clear Locks**

Forcefully terminate hung services and delete stale PID files before attempting a cold start.

```bash
sudo killall -9 zabbix_server
sudo killall -9 zabbix_agent2
sudo rm -f /run/zabbix/zabbix_agent2.pid
sudo rm -f /var/run/zabbix/zabbix_agent2.pid

```

---

## **2. Standardize the Agent Layer**

Stop, disable, and completely remove the legacy agent to prevent future port 10050 collisions.

```bash
sudo systemctl stop zabbix-agent
sudo systemctl disable zabbix-agent
sudo apt-get remove zabbix-agent
sudo apt-get autoremove

# Enable and start the modern agent
sudo systemctl enable zabbix-agent2
sudo systemctl restart zabbix-agent2

```

---

## **3. Blacklist Core Services from Auto-Updates**

Force Ubuntu to skip stateful monitoring/database services during unattended background upgrades.

```bash
sudo nano /etc/apt/apt.conf.d/50unattended-upgrades

```

Add the following to the `Unattended-Upgrade::Package-Blacklist` block:

```text
Unattended-Upgrade::Package-Blacklist {
    "mysql-server";
    "mysql-client";
    "mysql-common";
    "zabbix-server-mysql";
};

```

---

## **4. Configure Systemd Auto-Recovery**

Ensure MySQL and Zabbix Server aggressively attempt to restart themselves if terminated unexpectedly.

**For MySQL:**

```bash
sudo systemctl edit mysql

```

Add:

```ini
[Service]
Restart=always
RestartSec=5

```

**For Zabbix Server:**

```bash
sudo systemctl edit zabbix-server

```

Add:

```ini
[Service]
Restart=always
RestartSec=10

```

Apply the new rules and start the stack:

```bash
sudo systemctl daemon-reload
sudo systemctl start mysql
sudo systemctl start zabbix-server

```

---

# 📊 **Monitoring**

### Check unified stack health:

```bash
sudo systemctl status mysql zabbix-server zabbix-agent2 | grep Active

```

*(All three services should report `Active: active (running)`)*

### Audit unfiltered system logs for hidden failures:

Don't use `grep mysql`. Look at the whole timeline:

```bash
sudo journalctl --since "1 hour ago"

```

### Verify Agent 2 metrics:

Ensure Zabbix Server is receiving local hardware telemetry:

```bash
zabbix_get -s 127.0.0.1 -p 10050 -k "system.cpu.load[all,avg1]"

```

---

# 🏁 **Conclusion**

This guide transforms a brittle monolithic monitoring node into a **self-healing, production-ready stack** that withstands automated OS upgrades and service interruptions without manual sysadmin intervention.

It demonstrates:

* Comprehensive root cause analysis (RCA)
* Log investigation without tunnel-vision
* Service lock and PID management
* Systemd daemon hardening
* Portfolio-grade technical documentation
