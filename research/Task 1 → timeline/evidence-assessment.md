# Java4Shell Evidence-Status Assessment

## 1. Purpose

This document evaluates six claims about Java4Shell (CVE-2026-114938) identified in Task 1(b) of the assignment. Each claim is assigned an evidence status, justified using the supplied sources, and accompanied by an explanation of what additional evidence could change its status.

The assessment distinguishes between a researcher's reported demonstration, independently corroborated technical findings, observed attack attempts and confirmed successful exploitation.

## 2. Evidence-status table

| No. | Claim | Evidence status | Justification | Evidence that could change the status |
|---|---|---|---|---|
| 1 | The flaw allows remote code execution before login. | **Reported** | Calif reports demonstrating pre-authentication remote code execution in test environments and sending Oracle exploits targeting Jenkins and Keycloak [1]. However, this is primarily the discoverer's account. The assignment does not establish independent laboratory reproduction of the RCE. OX Security reports that independent reproduction of RCE had not occurred as of 18 November [9]. | Independent reproduction by a separate security laboratory, with documented conditions, technical evidence and confirmation that code execution occurs before authentication. |
| 2 | Crashing a vulnerable service is easy. | **Confirmed** | The assignment states that independent analysts agree that causing a denial-of-service crash is easy once an attacker can reach the vulnerable decoder [7], [9]. This is different from achieving remote code execution, which requires more complex heap manipulation and memory-address disclosure. The claim is limited to systems satisfying the relevant exposure conditions. | Evidence showing that the reported crash cannot be reliably reproduced under the stated vulnerable conditions, or independent testing demonstrating that additional requirements make the crash substantially harder than currently described. |
| 3 | The flaw has been exploited in the wild. | **Disputed** | SecurityWeek and GreyNoise report probing and attack-shaped requests after public disclosure, including more than 150 requests from five addresses by early 19 November [8], [10]. However, the assignment explicitly states that no successful compromise had been confirmed. Attempts to exploit a vulnerability do not prove that an attacker successfully compromised a system. | Credible incident-response reports, forensic evidence, affected-organisation confirmation or independently verified indicators demonstrating successful exploitation and its consequences. |
| 4 | An AI assistant found the flaw in about one hour. | **Reported** | Calif states that researcher Quang Luong discovered the vulnerability with assistance from an AI coding assistant in approximately one hour [1]. This is the discoverer's own account and has not been independently verified according to the assignment [1]. | Independent documentation of the discovery process, including timestamps, experiment records and reproducible evidence showing the AI assistant's contribution. |
| 5 | Standard Java 8 and Java 11 are unaffected. | **Confirmed** | The assignment's affected-build table identifies standard Java 8 and Java 11 as not affected [5], [6]. However, the Java 8 qualification matters: Oracle Java 8 Enterprise Performance Pack is listed as affected at specified builds. Therefore, the claim applies to standard Java 8, not every product or distribution associated with Java 8. | An updated vendor advisory or reliable technical analysis identifying affected standard Java 8 or Java 11 builds, or showing that the stated distinction between standard Java 8 and Enterprise Performance Pack is incorrect. |
| 6 | `-XX:-UseBASE64Intrinsics` on its own disables the vulnerable code. | **Disputed** | Calif lists `-XX:-UseBASE64Intrinsics` as a workaround [1]. However, VulnCheck reports that the option must be preceded by `-XX:+UnlockDiagnosticVMOptions` [7]. The supplied sources therefore do not support confidently claiming that the option works on its own in all relevant environments. | Clear vendor documentation or independently verified test evidence demonstrating whether the option works without the additional diagnostic unlock option across the affected Java builds. |

## 3. Discussion of important distinctions

### 3.1 Remote code execution versus denial of service

The most important distinction is between the ability to crash a vulnerable service and the ability to execute code remotely.

The assignment describes denial of service as relatively easy once the vulnerable decoder is reachable. Remote code execution is more difficult because it requires additional steps, including arranging heap memory and obtaining memory-address information [7], [9].

Therefore, evidence supporting the crash claim should not automatically be treated as proof of the RCE claim. Calif reports successful RCE demonstrations in test environments, but the assignment also records the lack of independent laboratory reproduction as of 18 November [1], [9].

### 3.2 Exploitation attempts versus confirmed compromise

The reported activity after 17 November demonstrates that attackers were probing for the vulnerability. However, an attack-shaped request in a sensor or honeypot is not equivalent to a successful intrusion into an organisation's production system.

A confirmed compromise would require stronger evidence, such as verified unauthorised code execution, forensic traces of malicious activity, or confirmation from the affected organisation.

Until such evidence is available, the claim that the vulnerability has been successfully exploited in the wild should not be presented as an established fact.

### 3.3 The limits of the Java version claim

The statement that standard Java 8 and Java 11 are unaffected must be read within the scope of the assignment's affected-build table [5], [6]. It does not mean that every Java 8-labelled product is safe. The Oracle Java 8 Enterprise Performance Pack is a specific exception listed in the brief.

Organisations should therefore identify the exact runtime distribution and build rather than relying only on the major Java version number.

### 3.4 The workaround must be verified

The difference between Calif's and VulnCheck's instructions illustrates why security workarounds should not be copied without checking their requirements.

If the diagnostic unlock option is required, using only `-XX:-UseBASE64Intrinsics` may fail to disable the vulnerable code path. The workaround should be verified through approved configuration evidence and vendor guidance. This assessment is a documentation exercise; it does not require running Java4Shell exploits or testing against live systems.

## 4. Overall assessment

The six claims do not have equal levels of certainty. The evidence supports the ease of causing a crash and the stated unaffected status of standard Java 8 and Java 11 within the assignment's qualifications. Calif reports pre-authentication RCE and AI-assisted discovery, but those claims should remain attributed to the researcher. Reports of probing do not establish successful exploitation, and the standalone effectiveness of the JVM workaround remains uncertain because the sources differ.

The main lesson is that security assessments must distinguish technical possibility, reported demonstrations, independent corroboration and confirmed real-world incidents. Using precise evidence labels prevents exaggerated conclusions and supports more defensible security decisions.

## 5. References

[1] Q. Luong, “Java4Shell: Write once, RCE everywhere,” Calif, 17 Nov. 2026; timeline added 19 Nov. 2026. https://calif.io/java4shell

[5] Canadian Centre for Cyber Security, “AL26-029: Critical vulnerability impacting Oracle Java – CVE-2026-114938,” Government of Canada, 17 Nov. 2026. https://cyber.gc.ca/en/alerts-advisories/al26-029-critical-vulnerability-impacting-oracle-java-cve-2026-114938

[6] watchTowr, “Frequently asked questions about the Java remote code execution vulnerability (Java4Shell CVE-2026-114938),” 17 Nov. 2026, updated 22 Nov. 2026. https://watchtowr.com/intelligence/java4shell-cve-2026-114938-faq/

[7] C. Condon, “Java4Shell CVE-2026-114938: Fine, I guess we'll do this again,” VulnCheck, 17 Nov. 2026. https://www.vulncheck.com/blog/java4shell

[8] E. Kovacs, “Java4Shell exploitation attempts begin as vendors rush out advisories,” SecurityWeek, 19 Nov. 2026. https://www.securityweek.com/java4shell-exploitation-attempts-begin-as-vendors-rush-out-advisories/

[9] OX Security, “Java4Shell (CVE-2026-114938): Easy to crash, hard to exploit — less than 0.12% of JVMs estimated at risk of RCE,” Nov. 2026 (data as of 18 Nov. 2026). https://www.ox.security/blog/java4shell-cve-2026-114938-rce-risk/

[10] GreyNoise, “Java4Shell (CVE-2026-114938) activity,” live dashboard. Record the date consulted when using the dashboard. https://java4shell.events.greynoise.io/