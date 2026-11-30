# Java4Shell: Memory Safety, JVM Intrinsics and Runtime Defences

## 1. Introduction

Java is commonly described as a memory-safe programming language because its runtime normally manages memory allocation and deallocation, checks array boundaries and prevents many common memory errors.

However, Java4Shell demonstrates that these protections do not eliminate every possibility of memory corruption. The vulnerability exists in an optimised HotSpot JVM intrinsic used for Base64 decoding on certain x86-64 processors supporting AVX-512 VBMI instructions [1], [7].

The case illustrates an important distinction: the safety of a programming language depends not only on application code but also on the correctness of the runtime components that execute that code.

## 2. How Java4Shell bypasses normal Java memory protections

### 2.1 Java memory safety

In ordinary Java code, the runtime performs array bounds checks. These checks prevent a program from accessing an array element outside its valid index range.

For example, if an array contains 10 elements, accessing an index outside the range 0–9 normally results in an exception rather than an uncontrolled write into neighbouring memory.

This protection is an important reason Java applications are generally considered memory-safe.

### 2.2 JVM intrinsics

A JVM intrinsic is a specially optimised implementation of a standard library operation. Instead of executing the normal Java implementation, HotSpot can replace certain methods with highly optimised machine-level instructions.

These implementations improve performance, but they introduce additional responsibility. Unlike ordinary Java array operations, intrinsic code is not automatically protected by Java's usual array bounds checks. Its implementation must correctly enforce memory boundaries itself [1].

In Java4Shell, the vulnerable intrinsic performs Base64 decoding using processor-specific optimised code. An error in its padding-handling logic allows an out-of-bounds write.

Therefore, the problem is not that ordinary Java array bounds checking has stopped working everywhere. The problem is that this particular low-level implementation does not correctly enforce the necessary memory boundaries.

### 2.3 Just-in-time (JIT) compilation

HotSpot uses just-in-time compilation to improve application performance.

Initially, Java code may be interpreted. When a method becomes frequently used, the JVM can compile it into native machine code while the application is running.

This process is called JIT compilation.

For Java4Shell, the vulnerable Base64 intrinsic is associated with the JIT-compiled execution path. Consequently, the vulnerability depends partly on whether the relevant decoder has been compiled and the affected processor-specific implementation is used [1], [7].

This helps explain why simply identifying a Java application is not enough to determine whether it is exposed. The runtime version, processor features, execution path and accessibility of attacker-controlled input must also be considered.

## 3. The trusted computing base (TCB)

The trusted computing base is the collection of hardware, software and mechanisms that must operate correctly to enforce a system's security properties.

For a Java application, the trusted computing base includes more than the application source code. It also includes important runtime components such as:

- The Java Virtual Machine.
- The HotSpot runtime and its memory-management mechanisms.
- JIT compilation components.
- Processor-specific intrinsic implementations.
- Relevant operating-system and hardware protections.

Java applications rely on these components to execute safely.

Java4Shell demonstrates why the JVM belongs to the trusted computing base. Even if an application is correctly written in Java, a memory-corruption flaw in its runtime can undermine the application's expected safety.

The lesson is that developers and organisations must not assume that using a memory-safe language automatically makes every component of the execution environment safe.

## 4. Week 6 security defences

The assignment asks us to relate Java4Shell to bounds checking, Address Space Layout Randomisation (ASLR), Data Execution Prevention (DEP/NX) and memory-safe languages.

| Defence | Purpose | Relevance to Java4Shell |
|---|---|---|
| Bounds checking | Prevents reads and writes outside valid memory boundaries. | Normal Java array bounds checks provide protection, but the vulnerable intrinsic must enforce its own boundaries correctly. |
| ASLR | Randomises memory locations to make addresses harder to predict. | Makes reliable memory-address discovery and code execution more difficult, but does not prevent the original out-of-bounds write. |
| DEP/NX | Prevents execution of code from memory regions marked as non-executable. | Can make some exploitation techniques harder, but does not prevent heap corruption or service crashes. |
| Memory-safe languages | Reduce or prevent common memory-management errors through language and runtime protections. | Java provides substantial protection in ordinary code, but unsafe low-level runtime implementations can still introduce memory-corruption vulnerabilities. |

### 4.1 Bounds checking

Bounds checking ensures that an operation stays within the valid boundaries of an allocated array or memory region.

In ordinary Java operations, the runtime provides this protection automatically. However, the vulnerable intrinsic performs its own low-level memory operations and must correctly calculate its destination boundaries.

The failure to maintain the correct counter and destination information allows the write to extend beyond the allocated array.

Therefore, bounds checking is relevant, but the particular vulnerable code path does not receive the same automatic protection as ordinary Java array operations.

### 4.2 Address Space Layout Randomisation (ASLR)

ASLR randomises important memory locations, making it more difficult for an attacker to predict where particular objects or code will be located.

This is especially important when an attacker attempts to turn memory corruption into reliable remote code execution. If memory addresses are unpredictable, the attacker may need an additional technique to discover relevant addresses.

Calif reports a memory-reading technique called JavaBleed that can help disclose memory contents [1].

However, ASLR does not prevent the original memory-corruption operation.

**Why does ASLR raise the barrier for RCE but not for DoS?**

A denial-of-service attack may only need to trigger the vulnerable memory write and cause the Java process to crash. It does not necessarily require the attacker to know specific memory addresses or execute malicious code.

Remote code execution is more demanding because the attacker must turn the corruption into controlled execution. Address randomisation makes this more difficult.

Therefore, ASLR can reduce the reliability of code-execution exploitation without necessarily preventing service crashes.

### 4.3 Data Execution Prevention (DEP/NX)

DEP/NX marks certain memory regions as non-executable. Its purpose is to prevent attackers from placing data in a memory region and then executing that data as program instructions.

This defence can make some exploitation techniques more difficult.

However, DEP/NX does not stop an out-of-bounds write from corrupting memory. It also does not prevent a vulnerable application from crashing.

Consequently, DEP/NX is a useful additional defence, but it cannot replace fixing the underlying vulnerability.

### 4.4 Memory-safe languages

Memory-safe languages aim to prevent programming errors such as invalid memory access, buffer overflows and unsafe memory manipulation.

Java normally provides these protections through its runtime. However, Java4Shell shows that a memory-safe language can still depend on lower-level components that must manage memory correctly.

The vulnerable intrinsic is an example of how a runtime optimisation can introduce a memory-safety problem even when the application itself is written in Java.

The important lesson is that memory safety must be considered across the complete execution environment, including runtime and native-code components.

## 5. Why processor-specific vulnerabilities can escape ordinary testing

Java4Shell affects a specific execution path involving x86-64 processors with AVX-512 VBMI support. The assignment identifies Intel Xeon Ice Lake, Sapphire Rapids, Emerald Rapids and Granite Rapids, and AMD Zen 4 or newer as examples of relevant processors [1].

This creates a testing challenge because not all computers support the same processor instruction sets.

Several factors explain why the problem may escape ordinary testing:

1. **Hardware differences:** Developers may test software on processors that do not support AVX-512 VBMI. Those tests may never execute the vulnerable intrinsic.

2. **Different runtime configurations:** Java distributions and builds can differ. A test environment may not use the same affected runtime version as production.

3. **JIT compilation behaviour:** The vulnerable execution path depends on the decoder being JIT-compiled. A test may not exercise the same execution path under every runtime condition.

4. **Limited input coverage:** Ordinary testing may include valid Base64 strings but fail to cover unusual padding patterns and boundary conditions.

5. **Incomplete hardware coverage:** Testing on only one processor model cannot establish that processor-specific implementations work correctly on every supported platform.

A stronger testing strategy should include a range of processor features, affected Java builds, boundary-value inputs and unusual Base64 padding cases. It should also test the optimised execution path rather than relying only on tests of the ordinary Java implementation.

## 6. Conclusion

Java4Shell demonstrates that Java's memory-safety guarantees are not absolute across every component of its runtime environment.

Ordinary Java array operations benefit from automatic bounds checking, but JVM intrinsics use optimised low-level implementations that must enforce memory boundaries correctly. The vulnerable Base64 intrinsic fails to do this, allowing an integer underflow to lead to heap corruption.

The case also demonstrates why security depends on the trusted computing base. The JVM, JIT compiler and processor-specific routines are essential components of the environment on which Java applications rely.

Finally, ASLR and DEP/NX can make exploitation more difficult, particularly remote code execution, but they do not eliminate the underlying memory-corruption vulnerability or reliably prevent denial of service. Correct implementation, patching and comprehensive testing across processor configurations remain essential.

## 7. References

[1] Q. Luong, “Java4Shell: Write once, RCE everywhere,” Calif, 17 Nov. 2026; timeline added 19 Nov. 2026. https://calif.io/java4shell

[7] C. Condon, “Java4Shell CVE-2026-114938: Fine, I guess we'll do this again,” VulnCheck, 17 Nov. 2026. https://www.vulncheck.com/blog/java4shell