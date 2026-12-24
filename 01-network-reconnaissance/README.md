# Lab 01: Passive & Active Network Reconnaissance

## Objective
Conduct legal passive and active reconnaissance against an authorized target (`scanme.nmap.org`) using command-line tools (`whois`, `dig`, and `nmap`) inside a ChromeOS Flex Debian Linux environment to map external attack surfaces, DNS records, and firewall behavior.

## Tools & Environment
* **OS:** ChromeOS Flex (Crostini Debian Linux Container)
* **Tools Used:** `whois`, `dig` (dnsutils), `nmap` v7.95

---

## Methodology & Findings

### 1. Passive Domain Intelligence (`whois`)
Queried public registration records for `nmap.org` without sending packets directly to the target host:
* **Command:** `whois nmap.org | head -n 25`
* **Key Findings:**
  * **Registrar:** Dynadot Inc (IANA ID: 472)
  * **Creation Date:** 1999-01-18
  * **Name Servers:** `https://linode.com` through `https://linode.com` (hosted on Linode/Akamai infrastructure)
  * **Domain Security:** `clientTransferProhibited` enabled (prevents unauthorized domain hijacking/transfers); `DNSSEC: unsigned`.

### 2. Passive DNS Resolution (`dig`)
Resolved the target subdomain's IPv4 address:
* **Command:** `dig scanme.nmap.org +short`
* **Result:** `45.33.32.156`

### 3. Active Port & Service Enumeration (`nmap`)
* **Initial Attempt:** `nmap -sV -F scanme.nmap.org`
  * **Observation:** Returned `Host seems down. If it is really up, but blocking our ping probes, try -Pn`. Default ICMP host discovery probes were dropped by upstream/container firewall filtering.
* **Firewall Bypass Scan:** `nmap -Pn -sV -F scanme.nmap.org`
  * **Result:** Host confirmed up (`0.0010s` latency); secondary IPv6 address discovered (`2600:3c01::f03c:91ff:fe18:bb2f`).
  * **Port Findings:** 99 filtered TCP ports (no-response); **Port `53/tcp` (domain / DNS)** identified as **open**.

---

## Security Takeaways & Defensive Recommendations
1. **Ping Probe Filtering Works:** Blocking ICMP echo/ping requests slows down automated blind discovery scans, requiring analysts to use `-Pn` flags during authorized assessments.
2. **DNSSEC Hardening:** Enabling DNSSEC on `nmap.org` would protect against DNS spoofing and cache-poisoning attacks.
3. **Attack Surface Minimization:** Filtering unused ports reduces exposure, while open DNS ports (`53/tcp`) should be restricted to authorized zone transfers and rate-limited against DNS amplification abuse.
