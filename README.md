# NMAP
## 🛡️ Network Reconnaissance and Defense with Nmap: A Deep Dive

This write-up explores the **Network Mapper (Nmap)**, a powerful, open-source tool for network discovery and security auditing. It details various scanning techniques, performance optimizations, and critical defense strategies to secure a network against external reconnaissance.

-----

### **1. Scanning Fundamentals and Host Enumeration**

Nmap is essential for understanding what devices are on your network and what services they offer.

#### **Targeted Port and Host Scanning**

We can target specific hosts and ports for a more focused scan. The `-sS` flag performs a **TCP SYN scan** (stealthy), which is often faster than a full TCP connect scan.

  * **Command Example:**
    ```bash
    nmap -sS -p23,80 192.168.0.0/30 
    ```
    This command scans a small subnet for hosts with **TCP ports 23 (Telnet)** and **80 (HTTP)** open.

#### **Visualizing the Network Topology**

Tools integrated with or building upon Nmap, such as **Zenmap**, can visualize the results in a **Topology tab**. This visualization shows the discovered hosts and how they are connected, often with clickable nodes for deeper host enumeration.

  * **Screenshot Note:** A screenshot would typically show the graphical representation of the scanned hosts and their connections .

#### **Practice and Preparation**

For safe practice, `scanme.nmap.org` is a dedicated host provided by the Nmap project to allow users to test scanning techniques without causing harm or legal issues.

-----

### **2. Host Discovery Techniques**

Before scanning ports, you must first confirm which hosts are actually online.

#### **Listing Hosts (`-sL`)**

The **List Scan** simply lists the targets without sending any packets to them, making it extremely fast but offering no validation that the host is online or accessible. It's useful for checking the scope of your own network range.

  * **Command Example:**
    ```bash
    nmap -sL scanme.nmap.org/27 
    ```
    (Lists all IP addresses in the specified /27 subnet).

#### **Ping Scan (`-sn`)**

The **Ping Scan** (No Port Scan) uses ARP requests, ICMP echo requests, or TCP/UDP probes to determine if a host is alive. This is the simplest way to get a response from a host to verify it is online.

  * **Basic Ping Scan:**
    ```bash
    nmap -sn scanme.nmap.org/27
    ```
  * **Specifying a DNS Server:**
    ```bash
    nmap -sn ip/cidr --dns-servers ip 
    ```
    (Used to specify an alternative DNS server for resolving names).

#### **Advanced Discovery Options**

  * **Exclude Hosts (`--exclude`):** To remove specific hosts from a scan range.
    ```bash
    nmap -sn --exclude 45.33.32.128 scanme.nmap.org/27
    ```
  * **Scan from File (`-iL`):** To scan a list of targets specified in a text file.
    ```bash
    nmap -sn -iL C:\Users\Joshua\Documents\Approvedip.txt
    ```
  * **Generate Random IPs (`-iR`):** Used to generate a random list of IP addresses for scanning, often for approved testing lists.

-----

### **3. Internal Security Scanning and Port Selection**

#### **Scanning Scope and Range**

  * **Fast Scan (`-F`):** Scans a smaller, pre-defined set of the most popular ports (usually around 100).
  * **Top Ports (`--top-ports 1000`):** Scans the **1000 most common open ports**, which is a balance between speed and coverage.
  * **Specific Port Ranges:**
    ```bash
    nmap -p 20 192.168.1.1-20
    nmap -p1-1023 nmap.scanme.org
    ```
    (Scans a specific port or range of ports).
  * **Scanning Beyond Default:**
    ```bash
    nmap -p1-1023,[1024-] nmap.scanme.org 
    ```
    (Scans the initial range and then continues from port 1024 up to the maximum port 65535, scanning more ports than the default).

-----

### **4. Performance and Timing Optimization**

Timing is crucial for both stealth and efficiency. Nmap offers granular control over scan speed.

| Control | Description |
| :--- | :--- |
| **`--min-hostgroup` / `--max-hostgroup`** | Controls how many hosts are scanned concurrently. |
| **`--min-parallelism` / `--max-parallelism`** | Controls how many probes (packets) Nmap launches in parallel. |
| **`--min-/--max-/--initial-rtt-timeout`** | Controls the time Nmap waits for a probe response. |
| **`--max-retries`** | Sets the maximum number of times to re-send a probe (can increase scan time, but improves accuracy). |
| **`--host-timeout`** | Sets a time limit for how long to spend scanning a single host. |
| **`--scan-delay` / `--max-scan-delay`** | Sets the time delay between sending each probe (increases stealth but greatly increases scan time). |
| **`--min-rate` / `--max-rate`** | Controls the number of packets sent per second. |

#### **Timing Templates**

Nmap provides pre-set timing templates (`-T0` through `-T5`) that group these parameters for convenience:

  * **`-T0` (Paranoid) & `-T1` (Sneaky):** Very high timeout, slow and stealthy.

  * **`-T2` (Polite) & `-T3` (Normal):** Moderate settings, balances speed and reliability. `-T3` is the default.

  * **`-T4` (Aggressive):** **Fastest** template that still attempts good accuracy; completes quickly but may miss some ports on unstable hosts.

  * **`-T5` (Insane):** Highest speed, but more prone to missing results due to high speed.

  * **Combined Example:**

    ```bash
    nmap --min-hostgroup 5 --min-rate 200 --max-retries 5 nmap.scanme.org
    ```

    (Scans in groups of 5 hosts, sends at least 200 packets/sec, and uses a maximum of 5 retries).

-----

### **5. Service and Application Version Detection**

Identifying the version of a service is vital for vulnerability assessment.

  * **Version Detection (`-sV`):** Activates service/version detection.

  * **Intensity (`--version-intensity`):** Controls how aggressively Nmap tries to determine the version. `-sV` defaults to intensity 7.

  * **Full Intensity (`--version-all`):** Tries every available probe (maximum intensity 9).

  * **Comprehensive Version Scan Example:**

    ```bash
    nmap -p1-65535 -sV --version-all -T4 nmap.scanme.org
    ```

    (Scans all 65535 ports, attempts maximum version detection, and uses the aggressive timing template).

-----

### **6. Defense Strategies**

Effective network defense requires anticipating and blocking the kind of reconnaissance Nmap performs.

| Defense Area | Strategy |
| :--- | :--- |
| **Tool Limitation** | **Limit the use of tools like Nmap** to only approved, legitimate internal security teams to detect additional devices and unauthorized scans. |
| **Access Control** | Ensure **external users only access the external-facing web servers** (e.g., via DMZ). |
| **Port Security** | **Close unnecessary ports** globally. Specifically, **close port 80 internally** if clear-text HTTP is not required, preferring HTTPS (port 443). |
| **Vulnerability Management** | **Patch or mitigate vulnerabilities** immediately upon discovery. |
| **Blocking Scans** | **Block external scans with Nmap** by configuring firewalls to filter or drop probes on common ports Nmap uses for host discovery and stealth scans. |
| **Detection and Prevention** | **Implement Intrusion Detection Systems (IDS)** and **Intrusion Prevention Systems (IPS)** to detect and block traffic patterns indicative of external Nmap scans. |

-----

### **7. Optimal Scanning Strategies**

To maximize efficiency and coverage:

1.  **Combine Scans:** Run a **quick scan of popular ports** followed by a **depth scan** (all ports or top 1000) to ensure thorough vulnerability detection.
2.  **Parallelization:** **Divide a large scan target into multiple large groups** (e.g., by subnet) and scan each group in parallel using separate Nmap instances to save significant time.
3.  **Optimal Scan Location:** **Select the optimal area to scan from.** For internal networks, this means connecting to a **switch or internal access point** to ensure the least number of intervening firewall rules or network latency issues.

That's an excellent next step! Formatting for GitHub Pages usually means a clean, professional look that incorporates more visual cues like emojis and clear tables.

Here is the revised content, optimized for a single copy-and-paste into a GitHub Pages Markdown file (`.md`), using an engaging and highly organized structure.

---

# 🛡️ Nmap Security Audit Guide: Discovery and Defense

This repository section outlines core Nmap commands and security principles for conducting host detection, service discovery, and firewall analysis.

---

## 🔍 Phase 1: OS and Service Detection

Identifying the operating system (OS) and application versions is the first critical step in a security audit. It allows you to pinpoint specific vulnerabilities.

### Nmap Commands for Comprehensive Detection

| Command | Option | Purpose | Notes |
| :--- | :--- | :--- | :--- |
| `nmap -A [target]` | **Aggressive Scan** | Enables **OS Detection** (`-O`), **Version Detection** (`-sV`), **Script Scanning** (`-sC`), and **Traceroute**. | **Highly Recommended** for maximum intelligence gathering. |
| `nmap -O [target]` | OS Detection | Attempts to guess the target's OS using TCP/IP fingerprinting. | Requires root/administrator privileges. |
| `nmap -sV [target]` | Service/Version Detection | Probes open ports to identify the exact **application name and version** (e.g., Apache 2.4.41). | Essential for checking specific software vulnerabilities. |
| `nmap -sV --version-all [target]` | High-Intensity Scan | Increases the detection intensity to maximize version accuracy. | Slower, but more thorough. |

### 🛠️ Remediation for Vulnerable Services

* **Switch to Secure Services:** **Replace** older, less secure protocols (like Telnet or FTP) with **SSH** or **SFTP/FTPS**.
* **Patch and Update:** Immediately apply all **security patches and updates** to detected software versions. **Always test and gain approval** before implementing changes in production.

---

## 🧱 Phase 2: Detecting and Scanning Firewalls (Filtering)

Understanding how a firewall filters traffic is vital. You want to distinguish between ports with no service running (`closed`) and ports that are actively being blocked (`filtered`).

### Nmap Techniques for Firewall Mapping

| Command/Technique | Scan Type | State Identification | Goal |
| :--- | :--- | :--- | :--- |
| `nmap -sS -p80,443 [target]` | **TCP SYN Scan** | `filtered` | If no response or an ICMP error is received, the port is being dropped by a filter. |
| `nmap -sA [target]` | **TCP ACK Scan** | `unfiltered` vs. `filtered` | Excellent for mapping firewall rules. A **stateful firewall** will often drop the out-of-sync ACK, showing the port as `filtered`. |
| `nmap -p- -T4 [target]` | **Full Port Scan** | Scans all 65,535 TCP ports (`-p-`). | Ensures no high-numbered, non-standard ports are missed. |
| `nmap -f [target]` | **Fragment Scan** | Breaks packets into small fragments. | Attempts to bypass simple packet filters and Intrusion Detection Systems (IDS). |
| `nmap -D RND:5 [target]` | **Decoy Scan** | Sends probes from random, spoofed IP addresses. | Evasion technique to clutter logs and hide the true scanner IP. |

### 🚨 Remediation for Firewall Configuration

* **Explicit Deny:** Enforce an **"Implicit Deny"** rule as the default policy. Only explicitly allowed traffic should pass.
* **Segment Networks:** Implement a **Demilitarized Zone (DMZ)** for all public-facing assets (like web servers) to isolate them from the internal network.
* **Defense-in-Depth:** Deploy additional security layers, such as an **Intrusion Prevention System (IPS)**, positioned behind the main firewall.
* **Limit External Access:** Strictly restrict access to non-public services (e.g., RDP, SMB, management interfaces).

---

## 📝 Conclusion & Future Steps

Mastering these Nmap functions allows you to identify vulnerabilities with precision. The key is to:

* **Structure** your commands to find vulnerable versions.
* **Know** the remediation options for every issue found.
* **Think Like an Adversary** to anticipate how your network will be probed.


