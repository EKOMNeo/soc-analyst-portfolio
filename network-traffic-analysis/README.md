# 🌐 Network & Web Traffic Analysis Labs

## 📌 Overview
Hands-on network and web application traffic analysis exercises focused on inspecting packet captures, identifying anomalous protocols and suspicious DNS/HTTP activity, intercepting web traffic, and enumerating exposed directories.

---

## 🔍 Packet Capture & Network Inspection (`Wireshark` & `tcpdump`)
* **Objective:** Analyze captured network packets (`PCAP`) and live traffic streams to spot suspicious connections, unusual ports, and anomalous DNS/HTTP behavior.
* **Key Techniques:**
  * Filtered traffic by protocol, IP address, and port to isolate suspicious sessions from normal baseline traffic.
  * Inspected packet headers, TCP handshakes/flags, and DNS/HTTP requests to identify potential command-and-control (C2) beacons, data exfiltration patterns, or anomalous queries.
  * Used `tcpdump` command-line filters for lightweight packet capture and quick terminal triage.

---

## 🕸️ Web Request Interception & Enumeration (`Burp Suite` & `Gobuster`)
* **Objective:** Examine how web applications handle requests/responses and identify exposed or unlinked directories/endpoints during security assessments.
* **Key Techniques:**
  * Configured browser/proxy traffic through **Burp Suite** to capture, inspect, and analyze HTTP/HTTPS headers, parameters, cookies, and status codes.
  * Used **Gobuster** directory/file brute-forcing against target web paths to locate hidden administrative or backup endpoints that could increase attack surface if left exposed.

---

## 🛡️ Defensive & SOC Triage Takeaways
* Correlating DNS anomalies, unusual outbound ports, and unexpected HTTP status codes/paths helps Tier 1 analysts quickly distinguish benign traffic from reconnaissance or active exploitation.
* Pairing packet-level visibility (`Wireshark`/`tcpdump`) with application-layer visibility (`Burp Suite`/`Gobuster`) gives a complete view of how threats move across the network.
