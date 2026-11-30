# Task 4(a): Verification and Detection Plan

## 1. Introduction

The purpose of this verification and detection plan is to determine whether the university's five Java-based systems are vulnerable to Java4Shell (CVE-2026-114938), confirm that security controls are effective, and identify possible exploitation attempts.

The verification process will cover Java runtime versions, processor capabilities, active JVM configurations, security workarounds, application logs, and future regression testing. The checks should be performed by authorised university IT and security personnel using approved administrative and monitoring tools.

Because Java4Shell is a runtime-level vulnerability, checking only the Java version reported by an application is insufficient. The university must also identify bundled Java runtimes, container images, processor features, and the actual JVM process configuration.

This plan is a written verification design. It does not require running Java4Shell exploit code, downloading proof-of-concept files, or testing against production systems.

## 2. Verification and Detection Checks

### Check 1: Inventory All Java Runtime Environments

**Purpose:** Identify every Java runtime used by the five university systems, including runtimes bundled with applications and those installed inside containers.

**Method:** Conduct an authorised software inventory across S1–S5. Inspect operating-system package records, Java installation directories, application configuration files, service definitions, container image manifests, and running application environments. Record the Java vendor, distribution, release line, and complete build number.

Particular attention should be given to S4 Elasticsearch and S5 the vendor appliance because both use bundled Java runtimes. Container images must also be inspected because their Java versions may differ from the host operating system.

**Expected secure result:** Every Java runtime is identified, documented, and associated with the application or service that uses it. No unknown or unmanaged Java installation remains.

**Observable evidence:** A central Java runtime inventory containing the system name, application name, Java vendor, complete version, installation location, container image identifier where applicable, and inventory date.

### Check 2: Confirm the Actual Running Java Version

**Purpose:** Verify that the Java version running each application is patched, rather than relying only on the version installed on the server.

**Method:** After applying the relevant vendor security update, inspect the actual running Java processes using approved administrative methods. Compare the running runtime's complete build number with the applicable vendor advisory and the assignment's affected-version table.

For example, the first fixed Oracle Java builds include 17.0.21.1 and 21.0.13.1. The exact vendor-specific build number must be checked because different OpenJDK distributions may use different numbering systems.

For bundled runtimes, verify the version actually used by the application rather than the system-wide Java installation. Restart applications after patching so that they load the updated runtime.

**Expected secure result:** Every application runs a verified fixed Java build. No application continues using an affected runtime after the patching process.

**Observable evidence:** Running-process inspection records, vendor version output, package or application update records, restart timestamps, and signed-off patch verification reports.

### Check 3: Verify Processor Features

**Purpose:** Determine whether each system uses a processor that supports AVX-512 VBMI, which is one of the exposure conditions for Java4Shell.

**Method:** Use authorised hardware inventory and processor-identification tools to record the processor model, architecture, and supported instruction-set features for every host.

Compare the collected information with the affected processor information in the case background. Particular attention should be given to Intel Xeon Ice Lake, Sapphire Rapids, Emerald Rapids, Granite Rapids, and AMD Zen 4 or newer.

For virtual machines and cloud instances, verify the processor features actually exposed to the guest operating system. Do not assume that the physical host's capabilities are identical to those available to the virtual machine.

**Expected secure result:** Each system has a documented processor architecture and feature assessment. Systems that do not support AVX-512 VBMI are identified as not meeting this hardware exposure condition.

**Observable evidence:** Hardware inventory reports, processor model information, virtual-machine configuration records, and a documented AVX-512 VBMI capability assessment for S1–S5.

### Check 4: Verify Interim JVM Workarounds

**Purpose:** Confirm that any temporary JVM workaround applied before patching is correctly configured and active.

**Method:** Review the actual JVM startup configuration and service definitions for the relevant options. The assignment identifies two possible approaches:

- `-XX:UseAVX=2`
- `-XX:+UnlockDiagnosticVMOptions -XX:-UseBASE64Intrinsics`

Verify that the selected option is present in the configuration used by the running application, and confirm through approved JVM configuration inspection that it has taken effect.

The second option requires particular care because VulnCheck reports that `-XX:-UseBASE64Intrinsics` must be preceded by `-XX:+UnlockDiagnosticVMOptions`. The configuration should therefore be checked rather than assumed to work.

**Expected secure result:** Systems temporarily relying on a workaround have a correctly configured and verified option that disables the vulnerable execution path. The workaround is documented as temporary until a fixed runtime is deployed.

**Observable evidence:** JVM startup configuration, service configuration records, process command-line information, configuration-management reports, and administrator verification records.

### Check 5: Detect Exploitation Attempts and Suspicious Requests

**Purpose:** Identify possible attempts to reach the vulnerable Base64 decoding functionality through attacker-controlled input.

**Method:** Monitor reverse-proxy, authentication-service, application, and security-monitoring logs for unusual requests involving malformed or repeated Base64 input, unexpected authentication failures, abnormal request patterns, and suspicious activity around authentication endpoints.

Correlate these events with the affected application's request timestamps and available network security alerts. Investigate suspicious activity without assuming that every malformed Base64 request represents a successful exploit.

The monitoring process should also consider activity against systems that accept incoming connections and Java clients that process data from external TLS servers.

**Expected secure result:** Suspicious requests are detected, recorded, and investigated. Security personnel can distinguish ordinary invalid input, possible exploitation attempts, and evidence of a confirmed compromise.

**Observable evidence:** Centralised log records, security alerts, investigation tickets, timestamps, source information where available, and documented incident-analysis results.

### Check 6: Monitor Application Crashes and Abnormal Behaviour

**Purpose:** Detect possible denial-of-service effects or runtime instability associated with Java4Shell.

**Method:** Monitor application availability, JVM process termination, unexpected restarts, crash reports, memory-related errors, and abnormal service resource consumption.

Correlate unusual crashes with incoming request records and application error logs. Compare the timing of the crashes with suspicious Base64-related requests and investigate whether the affected service was using a potentially vulnerable runtime.

**Expected secure result:** Unexpected JVM crashes and service interruptions are detected promptly. Any unexplained crash involving a potentially affected runtime is investigated as a possible security event.

**Observable evidence:** Application availability reports, JVM crash logs, operating-system event records, service restart histories, monitoring alerts, and incident investigation reports.

### Check 7: Perform Security Regression and Fuzz Testing

**Purpose:** Reduce the possibility that a similar Base64 decoding memory-corruption flaw will remain undetected in future Java runtime updates.

**Method:** Introduce a controlled security regression-testing process for the university's approved Java runtime testing environment.

Use a structured fuzz-testing approach to generate a wide range of Base64 inputs, including invalid characters, different input lengths, unusual padding patterns, and short padded endings. Test the approved decoder implementations across relevant supported processor configurations and JVM execution paths.

Compare the behaviour of the optimised decoder with the expected behaviour of a trusted reference implementation. Test both valid and invalid inputs, and check that invalid input is rejected without memory corruption, unexpected writes, or process crashes.

The testing should take place in an isolated, authorised development environment using vendor-approved test methods. It must not involve Java4Shell exploit code or production systems.

**Expected secure result:** The decoder correctly processes valid input and safely rejects invalid input. No out-of-bounds memory access, unexpected memory corruption, or unexplained JVM crash is observed during the controlled test campaign.

**Observable evidence:** Test plans, generated test-case records, test coverage reports, comparison results, crash and error reports, and approved regression-test results.

**Why this measure could catch the flaw:** Ordinary testing may use common Base64 inputs and may not exercise unusual padding patterns or processor-specific intrinsic code. Fuzz testing explores a much wider range of inputs. Combining it with tests on AVX-512 VBMI-capable hardware and JIT-compiled execution paths gives a more realistic chance of detecting defects that ordinary functional tests could miss.

### Check 8: Verify Remediation and Track Residual Risk

**Purpose:** Confirm that identified weaknesses have been corrected and that any remaining exposure is formally managed.

**Method:** Compare the results of Checks 1–7 against the university's risk register. Confirm that patched systems are running fixed builds, workarounds have been verified where still necessary, and systems with unknown runtime or processor details have assigned remediation actions.

For S5, obtain written confirmation from the appliance vendor about the bundled Java version, processor compatibility, and availability of a security update. If the vendor cannot confirm the system's safety, retain it as potentially exposed and apply appropriate temporary restrictions.

Repeat the relevant checks after updates, application changes, container rebuilds, or infrastructure changes.

**Expected secure result:** Every system has a documented security status, remediation owner, and evidence supporting its exposure decision. Unknown exposure is not treated as proof of safety.

**Observable evidence:** Updated risk register, vendor security advisories, patch records, approved change requests, verification reports, and documented acceptance of any remaining residual risk.

## 3. Summary of Verification Checks

| Check | Main area | Required evidence |
|---|---|---|
| 1 | Java runtime inventory | Complete Java runtime inventory |
| 2 | Running Java version | Verified fixed build and restart records |
| 3 | Processor features | Hardware and AVX-512 VBMI assessment |
| 4 | Interim workaround | Verified JVM configuration |
| 5 | Exploitation detection | Security alerts and investigation records |
| 6 | Crash detection | JVM crash and availability reports |
| 7 | Regression and fuzz testing | Controlled test and coverage reports |
| 8 | Remediation and residual risk | Updated risk register and remediation evidence |

## 4. Conclusion

The university should use these checks as a continuous verification process rather than a one-time activity. Identifying Java runtimes, confirming actual running versions, and checking processor features establish whether the technical exposure conditions exist. Monitoring requests and application crashes helps detect suspicious activity, while regression and fuzz testing improves the likelihood of identifying similar defects in future runtime updates.

S5 requires particular attention because its bundled Java version and processor model are unknown and the vendor has not issued a fix. Until these details are verified and an appropriate remediation is available, the university should treat the appliance as potentially exposed and maintain compensating security controls.

The verification process should be repeated after patching and significant system changes to ensure that security improvements remain effective.

## References

[1] Q. Luong, "Java4Shell: Write once, RCE everywhere," Calif, 17 Nov. 2026, updated 19 Nov. 2026. https://calif.io/java4shell

[4] Cybersecurity and Infrastructure Security Agency, "Critical Java vulnerability requires immediate patching," 17 Nov. 2026. https://www.cisa.gov/news-events/alerts/2026/11/17/critical-java-vulnerability-requires-immediate-patching

[5] Canadian Centre for Cyber Security, "AL26-029: Critical vulnerability impacting Oracle Java – CVE-2026-114938," 17 Nov. 2026. https://cyber.gc.ca/en/alerts-advisories/al26-029-critical-vulnerability-impacting-oracle-java-cve-2026-114938

[7] C. Condon, "Java4Shell CVE-2026-114938: Fine, I guess we'll do this again," VulnCheck, 17 Nov. 2026. https://www.vulncheck.com/blog/java4shell

[8] E. Kovacs, "Java4Shell exploitation attempts begin as vendors rush out advisories," SecurityWeek, 19 Nov. 2026. https://www.securityweek.com/java4shell-exploitation-attempts-begin-as-vendors-rush-out-advisories/

[9] OX Security, "Java4Shell (CVE-2026-114938): Easy to crash, hard to exploit — less than 0.12% of JVMs estimated at risk of RCE," Nov. 2026. https://www.ox.security/blog/java4shell-cve-2026-114938-rce-risk/

[14] M. Souppaya, K. Scarfone and D. Dodson, "Secure Software Development Framework (SSDF) Version 1.1," NIST SP 800-218, National Institute of Standards and Technology, Feb. 2022. https://csrc.nist.gov/pubs/sp/800/218/final