# TIS — Penetration Testing & Vulnerability Assessment

> A structured penetration-testing and vulnerability-assessment study of three isolated Hack The Box environments: **Cap, Interpreter, and NanoCorp**.

![Security](https://img.shields.io/badge/Focus-Cybersecurity-red)
![Platform](https://img.shields.io/badge/Platform-Hack%20The%20Box-green)
![Linux](https://img.shields.io/badge/Linux-Security-black)
![Windows](https://img.shields.io/badge/Windows-Active%20Directory-blue)

---

## Overview

This project documents a hands-on penetration-testing exercise performed against three intentionally vulnerable **Hack The Box** environments.

The assessment progresses from a relatively simple Linux web-application compromise to exploitation of a vulnerable third-party service and finally to a complex **Windows Active Directory** attack chain.

The objective was not only to obtain system access, but to understand:

- How vulnerabilities are discovered
- How seemingly isolated weaknesses can be chained
- How network and application-layer vulnerabilities lead to system compromise
- How misconfigurations affect overall security posture
- How the identified vulnerabilities can be mitigated

The three environments examined were:

| Machine | OS | Difficulty | Primary Attack Path |
|---|---|---|---|
| **Cap** | Linux | Easy | IDOR → PCAP Analysis → Credential Reuse → Linux Privilege Escalation |
| **Interpreter** | Linux | Medium | Mirth Connect RCE → Credential Analysis → Unsafe Python Evaluation |
| **NanoCorp** | Windows | Hard | Client-Side Vulnerability → NTLM Relay → Active Directory Abuse → Privilege Escalation |

The attack paths and assessment findings are documented in detail in the accompanying report.

---

## Objectives

The assessment focused on the following objectives:

1. Perform reconnaissance and identify exposed services.
2. Enumerate application and network attack surfaces.
3. Identify vulnerabilities and insecure configurations.
4. Validate vulnerabilities through controlled exploitation.
5. Analyze post-exploitation opportunities.
6. Investigate privilege-escalation paths.
7. Understand lateral movement and Active Directory attack chains.
8. Document root causes, security impact, and remediation strategies.

---

# Methodology

The assessment followed a structured penetration-testing workflow:

```text
Reconnaissance
      ↓
Service Enumeration
      ↓
Vulnerability Analysis
      ↓
Initial Access
      ↓
Post-Exploitation
      ↓
Credential Analysis
      ↓
Lateral Movement
      ↓
Privilege Escalation
      ↓
Impact Assessment
      ↓
Remediation
