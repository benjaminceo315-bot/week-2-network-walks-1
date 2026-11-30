# NETWORKWALKS B084C — Week 2 PM1

## Footprinting & Reconnaissance Report

**Student:** [Your Name]  
**Program:** Networkwalks Cybersecurity Internship  
**Batch:** B084C  
**Week:** 02  
**Module:** PM1 — Footprinting, Reconnaissance and Network Scanning  
**Target domain:** `networkwalks.com`  
**Operating system:** Kali Linux

> **Authorization and scope:** Perform reconnaissance only on systems for which you have explicit authorization. This report is limited to documenting the observations supplied for this lab. Do not use the findings to scan, probe, access, or test systems outside the approved scope. Confirm the target and permitted methods with the system owner before repeating any checks.

## Introduction

This report summarizes information-gathering activities for the Week 2 lab. The goal is to document domain registration, DNS, publicly visible web response details, and technology-identification observations. Findings below are the values provided for the exercise; verify them against the attached, dated command outputs before treating them as current or authoritative. No screenshots or tool outputs have been independently validated here.

## Activities and observations

### 1. WHOIS lookup

**Purpose:** Review publicly available registration and name-server information.

| Item | Reported value |
|---|---|
| Domain | `networkwalks.com` |
| Registrar | GoDaddy.com, LLC |
| Registration date | 06-Nov-2019 |
| Expiry date | 06-Nov-2027 |
| Name server 1 | `ns6135.hostgator.com` |
| Name server 2 | `ns6136.hostgator.com` |

The report indicates that registration details are protected by a privacy service. Registration data can be useful for asset-management and exposure reviews; it should not be used to contact individuals or conduct social engineering.

### 2. Web technology fingerprinting

**Purpose:** Record technologies that may be identified from publicly visible website responses.

**Observation:** Add only verified results from `outputs/whatweb.txt`. No specific technology or version is asserted here because none was included in the supplied findings.

### 3. DNS resolution

**Purpose:** Record the reported IPv4 resolution for the domain.

| Record | Reported value |
|---|---|
| A | `192.232.216.135` |

DNS answers can change and may represent shared hosting or an intermediary service; do not assume this address uniquely identifies a dedicated web server.

### 4. HTTP response headers

**Purpose:** Document the HTTP status, redirects, and security-relevant response headers observed during the authorized lab.

**Observation:** Add verified headers and the collection date from `outputs/curl.txt`. Avoid publishing session tokens, personal data, or other sensitive values.

### 5. WAF identification

**Purpose:** Record any defensive service identified by the lab's WAF-detection observation.

**Observation:** Add only the result captured in `outputs/wafw00f.txt`. A tool's identification is an indicator, not definitive proof that a particular protection is or is not present.

### 6. DNS record review

**Purpose:** Document relevant public DNS records observed within the approved scope.

**Observation:** Add the verified A, MX, TXT/SPF, NS, SOA, or SRV records from `outputs/dnsrecon.txt`. Redact values if publication would expose sensitive organizational configuration.

## Summary

| Activity | Purpose | Evidence to attach |
|---|---|---|
| WHOIS | Registration and name-server review | `outputs/whois.txt` |
| Web technology fingerprinting | Record public technology indicators | `outputs/whatweb.txt` |
| DNS resolution | Record reported address resolution | `outputs/nslookup.txt` |
| HTTP headers | Review public response metadata | `outputs/curl.txt` |
| WAF identification | Document a defensive-service indicator | `outputs/wafw00f.txt` |
| DNS record review | Document approved public DNS observations | `outputs/dnsrecon.txt` |

## Evidence and validation

Place genuine, unaltered lab outputs in `outputs/` and screenshots in `screenshots/`. Use descriptive filenames and include the collection date, time zone, and authorized scope. Do not create placeholder evidence or claim a result that is not supported by the captured output. The repository currently contains several screenshots with timestamp-based filenames; map each one to a task only after verifying its contents.

## Conclusion

The supplied observations illustrate how registration data, DNS responses, and public web responses can inform an organization's defensive asset inventory and exposure review. Results are time-sensitive and should be validated by the system owner. Any further assessment must remain within written authorization and the agreed scope.
