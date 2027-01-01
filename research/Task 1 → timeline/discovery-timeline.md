# Java4Shell Discovery, Disclosure and Response Timeline

## 1. Purpose

This timeline reconstructs the discovery, disclosure and response to Java4Shell (CVE-2026-114938) from 9 June to the assignment submission date, 30 November 2026. It distinguishes event dates from public disclosure dates and identifies what defenders could reasonably have known during each phase.

The timeline is based on the assignment's case background and identified sources, particularly Calif [1], Oracle [2], OpenJDK [3], CISA [4], the Canadian Centre for Cyber Security [5], watchTowr [6], VulnCheck [7], SecurityWeek [8], OX Security [9] and GreyNoise [10].

## 2. Discovery and Response Timeline

| Event date | Public availability | Event | Source |
|---|---|---|---|
| 9 June 2026 | Public accessibility not established. | A Java user encounters a crash during normal use and opens a support issue with Adoptium. At this stage, the issue is presented as a crash, not a demonstrated security vulnerability. | Calif [1] |
| 8–9 September 2026 | Reproducer described as posted on these dates. | The user posts a reproducer. An OpenJDK contributor identifies the root cause and proposes a fix. The pull request is later closed without being merged. | Calif [1] |
| 24 October 2026 | Privately reported to Oracle. | Calif researcher Quang Luong independently discovers the flaw with assistance from an AI coding assistant and reports it to Oracle with a working exploit. | Calif [1] |
| 31 October 2026 | Privately reported to Oracle. | Calif sends Oracle pre-authentication exploits targeting Jenkins and Keycloak, demonstrating potential exploitation before login. | Calif [1] |
| 13 November 2026 | Private communication. | Oracle informs Calif that the fix will be released on 17 November. | Calif [1] |
| 17 November 2026 | Public disclosure. | Oracle publishes its November Critical Patch Update, OpenJDK publishes a vulnerability advisory, Calif publishes its technical analysis, and CISA and the Canadian Centre for Cyber Security issue alerts. | Calif [1], Oracle [2], OpenJDK [3], CISA [4], Canadian Centre [5] |
| 18–19 November 2026 | Public reporting. | Researchers and monitoring organisations report probing and exploitation attempts. SecurityWeek reports more than 150 attack-shaped requests from five addresses recorded by GreyNoise. No successful intrusion is established by the supplied evidence. | SecurityWeek [8], GreyNoise [10] |
| 18–19 November 2026 | Public vendor advisories. | Vendors publish product-specific advisories. Red Hat rates the flaw Critical, while Elastic, Cisco, Siemens, Atlassian, Jenkins and Keycloak describe product impacts or mitigations. | SecurityWeek [8] |
| 30 November 2026 — submission cutoff | No additional event established by the assignment brief. | The latest stated position is that no successful compromise has been confirmed and the vulnerability is not listed in CISA's Known Exploited Vulnerabilities catalogue. | Assignment brief, Sections 3.1 and 3.6; watchTowr [6], SecurityWeek [8], GreyNoise [10] |

## 3. Phases of Defender Knowledge

### Phase 1: Initial Crash Report — June 2026

During June, defenders could know that a Java application had experienced a crash during normal use. A support issue had been opened with Adoptium, but the available information does not establish that the issue was recognised as a security vulnerability.

A crash alone does not demonstrate attacker-controlled memory corruption or remote code execution.

### Phase 2: Reproducer and Proposed Fix — September 2026

A crash reproducer was posted, and an OpenJDK contributor identified the underlying cause and proposed a fix.

However, the assignment does not establish that remote exploitation had been demonstrated at this stage. The proposed pull request was later closed without being merged. The reason is unknown, so assigning blame would be speculation.

### Phase 3: Security Exploitation Demonstrated Privately — October 2026

On 24 October, the Calif researcher independently found the flaw and reported it to Oracle with a working exploit. On 31 October, Calif also supplied pre-authentication exploits for Jenkins and Keycloak.

At this stage, Oracle had received evidence of a serious security problem. However, these communications were private, meaning ordinary external defenders could not necessarily have known about the exploit.

### Phase 4: Coordinated Disclosure and Patch — 13–17 November 2026

On 13 November, Oracle informed Calif that a fix would be released on 17 November. On that date, the vulnerability became publicly disclosed through vendor advisories, technical research and government cybersecurity alerts.

Defenders could then identify affected Java runtimes and processors and apply patches or temporary mitigations. The primary remediation was to install a fixed runtime and restart the affected application.

### Phase 5: Post-Disclosure Monitoring — 18–30 November 2026

After disclosure, monitoring organisations observed attack-shaped requests and probing activity. Vendors also published product-specific advisories and mitigation recommendations.

These observations demonstrate attempts to investigate or exploit the vulnerability, but they do not independently prove successful compromise. According to the evidence summarised in the assignment, no successful intrusion had been confirmed by the reporting cutoff.

## 4. How Long Was the Flaw Publicly Visible Before It Was Fixed?

The first reported crash occurred on 9 June 2026, while public disclosure and the announced fix occurred on 17 November 2026. This represents approximately five months, or 161 days, between the initial crash report and the public patch release.

However, these dates must be interpreted carefully. The June report concerned a crash, not a publicly established remote-code-execution vulnerability. The September reproducer and proposed fix increased technical understanding, but the assignment does not show that the security implications were publicly established at that time.

The vulnerability's security significance became publicly clear on 17 November, the same date as public disclosure and the patch release.

Therefore, it is more accurate to say that the **crash symptom was reported months before the security vulnerability was publicly disclosed**, rather than claiming that a confirmed public RCE vulnerability remained unpatched for five months.

## 5. Why Was It Not Treated as a Security Issue Earlier?

Several factors help explain the difference between the early reports and the later security response:

1. **The initial symptom was a crash.** A crash can indicate a reliability problem, but it does not automatically prove that an attacker can exploit the issue.

2. **The security impact was not yet demonstrated.** The assignment identifies the working exploit reported to Oracle on 24 October as a major change in understanding the flaw.

3. **The vulnerable code was a specialised JVM intrinsic.** The issue involved processor-specific optimised code rather than an ordinary Java application-level error. Its impact depended on conditions including the Java build, processor features, intrinsic execution and attacker-controlled input reaching the decoder.

4. **The early proposed fix was not merged.** The September pull request was closed, but the assignment does not explain why. It is therefore not possible to conclude that the delay resulted from negligence or deliberate disregard of a known security risk.

5. **Exploitability required further investigation.** Demonstrating a crash is different from demonstrating heap corruption, information disclosure or remote code execution. Calif's October work supplied stronger evidence of the security consequences.

Overall, the timeline shows why vulnerability handling should not rely only on the initial appearance of a bug. A crash report may deserve further investigation, particularly in low-level runtime code that processes untrusted input. However, conclusions about the handling process must be based on evidence rather than assumptions.

## 6. Evidence Limitations

- The assignment provides a retrospective timeline from Calif [1], but independent public timestamps are not available for every early event.
- The public accessibility of the June support issue is not established. Its opening date should not automatically be treated as a verified public-disclosure date.
- The assignment does not explain why the September pull request was closed.
- Private reports to Oracle in October and November should not be treated as information available to all defenders.
- Probing and attack-shaped requests after disclosure must be distinguished from confirmed successful exploitation.
- The latest general status in the assignment brief is dated 23 November 2026. The 30 November submission cutoff does not itself establish that the status remained unchanged after 23 November.