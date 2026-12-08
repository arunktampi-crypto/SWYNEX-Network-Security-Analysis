# SWYNEX Cybersecurity Internship – Task 2: Network Security Analysis

## 1. Executive Summary
This report documents a defensive network traffic analysis conducted in a controlled Kali Linux lab environment using **Wireshark**. Live network traffic was captured on the `eth0` interface to identify active protocols, evaluate unencrypted communications, and recommend practical security controls to reduce network-level risks.

---

## 2. Lab Environment & Scope
* **Operating System:** Kali Linux (Oracle VirtualBox)
* **Capture Interface:** `eth0`
* **Analysis Tool:** Wireshark
* **Traffic Generation Commands:**
  * `ping -c 4 google.com` (ICMP & DNS traffic)
  * `curl http://example.com` (Unencrypted HTTP & TCP traffic)
* **Total Packets Captured:** 54 packets (5,377 bytes) | **Dropped Packets:** 0 (0.0%)

---

## 3. Methodology
1. **Packet Capture:** Started a live capture on `eth0` using Wireshark with elevated privileges (`sudo wireshark`).
2. **Controlled Traffic Generation:** Generated baseline DNS, ICMP, TCP, and HTTP traffic from the terminal.
3. **Protocol Inspection:** Reviewed the overall traffic distribution via **Statistics → Protocol Hierarchy**.
4. **Targeted Filtering:** Applied Wireshark display filters (`http`, `dns`, `icmp`, `arp`) to isolate protocols and inspect packet headers and payloads.
5. **Defensive Assessment:** Evaluated cleartext exposure and reconnaissance risks, then mapped each finding to standard defensive mitigations.

---

## 4. Protocol Hierarchy Breakdown

| Protocol | Packets | Share (%) | Bytes | Role in Capture |
| :--- | :---: | :---: | :---: | :--- |
| **IPv4** | 43 | 79.6% | 860 | Primary network-layer routing |
| **TCP** | 21 | 38.9% | 624 | Reliable transport for web requests |
| **UDP (DNS)** | 14 | 25.9% | 762 | Domain name resolution (port 53) |
| **ICMP** | 8 | 14.8% | 512 | Connectivity testing (`ping` echo requests/replies) |
| **ARP** | 6 | 11.1% | 168 | Local IP-to-MAC address mapping |
| **IPv6 (ICMPv6)** | 5 | 9.3% | 248 | Local IPv6 neighbor discovery |
| **HTTP** | 2 | 3.7% | 422 | Unencrypted web request and response (`example.com`) |

---

## 5. Wireshark Display Filters Used

| Display Filter | Purpose |
| :--- | :--- |
| `http` | Isolate unencrypted web requests (`GET / HTTP/1.1`) and server responses |
| `dns` | Inspect domain name queries and resolved IP addresses |
| `icmp` | Verify echo request and reply sequences from `ping` |
| `arp` | Monitor local broadcast requests and MAC address resolution |

---

## 6. Security Findings & Defensive Recommendations

### Finding 1: Unencrypted HTTP Traffic (Cleartext Data Exposure)
* **Severity:** High (in production environments)
* **Observation:** Accessing `http://example.com` transmitted the HTTP request and HTML response in plaintext over TCP port 80.
* **Security Risk:** Any attacker positioned on the same network segment can capture and read sensitive data (credentials, cookies, session tokens) using packet sniffing or Man-in-the-Middle (MitM) techniques.
* **Defensive Recommendation:**
  * Enforce **HTTPS (TLS 1.2/1.3)** across all web applications.
  * Enable **HSTS (HTTP Strict Transport Security)** and configure automatic HTTP-to-HTTPS redirection.

### Finding 2: Plaintext DNS Queries
* **Severity:** Medium
* **Observation:** 14 UDP packets carried unencrypted DNS lookups over port 53.
* **Security Risk:** Plaintext DNS exposes browsing destinations to network observers and increases vulnerability to DNS spoofing or cache poisoning.
* **Defensive Recommendation:**
  * Implement **DNS over HTTPS (DoH)** or **DNS over TLS (DoT)** on endpoints and resolvers.
  * Use DNSSEC validation where supported.

### Finding 3: Unmonitored ICMP & ARP Traffic
* **Severity:** Low (Baseline Lab) / Medium (Unsegmented LAN)
* **Observation:** Standard ICMP echo packets and local ARP broadcasts were observed during normal operation.
* **Security Risk:** While expected in a lab, unrestricted ICMP can be leveraged for network mapping (ping sweeps), and unprotected ARP is vulnerable to **ARP Spoofing** on local networks.
* **Defe
