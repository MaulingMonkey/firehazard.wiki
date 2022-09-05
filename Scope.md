## In scope
To define the project scope:
* Windows specific APIs
* User-mode friendly sandboxing-related API
* Supporting APIs such as pipes - for IPC w/ sandboxed code - that aren't *strictly* part of the core act of sandboxing.
* Examples for playing friendly with various VMs, JITs, or interpreters.

## Out of scope
To avoid infinite scope creep:
* Linux, OS X, BSD, etc. sandboxing.
    * While not in scope, similar OS-specific crates would be worth linking to!
* High level opinionated abstraction layers.
    * Instead focus on just the low level unopinionated layer.
    * Example code can mimic this somewhat (e.g. see `max_sandbox`), but isn't a stabilized public interface component.
    * Could be worth linking to high level crates built atop this, possibly by spinning off example code into a new crate.
* Kernel-mode sandboxing (Hyper-V, etc.)
    * Might later add to scope, but I'm hesitant to get into that space.
    * Doesn't fit my current needs.
    * Increases security concerns, which is going "the wrong way" so to speak.
* JITs, bytecodes, or interpreter implementations or maintainence
    * Interop examples are okay though.
* Virtual machines for x86/x64/arm/aarch64/ppc/???
    * Interop examples are okay though.
