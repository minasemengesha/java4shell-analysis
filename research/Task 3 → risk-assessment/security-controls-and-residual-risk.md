# Security Controls and Residual Risk

## 1. Introduction

The university should use a combination of immediate compensating controls and long-term remediation to reduce the risk of Java4Shell (CVE-2026-114938). The most effective solution is to install a fixed Java runtime and restart the affected applications. However, because the five systems may not all be patched immediately, temporary controls are necessary to reduce exposure while remediation is being completed.

Controls should address the conditions required for exploitation: a vulnerable Java build, a processor supporting AVX-512 VBMI, execution of the vulnerable Base64 decoder intrinsic, and attacker-controlled input reaching `java.util.Base64` [1], [4], [7].

## 2. Interim Controls Before Patching

### 2.1 Apply a JVM workaround

Where patching is not immediately possible, administrators should consider disabling the vulnerable execution path using a supported JVM configuration. The assignment sources identify two possible approaches:

- `-XX:UseAVX=2`
- `-XX:+UnlockDiagnosticVMOptions -XX:-UseBASE64Intrinsics`

The exact option must be checked against the relevant Java vendor and runtime. Administrators should test the configuration in a controlled environment and confirm that it is active after restarting the application. A workaround should not be assumed effective merely because the option was added to a configuration file [7], [11].

**Operational trade-off:** Disabling or limiting processor-specific optimisations may reduce application performance. The university may experience slower response times or increased resource consumption.

**Possible failure:** The option may be incorrectly configured, unsupported by a particular runtime, or not applied to the JVM process actually running the application. In addition, a workaround that is effective on one Java build may not behave identically on another. Therefore, the university must verify the effective runtime configuration rather than relying only on the written configuration.

### 2.2 Validate Base64 input and enforce size limits

Applications should validate Base64 input at the application boundary before passing it to the decoder. They should reject malformed input and enforce reasonable maximum input sizes. These controls reduce the amount of attacker-controlled data that reaches the vulnerable decoding path [4].

**Operational trade-off:** Strict validation and size limits may reject legitimate requests containing unusually large or differently formatted data. Developers must select limits that protect the application without unnecessarily disrupting normal users.

**Possible failure:** Validation may be incomplete or implemented in only one request path. Another application component may still pass attacker-controlled input directly to `java.util.Base64`. Consequently, input validation is a compensating measure, not a replacement for installing the security fix.

### 2.3 Restrict network access and unauthenticated requests

The university should temporarily restrict access to exposed services, especially S1 (Keycloak) and S5 (the vendor appliance). Access should be allowed only from necessary networks and trusted sources. Where practical, administrators should reduce unnecessary unauthenticated access and place exposed services behind appropriately configured security controls [4], [11].

**Operational trade-off:** Network restrictions may make services less accessible to legitimate students, staff, remote users, or administrators. The university must balance security with service availability.

**Possible failure:** Network restrictions may not stop an attacker who already has access through an internal network, a compromised trusted system, or another permitted route. They also do not remove the underlying vulnerability.

## 3. Long-Term Controls

### 3.1 Install fixed Java versions and verify running applications

The university should upgrade affected Java installations to the fixed versions identified by the relevant vendor advisory. Administrators must verify the exact Java build, not just the major version, and restart affected services so that they actually run the patched runtime.

For products that bundle their own Java runtime, the university should obtain and install the vendor's updated product release. Updating the operating system's Java installation alone may leave a bundled vulnerable runtime unchanged [2], [3], [7].

### 3.2 Maintain a complete Java runtime inventory

The university should maintain an inventory of Java installations across servers, virtual machines, containers, and third-party products. Each record should include the Java vendor, exact build, processor model and relevant processor features, application, and patch status.

This reduces the chance that an overlooked runtime remains vulnerable. It is particularly important for S4 and S5, where bundled or unknown Java versions make exposure difficult to determine.

### 3.3 Improve secure development and testing

Development teams should review how applications process untrusted input, especially before authentication. Security testing should include malformed Base64 inputs, boundary conditions, and testing on supported processor configurations. Regression tests should be retained after remediation to help detect similar defects in future releases.

## 4. Application of Secure-Design Principles

The proposed controls apply the following secure-design principles:

| Principle | Application to Java4Shell | Security benefit |
|---|---|---|
| Defence in depth | Combine patching, JVM workarounds, input validation, network restrictions, monitoring, and least privilege. | If one control fails, other controls can still reduce the likelihood or impact of exploitation. |
| Fail-safe defaults | Deny unnecessary network access and unauthenticated requests by default; explicitly allow only required access. | Reduces the number of paths through which an attacker can reach exposed services. |
| Least privilege | Run Java applications with only the operating-system, file, database, and network permissions they require. | If memory corruption leads to code execution, the attacker's potential access and impact may be limited. |
| Secure defaults | Use fixed Java builds and secure application configurations as the standard deployment baseline. | Reduces the chance that new or rebuilt systems are deployed with vulnerable or unnecessarily exposed configurations. |

These principles do not all remove the vulnerability in the same way. Installing a fixed runtime directly removes the vulnerable Java build condition. A verified JVM workaround aims to prevent the vulnerable intrinsic from being used. Input validation and network restrictions reduce the opportunities for attacker-controlled input to reach the decoder. Least privilege mainly reduces the consequences if exploitation succeeds; it does not itself prevent the vulnerable code from executing.

## 5. Specific Response for S5

S5 requires special attention because it is an internet-facing vendor appliance with an unknown Java version and unknown processor model, while the vendor has not yet provided a fix. The university cannot confidently classify it as safe because two important exposure conditions remain unverified.

The university should:

1. Contact the vendor and request the exact bundled Java build, processor compatibility information, and a security remediation schedule.
2. Restrict access to the appliance to essential users and trusted networks.
3. Determine whether a vendor-supported JVM workaround is available and verify it before relying on it.
4. If the university cannot establish that the appliance is safe or apply an effective workaround, consider isolating it or temporarily disabling external access, subject to operational requirements.
5. Monitor the appliance for unusual requests, crashes, unexpected process activity, and other indicators of compromise.

Because S5 is internet-facing and its exposure cannot be determined, uncertainty should increase its remediation priority. The absence of a vendor fix does not mean the appliance is safe. If the appliance must remain operational, the university should document the risk and obtain explicit approval for continued use under compensating controls.

## 6. Residual Risk

Even after applying interim controls, residual risk remains. A workaround may be misconfigured, input validation may not cover every decoding path, and network restrictions may not prevent attacks from trusted or internal sources. Least privilege can reduce the impact of successful exploitation but cannot guarantee that memory corruption will not occur.

S5 presents the greatest unresolved uncertainty because its Java version and processor model are unknown and a vendor fix is unavailable. The university should therefore treat it as potentially exposed until sufficient evidence establishes otherwise.

The final objective must be to install and verify fixed software on every affected system. Interim controls reduce risk while patching is underway, but they should not become a permanent substitute for remediation [4], [7], [11].

## 7. Conclusion

The university should adopt a defence-in-depth approach: apply verified JVM workarounds and temporary access restrictions where necessary, validate untrusted input, enforce least privilege, maintain an accurate Java inventory, and install fixed vendor-supported runtimes as soon as possible. S5 should receive particular attention because its exposure remains uncertain. These measures reduce both the likelihood and potential impact of Java4Shell, while recognising that the underlying risk remains until affected systems are properly remediated.