# TypoPrompting: DNS Lookalike-Domain Lab

A controlled laboratory reproduction of the DNS component of the TypoPrompting campaign.

This project investigates how typo-generated lookalike domains can direct users to attacker-controlled infrastructure, and demonstrates how DNS monitoring and resolver-level blocking can help detect and disrupt that activity.

### Project overview

| Component | Implementation |
|---|---|
| Authoritative DNS | NSD |
| DNS resolver | Unbound |
| Automation | Python, Bash |
| Test domain | Reserved `.test` namespace |
| Test addresses | Documentation-only IP ranges |
| Defensive control | Query logging, watchlist and NXDOMAIN blocking |

**Key result:** The legitimate name continued resolving, while the generated lookalike returned `NXDOMAIN` after the defensive block was enabled.

**Scope:** DNS-side simulation only. Malicious payloads, malware execution and browser-extension behaviour were not reproduced.

## The case in short
