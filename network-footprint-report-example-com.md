# NETWORK FOOTPRINT REPORT

**Analyst:** [Your Name / GitHub Handle]  
**Analysis Date:** 25 November 2026  
**Engagement:** Passive Reconnaissance of `example.com`  
**Methodology:** Public DNS records → RDAP/WHOIS → Certificate Transparency → Public website metadata  

---

## 1. TARGET SUMMARY

**Domain:** `example.com`  
**Description:** Reserved example domain maintained for documentation and illustrative use. IANA states that it is not available for registration or transfer. [1]  
**Reason chosen:** Safe practice target intended for learning how to document a public internet footprint.  
**Scope:** Passive reconnaissance only — public sources only. No port scanning, vulnerability scanning, zone-transfer attempts, login attempts, exploitation, or interaction with private infrastructure was performed.

**Important context:** `example.com` is not a normal business target. Findings in this report are a training example and must not be presented as an audit of a real organisation.

---

## 2. EXECUTIVE SUMMARY

Public DNS data observed for `example.com` shows Cloudflare nameservers and A/AAAA records that fall within Cloudflare's published IP ranges. The domain publishes a Null MX record (`0 .`) and an SPF policy of `v=spf1 -all`, consistent with a domain that does not provide email service. [2][3][4]

RDAP/WHOIS data lists the domain as registered on 14 August 1995, with an expiry date of 13 August 2027 and a registrar/registry label of RESERVED-Internet Assigned Numbers Authority. IANA confirms that `example.com` is reserved for documentation. Certificate Transparency records include wildcard and historical hostnames, but those records do not prove that the names currently resolve or host active services. [1][5][6]

---

## 3. DNS RECORDS

**A record(s):**
- `104.20.23.154`
- `172.66.147.243`
- Both addresses fall within Cloudflare's published IPv4 ranges. This is consistent with Cloudflare handling the public-facing DNS/web edge; it does not reveal the origin server. [2][3]

**AAAA record(s):**
- `2606:4700:10::6814:179a`
- `2606:4700:10::ac42:93f3`
- Both are within Cloudflare's published IPv6 range. [2][3]

**MX record(s):**
- `0 .` — Null MX. This indicates that the domain does not accept email. [2][4]

**NS record(s):**
- `elliott.ns.cloudflare.com`
- `hera.ns.cloudflare.com`

**TXT record(s):**
- `v=spf1 -all` — explicitly indicates that the domain does not authorise email to be sent from it. [2][4]
- `_k2n1y4vw3qtb4skdx9e7dxt97qrmmq9` — additional TXT value observed; its purpose was not established from the available public record.

**Other notable records:**
- DNSSEC-related DS and DNSKEY records were present in the public DNS record listing. [2]
- A SOA record names `elliott.ns.cloudflare.com` as the primary nameserver. [2]

---

## 4. WHOIS / RDAP

**Registrar / registry label:** `RESERVED-Internet Assigned Numbers Authority` (IANA ID 376 in the WHOIS result). [5]  
**Registration date:** 14 August 1995. [5]  
**Expiration date:** 13 August 2027. [5]  
**Registrant:** No individual or business registrant details were established in the public result reviewed. IANA identifies the domain as reserved for documentation. [1][5]  
**Contact email:** Not established from the public result reviewed.  
**Domain age:** Approximately 31 years and 3 months as of 25 November 2026.

**Interpretation:** The age of this domain should not be treated as evidence that a business is established or trustworthy. It is a special-use documentation domain, not a normal commercial registration. [1]

---

## 5. CERTIFICATE TRANSPARENCY

**Total certificates issued:** Not stated as a reliable unique-certificate total in this report. The captured crt.sh result contains numerous entries, including repeat issuances and overlapping wildcard certificates. [6]  
**Certificate authorities observed:** Cloudflare TLS Issuing (SSL Corporation), Sectigo, DigiCert, and eMudhra entries appear in the captured results. The result was not independently normalised to calculate which CA issued the most certificates. [6]  
**Hostnames / identities visible in the results:**
- `example.com`
- `www.example.com`
- `*.example.com` (wildcard certificate identity)
- `emudhra-lab.example.com` (appears in 2026 certificate records)
- Historical Subject Alternative Name entries include `dev.example.com`, `products.example.com`, and `support.example.com` in an older certificate record. [6]

**Notable findings:** Certificate Transparency logs are historical issuance records. The presence of a hostname in a certificate does not establish that it currently resolves, is reachable, is owned by the same operator today, or represents an exposed development environment. No claim is made that the historical names above are active. [6][7]

---

## 6. TECHNOLOGY PROFILE

**Server software / edge provider:** Public A/AAAA records and nameservers are consistent with Cloudflare-managed edge infrastructure. The origin server and its software were not identified. [2][3]  
**CMS / framework:** Not established from the public sources reviewed.  
**Analytics:** No analytics platform was confidently identified.  
**Hosting provider:** Cloudflare is visible in the public DNS and address footprint; the underlying origin hosting provider cannot be determined from these records alone. [2][3]  
**Other technology:** DNSSEC is enabled according to the DS/DNSKEY records observed. The public website is served using TLS certificates recorded in Certificate Transparency logs. [2][6]

---

## 7. OBSERVATIONS

The strongest network-level observation is the use of Cloudflare nameservers and Cloudflare address space for the public-facing records. Email handling appears intentionally disabled through the Null MX and `SPF -all` records, rather than misconfigured as a conventional mail service. [2][3][4]

Certificate Transparency provides a useful historical view of certificate identities, including wildcard and older hostnames. These records alone are not evidence of a live staging system or a security weakness; current DNS/service validation was outside this passive-only scope. [6][7]

---

## 8. RECOMMENDATIONS

**This is a reserved training domain, so these are report-handling recommendations rather than remediation instructions for a real target security team.**

- [ ] Keep the scope and passive-only methodology clearly documented. Do not describe this practice report as a penetration test or a real organisation's security audit.
- [ ] Treat Certificate Transparency hostnames as historical leads only. Do not label a hostname as active or exposed unless it is verified through an authorised assessment.
- [ ] Preserve the Null MX and `SPF -all` interpretation accurately: these records indicate that the domain does not accept email and does not authorise email sending. [4]
- [ ] For a future real-world portfolio assessment, use a domain you own or have explicit written permission to assess, and record the permission and scope before collecting findings.

---

## SOURCES

All sources below were consulted on **25 November 2026**. DNS and certificate data can change; this report is a point-in-time snapshot.

1. IANA, **Example Domains** — https://www.iana.org/help/example-domains
2. ViewDNS, **DNS Record Lookup for example.com** — https://viewdns.info/dnsrecord/?domain=example.com
3. Cloudflare, **Published IP Ranges** — https://www.cloudflare.com/ips/
4. IETF, **RFC 7505: A “Null MX” No Service Resource Record for Domains That Accept No Mail** — https://www.rfc-editor.org/rfc/rfc7505.html
5. WHOIS.com, **WHOIS record for example.com** — https://www.whois.com/whois/example.com
6. crt.sh, **Certificate Transparency search for %.example.com** — https://crt.sh/?q=%25.example.com
7. OWASP, **Web Security Testing Guide: Attack Surface Identification** — https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/01-Information_Gathering/04-Attack_Surface_Identification

---

**END OF REPORT**

*Portfolio note: This is a learning exercise using IANA's reserved example domain. Replace the analyst field with your preferred public portfolio handle before publishing. Re-check every technical value and update the analysis date before reusing this report as a template for another authorised target.*
