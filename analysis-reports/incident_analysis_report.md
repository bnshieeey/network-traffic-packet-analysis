# Network Traffic Incident Analysis Report

## 1. Executive Summary
Three simulated network security incidents—a TCP SYN reconnaissance scan, an unencrypted HTTP credential leak, and suspicious DNS tunneling queries—were captured on the local network interface (`lo`) using `tcpdump` and analyzed with `tshark` / Wireshark display filters.

---

## 2. Detailed Findings

### Finding 1: TCP SYN Reconnaissance Scan (`01_nmap_port_scan.pcap`)
- **Wireshark Filter:** `tcp.flags.syn == 1 and tcp.flags.ack == 0`
- **Observation:** Source IP `127.0.0.1` sent 6 rapid TCP SYN probes across common service ports (`21, 22, 80, 443, 3306, 8080`) within 0.00013 seconds without completing a TCP three-way handshake.
- **Severity:** High
- **Remediation:** Block scanning IPs using host firewall rules (`ufw`/`iptables`) or an Intrusion Prevention System (IPS), and disable unused network services.

### Finding 2: Cleartext HTTP Credential Exposure (`02_http_cleartext_creds.pcap`)
- **Wireshark Filter:** `http.request.method == "POST"`
- **Observation:** Inspecting the HTTP POST payload revealed plaintext form credentials (`username=admin`, `password=SuperSecretPassword123`) transmitted unencrypted over port `8080`.
- **Severity:** Critical
- **Remediation:** Enforce HTTPS (TLS 1.2/1.3) on all web login endpoints and configure automatic HTTP-to-HTTPS redirection.

### Finding 3: Suspicious DNS Exfiltration Queries (`03_dns_anomaly.pcap`)
- **Wireshark Filter:** `dns`
- **Observation:** Captured abnormal outbound DNS `A` record queries with unusually long subdomains (`stolen-user-data-exfil-01.malicious-c2.example` and `stolen-password-dump-02.malicious-c2.example`), consistent with DNS tunneling.
- **Severity:** High
- **Remediation:** Restrict outbound port 53 traffic to authorized internal DNS resolvers and alert on abnormally long DNS query strings.
