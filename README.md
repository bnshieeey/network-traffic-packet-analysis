# Network Traffic & Packet Analysis: Detecting Attacks with Wireshark & tcpdump

## Overview
This project demonstrates hands-on network packet capture, protocol inspection, and incident reporting. Using `tcpdump`, `tshark`, and **Wireshark** display filters, three common network attack patterns were captured in `.pcap` format, analyzed for indicators of compromise (IoCs), and documented with actionable remediation steps.

## Repository Structure
- `pcaps/` — Captured network packet files (`.pcap`) for each simulated incident.
- `analysis-reports/` — Detailed SOC incident report (`incident_analysis_report.md`) covering filters, findings, severity, and fixes.
- `screenshots/` — Terminal and Wireshark filter verification captures.

## Summary of Captured Incidents

| Capture File | Attack Technique | Wireshark Display Filter | Key Finding |
| :--- | :--- | :--- | :--- |
| `01_nmap_port_scan.pcap` | TCP SYN Port Scan (T1046) | `tcp.flags.syn == 1 and tcp.flags.ack == 0` | Detected 6 rapid SYN probes across ports 21, 22, 80, 443, 3306, and 8080. |
| `02_http_cleartext_creds.pcap` | Cleartext Credential Sniffing (T1040) | `http.request.method == "POST"` | Extracted plaintext `admin` username and password from unencrypted HTTP POST traffic. |
| `03_dns_anomaly.pcap` | DNS Tunneling / Exfiltration (T1048.003) | `dns` | Identified suspicious long subdomains querying an external C2 domain (`malicious-c2.example`). |
