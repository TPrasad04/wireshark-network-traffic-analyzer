# Network Traffic Analyzer with Wireshark

A beginner-friendly packet capture and analysis project simulating Tier 1 SOC Analyst triage tasks.

## What I Did
- Captured live network traffic (HTTP, DNS, and ICMP) using Wireshark.
- Applied display filters to isolate specific protocols and inspect packet details.
- Documented screenshots of key findings.

## Filters Used
- `http.request` – Found unencrypted web requests.
- `dns` – Viewed domain name resolution queries.
- `icmp` – Tracked ping echo requests and replies.

## Screenshots
### 1. HTTP Request
![HTTP Request](screenshots/1-http-request.png)

### 2. DNS Lookup
![DNS Lookup](screenshots/2-dns-lookup.png)

### 3. ICMP Ping Traffic
![ICMP Ping](screenshots/3-icmp-ping.png)
