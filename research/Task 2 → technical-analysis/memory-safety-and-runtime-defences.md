# Java4Shell: Memory Safety, JVM Intrinsics and Runtime Defences

## 1. Introduction

Java is generally considered memory-safe because its runtime manages memory, checks array boundaries and prevents many common memory errors.

However, Java4Shell demonstrates that these protections do not eliminate every possibility of memory corruption. The vulnerability affects an optimised HotSpot JVM intrinsic used for Base64 decoding on certain x86-64 processors supporting AVX-512 VBMI instructions [1], [7].

This case shows that application security depends not only on the programming language but also on the correctness of the runtime components executing the application.

## 2. How Java4Shell bypasses normal Java memory protections

### 2.1 Java memory safety

Ordinary Java array operations perform bounds checks. Accessing an index outside an array's valid range normally produces an exception instead of an uncontrolled memory write.

This protection is one reason Java applications are generally considered memory-safe.

### 2.2 JVM intrinsics

A JVM intrinsic is an optimised implementation of a standard library operation. HotSpot can replace certain methods with processor-specific machine instructions to improve performance.

Unlike ordinary Java array operations, low-level intrinsic implementations must correctly enforce their own memory boundaries [1].

In Java4Shell, an error in the padding-handling logic of the optimised Base64 decoder allows an out-of-bounds write.

Therefore, the problem is not that Java's ordinary bounds checking has stopped working. The problem is that this particular low-level implementation does not correctly enforce memory boundaries.

### 2.3 Just-in-time (JIT) compilation

HotSpot uses just-in-time compilation to improve application performance. Frequently used Java methods can be compiled into native machine code while the application is running.

Java4Shell involves the vulnerable Base64 intrinsic in the optimised execution path. Whether this path is used depends on runtime behaviour and processor-specific implementation selection [1], [7].

Consequently, identifying the Java application alone is not enough to determine exposure. The Java build, processor features, execution path and accessibility of attacker-controlled input must also be considered.

## 3. The trusted computing base (TCB)

The trusted computing base is the collection of hardware, software and mechanisms that must operate correctly to enforce a system's security properties.

For a Java application, it includes:

- The Java Virtual Machine.
- The HotSpot runtime and memory-management mechanisms.
- JIT compilation components.
- Processor-specific intrinsic implementations.
- Relevant operating-system and hardware protections.

Java applications depend on these components for safe execution.

Java4Shell demonstrates why the JVM belongs to the trusted computing base. Even correctly written Java applications can be affected when a runtime component contains a memory-corruption vulnerability.

The lesson is that using a memory-safe programming language does not automatically make every component of its execution environment safe.

## 4. Week 6 security defences

The following table relates Java4Shell to the four security defences covered in Week 6.

| Defence | Purpose | Relevance to Java4Shell |
|---|---|---|
| Bounds checking | Prevents memory access outside valid boundaries. | Ordinary Java operations receive automatic checks, but the vulnerable intrinsic must enforce its own boundaries correctly. |
| ASLR | Randomises memory locations to make addresses harder to predict. | Makes reliable memory-address discovery and RCE more difficult, but does not prevent the original memory corruption. |
| DEP/NX | Prevents execution of instructions from memory regions marked non-executable. | Can make some exploitation techniques harder, but does not prevent heap corruption or service crashes. |
| Memory-safe languages | Reduce common memory-management errors through language and runtime protections. | Java provides substantial protection in ordinary code, but unsafe runtime implementations can still introduce memory-corruption vulnerabilities. |

### 4.1 Bounds checking

Bounds checking ensures that memory operations remain within valid array or memory boundaries.

Ordinary Java operations receive this protection automatically. However, the vulnerable intrinsic performs low-level memory operations and must calculate its destination boundaries correctly.

In Java4Shell, an error in the relevant calculation allows a write to extend beyond the allocated array.

Therefore, bounds checking remains an important defence, but the vulnerable implementation does not correctly enforce the required boundaries.

### 4.2 Address Space Layout Randomisation (ASLR)

ASLR randomises important memory locations, making it more difficult for attackers to predict where objects or code are located.

This is particularly important when an attacker attempts to turn memory corruption into reliable remote code execution. Calif reports a memory-reading technique called JavaBleed that can help disclose memory contents [1].

However, ASLR does not prevent the original memory-corruption operation.

**Why does ASLR raise the barrier for RCE but not necessarily for DoS?**

A denial-of-service attack may only need to trigger the vulnerable write and crash the Java process. It does not necessarily require knowledge of memory addresses or execution of malicious code.

RCE is more demanding because the attacker must turn memory corruption into controlled execution. Address randomisation makes this more difficult.

Therefore, ASLR can reduce the reliability of code-execution exploitation without necessarily preventing service crashes.

### 4.3 Data Execution Prevention (DEP/NX)

DEP/NX marks certain memory regions as non-executable. This prevents attackers from executing instructions directly from memory regions intended to hold data.

It can make some exploitation techniques more difficult. However, DEP/NX does not prevent an out-of-bounds write, heap corruption or an application crash.

It is therefore an additional defence, not a replacement for fixing the underlying vulnerability.

### 4.4 Memory-safe languages

Memory-safe languages aim to prevent errors such as invalid memory access and unsafe memory manipulation.

Java normally provides these protections through its runtime. However, Java4Shell shows that a memory-safe language can still depend on lower-level components that must manage memory correctly.

The vulnerable intrinsic demonstrates how a runtime optimisation can introduce a memory-safety problem even when the application itself is written in Java.

Memory safety must therefore be considered across the complete execution environment, including runtime and native-code components.

## 5. Why processor-specific vulnerabilities can escape ordinary testing

Java4Shell affects a specific execution path involving x86-64 processors with AVX-512 VBMI support. The assignment identifies Intel Xeon Ice Lake, Sapphire Rapids, Emerald Rapids and Granite Rapids, and AMD Zen 4 or newer as examples of relevant processors [1].

This creates a testing challenge because not all computers support the same processor instruction sets.

Several factors explain why the vulnerability may escape ordinary testing:

1. **Hardware differences:** Developers may test on processors without AVX-512 VBMI support, so the vulnerable intrinsic may not be selected.

2. **Different runtime configurations:** Java distributions and builds can differ. A test environment may not use the same affected runtime as production.

3. **JIT compilation behaviour:** Tests may not exercise the same optimised execution path used under production runtime conditions.

4. **Limited input coverage:** Ordinary tests may include valid Base64 strings but miss unusual padding patterns and boundary conditions.

5. **Incomplete hardware coverage:** Testing on one processor model cannot establish that processor-specific implementations work correctly across all supported platforms.

A stronger testing strategy should cover different processor features, affected Java builds, boundary-value inputs and unusual Base64 padding cases. It should also verify the optimised execution path rather than testing only the ordinary Java implementation.

## 6. Conclusion

Java4Shell demonstrates that Java's memory-safety guarantees are not absolute across every component of its runtime environment.

Ordinary Java array operations benefit from automatic bounds checking, but JVM intrinsics use optimised low-level implementations that must enforce memory boundaries correctly. The vulnerable Base64 intrinsic fails to do this, allowing memory corruption.

The case also demonstrates the importance of the trusted computing base. The JVM, JIT compiler and processor-specific routines are essential components of the environment on which Java applications depend.

Finally, ASLR and DEP/NX can make exploitation more difficult, particularly remote code execution, but they do not eliminate the underlying vulnerability or reliably prevent denial of service. Correct implementation, patching and comprehensive testing across processor configurations remain essential.