Zeek Network Security Monitor — Threat Detection Lab

[![Zeek](https://img.shields.io/badge/Zeek-9.0.0--dev.453-0E7C7B?style=flat-square&logo=zeek&logoColor=white)](https://zeek.org)
[![Platform](https://img.shields.io/badge/Platform-Kali%20Linux-557C94?style=flat-square&logo=kali-linux&logoColor=white)](https://kali.org)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Completed-22C55E?style=flat-square)]()
[![MITRE](https://img.shields.io/badge/MITRE%20ATT%26CK-T1071.001%20%7C%20T1046-red?style=flat-square)](https://attack.mitre.org/)

> **End-to-end deployment of Zeek NSM from source compilation through to live malicious IP detection using the Intel Framework — demonstrated across an isolated two-VM VirtualBox environment.**

---

##  Table of Contents

- [Overview](#-overview)
- [Lab Architecture](#-lab-architecture)
- [Tools & Technologies](#-tools--technologies)
- [Lab Walkthrough](#-lab-walkthrough)
  - [Phase 1 — Dependency Installation](#phase-1--dependency-installation)
  - [Phase 2 — Clone & Build](#phase-2--clone--build)
  - [Phase 3 — Live HTTP Capture](#phase-3--live-http-capture)
  - [Phase 4 — Intel Framework Detection](#phase-4--intel-framework-detection)
- [Key Findings](#-key-findings)
- [MITRE ATT&CK Mapping](#-mitre-attck-mapping)
- [Log Analysis](#-log-analysis)
- [Challenges & Resolutions](#-challenges--resolutions)
- [Skills Demonstrated](#-skills-demonstrated)
- [Author](#-author)

---

##  Overview

This lab demonstrates the deployment of **Zeek (formerly Bro)** — the industry-standard open-source Network Security Monitor — from source compilation on Kali Linux through to real-time threat detection using the **Intel Framework**.

The project covers:
- Full source compilation of Zeek 9.0.0 with all submodules
- Live packet capture on a production-style network interface
- Structured log generation and analysis (http.log, conn.log, dns.log, ssl.log, and 10 others)
- Deployment of the Zeek Intel Framework to detect a simulated malicious IP
- Cross-VM threat simulation using VirtualBox Bridged networking

This lab directly supports competencies required for **NHS Band 7 Cyber Security Analyst** roles and maps to real-world SOC workflows involving network intrusion detection, log pipeline management, and IOC-based threat hunting.

---

## Why This Matters

This lab simulates a real-world SOC detection workflow end-to-end: standing up an open-source NSM tool from source, generating and parsing 14 structured log types, and operationalising threat intel to catch malicious activity in near real time. It demonstrates the same core skill a Tier 1/2 SOC analyst uses daily — turning raw network traffic into an actionable, ATT&CK-mapped alert — and directly reflects the detection engineering competencies required for NHS Band 7 and equivalent SOC Analyst roles.

---

## Lab Architecture

```
┌─────────────────────────────────────────────────┐
│              Windows 11 Host Machine             │
│                VirtualBox 7.x                    │
│                                                  │
│  ┌─────────────────┐      ┌──────────────────┐  │
│  │  Kali Linux VM  │      │  Ubuntu 24.04 VM │  │
│  │                 │      │                  │  │
│  │  Zeek 9.0.0     │◄─────│  Simulated       │  │
│  │  Apache2        │ HTTP │  Threat Actor    │  │
│  │  192.168.0.57   │      │  192.168.0.139   │  │
│  │  (NSM Sensor)   │      │  (Malicious IP)  │  │
│  └─────────────────┘      └──────────────────┘  │
│                                                  │
│  Network: Bridged Adapter │ Subnet: 192.168.0/24 │
└─────────────────────────────────────────────────┘
```

| Component | Detail |
|-----------|--------|
| **Kali Linux** | NSM Sensor — Zeek 9.0.0-dev.453, Apache2, eth0 @ 192.168.0.57 |
| **Ubuntu 24.04** | Simulated Threat Actor — curl HTTP client @ 192.168.0.139 |
| **Networking** | VirtualBox Bridged Adapter, 192.168.0.0/24 subnet |
| **Host OS** | Windows 11 |

---

## Tools & Technologies

| Tool | Version | Purpose |
|------|---------|---------|
| **Zeek NSM** | 9.0.0-dev.453 | Network Security Monitor |
| **Kali Linux** | Rolling (6.18.12+kali-amd64) | NSM sensor platform |
| **Ubuntu** | 24.04 LTS | Threat simulation VM |
| **Apache2** | 2.4.x | HTTP target server |
| **libpcap** | 1.10.6 | Packet capture library |
| **VirtualBox** | 7.x + Extension Pack | Virtualisation |
| **GCC / CMake** | Latest Kali rolling | C++ build toolchain |

---

## Lab Walkthrough

### Phase 1 — Dependency Installation

Install all required build and runtime dependencies on Kali Linux:

```bash
sudo apt update && sudo apt install -y \
  cmake make gcc g++ flex bison \
  libpcap-dev libssl-dev zlib1g-dev \
  python3 python3-dev swig \
  libcaf-dev libmaxminddb-dev libgeoip-dev \
  libcurl4-openssl-dev libjsoncpp-dev \
  libjemalloc-dev libzstd-dev \
  libnode-dev nodejs \
  libczmq-dev libzmq3-dev git
```

**Key dependencies:**
- `libpcap-dev` — low-level packet capture for live traffic monitoring
- `libssl-dev` — SSL/TLS support for encrypted traffic analysis
- `libcaf-dev` — C++ Actor Framework for Zeek's Broker communication layer
- `libmaxminddb-dev` — GeoIP database for geographic IP enrichment
- `flex / bison` — lexer/parser generators for Zeek's scripting language

---

### Phase 2 — Clone & Build

**Clone Zeek with all submodules:**

```bash
git clone --recursive https://github.com/zeek/zeek.git
cd zeek
```

**Configure the build:**

```bash
./configure
# Output: Configuring done (42.8s) | Build files written to: /home/leonard/zeek/build
```

Build options enabled: `Broker: ON` | `ZeroMQ: ON` | `SQLite: ON` | `Kerberos: ON`

**Compile and install:**

```bash
make -j$(nproc)        # Utilises all CPU cores — ~20-60 min
sudo make install      # Installs to /usr/local/zeek/
```

**Add to PATH and verify:**

```bash
echo 'export PATH=/usr/local/zeek/bin:$PATH' >> ~/.zshrc
source ~/.zshrc
zeek --version
# zeek version 9.0.0-dev.453
```

>  **Tip:** Take a VirtualBox snapshot immediately after install to avoid recompiling.

---

### Phase 3 — Live HTTP Capture

**Create log directory and start Zeek:**

```bash
mkdir -p ~/zeek-logs
cd ~/zeek-logs
sudo /usr/local/zeek/bin/zeek -i eth0 local
# listening on eth0
```

**Generate HTTP traffic** (from another terminal or VM):

```bash
curl http://192.168.0.57
```

**Stop capture and examine logs:**

```bash
# Ctrl+C to stop Zeek
ls ~/zeek-logs/
cat http.log
```

**Capture statistics:**

| Metric | Value |
|--------|-------|
| Packets captured | 26,855 |
| Packet loss | 0.56% |
| Log files generated | 14 |
| HTTP 200 responses | 3 |
| Packets dropped | 0% |

**Log files generated:**

```
capture_loss.log  conn.log      dns.log    files.log
http.log          notice.log    ntp.log    ocsp.log
packet_filter.log reporter.log  ssl.log    stats.log
telemetry.log     weird.log     x509.log
```

---

### Phase 4 — Intel Framework Detection

The **Zeek Intel Framework** loads threat intelligence indicators (IPs, domains, hashes) and automatically generates alerts when those indicators appear in live traffic.

**Step 1 — Create the intel file** (`malicious-ip.intel`):

```bash
# Fields MUST be tab-separated — spaces cause parsing failures
printf '#fields\tindicator\tindicator_type\tmeta.source\n192.168.0.139\tIntel::ADDR\tLocalTest\n' > malicious-ip.intel

cat malicious-ip.intel
# #fields    indicator        indicator_type    meta.source
# 192.168.0.139    Intel::ADDR    LocalTest
```

**Step 2 — Create the Zeek script** (`load_intel.zeek`):

```zeek
@load policy/frameworks/intel/seen

redef Intel::read_files += {
    "/home/leonard/zeek-logs/malicious-ip.intel"
};

event zeek_init()
{
    print "Intel file loaded for malicious IP detection.";
}
```

**Script breakdown:**
- `@load policy/frameworks/intel/seen` — activates indicator matching on all connection events
- `redef Intel::read_files` — registers the intel file path at Zeek startup
- Absolute path used because `getenv("PWD")` doesn't resolve in `sudo` execution context

**Step 3 — Run Zeek with Intel script:**

```bash
sudo /usr/local/zeek/bin/zeek -C -i eth0 local ./load_intel.zeek
# listening on eth0
# Intel file loaded for malicious IP detection.
```

> The `-C` flag bypasses checksum validation — essential in VirtualBox environments where NIC offloading produces invalid checksums.

**Step 4 — Simulate malicious traffic** (from Ubuntu VM at 192.168.0.139):

```bash
curl http://192.168.0.57   # Repeat 3x
```

**Step 5 — Check detection log:**

```bash
cat intel.log
```

---

##  Key Findings

```
intel.log — Confirmed Detections
─────────────────────────────────────────────────────────
seen.indicator      192.168.0.139          ← Malicious IP matched
seen.indicator_type Intel::ADDR            ← IP address type
seen.where          Conn::IN_ORIG          ← IP was connection initiator
seen.node           zeek                   ← Detection by local Zeek instance
matched             Intel::ADDR            ← Indicator type that fired
sources             LocalTest              ← Intel source label
─────────────────────────────────────────────────────────
Total detections:   3 connections flagged
```

**`Conn::IN_ORIG`** is the critical field — it confirms the malicious IP was the **originator** (attacker) rather than the responder, directly mapping to attacker-initiated connection patterns.

---

##  MITRE ATT&CK Mapping

| Technique ID | Name | Tactic | Detection Method |
|-------------|------|--------|-----------------|
| [T1071.001](https://attack.mitre.org/techniques/T1071/001/) | Application Layer Protocol: Web | Command & Control | HTTP traffic in http.log from 192.168.0.139 |
| [T1046](https://attack.mitre.org/techniques/T1046/) | Network Service Discovery | Discovery | Multiple connections in conn.log |
| [T1595.001](https://attack.mitre.org/techniques/T1595/001/) | Active Scanning: IP Blocks | Reconnaissance | Repeated originating connections flagged in intel.log |
| [TA0011](https://attack.mitre.org/tactics/TA0011/) | Command and Control | Tactic | Intel Framework C2 IP blocklist enforcement |

---

## Log Analysis

### http.log — Key Fields

| Field | Description | Observed Value |
|-------|-------------|----------------|
| `id.orig_h` | Source IP (client) | 192.168.0.139 |
| `id.resp_h` | Destination IP | 192.168.0.57 |
| `id.resp_p` | Destination port | 80 |
| `method` | HTTP method | GET |
| `uri` | Requested URI | / |
| `version` | HTTP version | 1.1 |
| `status_code` | Response code | 200 |

### intel.log — Key Fields

| Field | Description |
|-------|-------------|
| `seen.indicator` | The IOC value matched in traffic |
| `seen.indicator_type` | Intel type constant (`Intel::ADDR`) |
| `seen.where` | Where matched (`Conn::IN_ORIG` = attacker initiated) |
| `matched` | Confirmed indicator type that triggered alert |
| `sources` | Intelligence source label (`LocalTest`) |

### Supported Intel Indicator Types

```
Intel::ADDR       IPv4/IPv6 addresses      ← Used in this lab
Intel::SUBNET     CIDR subnets
Intel::URL        URLs
Intel::SOFTWARE   Software signatures
Intel::EMAIL      Email addresses
Intel::DOMAIN     Domain names
Intel::FILE_HASH  MD5/SHA1/SHA256 hashes
```

---

## Challenges & Resolutions

| Challenge | Root Cause | Resolution |
|-----------|-----------|------------|
| Ubuntu on wrong subnet (10.0.2.x) | VirtualBox defaulted to NAT adapter | Changed to Bridged Adapter in VM Network settings |
| Kali VM instability | Running both VMs exhausted host resources | Sequential VM usage — Kali only during setup |
| apt mirror failures | Mirror network errors for specific packages | `sudo apt clean && apt update --fix-missing` |
| Intel file `cannot open` error | `getenv("PWD")` empty in sudo context | Replaced with hardcoded absolute path |
| Packets discarded by checksum | VirtualBox NIC offloading produces partial checksums | Added `-C` flag to Zeek command |
| `intel::read_files` parse error | Case sensitivity — Zeek identifiers are case-sensitive | Corrected to `Intel::read_files` (capital I) |

---

## Skills Demonstrated

| Competency | Evidence |
|-----------|---------|
| **Source-level tool deployment** | Zeek compiled from C++ source with all submodules |
| **Network packet analysis** | 26,855 packets captured and structured logs generated |
| **Threat intelligence integration** | IOC operationalised via Intel Framework at packet level |
| **Log pipeline management** | 14 structured TSV logs ready for SIEM ingestion |
| **Incident evidence collection** | Forensic-quality http.log, conn.log, intel.log |
| **MITRE ATT&CK mapping** | Detections mapped to T1071.001, T1046, T1595.001 |
| **SOC troubleshooting** | Systematic diagnosis of VM, network, and tool issues |
| **Multi-VM network lab design** | Isolated 2-VM environment with Bridged networking |

---

##  Production Extension (Next Steps)

```
Zeek → Filebeat → Elasticsearch → Kibana
         ↓
    MISP/OpenCTI (automated IOC feeds)
         ↓
    SOAR (Microsoft Sentinel / Splunk SOAR)
         ↓
    Automated Response Playbooks
```

- **Zeek → Filebeat → Elasticsearch** — centralised log ingestion and long-term retention
- **MISP / OpenCTI integration** — automated IOC feed updates to Intel Framework
- **Zeek cluster deployment** — Manager + Worker architecture for high-throughput segments
- **SOAR integration** — automated response playbooks triggered from `intel.log` alerts

---

## Reproduce This Lab

To reproduce: follow Phases 1–4 above in a two-VM VirtualBox lab (Kali Linux sensor + any second VM as traffic source).

---

##  Author

**Leonard Abanobi**
Cyber Security Consultant & SOC Analyst | Amdari

[![LinkedIn](https://img.shields.io/badge/LinkedIn-leonard--abanobi-0077B5?style=flat-square&logo=linkedin)](https://linkedin.com/in/leonard-abanobi)
[![GitHub](https://img.shields.io/badge/GitHub-Leomez17-181717?style=flat-square&logo=github)](https://github.com/Leomez17)
[![Portfolio](https://img.shields.io/badge/Portfolio-leomez17.github.io-0E7C7B?style=flat-square&logo=github-pages)](https://leomez17.github.io/Cybersecurity-Portfolio/)

**Certifications:** CompTIA Security+ | MSc Management (University of South Wales, 2024)

---

*Part of the [Cybersecurity Portfolio](https://leomez17.github.io/Cybersecurity-Portfolio/) — hands-on labs in network security monitoring, threat hunting, and SOC operations.*
