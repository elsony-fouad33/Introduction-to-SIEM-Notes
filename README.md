# Introduction to SIEM

## 📌 Overview
SIEM (Security Information and Event Management) is used to collect, analyze, and monitor logs from different devices and systems in one centralized platform.

**Logs** are records of events and activities that take place on devices.

---

## 1. What Are Log Sources?

A **Log Source** is any device on a network that performs activities and records logs.

Examples:
- Windows Endpoints
- Linux Servers
- Data Servers
- Firewalls
- Routers

## 2. Types of Log Sources

There are two main types:

### Host-Centric Logs
Logs that record events taking place within the device itself.

**Examples:**
- User Authentication Attempts
- Registry Modifications

### Network-Centric Logs
Logs that record events related to communications between devices and the network.

**Examples:**
- Web Traffic
- Network File Sharing (FTP)
- Firewall Connection Logs

---

## 3. SIEM Core Features

1. **Centralized Log Collection**
   - Collecting all logs in one place.

2. **Parsing & Normalization**
   - Parsing: Breaking logs into fields.
   - Normalization: Converting logs into a consistent format.

3. **Real-Time Alerting**
   - Creating alerts when detection rules are triggered.

4. **Correlation**
   - Linking related events together.

5. **Dashboards & Reporting**
   - Displaying and analyzing data.

---

## 4. Log Ingestion

Log Ingestion is the process of sending logs from different sources to the SIEM platform.

### Windows Log Collection
- Tool: **Event Viewer**
- Displays events recorded by Windows.

### Linux Log Collection

Commands used to view logs:

```bash
sudo cat /var/log/cron
```

```bash
sudo cat /var/log/auth.log
```

To continuously monitor logs:

```bash
sudo tail -f /var/log/auth.log
```

---

## 5. Syslog

**Syslog** is a standard protocol used for sending and collecting logs from various devices to a centralized server.

For example, a FortiGate Firewall can send its logs to a SIEM using a Syslog server.

### Syslog Ports

| Protocol | Port |
|---|---:|
| Syslog UDP | 514 |
| Syslog TCP | 514 |
| Syslog TLS | 6514 |

---

## 6. Log Sources to SIEM Workflow

```text
Log Sources
(Windows, Firewall, Linux, Servers)
          |
          v
Log Ingestion
(Syslog, Agent/Forwarder,
Port Forwarding, Manual Upload)
          |
          v
SIEM Platform
(Collect, Parse, Normalize,
Correlate, Alert)
          |
          v
SOC Analyst
(Monitor, Investigate, Respond)
```

---

## 7. Detection Rules

A **Detection Rule** is a group of logical conditions that a SIEM monitors.

When a condition becomes true, the rule triggers an alert.

**Important:**

Not every detection rule means a confirmed attack. It detects suspicious activity that needs investigation.

---

## 📚 Key Notes

| Term | Description |
|---|---|
| Centralized | All logs in one place |
| Parsing | Breaking logs into fields |
| Normalization | Converting logs into a consistent format |
| Log Ingestion | Sending logs to SIEM |
| Correlation | Linking related events |
| Detection Rule | A group of logical conditions monitored by SIEM |
| Syslog | Protocol for sending and collecting logs |

---

**Source:** Personal notes – Introduction to SIEM.
