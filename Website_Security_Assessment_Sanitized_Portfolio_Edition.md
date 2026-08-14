# Website Security Assessment — Passive OSINT & Public Reconnaissance
### Sanitized Portfolio Edition

> This document is a sanitized, public-portfolio adaptation of a cybersecurity assessment I performed as part of professional work. Client-identifying details, the target identifier, and secret values have been redacted or replaced with placeholders pending employer/client approval. The original report was classified **Internal Use**; this edition was independently prepared for public demonstration of methodology and skills only, and does not imply the original report or its findings were authorized for public release.

**Prepared by:** [COMPANY NAME] — Cybersecurity Analysis Team (professional engagement)
**Assessment Type:** Passive OSINT and Public Website Reconnaissance
**Report Classification:** Sanitized Portfolio Edition (derived from an Internal Use original)
**Date of Assessment:** August 2026

---

## Table of Contents
1. Executive Summary
2. Scope
3. Assessment Objectives
4. Methodology
5. Assessment Limitations
6. Investigation Findings
7. Security Observations
8. Positive Security Controls
9. Hardening Opportunities
10. Overall Risk Assessment
11. Conclusion
12. Source Documentation

---

## 1. Executive Summary

This report presents the findings of a passive Open-Source Intelligence (OSINT) and public reconnaissance assessment conducted against **[TARGET DOMAIN]**, performed as part of a professional engagement. The purpose of the investigation was to determine what information about the site's domain, infrastructure, and security configuration is visible to an external observer using only non-intrusive, publicly available methods.

The assessment covered domain registration data, DNS configuration, hosting and infrastructure identification, SSL/TLS configuration, HTTP security headers, technology fingerprinting, publicly exposed files (robots.txt, sitemap.xml, security.txt, humans.txt, ads.txt), and general web server behavior. **No authentication testing, exploitation, or intrusive scanning was performed at any stage.**

Overall, the website demonstrates a modern, cloud-hosted architecture. The application sits behind Cloudflare's reverse proxy, CDN, and Web Application Firewall, which masks the origin server and reduces the directly exposed attack surface. HTTPS is enforced with a valid certificate issued by Google Trust Services, and modern TLS cipher suites are supported. No critical vulnerabilities, exposed administrative interfaces, or sensitive publicly accessible files were identified during passive analysis.

A small number of hardening opportunities were identified, none of which constitute confirmed vulnerabilities. These include reviewing whether legacy TLS 1.0/1.1 support remains necessary, considering additional browser security headers (Content-Security-Policy, Referrer-Policy, Permissions-Policy, X-Content-Type-Options), and publishing a security.txt file to support coordinated vulnerability disclosure.

**Overall Risk Rating: Low**
This rating reflects the absence of confirmed weaknesses within the scope of a passive assessment, not a guarantee of complete security.

---

## 2. Scope

The assessment consisted solely of passive reconnaissance and publicly available information gathering. No intrusive testing or exploitation was performed against the target at any point. Activities performed:

- Domain registration analysis
- DNS enumeration
- Infrastructure identification
- SSL/TLS inspection
- HTTP response analysis
- Security header review
- Technology fingerprinting
- Passive subdomain enumeration
- robots.txt review
- sitemap.xml review
- Public metadata collection
- Limited web server enumeration

## 3. Assessment Objectives

Identify publicly available information relating to: domain registration, infrastructure, DNS configuration, hosting, SSL/TLS configuration, security headers, technologies used, publicly accessible files, public attack surface, and general security posture.

## 4. Methodology

Structured passive reconnaissance, performed in order:

1. Domain Registration Analysis (RDAP)
2. DNS Enumeration
3. Infrastructure Identification
4. SSL/TLS Analysis
5. HTTP Header Inspection
6. Technology Fingerprinting
7. Web Application Firewall Detection
8. Passive Subdomain Enumeration
9. robots.txt Review
10. sitemap.xml Review
11. Public Metadata Collection
12. Security Configuration Review

## 5. Assessment Limitations

This assessment consisted only of passive OSINT and non-intrusive reconnaissance. The following were **intentionally not performed** and fall outside scope:

- Authentication testing
- Password / brute-force attacks
- SQL Injection testing
- Cross-Site Scripting testing
- Command Injection testing
- Directory brute forcing
- Source code review
- Business logic testing
- Cloud infrastructure assessment
- Internal network testing
- Vulnerability exploitation

The absence of identified vulnerabilities should not be interpreted as proof the application is free from security weaknesses. This assessment was limited to publicly available information and passive reconnaissance.

## 6. Investigation Findings

### 6.1 Domain Information
- Target: **[TARGET DOMAIN]**
- Top-Level Domain: `.app`
- Risk Rating: Informational

### 6.2 RDAP / Domain Registration
- Registrar: `[REQUIRES COMPANY REVIEW: REGISTRAR NAME]`
- Registration Date: 2025-05-13 | Expiration: 2027-05-13 | Last Changed: 2026-05-04
- Domain Status: `clientTransferProhibited`
- Nameservers: Cloudflare-managed
- DNSSEC: Zone Signed; Delegation Signed: False
- No registrant information was publicly exposed through RDAP.
- Risk Rating: Informational — Evidence Source: RDAP (RDAP.org)

### 6.3 DNS Records
- A Records: Cloudflare anycast IPv4 addresses
- AAAA Records: Cloudflare anycast IPv6 addresses
- NS Records: Cloudflare-managed nameservers
- TXT Record: `google-site-verification=[VERIFICATION TOKEN REDACTED]`
- MX Records: None identified
- SOA: Cloudflare-managed
- Observation: The domain uses Cloudflare DNS. The Google verification TXT record indicates Google Search Console ownership verification. No mail exchange records were identified, suggesting the domain is not configured to receive email directly.
- Risk Rating: Informational — Tool used: `dig`

### 6.4 IP Address Information
- The observed IPv4/IPv6 addresses belong to **Cloudflare's shared reverse-proxy infrastructure** (anycast ranges used by many customer sites, not unique to this target).
- The origin server IP address is **not** publicly exposed.
- Risk Rating: Positive Control

### 6.5 Hosting / Infrastructure
- Observed infrastructure: Cloudflare Reverse Proxy, Cloudflare CDN, Cloudflare DNS
- Indicators of a Vercel deployment observed through HTTP response headers
- Application Framework: Next.js
- Observation: Cloudflare sits in front of the application infrastructure; HTTP response headers indicate deployment through Vercel, although Cloudflare obscures the origin server.
- Risk Rating: Positive Control

### 6.6 SSL / TLS Certificate
- Certificate Subject / SAN: **[TARGET DOMAIN]** and wildcard `*.[TARGET DOMAIN]`
- Issuer: Google Trust Services (CN: WE1)
- Public Key: Elliptic Curve, 256-bit; Signature Algorithm: ECDSA with SHA256
- Validity: 2026-07-05 to 2026-10-03
- Risk Rating: Positive Control — Tool used: OpenSSL

### 6.7 TLS Configuration
- Supported Protocols: TLS 1.0, TLS 1.1, TLS 1.2, TLS 1.3
- Cipher Strength: All observed cipher suites received an A rating
- TLS 1.3 Preferred Ciphers: `TLS_AES_128_GCM_SHA256`, `TLS_AES_256_GCM_SHA384`, `TLS_CHACHA20_POLY1305_SHA256`
- Observation: Modern TLS with strong cipher suites is supported. Legacy protocol support (TLS 1.0/1.1) was also observed; many CDN platforms present this for backward-compatibility, and it is not by itself evidence of a vulnerability, though it may warrant review.
- **Recommendation:** Review the continued need for legacy TLS 1.0/1.1 support.
- Risk Rating: Positive Control — Tool used: Nmap (`ssl-cert`, `ssl-enum-ciphers`)

### 6.8 Open Ports
- `443/TCP` (HTTPS) — Open. No additional publicly exposed ports identified.
- Risk Rating: Positive Control

### 6.9 Security Headers
- `Strict-Transport-Security: max-age=63072000`
- `Cache-Control: private, no-cache, no-store, max-age=0, must-revalidate`
- Observation: HSTS is enabled; caching controls reduce client-side caching of sensitive responses. CSP, Referrer-Policy, Permissions-Policy, and X-Content-Type-Options were not observed — presented as a hardening opportunity, not a confirmed vulnerability.
- **Recommendation:** Review implementation of additional browser security headers.
- Risk Rating: Positive Control — Tool used: Nmap (`http-security-headers`)

### 6.10 Web Application Firewall
- Detection Tool: WAFW00F — Result: Cloudflare WAF detected.
- Risk Rating: Positive Control

### 6.11 Technologies Identified
- Confirmed: Cloudflare (CDN, Reverse Proxy, WAF), Next.js
- Observed infrastructure indicators: Vercel deployment indicators via HTTP headers (`x-vercel-id`, `x-vercel-cache`)
- HTTP/3 advertised via `Alt-Svc` header
- Risk Rating: Positive Control

### 6.12 Subdomains
- Wildcard certificate: `*.[TARGET DOMAIN]`
- Passive enumeration and Certificate Transparency logs did not identify any sensitive publicly exposed subdomains beyond the wildcard entry. No administrative or development subdomains identified.
- Risk Rating: Informational — Evidence Source: Certificate Transparency (crt.sh), passive OSINT

### 6.13 robots.txt
- Location: `https://[TARGET DOMAIN]/robots.txt`
- `Allow: /` | `Disallow: /api/*, /go/*, /pages/[REQUIRES COMPANY REVIEW: PATH NAME]`
- Blocked crawlers: AhrefsBot, SemrushBot, DotBot, Screaming Frog SEO Spider, ChatGPT-User
- Sitemap reference present
- Observation: robots.txt intentionally discourages indexing of API endpoints and selected paths. The Robots Exclusion Protocol is crawler guidance only, not access control — sensitive resources should always rely on proper authentication/authorization.
- Risk Rating: Informational — Tool used: `curl`

### 6.14 sitemap.xml
- A single primary page was listed, with alternate language versions (DE, ES, FR, PL, RO) and a recent modification timestamp.
- Observation: Sitemap exposed only publicly intended content; no hidden admin, dev, backup, or testing pages discovered.
- Risk Rating: Informational — Tool used: `curl`

### 6.15 security.txt
- No publicly available security.txt file identified (checked `/.well-known/security.txt` and `/security.txt`).
- Risk Rating: Hardening Opportunity
- **Recommendation:** Consider implementing an RFC 9116 security.txt file for coordinated vulnerability disclosure.

### 6.16 humans.txt / 6.17 ads.txt
- Neither file was publicly accessible. No security impact identified.
- Risk Rating: Informational

### 6.18 HTTP Methods
- Supported: `GET, HEAD, POST, OPTIONS`. No dangerous methods (`PUT, DELETE, CONNECT, TRACE`) identified.
- Risk Rating: Positive Control

### 6.19 Additional Enumeration Observations
- Server: Cloudflare; Framework: Next.js
- Headers observed: `x-powered-by`, `x-vercel-id`, `x-vercel-cache`, `x-matched-path`, `speculation-rules`
- HTTP/3 advertised; Cloudflare confirmed via `cf-ray` header
- robots.txt retrieved successfully; no CGI directories identified
- Scan terminated early after multiple TLS-related connection errors caused by Cloudflare protection mechanisms
- No confirmed critical web server vulnerabilities identified during passive enumeration
- Risk Rating: Informational — Tool used: Nikto

### 6.20 Additional Public Information
- Google Search Console verification present (token redacted)
- Wildcard TLS certificate; Cloudflare reverse proxy/DNS; HTTP/3 advertisement
- No publicly exposed mail infrastructure, administrative interfaces, or development endpoints identified
- Risk Rating: Informational

---

## 7. Security Observations

Across all areas examined, the assessment did not identify any confirmed vulnerabilities, exposed administrative interfaces, sensitive publicly accessible files, or dangerous HTTP methods. The public-facing surface is deliberately minimized: only HTTPS (443/TCP) is exposed, and the origin server is masked behind Cloudflare's reverse proxy and WAF.

The primary limiting factor is that Cloudflare's protection intentionally reduces visibility into the true backend infrastructure — a positive characteristic for attack-surface reduction, but it also means backend configuration, application logic, and authenticated functionality could not be evaluated through passive methods alone.

## 8. Positive Security Controls

- Cloudflare Reverse Proxy, CDN, and WAF
- HTTPS enforced with a valid TLS certificate (Google Trust Services)
- Strong TLS cipher suites (A-rated)
- HTTP Strict Transport Security enabled
- Minimal exposed attack surface (443/TCP only)
- Origin infrastructure protected behind Cloudflare
- Modern cloud-hosted architecture (Next.js / Vercel indicators)

## 9. Hardening Opportunities

None of the following are confirmed vulnerabilities:

- Review whether legacy TLS 1.0/1.1 support remains necessary
- Consider a Content-Security-Policy header
- Consider a Referrer-Policy header
- Consider a Permissions-Policy header
- Consider an X-Content-Type-Options header
- Consider publishing an RFC 9116 security.txt file

## 10. Overall Risk Assessment

**Overall Risk Rating: Low.** The website demonstrates a modern cloud-based deployment protected by Cloudflare infrastructure, with HTTPS enforced via a valid certificate and modern TLS cipher suites. Publicly exposed attack surface is limited, and no critical security weaknesses were identified during this assessment. Findings primarily relate to hardening opportunities and best practices, not confirmed exploitable vulnerabilities.

## 11. Conclusion

This investigation achieved its stated objectives: publicly available infrastructure relating to the target was identified and documented, including DNS configuration, SSL/TLS setup, hosting indicators, technologies in use, security headers, and publicly exposed files.

No critical vulnerabilities were identified during passive reconnaissance. Use of Cloudflare's reverse proxy, CDN, and WAF, combined with enforced HTTPS and modern TLS configuration, reflects a reasonably mature baseline security posture for the elements visible externally. As noted in Section 5, the absence of identified vulnerabilities in a passive assessment does not constitute proof the application is free of security weaknesses; a complete evaluation would require authenticated and intrusive testing, which was outside this engagement's scope.

## 12. Source Documentation

| Information Collected | Tool Used | Purpose | Primary Source |
|---|---|---|---|
| Domain Registration Data | RDAP | Registrar, dates, nameservers | RDAP.org |
| DNS Records | dig | A, AAAA, NS, TXT, MX, SOA | Authoritative DNS |
| Host Information | host | Confirm IP resolution | Authoritative DNS |
| SSL Certificate | OpenSSL | Subject, issuer, validity | Target web server |
| TLS Enumeration | Nmap (ssl-cert, ssl-enum-ciphers) | Supported TLS versions/ciphers | Target web server |
| Security Headers | Nmap (http-security-headers) | Review HTTP security headers | Target web server |
| HTTP Methods | Nmap (http-methods) | Identify supported HTTP methods | Target web server |
| Technology Fingerprinting | Nikto | Platform/deployment metadata | Target web server |
| Web Application Firewall | WAFW00F | Detect presence of a WAF | Target web server |
| robots.txt | curl | Crawler directives, disallowed paths | Target web server |
| sitemap.xml | curl | Publicly indexed content | Target web server |
| Certificate Transparency | crt.sh | Passive subdomain/cert history | Certificate Transparency logs |
| Subdomain Enumeration | Passive OSINT | Publicly known subdomains | Public OSINT sources |

---
*This is a sanitized portfolio edition derived from professional work. Items marked `[REQUIRES COMPANY REVIEW]` or `[TARGET DOMAIN]` / `[COMPANY NAME]` are pending employer/client approval before any further disclosure.*
