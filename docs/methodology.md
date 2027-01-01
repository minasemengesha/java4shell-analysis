# Research Methodology — Java4Shell Security Analysis

## 1. Introduction

This document describes the methodology used to investigate Java4Shell (CVE-2026-114938). The research examines the vulnerability's discovery, technical causes, security consequences, system exposure, associated risks, and defensive measures.

The methodology follows the four tasks of the SEng7431 Assignment 2 brief:

1. Evidence collection and incident reconstruction.
2. Technical causes and security consequences.
3. Secure design and risk analysis.
4. Verification and critical judgement.

This is a theoretical security analysis. No exploits are executed, and no real systems are tested.

## 2. Research Approach

The project uses a qualitative, evidence-based research approach. Information is collected from the 15 sources identified in the assignment brief, including official advisories, technical research, cybersecurity reports, threat-intelligence observations, and security standards.

The main methods include:

- Documentary research and source evaluation.
- Timeline and evidence reconstruction.
- Technical vulnerability analysis.
- System exposure and risk assessment.
- Data Flow Diagram (DFD) development.
- STRIDE threat modelling.
- Security control evaluation.
- Verification and detection planning.

Each method supports one or more of the four assignment tasks.

## 3. Evidence Collection and Evaluation

Sources are evaluated based on authority, relevance, publication date, and supporting evidence. Official advisories are prioritized for affected versions and remediation information, while technical research supports the analysis of vulnerability mechanisms and exploitation conditions.

The project uses five evidence classifications:

| Classification | Meaning |
|---|---|
| Confirmed | Supported by authoritative or sufficiently corroborated evidence. |
| Reported | Stated by a source but not independently verified. |
| Disputed | Supported by conflicting accounts or interpretations. |
| Inference | A reasoned conclusion based on available evidence. |
| Assumption | A condition accepted for analysis due to insufficient information. |

Important claims are assessed using these classifications. A reported attack is not automatically considered a successful compromise, and a demonstrated exploit does not prove that an organization was compromised.

## 4. Task 1 — Evidence and Incident Reconstruction

The investigation reconstructs the discovery, disclosure, exploitation research, and remediation history chronologically, from the initial crash report through the assignment submission date.

Each timeline entry identifies the event date, available evidence, supporting source, and what defenders could reasonably have known at that time.

The six assignment claims are evaluated individually, covering remote code execution, service crashes, exploitation in the wild, AI-assisted discovery, affected Java versions, and the effectiveness of JVM mitigation options.

The analysis also distinguishes between a vulnerability, a threat, a risk, an attempted attack, and a confirmed security incident.

## 5. Task 2 — Technical Causes and Security Consequences

The technical analysis examines how attacker-controlled Base64 input can trigger integer underflow and an out-of-bounds heap write in the vulnerable Java runtime.

It considers the roles of the HotSpot JVM, JIT compilation, processor-specific Base64 intrinsics, and incorrect handling of padded input. CWE-191 (Integer Underflow) and CWE-122 (Heap-based Buffer Overflow) are used to classify the underlying weakness and its consequence.

The investigation also evaluates Java memory-safety protections, array bounds checking, ASLR, DEP/NX, and processor-specific testing limitations.

Finally, the potential effects are assessed against confidentiality, integrity, availability, and accountability, including the risks of processing untrusted input before authentication.

## 6. Task 3 — Secure Design and Risk Analysis

The project assesses the five university systems provided in the assignment scenario. Each system is evaluated according to:

- Java runtime version and vulnerability status.
- Processor architecture and relevant CPU capabilities.
- Whether the vulnerable Base64 intrinsic is active.
- Whether attacker-controlled input can reach the decoder.

Based on the available information, each system is classified as exposed to remote code execution, exposed to crashes only, not exposed, or undetermined.

Risk assessment follows NIST SP 800-30 and considers likelihood, impact, system importance, exposure conditions, remediation, and residual risk. Unknown configurations are documented rather than assumed to be safe.

A Data Flow Diagram is developed for the Keycloak authentication system (S1), showing the browser, reverse proxy, authentication service, database, data flows, and trust boundaries.

STRIDE threat modelling is then applied to identify spoofing, tampering, repudiation, information disclosure, denial of service, and elevation-of-privilege threats.

Finally, interim and long-term security controls are evaluated, including JVM workarounds, input validation, monitoring, patch management, runtime inventory, least privilege, and defence in depth.

## 7. Task 4 — Verification and Critical Judgement

A written verification plan defines at least six checks covering:

1. Identifying Java installations and bundled runtimes.
2. Confirming that patched versions are running.
3. Checking processor capabilities.
4. Verifying required JVM workarounds.
5. Monitoring suspicious requests and service crashes.
6. Planning security regression and fuzz testing.

Each check describes its purpose, proposed method, expected secure result, and observable evidence.

The project also evaluates vulnerability-handling practices using NIST SP 800-218, considering the discovery, reporting, investigation, remediation, and disclosure process.

Severity assessments, exploitability, remediation priorities, and available exposure estimates are compared to support the final security judgement.

No exploit or vulnerability test is executed as part of this assignment.

## 8. Limitations

The analysis depends on publicly available sources and the information supplied in the assignment scenario. Some system configurations and vendor-specific details remain unknown. Therefore, certain exposure and risk conclusions are estimates rather than confirmed operational findings.

The project provides a research-based security assessment and does not claim to establish whether any real organization has been compromised.

## 9. Conclusion

This methodology provides a structured approach to investigating Java4Shell through evidence evaluation, technical analysis, risk assessment, threat modelling, and verification planning. It ensures that conclusions are supported by available evidence while clearly identifying uncertainty and limitations.