# Java4Shell Discovery, Disclosure and Response Timeline

## 1. Purpose

This timeline reconstructs the discovery, disclosure and response to Java4Shell (CVE-2026-114938) from 9 June to the assignment submission date, 30 November 2026. It distinguishes the date an event occurred from the date information became publicly available. It also identifies what defenders could reasonably have known during each phase.

The timeline is based primarily on the assignment's case background and the sources it identifies, particularly Calif [1], Oracle [2], OpenJDK [3], CISA [4], the Canadian Centre for Cyber Security [5], watchTowr [6], VulnCheck [7], SecurityWeek [8], OX Security [9] and GreyNoise [10].

## 2. Discovery and response timeline

| Event date | Date it became public | Event | Source and source type |
|---|---|---|---|
| 9 June 2026 | 9 June is the date the support issue was opened; the brief does not establish when or whether it became publicly accessible. | A Java user encounters a crash during normal use and opens a support issue with the Adoptium (Eclipse Temurin) project. At this point, the issue is presented as a crash rather than a demonstrated security vulnerability. | Calif [1] — researcher's retrospective account and timeline. |
| 8–9 September 2026 | The crash reproducer is described as having been posted on these dates. The brief does not give a separate public-announcement date. | The user posts a reproducer. An OpenJDK contributor identifies the root cause and proposes a fix. The pull request is later closed without being merged. | Calif [1] — researcher's retrospective account and timeline. |
| 24 October 2026 | Not publicly disclosed at the time; reported privately to Oracle. | Calif researcher Quang Luong independently discovers the flaw with assistance from an AI coding assistant and reports it to Oracle with a working exploit. This changes the understanding of the issue from a crash to an exploitable security vulnerability. | Calif [1] — discoverer's account of private vulnerability reporting. |
| 31 October 2026 | Not publicly disclosed at the time; sent privately to Oracle. | Calif sends Oracle pre-authentication exploits targeting Jenkins and Keycloak. These demonstrations indicate that exploitation may be possible before a user logs in. | Calif [1] — discoverer's account of private technical demonstrations. |
| 13 November 2026 | Not publicly disclosed at the time; communicated privately to Calif. | Oracle informs Calif that the fix will be released on 17 November. | Calif [1] — discoverer's account of vendor communication. |
| 17 November 2026 | 17 November 2026. | Public disclosure takes place. Oracle publishes its November Critical Patch Update, OpenJDK publishes a vulnerability advisory, Calif publishes its technical write-up, CISA urges immediate patching, and the Canadian Centre for Cyber Security issues alert AL26-029. | Calif [1], Oracle [2], OpenJDK [3], CISA [4] and Canadian Centre [5] — researcher disclosure and official advisories. |
| 18–19 November 2026 | 18–19 November 2026. | Security researchers and monitoring organisations report probing and exploitation attempts. SecurityWeek reports that GreyNoise recorded more than 150 attack-shaped requests from five addresses by early 19 November. The brief reports no successful intrusion. | SecurityWeek [8] and GreyNoise [10] — security reporting and live monitoring dashboard. |
| 18–19 November 2026 | 18–19 November 2026. | Vendors publish product-specific advisories. Red Hat rates the flaw Critical; Elastic, Cisco, Siemens, Atlassian, Jenkins and Keycloak describe product impacts or mitigations. | SecurityWeek [8] — vendor advisory reporting. |
| 30 November 2026 — submission cutoff | No additional public event is established by the supplied assignment brief after the events above. | The assignment's latest stated position is that no successful compromise has been confirmed and the vulnerability is not listed in CISA's Known Exploited Vulnerabilities catalogue. This status should not be interpreted as proof that no compromise has occurred anywhere; it describes the evidence identified by the brief. | Assignment brief, Sections 3.1 and 3.6; watchTowr [6], SecurityWeek [8] and GreyNoise [10]. |

## 3. Phases of defender knowledge

### Phase 1: Initial crash report — June 2026

During June, defenders could know that a Java application had experienced a crash during normal use. A support issue had been opened with the Adoptium project, but the information in the assignment does not establish that the issue had been recognised as a security vulnerability.

A crash alone does not demonstrate that an attacker can control the input, corrupt memory deliberately or execute code remotely. Therefore, it would be inaccurate to describe the June report as a confirmed exploitation incident.

### Phase 2: Reproducer and proposed fix — September 2026

In September, a crash reproducer was posted and an OpenJDK contributor identified the underlying cause and proposed a fix. This represented greater technical understanding than the original crash report.

However, the assignment does not establish that remote exploitation had been demonstrated at this stage. The proposed pull request was later closed without being merged. The available information also does not explain why it was closed, so it would be speculation to assign a specific reason or conclude that the project knowingly ignored a confirmed remote-code-execution vulnerability.

### Phase 3: Security exploitation demonstrated privately — October 2026

The situation changed significantly on 24 October, when the Calif researcher independently found the flaw and reported it to Oracle with a working exploit. On 31 October, Calif also supplied pre-authentication exploits for Jenkins and Keycloak.

At this stage, Oracle had received evidence of a serious security problem. However, the assignment describes these communications as private reporting. Ordinary external defenders could not necessarily have known about the exploit or its demonstrated impact.

### Phase 4: Coordinated disclosure and patch — 13–17 November 2026

On 13 November, Oracle informed Calif that a fix would be released on 17 November. On 17 November, the vulnerability became publicly disclosed through vendor advisories, the researcher's technical write-up and government cybersecurity alerts.

From this point, defenders could identify the vulnerability, assess whether their Java runtime and processor were affected, and apply patches or temporary mitigations. The primary remediation was to install a fixed runtime and restart the affected application.

### Phase 5: Post-disclosure monitoring — 18–30 November 2026

After public disclosure, monitoring organisations observed attack-shaped requests and probing activity. Vendors also published product-specific advisories and mitigation recommendations.

These observations demonstrate attempts to investigate or exploit the vulnerability, but they do not independently prove successful compromise. According to the evidence summarised in the assignment, no successful intrusion had been confirmed by the reporting cutoff.

## 4. How long was the flaw publicly visible before it was fixed?

The first reported crash occurred on 9 June 2026, while public disclosure and the announced fix occurred on 17 November 2026. This represents approximately five months, or 161 days, between the initial crash report and the public patch release.

However, these dates must be interpreted carefully. The June report concerned a crash, not a publicly established remote-code-execution vulnerability. The September reproducer and proposed fix increased technical understanding, but the assignment does not show that the security implications were publicly established at that time.

The vulnerability's security significance became publicly clear on 17 November, the same date as the public disclosure and patch release. Therefore, it is more accurate to say that the **crash symptom was reported months before the security vulnerability was publicly disclosed**, rather than claiming that a confirmed public RCE vulnerability remained unpatched for five months.

## 5. Why was it not treated as a security issue earlier?

Several factors help explain the difference between the early reports and the later security response:

1. **The initial symptom was a crash.** A crash can indicate a reliability or stability problem, but it does not automatically prove that an attacker can exploit the problem.

2. **The security impact was not yet demonstrated in the information available from the early reports.** The assignment identifies the working exploit reported to Oracle on 24 October as a major change in the understanding of the flaw.

3. **The vulnerable code was a specialised JVM intrinsic.** The issue involved processor-specific optimised code rather than an ordinary Java application-level error. Its impact depended on several conditions, including the Java build, processor features, JIT compilation and attacker-controlled input reaching the decoder.

4. **The early proposed fix was not merged.** The September pull request was later closed, but the assignment does not provide enough evidence to determine why. It is therefore not possible to conclude confidently that the delay resulted from negligence, inadequate review or a deliberate decision to ignore a known security risk.

5. **The exploitability required further investigation.** Demonstrating that a crash could be triggered is different from demonstrating heap corruption, information disclosure or remote code execution. Calif's October work supplied stronger evidence of the security consequences.

Overall, the timeline shows why vulnerability handling should not rely only on the initial appearance of a bug. A crash report may deserve further investigation, particularly in low-level runtime code that processes untrusted input. At the same time, conclusions about the handling process must be based on evidence rather than assumptions about decisions that the available sources do not explain.

## 6. Evidence limitations

- The assignment provides a retrospective timeline from Calif [1], but it does not give independent public timestamps for every early event.
- The public accessibility of the June support issue is not established in the brief. Its opening date should not automatically be treated as a verified public-disclosure date.
- The assignment does not explain why the September pull request was closed.
- Private reports to Oracle in October and November should not be treated as information available to all defenders.
- Probing and attack-shaped requests after disclosure must be distinguished from confirmed successful exploitation.
- The latest general status in the assignment brief is dated 23 November 2026. The 30 November submission cutoff does not itself establish that the status remained unchanged after 23 November.

## 7. References

[1] Q. Luong, “Java4Shell: Write once, RCE everywhere,” Calif, 17 Nov. 2026; timeline added 19 Nov. 2026. https://calif.io/java4shell

[2] Oracle, “Oracle Critical Security Patch Update Advisory – November 2026,” Oracle Corporation, 17 Nov. 2026. https://www.oracle.com/security-alerts/cspunov2026.html

[3] OpenJDK Vulnerability Group, “OpenJDK Vulnerability Advisory: 2026/11/17,” OpenJDK, 17 Nov. 2026. https://openjdk.org/groups/vulnerability/advisories/2026-11-17

[4] Cybersecurity and Infrastructure Security Agency, “Critical Java vulnerability requires immediate patching,” Alert, 17 Nov. 2026. https://www.cisa.gov/news-events/alerts/2026/11/17/critical-java-vulnerability-requires-immediate-patching

[5] Canadian Centre for Cyber Security, “AL26-029: Critical vulnerability impacting Oracle Java – CVE-2026-114938,” Government of Canada, 17 Nov. 2026. https://cyber.gc.ca/en/alerts-advisories/al26-029-critical-vulnerability-impacting-oracle-java-cve-2026-114938

[6] watchTowr, “Frequently asked questions about the Java remote code execution vulnerability (Java4Shell CVE-2026-114938),” 17 Nov. 2026, updated 22 Nov. 2026. https://watchtowr.com/intelligence/java4shell-cve-2026-114938-faq/

[8] E. Kovacs, “Java4Shell exploitation attempts begin as vendors rush out advisories,” SecurityWeek, 19 Nov. 2026. https://www.securityweek.com/java4shell-exploitation-attempts-begin-as-vendors-rush-out-advisories/

[10] GreyNoise, “Java4Shell (CVE-2026-114938) activity,” live dashboard. Record the date consulted when using the dashboard. https://java4shell.events.greynoise.io/