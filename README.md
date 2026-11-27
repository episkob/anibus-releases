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
- **Port scanning** — TCP/UDP, multi-threaded, banner grabbing, stealth mode
- **Web vulnerabilities** — SQLi, XSS, SSRF, XXE, SSTI, CORS, IDOR, and 20+ more checks
- **JavaScript analysis** — API endpoint discovery, secrets, DB schemas from JS files
- **Reconnaissance** — subdomain enumeration, SSL/TLS audit, WHOIS, ASN, traceroute
- **GraphQL & API** — introspection, OpenAPI/Swagger security mode
- **CVE intelligence** — NVD lookup, EPSS scoring, CISA KEV
- **Proxy system** — auto-harvesting, proxy chains, Tor support, geo-routing
- **Export** — CSV, XML, HTML, PDF

---

## Documentation

Full documentation is available in the [Wiki](https://github.com/episkob/anibus-releases/wiki):

- [Installation & Usage](https://github.com/episkob/anibus-releases/wiki/Installation)
- [Features](https://github.com/episkob/anibus-releases/wiki/Features)
- [JavaScript Analysis](https://github.com/episkob/anibus-releases/wiki/JS-Analysis)
- [Proxy & Anonymity](https://github.com/episkob/anibus-releases/wiki/Proxy)
- [Exporting Results](https://github.com/episkob/anibus-releases/wiki/Export)
