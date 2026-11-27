# Anibus

**Anibus** is a desktop security analysis tool for penetration testers and bug bounty hunters.

It combines a port scanner, web vulnerability scanner, and reconnaissance platform in a single standalone application.

---

## Download

Get the latest release from the [Releases](https://github.com/episkob/anibus-releases/releases) page.

## Quick Start

```bash
java -jar anibus-3.0.10020.jar
```

Requires **Java 21** or later — [download here](https://adoptium.net/).

---

## Features

### v3.0.10020 (New in this release)
- **20 new security modules** — Business Logic, Cache Poisoning, Clickjacking, Command Injection, CSRF, Host Header Injection, HTTP Methods, HTTP Request Smuggling, IDOR, LFI/RFI, Mass Assignment, NoSQL Injection, OAuth/OIDC, Open Redirect, Path Traversal, Prototype Pollution, Race Condition, Rate Limit Audit, Security Headers, Sensitive Data Exposure, SSTI, Subdomain Enumeration, WebSocket, XSS refinements
- **Scan profiles** — 5 ready-made templates (Passive, Quick, OWASP Top 10, API Security, Full)
- **Unified findings export** — All discovery types now supported in CSV/XML/HTML
- **Jackson JSON parser** — Robust endpoint extraction with regex fallback
- **Refactored architecture** — Modular handler system, eliminates code duplication

### Core Features

**Network & Infrastructure**
- Port scanning (TCP/UDP, multi-threaded, banner grabbing, stealth mode)
- SSL/TLS deep audit (protocol, ciphers, chain, SANs, OCSP, HSTS, ALPN)
- DNS AXFR zone transfer, HTTP/2 & HTTP/3 detection, WebSocket probe
- Traceroute (ICMP/TCP/UDP), topology mapping with /24 + ASN clustering
- WHOIS + RDAP with normalized registrar/abuse contacts
- Subdomain enumeration, geolocation, IPv6 support

**Web Vulnerabilities (40+ checks)**
- Injection attacks: SQLi (blind + OOB), NoSQL, Command, CRLF, LDAP, Xpath
- XSS (reflected/stored/DOM), SSRF, XXE, SSTI
- Authorization: IDOR, horizontal/vertical escalation, broken auth
- Business logic: race conditions, state transition flaws, mass assignment
- API security: CORS bypass, JWT weaknesses, OAuth/OIDC misconfigs, GraphQL abuse
- Configuration: weak TLS, misconfigured services, secrets exposure
- Advanced: cache poisoning, clickjacking, host header injection, prototype pollution, request smuggling

**JavaScript Analysis**
- Extract endpoints, API calls, hardcoded secrets from JS bundles
- Identify frameworks, libraries, build info from source maps
- DB schema inference, authentication flow analysis
- 40+ secret format validators (AWS, GitHub, Stripe, GCP, etc.)

**CVE Intelligence**
- Offline NVD cache with EPSS + CISA KEV prioritization
- Exploit maturity (WEAPONIZED/POC/THEORETICAL)
- PoC links: NVD, MITRE, Exploit-DB, vendor advisories
- Extended fingerprints: 50+ services with version capture

**Proxy & Anonymity**
- Auto-harvesting from SOCKS/HTTP proxy lists
- Proxy chain builder with visual manager
- Geo-routing (by country, region, ISP)
- Tor integration, rotation policies

**Export & Reporting**
- CSV, XML, HTML formats with unified findings
- Multi-target batch scans with aggregated reports
- Banner timeline with historical diff
- Customizable templates per scan type

---

## Documentation

Full documentation is available in the [Wiki](https://github.com/episkob/anibus-releases/wiki):

- [Installation & Usage](https://github.com/episkob/anibus-releases/wiki/Installation)
- [Features](https://github.com/episkob/anibus-releases/wiki/Features)
- [JavaScript Analysis](https://github.com/episkob/anibus-releases/wiki/JS-Analysis)
- [Proxy & Anonymity](https://github.com/episkob/anibus-releases/wiki/Proxy)
- [Exporting Results](https://github.com/episkob/anibus-releases/wiki/Export)
