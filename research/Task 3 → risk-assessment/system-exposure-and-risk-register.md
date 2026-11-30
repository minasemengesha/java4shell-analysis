## 1. Introduction

This assessment considers the five hypothetical Java-based systems described in the assignment scenario. The purpose is to determine whether each system satisfies the conditions required for Java4Shell exposure, assess the resulting risks, and establish a remediation priority.

According to the assignment, a system is exposed only when all four conditions are satisfied:

1. It runs a vulnerable Java build.
2. It runs on an x86-64 processor supporting AVX-512 VBMI.
3. The vulnerable Base64 decoder has been JIT-compiled.
4. Attacker-controlled data can reach `java.util.Base64`.

The presence of a vulnerable Java version alone is therefore insufficient to establish exposure. Processor architecture, runtime behaviour, and the available attack path must also be considered [1], [7], [9].

This assessment uses the information supplied in the assignment. Where a required fact is unknown, the uncertainty is stated rather than treated as proof of safety.

## 2. Exposure Assessment of the Five Systems

### 2.1 System S1: Keycloak Single Sign-On

**Configuration:** OpenJDK 21.0.13, Intel Xeon Sapphire Rapids, internet-facing login page.

| Exposure condition | Assessment |
|---|---|
| Vulnerable Java build | OpenJDK 21.0.13 is within the affected Java 21 release line unless it includes the fixed build 21.0.13.1. The exact build suffix must be verified. |
| Required processor | Sapphire Rapids supports the relevant AVX-512 VBMI processor capability. |
| JIT-compiled decoder | Not confirmed from the scenario. It must be verified during technical assessment. |
| Attacker-controlled Base64 input | Likely reachable through the internet-facing login process. The assignment identifies authentication-related decoding as a pre-authentication attack surface. |

**Exposure classification: Potential pre-authentication code execution, subject to runtime-build and JIT verification.**

S1 should receive the highest remediation priority. It provides single sign-on for staff and students, making a successful compromise potentially significant across multiple university services. Its internet-facing login page also provides an accessible attack path.

The assignment reports pre-authentication code execution against Keycloak in the researcher's testing [1]. This supports treating the system as a serious potential RCE risk, but the university's exact runtime build and execution path still require verification.

### 2.2 System S2: Jenkins Build Server

**Configuration:** OpenJDK 17.0.21, AMD EPYC Zen 3, internal network only.

| Exposure condition | Assessment |
|---|---|
| Vulnerable Java build | Java 17.0.21 is within the affected release line unless it includes the fixed build 17.0.21.1. |
| Required processor | AMD Zen 3 does not meet the assignment's stated AMD Zen 4-or-newer processor condition. |
| JIT-compiled decoder | The decoder's JIT status does not change the processor incompatibility. |
| Attacker-controlled Base64 input | The server is internal-only, reducing external reachability. Internal users or compromised systems may still provide input. |

**Exposure classification: Not exposed to this Java4Shell vulnerability under the stated processor configuration.**

Although the Java release line may be vulnerable, the stated AMD Zen 3 processor does not satisfy the required AVX-512 VBMI condition. Therefore, the vulnerability's processor-specific code path is not available on this host.

The internal-only network position provides an additional security boundary, but it is not the main reason for the classification. The processor condition is the decisive factor based on the assignment's information.

The university should still maintain normal Java patching and Jenkins security practices. The classification applies to this specific vulnerability, not to Jenkins or its Java runtime in general.

### 2.3 System S3: Student Portal

**Configuration:** OpenJDK 11.0.33, ARM64 cloud instance, internet-facing.

| Exposure condition | Assessment |
|---|---|
| Vulnerable Java build | Standard Java 11 is identified as not affected in the assignment. |
| Required processor | ARM64 is not affected by the vulnerable x86-64 AVX-512 VBMI intrinsic. |
| JIT-compiled decoder | The processor architecture does not support the vulnerable path described in the assignment. |
| Attacker-controlled Base64 input | The portal is internet-facing, but reachability alone cannot create exposure when the required runtime and processor conditions are absent. |

**Exposure classification: Not exposed to Java4Shell under the stated configuration.**

The student portal is publicly accessible, but internet exposure does not automatically mean that it is vulnerable to this particular flaw. The assignment identifies standard Java 11 and ARM64 as not affected [5], [7].

The university should not confuse general internet-facing risk with Java4Shell exposure. The portal still requires ordinary security controls, including secure authentication, input validation, and regular software maintenance.

### 2.4 System S4: Elasticsearch Log Cluster

**Configuration:** Bundled OpenJDK 21, Intel Xeon Ice Lake, internal network, credentials required.

| Exposure condition | Assessment |
|---|---|
| Vulnerable Java build | The bundled Java 21 build is unknown. It may be affected or fixed. |
| Required processor | Intel Xeon Ice Lake is among the processor families identified in the assignment as supporting the relevant feature. |
| JIT-compiled decoder | Not confirmed and requires verification. |
| Attacker-controlled Base64 input | The system requires credentials. The assignment reports that Elasticsearch RCE requires valid credentials, while unauthenticated attackers may cause a crash. |

**Exposure classification: Cannot be determined without verifying the bundled Java build and decoder execution path.**

S4 has a potentially vulnerable processor and a Java 21 runtime, but the exact bundled runtime build is not supplied. It would therefore be incorrect to classify it as definitely vulnerable or definitely safe.

The authentication requirement reduces the available attack path for remote code execution. However, it does not eliminate the possibility of exploitation by an authenticated attacker or a compromised internal account. The assignment also reports that unauthenticated attackers may cause an Elasticsearch crash [1], [8].

The university should obtain the exact bundled Java version from the product vendor, verify whether the vulnerable decoder is reachable, and check the relevant vendor advisory before making a final exposure decision.

### 2.5 System S5: Vendor Library Management Appliance

**Configuration:** Bundled Java 17, exact version unknown, Intel Xeon processor with unknown model, internet-facing, and no vendor fix available.

| Exposure condition | Assessment |
|---|---|
| Vulnerable Java build | Cannot be determined because the bundled Java version is unknown. |
| Required processor | Cannot be determined because the exact Intel Xeon model and AVX-512 VBMI support are unknown. |
| JIT-compiled decoder | Not confirmed. |
| Attacker-controlled Base64 input | The appliance is internet-facing, but the exact input path to the decoder is unknown. |

**Exposure classification: Cannot be determined.**

S5 has the greatest uncertainty among the five systems. Its Java 17 runtime may fall within the affected release range, and some Intel Xeon processors support the required processor feature. However, neither condition can be confirmed from the information provided.

The absence of a vendor fix makes this situation more difficult. The university cannot rely on its own Java installation procedures if the appliance uses a vendor-controlled bundled runtime.

The university should immediately request the exact Java build, processor model, and vendor security guidance. Until the exposure conditions are ruled out, the appliance should be treated as potentially exposed because it is internet-facing and cannot currently be patched through the vendor.

## 3. Comparative Exposure Summary

| System | Exposure classification | Main reason | Immediate action |
|---|---|---|---|
| S1 Keycloak | Potential pre-authentication RCE | Internet-facing login, affected Java 21 release line and compatible processor; verify exact build and JIT path | Highest-priority patching and interim mitigation |
| S2 Jenkins | Not exposed under stated configuration | AMD Zen 3 does not meet the required processor condition | Maintain normal security updates |
| S3 Student portal | Not exposed under stated configuration | Standard Java 11 and ARM64 are identified as unaffected | Maintain normal security updates |
| S4 Elasticsearch | Cannot be determined | Bundled Java build unknown; compatible processor; credentials required | Verify bundled runtime and restrict access |
| S5 Vendor appliance | Cannot be determined | Java build, CPU model, and decoder path unknown; no vendor fix | Treat as potentially exposed and reduce network exposure |

A system classified as "not exposed" in this table is not necessarily secure against other vulnerabilities. The classification concerns only the Java4Shell conditions described in the assignment.

## 4. Risk Assessment Method

The risk assessment follows the qualitative approach requested by NIST SP 800-30. Risk is considered by examining the likelihood of a threat exploiting a vulnerability and the potential impact if exploitation succeeds [14].

The following qualitative scales are used:

**Likelihood**

- High: The attack path is accessible and the necessary exposure conditions are known or strongly indicated.
- Medium: Some exposure conditions are present, but important technical or access conditions remain uncertain.
- Low: The stated configuration does not satisfy a required exposure condition, or the attack path is substantially restricted.

**Impact**

- High: A successful attack could enable remote code execution, compromise sensitive systems, or affect important university services.
- Medium: The likely consequence is service disruption, limited compromise, or an impact restricted by authentication and network boundaries.
- Low: The stated configuration does not provide a credible Java4Shell impact path.

The ratings are qualitative judgements for this synthetic university scenario. They are not official NIST scores and should be revised when additional technical evidence becomes available.

## 5. Risk Register

| ID | System | Threat / risk | Likelihood | Impact | Overall priority | Recommended treatment |
|---|---|---|---|---|---|---|
| R1 | S1 Keycloak | An unauthenticated attacker may reach the vulnerable decoder through the login process and achieve memory corruption or code execution. | High, subject to build and JIT verification | High | Critical | Patch the runtime, restart Keycloak, apply a verified workaround until patched, and restrict exposure where practical. |
| R2 | S5 Vendor appliance | An attacker may exploit a vulnerable bundled Java runtime through the internet-facing appliance. The exact Java build and processor support are unknown. | Medium, with high uncertainty | High | High | Request vendor confirmation, restrict network access, isolate the appliance where possible, and prepare a replacement or shutdown decision if exposure is confirmed. |
| R3 | S4 Elasticsearch | An authenticated attacker may reach a vulnerable decoder and cause memory corruption or code execution. Unauthenticated crash risk may also exist. | Medium, pending runtime verification | High | High | Verify the bundled runtime, apply the vendor fix, restrict credentials and network access, and monitor for crashes and suspicious activity. |
| R4 | S2 Jenkins | Java 17 may be in an affected release line, but the stated AMD Zen 3 processor does not meet the required processor condition. | Low for Java4Shell | Low for this vulnerability | Low | Maintain normal patching and verify the host inventory periodically. |
| R5 | S3 Student portal | The system is internet-facing, but standard Java 11 and ARM64 do not satisfy the stated Java4Shell exposure conditions. | Low for Java4Shell | Low for this vulnerability | Low | Maintain normal security controls and software updates. |

### 5.1 Remediation Ranking

**Priority 1 — S1 Keycloak**

S1 should be addressed first because it is an internet-facing authentication service used by staff and students. A successful compromise could affect the identity and access management of other university services. The university should verify the full Java build immediately and apply the fixed runtime or a verified interim workaround.

**Priority 2 — S5 Vendor appliance**

S5 should be treated as potentially exposed because the exact Java build and processor model are unknown. The absence of a vendor fix increases the difficulty of remediation. Its internet-facing position makes reducing network exposure particularly important. The university should not wait for proof of exploitation before reducing its attack surface.

**Priority 3 — S4 Elasticsearch**

S4 requires investigation because its processor is compatible with the affected code path, while its bundled Java build is unknown. The credential requirement reduces exposure compared with an unauthenticated login path, but it does not eliminate risk. The university should verify the runtime and enforce strong access restrictions.

**Priority 4 — S2 Jenkins**

The stated AMD Zen 3 processor does not meet the required processor condition. The system should continue receiving routine security updates, but it does not need to take precedence over systems with a plausible Java4Shell exposure path.

**Priority 5 — S3 Student portal**

Standard Java 11 and ARM64 are identified as unaffected. The portal still requires normal security maintenance, but the available scenario does not justify prioritising it for Java4Shell remediation.

### 5.2 Treatment of Missing Information About S5

Unknown information must not be interpreted as evidence that a system is safe. S5 has three important information gaps:

1. The exact bundled Java 17 build is unknown.
2. The Intel Xeon processor model and AVX-512 VBMI support are unknown.
3. The exact application input path to the Base64 decoder is unknown.

These gaps prevent a definitive exposure classification. Because S5 is internet-facing and the vendor has not issued a fix, the university should use a precautionary approach.

The university should request technical information from the vendor, restrict access to authorised networks or users, and consider isolating the appliance if the exposure cannot be ruled out. If the vendor cannot provide adequate information or a fix, the university should evaluate temporary suspension or replacement.

## 6. Risk Assessment Limitations

This assessment is based on the synthetic configuration in the assignment rather than a real university asset inventory. Some important technical details are not supplied, including exact Java patch build identifiers, JIT compilation status, and the precise application paths that process attacker-controlled Base64 data.

The likelihood ratings therefore express reasoned judgements rather than measured probabilities. They should be updated after runtime inventory, processor verification, application testing, and vendor confirmation.

The assessment also distinguishes between code execution and denial of service. The assignment explains that crashing a vulnerable service is easier than achieving reliable remote code execution [7], [9]. A system's risk should therefore not be reduced to a single question of whether RCE is possible.

## 7. Conclusion

The assessment identifies S1 as the highest immediate priority because of its role as an internet-facing single sign-on service and its plausible pre-authentication attack path. S5 is the next priority because critical exposure information is missing and the vendor has not issued a fix. S4 also requires investigation because its bundled runtime version is unknown and the system may be vulnerable to post-authentication exploitation.

S2 and S3 do not satisfy the processor or runtime conditions specified for Java4Shell under the given scenario. They should continue receiving routine security maintenance.

The main lesson is that vulnerability assessment must consider the complete exposure chain: Java build, processor capability, JIT execution, and attacker-controlled input reachability. A risk-based approach should prioritise systems according to their actual exposure, potential impact, and uncertainty rather than relying only on the Java version or a vulnerability severity score.

## References

[1] Q. Luong, Calif, "Java4Shell: Write once, RCE everywhere," 17 Nov. 2026, updated 19 Nov. 2026.

[4] CISA, "Critical Java vulnerability requires immediate patching," 17 Nov. 2026.

[5] Canadian Centre for Cyber Security, "AL26-029: Critical vulnerability impacting Oracle Java – CVE-2026-114938," 17 Nov. 2026.

[7] C. Condon, "Java4Shell CVE-2026-114938: Fine, I guess we'll do this again," VulnCheck, 17 Nov. 2026.

[8] E. Kovacs, "Java4Shell exploitation attempts begin as vendors rush out advisories," SecurityWeek, 19 Nov. 2026.

[9] OX Security, "Java4Shell (CVE-2026-114938): Easy to crash, hard to exploit — less than 0.12% of JVMs estimated at risk of RCE," Nov. 2026.

[14] M. Souppaya, K. Scarfone and D. Dodson, "Secure Software Development Framework (SSDF) Version 1.1," NIST SP 800-218, Feb. 2022.