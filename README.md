# Threat Intelligence Case Studies

A growing journal of security case studies, written in the style of a threat intelligence analyst. Each one takes a real, publicly reported incident or vulnerability, breaks it down, and records what I learned from it.

**Focus areas:** web application security, vulnerability exploitation, detection engineering, purple teaming.

> All content is based on public reporting and defensive analysis. This repository contains **no exploit code or working payloads**.

---

## Case Studies

| # | Date | Case | Category | Key concepts |
|---|---|---|---|---|
| 1 | 2026-11 | [TypoPrompting: DNS lookalike-domain lab](case-studies/2026-11-typoprompting-dns-lookalike-lab/README.md) | DNS / Defensive detection | Typosquatting, NSD, Unbound, NXDOMAIN blocking |
| 2 | 2026-12 | [Ivanti ITSM: exploitation attempt one day after a CVSS 10.0 patch](case-studies/2026-12-ivanti-itsm-deserialization-rce/README.md) | Exploitation / RCE | Insecure deserialization, patch-to-exploit window, honeypots |

## Concept Notes

Short reference notes that case studies link to.

| Concept | Note |
|---|---|
| Insecure deserialization | [concepts/insecure-deserialization.md](concepts/insecure-deserialization.md) |

## Repository Layout

```
threat-intel-case-studies/
├── README.md                  <- this index
├── .gitignore
├── templates/
│   └── case-study-template.md <- copy this for each new case
├── concepts/                  <- reusable concept notes
│   └── insecure-deserialization.md
└── case-studies/
    └── YYYY-MM-short-name/    <- one folder per case
        └── README.md
```

## Adding a New Case Study

1. Copy `templates/case-study-template.md` to `case-studies/YYYY-MM-short-name/README.md`.
2. Fill in the sections. Mark anything unconfirmed as such and give a confidence level.
3. Add a row to the table above.
4. Commit with a message like `Add case study: <short name>`.

## About

Written by moglxh. Feedback and corrections welcome via issues.
