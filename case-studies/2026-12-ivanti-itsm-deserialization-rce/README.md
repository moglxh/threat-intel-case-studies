# Case Study: Exploitation Attempt Against Ivanti ITSM One Day After a CVSS 10.0 Patch

| Field | Detail |
|---|---|
| **Status** | Draft v1 |
| **Date of reporting** | 2026-12-10 |
| **Analyst** | moglxh |
| **Category** | Vulnerability exploitation / Insecure deserialization / RCE |
| **Affected product** | Ivanti IT Service Management (ITSM) |
| **Primary CVE (patched)** | CVE-2026-126124 (CVSS 10.0) |
| **Related CVEs** | CVE-2026-126125, -126126, -126127 (SQLi, CVSS 8.8); CVE-2026-12744, CVE-2026-12745 (deserialization, CVSS 9.8, patched Sep 2026) |
| **Confidence in attribution to a specific CVE** | **Low** (see Section 5) |

> **Scope note:** This report is built from public reporting and defensive analysis. It contains no exploit code or working payloads. Technical specifics of the observed payload were withheld by the original researchers.

---

## 1. Executive Summary

Ivanti released patches for a critical, unauthenticated remote code execution (RCE) flaw in its ITSM product, CVE-2026-126124 (CVSS 10.0), caused by deserialization of untrusted data. About one day later, threat intelligence firm Previdian observed an exploitation attempt against an Ivanti ITSM **honeypot**: an HTTP POST request carrying a JSON-based .NET deserialization payload designed to run commands via PowerShell and call out to an external server.

It is **not confirmed** which vulnerability the attempt targeted. Two earlier Ivanti ITSM deserialization flaws patched in September 2026 share the same traits. The practical takeaway is the same either way: the window between patch release and exploitation attempts is very short, and internet-facing ITSM servers are being probed for deserialization-to-RCE.

## 2. Background

**Ivanti ITSM** is IT service management software (ticketing, requests, incidents). Such platforms typically hold sensitive operational data and can have broad integration access, which makes them attractive targets.

**Insecure deserialization** occurs when an application rebuilds objects from untrusted data without restricting which types may be created. Because object creation can trigger code, an attacker who controls the data may be able to execute commands. See [`concepts/insecure-deserialization.md`](../../concepts/insecure-deserialization.md).

## 3. Timeline

| When | Event | Source |
|---|---|---|
| Sep 2026 | Ivanti patches CVE-2026-12744 and CVE-2026-12745 (CVSS 9.8, insecure deserialization, Neurons for ITSM before 2026.2) | The Hacker News |
| ~1 day before observation (exact date not stated) | Ivanti ships patches for CVE-2026-126124 plus three SQL injection flaws | The Hacker News |
| ~1 day after patch | Previdian observes exploitation attempt on an ITSM honeypot | Previdian via The Hacker News |
| 2026-12-10 | The Hacker News publishes the report | The Hacker News |

## 4. Technical Analysis

### 4.1 Vulnerabilities in the advisory

| CVE | Type | CVSS | Notes |
|---|---|---|---|
| CVE-2026-126124 | Deserialization of untrusted data to RCE | 10.0 | Remote, unauthenticated |
| CVE-2026-126125 | SQL injection | 8.8 | |
| CVE-2026-126126 | SQL injection | 8.8 | |
| CVE-2026-126127 | SQL injection | 8.8 | |

All four were reported to Ivanti by security researcher Mohamed Elawadly.

**Fixed versions:** ITSM 2026.3.1.3 (2026.3 branch); November 2026 Security Patch for on-prem 2025.3, 2025.4, 2026.1 and 2026.2.

### 4.2 Observed attack activity

- **Delivery:** crafted HTTP POST request.
- **Payload format:** JSON-based .NET deserialization payload.
- **Behaviour:** runs Windows commands using PowerShell and makes an outbound HTTP request to an external server.
- **Likely purpose (per researchers):** a verification probe to test whether code execution is possible, not (yet) a full compromise.
- **Target:** a decoy Ivanti ITSM honeypot, so no real organisation is confirmed compromised by this event.

### 4.3 Why a callback probe matters

An outbound request to an attacker-controlled server confirms three things at once: the payload was deserialized, code ran, and the server can reach the internet. It is a cheap, low-noise way to find vulnerable hosts before launching a heavier payload. For defenders, it also means egress traffic from application servers is a high-value signal.

## 5. Assessment and Confidence

| Question | Assessment | Confidence |
|---|---|---|
| Is there real-world exploitation interest in Ivanti ITSM deserialization? | Yes, an attempt was observed | High |
| Was CVE-2026-126124 the target? | Unknown; could instead be CVE-2026-12744/12745 | **Low** |
| Was any real victim compromised by this event? | Not established (honeypot) | High that none is reported |
| Are unpatched ITSM servers at elevated risk? | Yes | Medium-High |

_Analyst note:_ the researchers state public technical information is not yet sufficient to separate the three similar flaws. Treat any claim that this was "exploitation of the CVSS 10.0 bug" as unverified.

## 6. MITRE ATT&CK Mapping (analyst assessment)

| Tactic | Technique | Basis |
|---|---|---|
| Initial Access | T1190 Exploit Public-Facing Application | Crafted POST to ITSM web application |
| Execution | T1059.001 PowerShell | Payload runs commands via PowerShell |
| Command and Control (probe) | T1071.001 Application Layer Protocol: Web | Outbound HTTP request to external server (low confidence; may be verification only) |

## 7. Detection and Defensive Recommendations

**From the source article:**
- Prioritise applying the latest security updates.
- Review for unusual outbound network connections.
- Monitor for unexpected process execution originating from ITSM application servers.

**Analyst additions (my suggestions, validate in your environment):**
- Alert when the ITSM application's worker process spawns a shell or PowerShell (parent-child process anomaly). If hosted on IIS, the process is commonly `w3wp.exe`; verify for your deployment.
- Restrict outbound traffic from ITSM servers to known destinations (egress filtering).
- Reduce exposure: confirm whether the ITSM interface needs to be internet-facing; put it behind a VPN or access proxy where possible.
- Patch the whole vulnerability family, not only the newest CVE.
- Hunt retrospectively: since exploitation can occur before patching, review logs from before the patch date for suspicious POST requests and outbound connections.

## 8. Purple Team Takeaways

1. **Patch-to-exploit window:** measure your own time to patch; assume attackers act within a day.
2. **Honeypots as sensors:** decoys provided the early warning in this case.
3. **Detection testing:** simulate a "web process launches PowerShell and calls out" scenario safely and check whether alerts fire.
4. **Assume breach:** a patch does not tell you whether you were already exploited.
5. **Attribution humility:** record what is unknown alongside what is known.

## 9. Personal Learning Notes

_Fill this section with your own words. It is what makes the case study yours._

- What I studied: Insecure deserialization on PortSwigger Web Security Academy, completing all the labs from tampering with serialized cookies up to custom gadget chains.
- Key lesson from labs: The attacker doesn't upload code; they control the data that decides which objects the app builds, so the app's own code (a gadget chain) does the damage.
- How the labs connect to this case: The labs showed the same root cause the Ivanti payload relies on (untrusted data deserialized without restriction), just in a different format, so recognising the pattern transfers.
- What surprised me: You don't need code execution to cause harm, since simply editing a serialized value or type can break the app's logic.
- What I would investigate next: How .NET JSON serializers handle type information, and building a detection for a web process spawning PowerShell.

## 10. References

- [The Hacker News: Attackers Target Ivanti ITSM Just One Day After Patch Released for CVSS 10.0 RCE Flaw](https://thehackernews.com/2026/12/attackers-target-ivanti-itsm-just-one.html) (2026-12-10)
- Previdian research blog post on the observed exploitation attempts (linked from the article above)
- Ivanti Security Advisory: ITSM Multiple CVEs (linked from the article above)
- [PortSwigger Web Security Academy: Insecure deserialization](https://portswigger.net/web-security/deserialization) (background learning)
