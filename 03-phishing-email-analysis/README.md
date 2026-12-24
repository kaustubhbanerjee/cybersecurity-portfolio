# Lab 03: SOC Email Forensics — PayPal Phishing Header & Payload Analysis

## Executive Summary
Conducted static header and HTML payload analysis on a suspected PayPal invoice phishing email (`paypal.eml`) inside a sandboxed SOC environment. Identified a spoofed sender infrastructure (`rjttznyzjjzydnillquh[.]designclub[.]uk[.]com` / `foresthillrestaurant[.]com`) abusing Google Cloud Storage (`storage[.]googleapis[.]com`) to host a credential-harvesting lure (`awmmfcylwsen.html`)—a classic **Living off Trusted Sites (LoTS)** evasion technique.

* **Verification Badge:** [LetsDefend — Phishing Analyzer]((https://app.letsdefend.io/my-rewards/detail/faba5a45096c4e198e8f8b4da1aeddb5)
* **Tools Used:** Static `.eml` Header Inspection, Notepad++ Keyword Search (`http`), SPF/ARC Authentication Analysis

---

## Forensic Findings & Indicators of Compromise (IoCs)

*(Note: All malicious domains and URLs are defanged using `[.]` per standard SOC reporting practices to prevent accidental execution).*

| Forensic Artifact | Extracted Value | Analysis & Security Significance |
| :--- | :--- | :--- |
| **Envelope `Return-Path`** | `bounce@rjttznyzjjzydnillquh[.]designclub[.]uk[.]com` | Randomized 18-character subdomain used for bounce tracking; completely unrelated to `paypal[.]com`. |
| **Originating Sender IP** | `134.195.196.43` | Extracted from `Received-SPF` and `Received: from foresthillrestaurant[.]com` headers. |
| **SPF Authentication** | `pass` (for `rjttznyzjjzydnillquh[.]designclub[.]uk[.]com`) | Attacker configured valid SPF on their own compromised/throwaway domain to bypass basic gateway rejection, failing brand alignment against `paypal[.]com`. |
| **Malicious Payload Domain** | `storage[.]googleapis[.]com` | Legitimate Google Cloud Storage infrastructure abused to host the HTML credential harvester (`/hqyoqsatgthj/awmmfcylwsen.html`). |
| **Target Recipient** | `krystyelia@gmail[.]com` | Extracted from `Delivered-To` and `Received ... for` SMTP routing headers. |

---

## Investigation Methodology

1. **Safe Artifact Handling:** Extracted `PhishingChallenge.zip` inside an isolated sandbox VM and inspected `paypal.eml` strictly as raw plain text without rendering active HTML scripts or external tracking pixels.
2. **SMTP Routing & Authentication Triage:** Traced `Received` headers bottom-to-top to identify the true originating relay (`134.195.196.43` via `caponr145[.]org` / `foresthillrestaurant[.]com`) and confirmed `Return-Path` domain mismatch against the purported PayPal sender.
3. **Payload URL Extraction:** Queried the HTML body (`windows-1252` encoded invoice lure) for embedded `http` anchors, isolating three malicious redirect links pointing to `storage[.]googleapis[.]com`.

---

## Containment & Remediation Recommendations
1. **Email Gateway & Proxy Block:** Block sender IP `134.195.196.43`, sender domain `rjttznyzjjzydnillquh[.]designclub[.]uk[.]com`, and the specific Google Cloud Storage bucket path `hxxps://storage[.]googleapis[.]com/hqyoqsatgthj/awmmfcylwsen.html` across Secure Email Gateways (SEG) and web proxies.
2. **Mailbox Purge:** Search enterprise mail logs for any other messages originating from `134.195.196.43` or containing `awmmfcylwsen.html` and purge them from user inboxes.
3. **DMARC Enforcement:** Enforce strict DMARC alignment (`p=reject`) to prevent display-name/brand spoofing when `Return-Path` domains fail alignment with purported brands.
