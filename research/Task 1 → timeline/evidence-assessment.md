# Java4Shell Evidence-Status Assessment

## 1. Purpose

This document evaluates six claims about Java4Shell (CVE-2026-114938) identified in Task 1(b). Each claim is assigned an evidence status, supported by the supplied sources, and accompanied by an explanation of what additional evidence could change its status.

The assessment distinguishes between reported demonstrations, independently corroborated findings, observed attack attempts, and confirmed successful exploitation.

## 2. Evidence-status table

| No. | Claim | Evidence status | Justification | Evidence that could change the status |
|---|---|---|---|---|
| 1 | The flaw allows remote code execution before login. | **Reported** | Calif reports pre-authentication RCE demonstrations in test environments and sending Oracle exploits targeting Jenkins and Keycloak [1]. However, these claims are primarily based on the researcher's account. OX Security reports that independent RCE reproduction had not occurred as of 18 November [9]. | Independent laboratory reproduction with documented conditions and technical evidence confirming code execution before authentication. |
| 2 | Crashing a vulnerable service is easy. | **Confirmed** | The supplied sources indicate that causing a denial-of-service crash is relatively easy once an attacker can reach the vulnerable decoder [7], [9]. This differs from RCE, which requires more complex heap manipulation and memory-address disclosure. The claim applies only to systems meeting the relevant exposure conditions. | Independent testing showing that the reported crash cannot be reliably reproduced or requires additional conditions. |
| 3 | The flaw has been exploited in the wild. | **Disputed** | SecurityWeek and GreyNoise report probing and attack-shaped requests after public disclosure, including more than 150 requests from five addresses by early 19 November [8], [10]. However, the assignment does not establish a confirmed successful compromise. Exploitation attempts do not prove that an attacker compromised a system. | Credible incident-response reports, forensic evidence, or affected-organisation confirmation demonstrating successful exploitation. |
| 4 | An AI assistant found the flaw in about one hour. | **Reported** | Calif states that researcher Quang Luong discovered the vulnerability with assistance from an AI coding assistant in approximately one hour [1]. This account has not been independently verified. | Independent documentation of the discovery process, including timestamps, experiment records, and evidence of the AI assistant's contribution. |
| 5 | Standard Java 8 and Java 11 are unaffected. | **Confirmed** | The assignment's affected-build table identifies standard Java 8 and Java 11 as unaffected [5], [6]. However, Oracle Java 8 Enterprise Performance Pack is listed as affected at specified builds. Therefore, this claim applies to standard Java 8, not every Java 8-related product. | Updated vendor advisories or reliable technical analysis identifying affected standard Java 8 or Java 11 builds. |
| 6 | `-XX:-UseBASE64Intrinsics` on its own disables the vulnerable code. | **Disputed** | Calif lists `-XX:-UseBASE64Intrinsics` as a workaround [1]. However, VulnCheck reports that the option must be preceded by `-XX:+UnlockDiagnosticVMOptions` [7]. The supplied sources therefore do not establish that the option works independently in all relevant environments. | Vendor documentation or independent testing confirming whether the option works without the diagnostic unlock option across affected Java builds. |

## 3. Discussion of important distinctions

### 3.1 Remote code execution versus denial of service

The most important distinction is between crashing a vulnerable service and executing code remotely.

The supplied sources describe denial of service as relatively easy once the vulnerable decoder is reachable. RCE is more difficult because it requires additional steps, including arranging heap memory and obtaining memory-address information [7], [9].

Evidence supporting the crash claim should therefore not automatically be treated as proof of RCE. Calif reports successful RCE demonstrations in test environments, but independent reproduction had not been established as of 18 November [1], [9].

### 3.2 Exploitation attempts versus confirmed compromise

Reported activity after public disclosure demonstrates that attackers were probing for the vulnerability. However, an attack-shaped request detected by a sensor or honeypot is not equivalent to a successful intrusion into an organisation's production system.

A confirmed compromise requires stronger evidence, such as verified unauthorised code execution, forensic traces, or confirmation from an affected organisation.

Until such evidence is available, successful exploitation in the wild should not be presented as an established fact.

### 3.3 The limits of the Java version claim

The statement that standard Java 8 and Java 11 are unaffected must be interpreted within the scope of the assignment's affected-build table [5], [6].

It does not mean that every Java 8-labelled product is safe. Oracle Java 8 Enterprise Performance Pack is a specific exception identified in the supplied information.

Organisations should therefore identify the exact runtime distribution and build rather than relying only on the major Java version.

### 3.4 The workaround must be verified

The difference between Calif's and VulnCheck's instructions demonstrates why security workarounds should be checked before implementation.

If the diagnostic unlock option is required, using only `-XX:-UseBASE64Intrinsics` may not disable the vulnerable code path. The workaround should be verified against vendor guidance and approved configuration evidence.

This assessment is a documentation exercise and does not require running exploits or testing against live systems.

## 4. Overall assessment

The six claims have different levels of certainty. The evidence supports the relative ease of causing a crash and the unaffected status of standard Java 8 and Java 11 within the assignment's stated qualifications.

Calif reports pre-authentication RCE and AI-assisted discovery, but these claims should remain attributed to the researcher. Reports of probing do not establish successful exploitation, while the standalone effectiveness of the JVM workaround remains uncertain because the supplied sources differ.

The main lesson is that security assessments must distinguish technical possibility, reported demonstrations, independent corroboration, and confirmed real-world incidents. Applying precise evidence labels prevents exaggerated conclusions and supports defensible security decisions.