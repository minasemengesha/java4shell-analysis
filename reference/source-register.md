# Source Register — Java4Shell (CVE-2026-114938)

## 1. Purpose

This register documents the sources used in the Java4Shell security analysis. It records each source's author or organization, publication date, source type, relevance to the investigation, and any limitations that should be considered when evaluating its claims.

The numbering follows the reference list in the assignment brief and is retained for consistency with IEEE-style citations in the final report.

## 2. Source Register

| Ref. | Author / Organization | Source / Title | Source Type | Main Relevance |
|---|---|---|---|---|
| [1] | Quang Luong / Calif | *Java4Shell: Write Once, RCE Everywhere* (2026) | Security research / vendor analysis | Main technical investigation, vulnerability discovery, exploitation claims, and attack scenarios. |
| [2] | Oracle | November 2026 Critical Patch Update | Official vendor advisory | Official vulnerability information, affected products, severity, and fixed versions. |
| [3] | OpenJDK | Vulnerability Advisory, 17 November 2026 | Official project advisory | OpenJDK vulnerability information and remediation details. |
| [4] | CISA | Critical Java Vulnerability Requires Immediate Patching | Government security alert | Security warning, urgency, and recommended remediation. |
| [5] | Canadian Centre for Cyber Security | AL26-029: Critical Vulnerability Impacting Oracle Java | Government security advisory | Vulnerability impact, severity assessment, and mitigation guidance. |
| [6] | watchTowr | Java4Shell CVE-2026-114938 FAQ | Security research / technical analysis | Technical explanations and answers to common questions about the vulnerability. |
| [7] | VulnCheck | Java4Shell CVE-2026-114938 | Vulnerability research | Technical analysis, exploit conditions, and mitigation considerations. |
| [8] | E. Kovacs | Java4Shell Exploitation Attempts Begin as Vendors Rush Out Advisories | Cybersecurity news | Reporting on exploitation attempts and vendor responses. |
| [9] | Easy to crash, hard to exploit | Java4Shell CVE-2026-114938 Risk Analysis | Security research / vendor analysis | Exposure estimates, attack conditions, and risk assessment. |
| [10] | GreyNoise | Java4Shell Live Dashboard | Threat intelligence / live telemetry | Observed scanning and suspicious activity associated with Java4Shell. |
| [11] | Palo Alto Networks | Java4Shell Risks and Mitigations | Security vendor analysis | Risk explanation and practical mitigation recommendations. |
| [12] | Cycode | Java4Shell CVE-2026-114938 | Security research / vendor analysis | Vulnerability explanation and security implications. |
| [13] | MITRE | CWE-122 and CWE-191 | Weakness classification reference | Classification of heap-based buffer overflow and integer underflow weaknesses. |
| [14] | NIST | SP 800-218: Secure Software Development Framework (SSDF) | Official security standard | Secure software development practices and vulnerability response principles. |
| [15] | NIST National Vulnerability Database | CVE-2026-114938 | Official vulnerability database | Vulnerability identification, published metadata, and severity information. |

## 3. Source Reliability and Evidence Considerations

Sources should not be treated as equally authoritative. Their claims must be evaluated according to their purpose, evidence, and independence.

### Official advisories and standards

Sources [2], [3], [4], [5], [13], [14], and [15] provide official vulnerability information, security guidance, weakness classifications, or established security practices. They are particularly useful for confirming published advisories, affected versions, remediation recommendations, and security terminology.

### Independent and vendor security research

Sources [1], [6], [7], [9], [11], and [12] provide technical investigations, analysis, and risk assessments. Their technical findings are valuable, but claims about exploitability, successful attacks, and exposure estimates should be attributed to the specific source rather than automatically treated as independently confirmed facts.

### News reporting and threat intelligence

Source [8] provides cybersecurity news coverage, while [10] provides threat-intelligence observations. These sources are useful for understanding reported activity. However, observed scanning or attack-shaped requests do not, by themselves, establish a successful compromise.

## 4. Source Usage Rules

- Use IEEE-style numerical citations consistently throughout the report.
- Cite factual claims close to the statements they support.
- Distinguish confirmed facts from reported claims, disputed claims, inferences, and assumptions.
- Attribute vendor-specific findings and estimates to the organization that published them.
- Do not treat scanning attempts as proof of successful exploitation.
- Record the date consulted when accessing live or changing sources, especially the GreyNoise dashboard [10].
- Verify publication dates and source details against the original pages before final submission.

## 5. Reference List Consistency

The reference numbers in this register must remain consistent with the final report's reference list. If a source is added, removed, or replaced, update the numbering and all corresponding in-text citations.

**Note:** This register is an initial documentation of the 15 sources listed in the assignment brief. It does not claim that every source or every statement has been independently verified.