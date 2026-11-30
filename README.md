# NETWORKWALKS B084C - Week 2 PM1

## Footprinting & Reconnaissance Report

**Student:** benjamin obi chiemego  
**Program:** Networkwalks Cybersecurity Internship  
**Batch:** B084C  
**Week:** 02  
**Module:** PM1 - Footprinting, Reconnaissance and Network Scanning  
**Target Domain:** `networkwalks.com`  
**Operating System:** Kali Linux

## Introduction

This report documents the footprinting and reconnaissance activities performed against `networkwalks.com` using standard Kali Linux reconnaissance tools. The objective was to gather publicly available information about the target organization without directly attacking its systems.

Reconnaissance is the first phase of ethical hacking and penetration testing. During this phase, security professionals and attackers collect publicly accessible information about a target to understand its infrastructure, technologies, DNS configuration, hosting environment, and security controls.

The following tools were used:

- WHOIS
- WhatWeb
- NSLookup
- Curl
- WAFW00F
- DNSRecon

## Task 1: WHOIS Lookup

### Objective

Identify domain ownership details, registration dates, registrar information, and name servers.

### Command

```bash
whois networkwalks.com
```

### Findings

| Item | Value |
|---|---|
| Domain | `networkwalks.com` |
| Registrar | GoDaddy.com, LLC |
| Registration Date | 06-Nov-2019 |
| Expiry Date | 06-Nov-2027 |
| Name Server 1 | `ns6135.hostgator.com` |
| Name Server 2 | `ns6136.hostgator.com` |

The WHOIS record shows that the domain is registered through GoDaddy and uses HostGator name servers. The registration information is protected through a privacy service.

### Security Significance

An attacker can use WHOIS information to:

- Identify the hosting provider
- Discover registrar details
- Learn domain lifecycle information
- Gather contacts for social engineering attacks

### Screenshot

Replace with your screenshot:

`screenshots/whois.png`

![WHOIS Screenshot](https://github.com/benjaminceo315-bot/week-2-network-walks-1/blob/28604b05af783e4452a2092053682a04ad977e2b/Screenshot%202026-11-29%20201251.png)

## Task 2: WhatWeb Fingerprinting

### Objective

Identify technologies used by the website.

### Command

```bash
whatweb networkwalks.com
```

### Expected Findings

WhatWeb may reveal:

- Web server information
- CMS platform
- WordPress version
- Installed plugins
- Email addresses
- Server IP address

### Security Significance

Technology fingerprinting allows attackers to:

- Identify vulnerable software versions
- Search exploit databases
- Map application architecture
- Locate attack vectors

### Screenshot

![WhatWeb Output](https://github.com/benjaminceo315-bot/week-2-network-walks-1/blob/529a1c00f60b4dcb36be7a25b7a798f8a82e3495/Screenshot%202026-11-29%20202243.png)

`screenshots/whatweb.png`

## Task 3: NSLookup

### Objective

Resolve the domain name into its IP address.

### Command

```bash
nslookup networkwalks.com
```

### Findings

The domain resolves to:

```text
192.232.216.135
```

This IPv4 address identifies the web server hosting the website.

### Security Significance

Obtaining the IP address allows:

- Network scanning
- Port enumeration
- Reverse IP lookups
- Infrastructure mapping

### Screenshot

![NSLookup Output](https://github.com/benjaminceo315-bot/week-2-network-walks-1/blob/d8c734b6c80f02e02c7ca54306bf0d0a8bda85c0/Screenshot%202026-11-30%20123354.png)

`screenshots/nslookup.png`

## Task 4: HTTP Header Enumeration

### Objective

Inspect HTTP response headers for server and application information.

### Command

```bash
curl -I https://networkwalks.com
```

### Information Gathered

Headers commonly reveal:

- HTTP status codes
- Redirect behavior
- Server software
- Security headers
- Cookies
- API endpoints

### Security Significance

HTTP headers help identify:

- Underlying web technologies
- Security configurations
- Hidden functionality
- Framework fingerprints

### Screenshot

![Curl Headers](https://github.com/benjaminceo315-bot/week-2-network-walks-1/blob/44a556c1bafd35c03eef14e54d1e03659926f4af/Screenshot%202026-11-29%20205450.png)

`screenshots/curl.png`

## Task 5: WAF Detection

### Objective

Determine whether a Web Application Firewall is protecting the website.

### Command

```bash
wafw00f networkwalks.com
```

### Expected Findings

WAFW00F analyzes responses and attempts to identify:

- ModSecurity
- Cloudflare
- AWS WAF
- Imperva
- F5 BIG-IP
- Other protection mechanisms

### Security Significance

Knowledge of a WAF helps attackers understand:

- Detection capabilities
- Potential restrictions
- Logging mechanisms
- Security controls protecting the application

### Screenshot

![WAFW00F Output](
https://github.com/benjaminceo315-bot/week-2-network-walks-1/blob/44a556c1bafd35c03eef14e54d1e03659926f4af/Screenshot%202026-11-29%20205118.png
)

`screenshots/wafw00f.png`

## Task 6: DNS Enumeration

### Objective

Enumerate available DNS records.

### Command

```bash
dnsrecon -d networkwalks.com
```

### Records Typically Discovered

- A Records
- MX Records
- TXT Records
- SPF Records
- NS Records
- SOA Records
- SRV Records

### Security Significance

DNS enumeration reveals:

- Mail infrastructure
- DNS architecture
- Third-party services
- Security policies
- Potential attack surfaces

### Screenshot

![DNSRecon Output](https://github.com/benjaminceo315-bot/week-2-network-walks-1/blob/44a556c1bafd35c03eef14e54d1e03659926f4af/Screenshot%202026-11-29%20205450.png
)

`screenshots/dnsrecon.png`

## Summary of Findings

| Tool | Purpose | Information Obtained |
|---|---|---|
| WHOIS | Domain Registration | Registrar, registration dates, name servers |
| WhatWeb | Technology Detection | Web technologies, CMS, plugins |
| NSLookup | DNS Resolution | Domain IP address |
| Curl | Header Inspection | Server and HTTP information |
| WAFW00F | WAF Detection | Firewall identification |
| DNSRecon | DNS Enumeration | DNS records and mail infrastructure |

## Conclusion

This laboratory exercise demonstrated how publicly available information can be collected using reconnaissance tools in Kali Linux. No intrusive actions were performed against the target system. Instead, information already exposed through domain registration records, DNS services, HTTP responses, and public web services was gathered and analyzed.

The exercise highlights why organizations should minimize unnecessary information disclosure, as attackers can leverage these details to plan future attacks more effectively. Reconnaissance remains one of the most valuable stages of both ethical hacking and real-world penetration testing because it forms the foundation for all subsequent assessment activities.
