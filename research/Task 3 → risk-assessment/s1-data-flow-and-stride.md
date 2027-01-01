# S1 Data-Flow Diagram and STRIDE Threat Model

## 1. Introduction

This section examines the login request flow of System S1, the university's Keycloak single sign-on service. It identifies where untrusted data enters the system, where Base64 decoding may occur, and whether decoding happens before or after authentication.

Base64 decoding can occur before authentication in request-processing paths such as HTTP Basic authentication, JWTs, and SAML messages. Therefore, an attacker may reach a vulnerable decoder before the application establishes the user's identity [11].

The diagram presents a simplified teaching model of the S1 login flow. It does not claim that every Keycloak login request follows this exact path. The vulnerable decoder is reached only when a request-processing path invokes `java.util.Base64` with attacker-controlled input.

## 2. Data-Flow Diagram (DFD)

### 2.1 Diagram

```mermaid
flowchart LR
    A["User's Browser<br/>Untrusted client"]

    subgraph TB1["Trust Boundary 1: Internet / University Network"]
        B["Reverse Proxy<br/>Request forwarding"]
    end

    subgraph TB2["Trust Boundary 2: Keycloak Application Environment"]
        C["Keycloak Request Handler<br/>Receives login request"]
        D["Base64 Decoder<br/>java.util.Base64"]
        E["Authentication Validation<br/>Verify identity and credentials"]
    end

    subgraph TB3["Trust Boundary 3: Internal Data Environment"]
        F[("Keycloak Database<br/>User and identity data")]
    end

    A -->|"1. Login request and untrusted input"| B
    B -->|"2. Forward request"| C
    C -->|"3. Base64-bearing data, if applicable"| D
    D -->|"4. Decoded data"| E
    E -->|"5. Required database operation"| F
    F -->|"6. User and identity information"| E
    E -->|"7. Authentication result"| C
    C -->|"8. Response"| B
    B -->|"9. Response to browser"| A

    classDef untrusted fill:#fce8e6,stroke:#b3261e,color:#222
    classDef processing fill:#e8f0fe,stroke:#1a73e8,color:#222
    classDef database fill:#e6f4ea,stroke:#188038,color:#222

    class A untrusted
    class B,C,D,E processing
    class F database
```

### 2.2 Explanation of the Data Flow

1. **Browser sends a request:** The browser sends a login request that may contain attacker-controlled data.
2. **Reverse proxy receives the request:** The proxy forwards the request to Keycloak. It does not automatically make incoming data trustworthy.
3. **Keycloak processes the request:** Keycloak receives the request and processes its relevant fields.
4. **Base64 decoding occurs:** If the request-processing path contains Base64 data, Keycloak may invoke `java.util.Base64`. This operation may occur before authentication is completed.
5. **Authentication validation:** Keycloak validates the relevant credentials or authentication information.
6. **Database interaction:** Keycloak performs the required database operations as part of authentication and identity management.
7. **Authentication result:** Keycloak produces an authentication result and returns a response through the reverse proxy to the browser.

### 2.3 Trust Boundaries

The diagram identifies three important trust boundaries:

- **Trust Boundary 1 — Internet and university network:** The browser is outside the trusted application environment. Incoming requests must be treated as untrusted.
- **Trust Boundary 2 — Keycloak application environment:** The reverse proxy forwards requests to Keycloak. Incoming request data remains untrusted until safely validated.
- **Trust Boundary 3 — Internal data environment:** The database contains identity and user information. Access must be restricted to authorised application operations.

A trust boundary does not mean that every component inside it is automatically secure. Data crossing a boundary must be validated, and access must be controlled.

### 2.4 Why the Decoding Position Matters

Base64 decoding may take place before authentication validation. If attacker-controlled input reaches a vulnerable decoder at this stage, an attacker may trigger the vulnerability without having a valid account.

Therefore, authentication alone cannot protect a component that processes untrusted input before authentication. The decoder must be protected independently through patching, safe input processing, and other security controls [4], [11].

## 3. STRIDE Threat Modelling

STRIDE is a threat-modelling approach used to identify six categories of security threats:

- **S — Spoofing:** Pretending to be another user or system.
- **T — Tampering:** Modifying data without authorisation.
- **R — Repudiation:** Denying an action when evidence is insufficient to establish what happened.
- **I — Information Disclosure:** Exposing information to unauthorised parties.
- **D — Denial of Service:** Making a service unavailable to legitimate users.
- **E — Elevation of Privilege:** Gaining permissions or capabilities beyond those legitimately assigned.

The following table applies these categories to the S1 login request flow, particularly the Base64 decoding stage.

| STRIDE category | Potential threat to S1 | Possible security consequence |
|---|---|---|
| Spoofing | An attacker attempts to impersonate a legitimate user using manipulated authentication data. | Unauthorised access if authentication controls are bypassed. |
| Tampering | Crafted Base64 input causes memory corruption in the vulnerable decoder. | Modification of memory or application data, affecting system integrity. |
| Repudiation | An attacker submits malicious requests without becoming authenticated. | Difficulty attributing activity if request logging is insufficient. |
| Information Disclosure | Memory corruption exposes information from neighbouring heap objects. | Disclosure of sensitive memory or application data. |
| Denial of Service | Malformed input triggers a crash in the vulnerable decoding routine. | Keycloak disruption and loss of access to university SSO services. |
| Elevation of Privilege | Successful exploitation allows code execution in the Keycloak process context. | Unauthorised control over the application and potentially connected resources. |

## 4. Two Most Serious Threats

### 4.1 Elevation of Privilege — Remote Code Execution

Elevation of privilege is one of the most serious threats because successful exploitation could allow an attacker to execute code within the Keycloak process.

The vulnerable Base64 decoder may perform an out-of-bounds heap write following an integer underflow. If an attacker exploits this memory corruption and achieves reliable code execution, the attacker may gain capabilities beyond those normally available to an unauthenticated user.

Because Keycloak provides single sign-on for university staff and students, compromising this service could affect other connected systems. The actual impact depends on the privileges of the Keycloak process and the resources it can access.

The assignment reports pre-authentication code execution against Keycloak in the researcher's testing [1]. However, actual exposure depends on the Java runtime build, processor support, whether the vulnerable Base64 intrinsic is active, and whether attacker-controlled input can reach it.

### 4.2 Denial of Service — Service Crash

Denial of Service is also a major threat because crashing a vulnerable service is easier than achieving reliable remote code execution.

An attacker may send crafted Base64 input that reaches the vulnerable decoder and causes memory corruption. This may crash the Keycloak process or interrupt its availability.

Since Keycloak provides authentication for university services, an outage could prevent staff and students from accessing systems that depend on single sign-on. Even without code execution or data theft, this disruption could have significant operational consequences.

The assignment states that the vulnerability is relatively easy to use to crash a vulnerable service, while reliable code execution requires more complex exploitation [7], [9].

## 5. Security Recommendations from the Threat Model

The STRIDE analysis suggests the following controls:

1. **Patch the Java runtime:** Install the vendor's fixed Java build and restart Keycloak so that it uses the corrected runtime.
2. **Apply a verified interim JVM workaround:** If immediate patching is not possible, use an appropriate workaround to disable the vulnerable code path. Verify its effectiveness on the installed runtime.
3. **Validate untrusted input:** Validate Base64 input at the application boundary and reject malformed input before sensitive processing.
4. **Enforce input-size limits:** Restrict the size of unauthenticated input to reduce opportunities for abuse.
5. **Restrict network access:** Limit access to Keycloak where operationally possible, particularly before patching.
6. **Apply least privilege:** Run Keycloak with only the permissions necessary for its operation, reducing the potential impact of compromise.
7. **Monitor requests and failures:** Monitor suspicious authentication requests, repeated malformed inputs, unexpected process crashes, and unusual application behaviour.

These measures provide multiple layers of protection. However, input validation, network restrictions, and authentication controls do not replace installing the fixed Java runtime.

## 6. Conclusion

The S1 data-flow diagram shows that attacker-controlled input may reach the Base64 decoder before Keycloak completes authentication. This creates a security weakness because an unauthenticated attacker may reach vulnerable processing functionality.

The STRIDE analysis identifies elevation of privilege through potential remote code execution and denial of service through service crashes as the two most serious threats. These threats are particularly important because Keycloak supports single sign-on for university users.

The university should prioritise patching the runtime, applying verified interim protections, restricting unnecessary access, and monitoring the authentication service. The analysis demonstrates why security controls must protect input-processing components before authentication rather than relying on authentication alone.