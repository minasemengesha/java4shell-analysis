# System Exposure and Risk Register

## 1. Introduction

This assessment examines the five hypothetical Java-based systems described in the assignment scenario. Its purpose is to determine whether each system satisfies the conditions required for Java4Shell exposure, assess the resulting risks, and establish remediation priorities.

Based on the assignment, exposure depends on four main conditions:

1. The system runs an affected Java build.
2. It runs on an x86-64 processor supporting AVX-512 VBMI.
3. The vulnerable Base64 decoder intrinsic is active or selected by the JVM.
4. Attacker-controlled data can reach the vulnerable `java.util.Base64` decoding path.

A vulnerable Java version alone is therefore insufficient to establish exposure. Processor capabilities, runtime configuration, and input reachability must also be considered [1], [7], [9].

This assessment uses the information supplied in the assignment. Where a required fact is unknown, the uncertainty is stated rather than treated as proof of safety.

## 2. Exposure Assessment of the Five Systems

### 2.1 System S1: Keycloak Single Sign-On

**Configuration:** OpenJDK 21.0.13, Intel Xeon Sapphire Rapids, internet-facing login page.

| Exposure condition | Assessment |
|---|---|
| Vulnerable Java build | The Java 21 release line may be affected. The exact build and fixed-build status must be verified. |
| Required processor | Sapphire Rapids supports the relevant AVX-512 VBMI processor capability. |
| Vulnerable intrinsic active | Not confirmed. The effective JVM configuration and decoder selection require verification. |
| Attacker-controlled Base64 input | Likely reachable through the internet-facing login process. Authentication-related decoding may occur before authentication. |

**Exposure classification: Potentially exposed to pre-authentication exploitation; runtime and decoder-path verification required.**

S1 should receive the highest remediation priority. It provides single sign-on for staff and students, so successful compromise could affect multiple university services. Its internet-facing login page also provides an accessible attack path.

The assignment reports pre-authentication code execution against Keycloak in the researcher's testing [1]. This supports treating S1 as a serious potential RCE risk. However, the exact Java build, effective JVM configuration, and vulnerable input path must still be verified before confirming the university system's exposure.

### 2.2 System S2: Jenkins Build Server

**Configuration:** OpenJDK 17.0.21, AMD EPYC Zen 3, internal network only.

| Exposure condition | Assessment |
|---|---|
| Vulnerable Java build | Java 17.0.21 is within the affected release line unless it includes the relevant fixed build. |
| Required processor | AMD Zen 3 does not meet the assignment's stated AMD Zen 4-or-newer processor condition. |
| Vulnerable intrinsic active | The processor incompatibility prevents the stated processor-specific vulnerable path. |
| Attacker-controlled Base64 input | Internal users or compromised systems may provide input, but the required processor condition is absent. |

**Exposure classification: Not exposed under the stated processor configuration.**

Although the Java release line may be affected, the stated AMD Zen 3 processor does not satisfy the required processor condition. Therefore, the processor-specific vulnerable code path described in the assignment is not available on this host.

The internal-only network position provides an additional security boundary, but it is not the main reason for this classification. The processor condition is decisive based on the supplied information.

The university should continue normal Java patching and Jenkins security practices. This classification applies only to Java4Shell, not to other vulnerabilities affecting Jenkins or its runtime.

### 2.3 System S3: Student Portal

**Configuration:** OpenJDK 11.0.33, ARM64 cloud instance, internet-facing.

| Exposure condition | Assessment |
|---|---|
| Vulnerable Java build | Standard Java 11 is identified as unaffected in the assignment. |
| Required processor | ARM64 does not support the vulnerable x86-64 AVX-512 VBMI code path. |
| Vulnerable intrinsic active | The processor architecture does not support the vulnerable path described in the assignment. |
| Attacker-controlled Base64 input | The portal is internet-facing, but reachability alone does not establish Java4Shell exposure. |

**Exposure classification: Not exposed under the stated configuration.**

The student portal is publicly accessible, but internet exposure does not automatically make it vulnerable to this specific flaw. The assignment identifies standard Java 11 and ARM64 as unaffected [5], [7].

The university should distinguish general internet-facing security risks from Java4Shell exposure. The portal still requires normal security controls, including secure authentication, input validation, and regular software maintenance.

### 2.4 System S4: Elasticsearch Log Cluster

**Configuration:** Bundled OpenJDK 21, Intel Xeon Ice Lake, internal network, credentials required.

| Exposure condition | Assessment |
|---|---|
| Vulnerable Java build | The bundled Java 21 build is unknown and may be affected or fixed. |
| Required processor | Intel Xeon Ice Lake is identified in the assignment as supporting the relevant processor feature. |
| Vulnerable intrinsic active | Not confirmed and requires verification. |
| Attacker-controlled Base64 input | Credentials are required for access. The assignment reports that unauthenticated attackers may cause a crash, while RCE requires valid credentials. |

**Exposure classification: Cannot be determined without verifying the bundled Java build and decoder path.**

S4 has a potentially compatible processor and a Java 21 runtime, but the exact bundled Java build is unknown. It would therefore be incorrect to classify it as definitely vulnerable or definitely safe.

The authentication requirement reduces the available attack path for remote code execution. However, it does not eliminate the possibility of exploitation by an authenticated attacker or through a compromised internal account. The assignment also reports that unauthenticated attackers may cause an Elasticsearch crash [1], [8].

The university should obtain the exact bundled Java version from the product vendor, verify the vulnerable decoder path, and check the relevant vendor advisory before making a final exposure decision.

### 2.5 System S5: Vendor Library Management Appliance

**Configuration:** Bundled Java 17, exact version unknown, Intel Xeon processor with unknown model, internet-facing, and no vendor fix available.

| Exposure condition | Assessment |
|---|---|
| Vulnerable Java build | Cannot be determined because the bundled Java version is unknown. |
| Required processor | Cannot be determined because the exact Intel Xeon model and AVX-512 VBMI support are unknown. |
| Vulnerable intrinsic active | Not confirmed. |
| Attacker-controlled Base64 input | The appliance is internet-facing, but the exact input path to the decoder is unknown. |

**Exposure classification: Cannot be determined; treat as potentially exposed.**

S5 has the greatest uncertainty among the five systems. Its Java 17 runtime may fall within the affected release range, and some Intel Xeon processors support the required processor feature. However, neither condition can be confirmed from the information provided.

The absence of a vendor fix makes remediation more difficult. The university cannot assume that updating its own Java installation will resolve the problem if the appliance uses a vendor-controlled bundled runtime.

The university should request the exact Java build, processor model, and vendor security guidance. Until exposure can be ruled out, the appliance should be treated as potentially exposed because it is internet-facing and cannot currently be patched through the vendor.

## 3. Comparative Exposure Summary

| System | Exposure classification | Main reason | Immediate action |
|---|---|---|---|
| S1 Keycloak | Potentially exposed | Internet-facing login, compatible processor, and potentially affected Java build; verify runtime and decoder path. | Highest-priority verification, patching, and interim mitigation. |
| S2 Jenkins | Not exposed under stated configuration | AMD Zen 3 does not meet the required processor condition. | Maintain normal security updates. |
| S3 Student portal | Not exposed under stated configuration | Standard Java 11 and ARM64 are identified as unaffected. | Maintain normal security updates. |
| S4 Elasticsearch | Cannot be determined | Bundled Java build unknown; compatible processor; credentials required. | Verify runtime and restrict access. |
| S5 Vendor appliance | Cannot be determined | Java build, CPU model, and decoder path unknown; no vendor fix. | Treat as potentially exposed and reduce network exposure. |

A system classified as not exposed is not necessarily secure against other vulnerabilities. These classifications concern only the Java4Shell conditions described in the assignment.

## 4. Risk Assessment Method

This assessment uses a qualitative approach based on the likelihood of exploitation and the potential impact if exploitation succeeds. The ratings are judgements for the hypothetical university scenario, not measured probabilities or official NIST scores.

**Likelihood**

- **High:** The attack path is accessible and the necessary exposure conditions are confirmed or strongly indicated.
- **Medium:** Some exposure conditions are present, but important technical or access conditions remain uncertain.
- **Low:** The stated configuration does not satisfy a required exposure condition, or the attack path is substantially restricted.

**Impact**

- **High:** Successful exploitation could enable remote code execution, compromise sensitive systems, or affect important university services.
- **Medium:** The likely consequence is service disruption or limited compromise, with impact restricted by authentication or network boundaries.
- **Low:** The stated configuration does not provide a credible Java4Shell impact path.

Ratings should be revised when additional technical evidence becomes available.

## 5. Risk Register

| ID | System | Threat / risk | Likelihood | Impact | Priority | Recommended treatment |
|---|---|---|---|---|---|---|
| R1 | S1 Keycloak | Attacker may reach the vulnerable decoder through the login process and cause memory corruption or code execution. | High, subject to verification | High | Critical | Verify the runtime, patch, restart Keycloak, apply a verified workaround until patched, and restrict exposure where practical. |
| R2 | S5 Vendor appliance | Attacker may exploit a vulnerable bundled Java runtime through the internet-facing appliance. | Medium, with high uncertainty | High | High | Request vendor confirmation, restrict network access, isolate where possible, and prepare a replacement or shutdown decision if exposure is confirmed. |
| R3 | S4 Elasticsearch | An authenticated attacker may reach a vulnerable decoder and cause memory corruption or code execution. Unauthenticated crash risk may also exist. | Medium, pending verification | High | High | Verify the bundled runtime, apply the vendor fix, restrict credentials and network access, and monitor for crashes and suspicious activity. |
| R4 | S2 Jenkins | The Java release line may be affected, but AMD Zen 3 does not meet the required processor condition. | Low for Java4Shell | Low for this vulnerability | Low | Maintain normal patching and periodically verify the host inventory. |
| R5 | S3 Student portal | The system is internet-facing, but standard Java 11 and ARM64 do not satisfy the stated Java4Shell exposure conditions. | Low for Java4Shell | Low for this vulnerability | Low | Maintain normal security controls and software updates. |

### 5.1 Remediation Ranking

**Priority 1 — S1 Keycloak**

S1 should be addressed first because it is an internet-facing authentication service used by staff and students. A successful compromise could affect identity and access management across other university services. The university should verify the full Java build and apply the fixed runtime or a verified interim workaround.

**Priority 2 — S5 Vendor appliance**

S5 should be treated as potentially exposed because its exact Java build and processor model are unknown. The absence of a vendor fix increases remediation difficulty. Its internet-facing position makes reducing network exposure particularly important. The university should not wait for proof of exploitation before reducing its attack surface.

**Priority 3 — S4 Elasticsearch**

S4 requires investigation because its processor is compatible with the affected code path, while its bundled Java build is unknown. The credential requirement reduces exposure compared with an unauthenticated login path, but it does not eliminate risk. The university should verify the runtime and enforce strong access restrictions.

**Priority 4 — S2 Jenkins**

The stated AMD Zen 3 processor does not meet the required processor condition. The system should continue receiving routine security updates, but it does not need to take precedence over systems with plausible Java4Shell exposure paths.

**Priority 5 — S3 Student portal**

Standard Java 11 and ARM64 are identified as unaffected. The portal still requires normal security maintenance, but the available scenario does not justify prioritising it for Java4Shell remediation.

### 5.2 Treatment of Missing Information About S5

Unknown information must not be interpreted as evidence that a system is safe. S5 has three important information gaps:

1. The exact bundled Java 17 build is unknown.
2. The Intel Xeon processor model and AVX-512 VBMI support are unknown.
3. The application input path to the Base64 decoder is unknown.

These gaps prevent a definitive exposure classification. Because S5 is internet-facing and the vendor has not issued a fix, the university should use a precautionary approach.

The university should request technical information from the vendor, restrict access to authorised networks and users, and consider isolating the appliance if exposure cannot be ruled out. If the vendor cannot provide adequate information or a fix, the university should evaluate temporary suspension or replacement.

## 6. Risk Assessment Limitations

This assessment is based on the synthetic configurations in the assignment rather than a real university asset inventory. Important technical details are missing, including exact Java patch-build identifiers, effective JVM configuration, and the application paths that process attacker-controlled Base64 data.

The likelihood ratings therefore represent reasoned judgements rather than measured probabilities. They should be updated after runtime inventory, processor verification, application testing, and vendor confirmation.

The assessment also distinguishes between code execution and denial of service. The assignment explains that crashing a vulnerable service is easier than achieving reliable remote code execution [7], [9]. A system's risk should therefore not be reduced to a single question of whether RCE is possible.

## 7. Conclusion

The assessment identifies S1 as the highest immediate priority because of its role as an internet-facing single sign-on service and its plausible pre-authentication attack path. S5 is the next priority because critical exposure information is missing and the vendor has not issued a fix. S4 also requires investigation because its bundled runtime version is unknown and the system may be vulnerable to exploitation.

S2 and S3 do not satisfy the processor or runtime conditions specified for Java4Shell under the given scenario. They should continue receiving routine security maintenance.

The main lesson is that vulnerability assessment must consider the complete exposure chain: Java build, processor capability, vulnerable intrinsic activation, and attacker-controlled input reachability. A risk-based approach should prioritise systems according to their exposure, potential impact, and uncertainty rather than relying only on the Java version or a vulnerability severity score.