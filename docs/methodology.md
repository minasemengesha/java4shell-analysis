# Research Methodology — Java4Shell Security Analysis

## 1. Introduction

This document describes the methodology used to investigate Java4Shell (CVE-2026-114938). It establishes a structured approach for collecting and evaluating evidence, understanding the vulnerability's technical mechanism, assessing system exposure, identifying security threats, prioritizing risks, and developing defensive recommendations.

The methodology follows the four main tasks of the SEng7431 Assignment 2 brief:

1. Evidence and reconstruction.
2. Technical causes and security consequences.
3. Secure design and risk analysis.
4. Verification and critical judgement.

The project is a theoretical security analysis. It does not involve executing exploits, testing real vulnerable systems, or conducting unauthorized security activities.

## 2. Research Approach

The project uses a qualitative, evidence-based security research approach.

Information is collected from the sources listed in `references/references.md`, including official security advisories, vulnerability research, cybersecurity reports, threat-intelligence observations, and security standards.

The analysis combines the following methods:

- Documentary research and source evaluation.
- Chronological event reconstruction.
- Technical vulnerability analysis.
- Evidence classification.
- System exposure assessment.
- Data Flow Diagram (DFD) development.
- STRIDE threat modelling.
- Risk assessment based on NIST SP 800-30.
- Security control evaluation.
- Written verification and detection planning.

Each method addresses a specific part of the assignment and contributes to the overall assessment.

## 3. Evidence Collection and Evaluation

### 3.1 Source Collection

The investigation uses the 15 sources identified in the assignment brief.

Sources are considered according to their relevance, authority, publication date, and relationship to the claims being investigated.

The following source categories are used:

| Source Category | Purpose |
|---|---|
| Official advisories | Identify published vulnerability information, affected versions, and recommended remediation. |
| Security research | Understand the technical mechanism, exploitation conditions, and security implications. |
| Government security alerts | Examine security warnings, severity assessments, and defensive recommendations. |
| Cybersecurity news | Establish reported exploitation attempts and vendor responses. |
| Threat-intelligence observations | Examine publicly reported scanning and suspicious activity. |
| Security standards and classifications | Apply established vulnerability classifications and security practices. |

The project gives particular attention to primary advisories and technical evidence when evaluating important claims.

### 3.2 Evidence Classification

To avoid treating every statement as an established fact, the project uses the five evidence categories specified in the assignment.

| Classification | Meaning | Application |
|---|---|---|
| Confirmed | Supported by authoritative or sufficiently corroborated evidence. | Published patch information or an official advisory. |
| Reported | A claim made by a particular source that has not been independently corroborated. | A researcher's account of discovering the vulnerability with an AI assistant. |
| Disputed | Sources provide conflicting accounts or interpretations. | Differences in technical assessments or vulnerability severity. |
| Inference | A reasoned conclusion derived from available evidence. | Assessing the potential risk of a system based on its runtime and exposure conditions. |
| Assumption | A condition accepted for analysis because sufficient evidence is unavailable. | An explicitly stated assumption about an unknown vendor appliance configuration. |

Every important claim is evaluated using its supporting evidence and limitations.

A reported exploitation attempt is not automatically classified as a successful compromise. Similarly, a demonstrated exploit in a test environment does not establish that an organization has been compromised.

### 3.3 Source Reliability

Sources are not treated as equally authoritative for every type of claim.

Official advisories are prioritized for published patch information and affected versions. Technical research is used to understand vulnerability mechanisms and exploit conditions. News and threat-intelligence sources provide context about observed activity but are not treated as proof of successful intrusion without supporting evidence.

Live sources are associated with their actual consultation dates where applicable.

## 4. Task 1 — Evidence and Reconstruction

### 4.1 Timeline Reconstruction

The discovery, disclosure, and remediation history is reconstructed chronologically, beginning on 9 June 2026 and continuing through the report submission date.

Each timeline entry records:

- Event date.
- Date the information became publicly available, where known.
- Description of the event.
- Supporting source.
- Source type.
- What defenders could reasonably have known at that stage.

The timeline is divided into phases to distinguish the initial crash report, technical investigation, exploitation research, public disclosure, and post-disclosure response.

This approach helps evaluate how knowledge of the vulnerability changed over time.

### 4.2 Evidence-Status Assessment

The six claims identified in the assignment are evaluated individually:

1. Remote code execution before authentication.
2. Ease of crashing a vulnerable service.
3. Exploitation in the wild.
4. Discovery using an AI assistant in approximately one hour.
5. Whether standard Java 8 and Java 11 are unaffected.
6. Whether `-XX:-UseBASE64Intrinsics` alone disables the vulnerable code.

For each claim, the analysis records its evidence classification, supporting sources, justification, and the type of additional evidence that could change its classification.

### 4.3 Vulnerability, Threat, Risk, and Incident

The analysis applies the Week 1 definitions of threat, vulnerability, risk, and incident to distinguish a vulnerable system from an attempted attack and a confirmed security compromise.

It also identifies observable evidence that would support a conclusion that an exploitation attempt resulted in an actual compromise.

## 5. Task 2 — Technical Causes and Security Consequences

### 5.1 Technical Root-Cause Analysis

The vulnerability is examined by tracing the sequence from attacker-controlled Base64 input to potential heap memory corruption.

The analysis considers:

- The role of the HotSpot JVM and JIT compilation.
- Processor-specific Base64 intrinsics.
- The handling of padded Base64 input.
- Integer underflow in the decoding process.
- Corruption of the destination pointer and write mask.
- The resulting out-of-bounds write.
- Why rejecting invalid input after the write does not undo the memory corruption.

CWE-191 (Integer Underflow) and CWE-122 (Heap-based Buffer Overflow) are used to explain the relationship between the underlying cause and its memory-corruption consequence.

### 5.2 Memory Safety and Runtime Defences

The investigation examines why Java's usual memory-safety protections do not necessarily prevent a defect inside a processor-specific intrinsic.

The analysis considers:

- Array bounds checking.
- JIT compilation and intrinsic execution.
- The trusted computing base.
- Address Space Layout Randomization (ASLR).
- Data Execution Prevention (DEP/NX).
- Memory-safe language protections.
- Processor-specific testing limitations.

These concepts are evaluated in relation to denial of service and the more difficult conditions required for reliable remote code execution.

### 5.3 Security Goals

The consequences are evaluated against the following security goals:

| Security Goal | Analytical Focus |
|---|---|
| Confidentiality | Potential exposure of memory contents or sensitive information. |
| Integrity | Potential corruption or unauthorized modification of memory and application state. |
| Availability | Service crashes and denial of service. |
| Accountability | Difficulties in establishing what occurred through available logs and monitoring evidence. |

The analysis also considers how processing untrusted input before authentication expands the attack surface and why client-side TLS scenarios mean the exposure is not limited to internet-facing servers.

## 6. Task 3 — Secure Design and Risk Analysis

### 6.1 System Exposure Assessment

The project uses the five-system university scenario supplied in the assignment brief.

Each system is assessed against the following exposure conditions:

1. Whether it uses a vulnerable Java build.
2. Whether its processor is x86-64 and supports AVX-512 VBMI.
3. Whether the vulnerable decoder has been JIT-compiled.
4. Whether attacker-controlled input can reach `java.util.Base64`.

The assessment distinguishes four possible outcomes:

- Exposed to remote code execution.
- Exposed to crashes only.
- Not exposed.
- Cannot be determined.

The conclusion for each system must account for all relevant conditions rather than relying only on its Java version or internet accessibility.

### 6.2 Risk Assessment

The project uses the risk assessment approach associated with NIST SP 800-30.

For each system, the risk register considers:

- System identification.
- Relevant threat and vulnerability conditions.
- Likelihood of exploitation.
- Potential impact.
- Overall risk judgement.
- Recommended remediation.
- Remaining uncertainty and residual risk.

The five systems are then prioritized for remediation using their exposure conditions, operational importance, accessibility, and potential consequences.

Unknown information is explicitly documented rather than silently treated as evidence of safety.

### 6.3 Data Flow Diagram

A Data Flow Diagram is developed for the Keycloak single sign-on system (S1).

The diagram represents the login request through the following components:

1. User's browser.
2. Reverse proxy.
3. Keycloak authentication service.
4. Database.

It identifies the relevant data flows, processes, data stores, and trust boundaries.

The Base64 decoding location is marked relative to the authentication decision so that the analysis can show whether attacker-controlled input reaches the vulnerable decoder before authentication is completed.

### 6.4 STRIDE Threat Modelling

STRIDE is applied to the relevant authentication data flow and its trust boundaries.

The analysis considers:

- Spoofing.
- Tampering.
- Repudiation.
- Information Disclosure.
- Denial of Service.
- Elevation of Privilege.

The most serious threats are selected according to their relevance to the vulnerability, potential impact, and exposure conditions.

### 6.5 Security Controls

Security controls are evaluated for two periods:

**Interim controls**

Measures intended to reduce exposure while permanent patches are not yet available or cannot immediately be deployed.

Examples include:

- Applying appropriate JVM workaround options.
- Validating Base64 input and enforcing input-size limits.
- Restricting unauthenticated access.
- Applying network isolation where appropriate.
- Monitoring suspicious requests and service crashes.

**Long-term controls**

Measures intended to improve the organization's security posture beyond the immediate vulnerability.

Examples include:

- Maintaining an accurate Java runtime inventory.
- Applying vendor security updates.
- Managing bundled Java runtimes.
- Reviewing authentication and input-processing boundaries.
- Improving security regression testing.
- Applying defence in depth, least privilege, fail-safe defaults, and secure defaults.

At least three Week 3 secure design principles are applied. The analysis also considers operational trade-offs, possible control failures, and residual risk, particularly for S5, the vendor appliance.

## 7. Task 4 — Verification and Critical Judgement

### 7.1 Written Verification Plan

The project develops a written verification and detection plan containing at least six checks.

Each check includes:

- Purpose.
- Proposed method.
- Expected secure result.
- Observable evidence of success.

The plan covers:

1. Identifying all Java installations, including bundled runtimes and container environments.
2. Confirming that the patched runtime is the version actually running.
3. Confirming processor capabilities on each host.
4. Verifying that an interim JVM workaround is in effect where required.
5. Detecting suspicious exploitation attempts and service crashes.
6. Proposing security regression or fuzz testing to identify similar defects.

The proposed regression-testing measure is evaluated in terms of its ability to detect invalid boundary conditions, processor-specific behavior, and memory-safety failures that ordinary testing may miss.

No exploit, trigger, or vulnerability test is executed as part of this assignment.

### 7.2 Vulnerability-Handling Evaluation

The analysis examines the period between the June crash report, the September proposed fix, the October exploitation demonstration, and the November public disclosure.

NIST SP 800-218 (Secure Software Development Framework) provides the framework for discussing vulnerability reporting, investigation, remediation, and response practices.

The evaluation considers both the information available at the time and the potential weaknesses in the vulnerability-handling process.

### 7.3 Severity and Remediation Judgement

The project compares the different severity assessments and the OX Security estimate of the proportion of JVM environments exposed to remote code execution.

Rather than relying on a single severity score, the analysis considers:

- Technical exploitability