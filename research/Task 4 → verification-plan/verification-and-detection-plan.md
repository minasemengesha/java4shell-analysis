# Task 4(a): Verification and Detection Plan

## 1. Introduction

The purpose of this plan is to determine whether the university's five Java-based systems are vulnerable to Java4Shell (CVE-2026-114938), verify that security controls are effective, and identify possible exploitation attempts.

The process covers Java runtime versions, processor capabilities, active JVM configurations, security workarounds, application logs, and regression testing. All checks should be performed by authorised university IT and security personnel using approved tools.

Because Java4Shell is a runtime-level vulnerability, checking only the Java version reported by an application is insufficient. The university must also identify bundled runtimes, container images, processor features, and the actual JVM configuration used by each running application.

This is a written verification plan. It does not require running exploit code, downloading proof-of-concept files, or testing production systems.

## 2. Verification and Detection Checks

### Check 1: Inventory All Java Runtime Environments

**Purpose:** Identify every Java runtime used by S1–S5, including bundled runtimes and those installed inside containers.

**Method:** Conduct an authorised software inventory. Inspect operating-system package records, Java installation directories, application configurations, service definitions, container image manifests, and running application environments. Record each runtime's vendor, distribution, release line, and complete build number.

Pay particular attention to S4 Elasticsearch and S5 the vendor appliance because both use bundled Java runtimes. Container images should also be inspected because their Java versions may differ from the host operating system.

**Expected secure result:** Every Java runtime is identified, documented, and associated with its application or service. No unknown or unmanaged Java installation remains.

**Observable evidence:** A central inventory containing the system name, application, Java vendor, complete version, installation location, container image identifier where applicable, and inventory date.

### Check 2: Confirm the Actual Running Java Version

**Purpose:** Verify that each application is running a patched Java version rather than relying only on the version installed on the server.

**Method:** After applying the relevant vendor security update, inspect the Java runtime used by each running application through approved administrative methods. Compare its complete build number with the applicable vendor advisory and the assignment's affected-version information.

For example, the first fixed Oracle Java builds include 17.0.21.1 and 21.0.13.1. Vendor-specific build numbers must be checked because different OpenJDK distributions may use different numbering systems.

For bundled runtimes, verify the version actually used by the application rather than the system-wide Java installation. Restart applications after patching so they load the updated runtime.

**Expected secure result:** Every application runs a verified fixed Java build. No application continues using an affected runtime after patching.

**Observable evidence:** Running-process inspection records, vendor version output, package or application update records, restart timestamps, and patch-verification reports.

### Check 3: Verify Processor Features

**Purpose:** Determine whether each system uses a processor that supports AVX-512 VBMI, one of the stated exposure conditions for Java4Shell.

**Method:** Use authorised hardware inventory and processor-identification tools to record the processor model, architecture, and supported instruction-set features for every host.

Compare the results with the affected processor information in the case background, paying particular attention to Intel Xeon Ice Lake, Sapphire Rapids, Emerald Rapids, Granite Rapids, and AMD Zen 4 or newer.

For virtual machines and cloud instances, verify the processor features exposed to the guest operating system. Do not assume that the physical host's capabilities are identical to those available to the virtual machine.

**Expected secure result:** Each system has a documented processor assessment. Systems without AVX-512 VBMI are identified as not meeting this hardware exposure condition.

**Observable evidence:** Hardware inventory reports, processor model information, virtual-machine configuration records, and an AVX-512 VBMI capability assessment for S1–S5.

### Check 4: Verify Interim JVM Workarounds

**Purpose:** Confirm that any temporary JVM workaround applied before patching is correctly configured and active.

**Method:** Review the actual JVM startup configuration and service definitions for the relevant options. The assignment identifies two possible approaches:

- `-XX:UseAVX=2`
- `-XX:+UnlockDiagnosticVMOptions -XX:-UseBASE64Intrinsics`

Verify that the selected option is included in the configuration used by the running application and confirm through approved JVM configuration inspection that it has taken effect.

The second option requires particular care because VulnCheck reports that `-XX:-UseBASE64Intrinsics` must be preceded by `-XX:+UnlockDiagnosticVMOptions`. Administrators should verify the complete configuration rather than assume the workaround is active.

**Expected secure result:** Systems relying on a workaround have a correctly configured and verified option that disables the vulnerable execution path. The workaround remains documented as temporary until a fixed runtime is deployed.

**Observable evidence:** JVM startup and service configuration records, process command-line information, configuration-management reports, and administrator verification records.

### Check 5: Detect Exploitation Attempts and Suspicious Requests

**Purpose:** Identify possible attempts to reach vulnerable Base64 decoding functionality through attacker-controlled input.

**Method:** Monitor reverse-proxy, authentication-service, application, and security-monitoring logs for unusual requests involving malformed or repeated Base64 input, unexpected authentication failures, abnormal request patterns, and suspicious activity around authentication endpoints.

Correlate these events with application request timestamps and available network security alerts. Investigate suspicious activity without assuming that every malformed Base64 request represents a successful exploit.

Monitoring should also consider systems that accept incoming connections and Java clients that process data from external TLS servers.

**Expected secure result:** Suspicious requests are detected, recorded, and investigated. Security personnel can distinguish ordinary invalid input, possible exploitation attempts, and evidence of confirmed compromise.

**Observable evidence:** Centralised log records, security alerts, investigation tickets, timestamps, available source information, and documented incident-analysis results.

### Check 6: Monitor Application Crashes and Abnormal Behaviour

**Purpose:** Detect possible denial-of-service effects or runtime instability associated with Java4Shell.

**Method:** Monitor application availability, JVM process termination, unexpected restarts, crash reports, memory-related errors, and abnormal service resource consumption.

Correlate unusual crashes with incoming request records and application error logs. Compare crash timestamps with suspicious Base64-related requests and investigate whether the affected service was using a potentially vulnerable runtime.

**Expected secure result:** Unexpected JVM crashes and service interruptions are detected promptly. Unexplained crashes involving potentially affected runtimes are investigated as possible security events.

**Observable evidence:** Application availability reports, JVM crash logs, operating-system event records, service restart histories, monitoring alerts, and incident investigation reports.

### Check 7: Perform Security Regression and Fuzz Testing

**Purpose:** Reduce the possibility that similar Base64 decoding memory-corruption flaws remain undetected in future Java runtime updates.

**Method:** Introduce controlled security regression testing in the university's approved Java runtime testing environment.

Use structured fuzz testing to generate different Base64 inputs, including invalid characters, varying input lengths, unusual padding patterns, and short padded endings. Test approved decoder implementations across relevant processor configurations and JVM execution paths.

Compare the optimised decoder's behaviour with a trusted reference implementation. Test valid and invalid inputs, checking that invalid input is rejected without memory corruption, unexpected writes, or process crashes.

Testing must take place in an isolated, authorised development environment using approved test methods. It must not involve Java4Shell exploit code or production systems.

**Expected secure result:** The decoder correctly processes valid input and safely rejects invalid input. No out-of-bounds memory access, unexpected memory corruption, or unexplained JVM crash occurs during testing.

**Observable evidence:** Test plans, generated test-case records, coverage reports, comparison results, crash and error reports, and approved regression-test results.

**Why this measure could catch the flaw:** Ordinary testing may use common Base64 inputs and fail to exercise unusual padding patterns or processor-specific intrinsic code. Fuzz testing explores a wider range of inputs. Combining it with testing on AVX-512 VBMI-capable hardware and relevant JVM execution paths improves the chance of detecting defects that ordinary functional tests could miss.

### Check 8: Verify Remediation and Track Residual Risk

**Purpose:** Confirm that identified weaknesses have been corrected and that remaining exposure is formally managed.

**Method:** Compare the results of Checks 1–7 with the university's risk register. Confirm that patched systems run fixed builds, workarounds have been verified where necessary, and systems with unknown runtime or processor details have assigned remediation actions.

For S5, obtain written confirmation from the appliance vendor about the bundled Java version, processor compatibility, and availability of a security update. If the vendor cannot confirm the system's safety, retain it as potentially exposed and apply appropriate temporary restrictions.

Repeat relevant checks after updates, application changes, container rebuilds, or infrastructure changes.

**Expected secure result:** Every system has a documented security status, remediation owner, and evidence supporting its exposure assessment. Unknown exposure is not treated as proof of safety.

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

S5 requires particular attention because its bundled Java version and processor model are unknown and the vendor has not issued a fix. Until these details are verified and appropriate remediation is available, the university should treat the appliance as potentially exposed and maintain compensating security controls.

The verification process should be repeated after patching and significant system changes to ensure that security improvements remain effective.