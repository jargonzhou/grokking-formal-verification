# Formal Verification: Comprehensive Survey & Undergraduate Study Agendas

> **Session Reference Export** — Taxonomy, Logical Foundations, Automated Reasoning, Concurrent & Distributed Systems Agenda, and Full Broad Curriculum.

---

## Part I: Definition & Classification of Formal Verification

**Formal verification is the use of rigorous mathematical logic and automated reasoning to prove or disprove that a hardware or software system satisfies a formal specification across all possible inputs and execution paths.**

While traditional software testing demonstrates the presence of bugs on specific test cases, formal verification provides a **mathematical guarantee of the absence of specified bugs** (or produces a counterexample trace showing how the specification can be violated).

### 1. Core Methodological Paradigms

| Category | Core Mechanism | Scope & Expressiveness | Automation Level | Representative Tools & Languages |
| :--- | :--- | :--- | :--- | :--- |
| **1. Model Checking** | Exhaustively explores the state-transition graph of a finite (or bounded) system model to verify temporal logic properties (LTL/CTL). | Finite-state or bounded instances (e.g., N=3 nodes); handles concurrency and temporal liveness well. | **Fully Automated** ("push-button" + counterexamples). | **TLA+ / TLC**, **SPIN**, **NuSMV**, **CBMC**, **Loom**, **GenMC** |
| **2. Deductive Verification (Program Logics)** | Annotates source code with formal contracts (preconditions, postconditions, loop invariants) using Hoare Logic or Separation Logic, generating Verification Conditions (VCs) discharged by SMT solvers. | Infinite/unbounded state spaces and arbitrary input sizes; verifies functional correctness directly on code. | **Semi-Automated** (humans write invariants/contracts; SMT solvers prove VCs). | **Dafny**, **F***, **Viper**, **VeriFast**, **Why3**, **SPARK Ada**, **KeY** |
| **3. Interactive Theorem Proving (ITP)** | Encodes both the system and its specification inside an expressive higher-order or dependent type theory; human engineers construct machine-checked mathematical proofs. | Arbitrarily complex mathematics, infinite systems, compilers, and concurrent separation logics. | **Human-Guided** (tactic scripts + automation hammers). | **Lean 4**, **Rocq (Coq)**, **Isabelle/HOL**, **Agda** |
| **4. Static Analysis & Abstract Interpretation** | Approximates all possible runtime behaviors over an abstract mathematical domain (e.g., intervals, octagons, ownership types) without executing the code. | Entire large codebases; proves absence of broad classes of runtime errors (buffer overflows, null dereferences, data races). | **Fully Automated** (fast, sound over-approximation, may emit false positives). | **Astrée**, **Frama-C**, **Facebook Infer**, **Rust Borrow Checker** |

*(Note: A fifth specialized category, **Equivalence Checking**, is widely used in hardware design and compiler verification to prove that two representations—such as an RTL circuit and a synthesized gate-level netlist, or unoptimized and optimized IR—behave identically across all inputs.)*

### 2. Secondary Classification Dimensions

* **Target Level (Specification vs. Implementation):**
  * *Design / Model-Level Verification:* Verifies an abstract mathematical model of a protocol or algorithm *before* writing production code (e.g., **TLA+** or **Alloy**).
  * *Code-Level Verification:* Verifies actual executable source code or binary artifacts directly (e.g., **Frama-C**, **CBMC**, **Dafny**, **Verus**, **Aeneas**).
* **Property Class (Safety vs. Liveness vs. Hyperproperties):**
  * *Safety Properties:* *"Something bad never happens"* (e.g., memory safety, mutual exclusion, type safety). Violated by a finite execution trace.
  * *Liveness Properties:* *"Something good eventually happens"* (e.g., termination, deadlock freedom, eventual consistency). Violated only by an infinite execution trace.
  * *Hyperproperties:* Relations across *multiple* execution traces simultaneously (e.g., **constant-time execution** to prevent cryptographic timing side-channels, or **non-interference** in security).
* **Underlying Reasoning Engine:**
  * *SAT / SMT-Based:* Reduces verification obligations to boolean satisfiability (SAT) or Satisfiability Modulo Theories (SMT, e.g., **Z3**, **CVC5**).
  * *Type-Theoretic / Kernel-Checked:* Relies on the Curry-Howard correspondence where proofs are terms checked by a small, trusted type-checking kernel (e.g., **Lean 4**, **Rocq**).

### 3. The Fundamental Trade-Off Triangle

```text
                 Full Automation
                       /\
                      /  \
                     /    \
                    /      \
                   /        \
   Unbounded Scope ---------- Complete Soundness
   (Infinite State)           (No False Positives)
```

* **Model Checking** gives up *Unbounded Scope* (restricting to finite states) to achieve *Full Automation* and *Complete Soundness*.
* **Abstract Interpretation** gives up *Complete Soundness/Precision* (accepting false alarms) to achieve *Full Automation* on *Unbounded Codebases*.
* **Deductive Verification & ITP** give up *Full Automation* (requiring human-written invariants or proof tactics) to verify *Unbounded Scope* with *Complete Soundness*.

---

## Part II: Comprehensive Survey of Formal Verification

### 1. Historical Lineage & Evolution

1. **1930s–1960s: Logical & Operational Foundations**
   * **Alan Turing (1949):** Wrote *"Checking a Large Routine"*, introducing assertions and rank functions (termination measures).
   * **Robert Floyd (1967) & C.A.R. Hoare (1969):** Formalized flowchart assertions and **Hoare Logic** (`{P} C {Q}`), establishing axiomatic semantics for imperative programs.
   * **Edsger Dijkstra (1975):** Introduced **Weakest Preconditions (`wp`)** and guarded commands.
2. **1970s–1980s: Type Theory & Temporal Model Checking**
   * **Per Martin-Löf (1972) & Thierry Coquand / Gérard Huet (1985):** Developed Intuitionistic Type Theory and the **Calculus of Constructions (CoC)**, leveraging the **Curry-Howard Correspondence** to launch proof assistants like Nuprl and Coq (now Rocq).
   * **Amir Pnueli (1977):** Introduced **Linear Temporal Logic (LTL)** to reason about ongoing reactive and concurrent systems.
   * **Edmund Clarke, E. Allen Emerson (1981), & Jean-Pierre Queille / Joseph Sifakis (1982):** Independently invented **Model Checking**.
3. **1990s: Symbolic Breakthroughs (BDDs & The Pentium FDIV Bug)**
   * **Kenneth McMillan (1992):** Combined **Ordered Binary Decision Diagrams (OBDDs)** with model checking (SMV), scaling verification from $10^6$ to over $10^{20}$ states.
   * **Intel Pentium FDIV Bug (1994):** A $475M hardware recall catalyzed semiconductor investment in formal equivalence and model checking.
4. **2000s: SAT/SMT Revolution & Separation Logic**
   * **CDCL SAT Solvers (GRASP, Chaff, MiniSat) & SMT Solvers (Z3, CVC3):** Transformed bounded model checking and deductive verification into practical automated engines.
   * **John Reynolds & Peter O’Hearn (2001):** Invented **Separation Logic**, enabling local, modular reasoning about mutable pointers and heap memory.
   * **Xavier Leroy (2006) & Gerwin Klein et al. (2009):** Demonstrated full-scale systems verification with **CompCert** (verified C compiler) and **seL4** (verified OS microkernel).
5. **2010s–2020s: Concurrent Separation Logic, Cloud Infrastructure & AI-Assisted Proofs**
   * **Iris Framework (2015):** Unified higher-order concurrent separation logic for verifying fine-grained lock-free algorithms and Rust's type system (**RustBelt**).
   * **Industrial Adoption:** AWS (**TLA+**, **Kani**, **Zelkova**, **Cedar**), seL4, and automotive/aerospace safety standards made formal methods mainstream, while **Lean 4** and neural theorem provers began bridging formal mathematics with automated proof search.

### 2. Mathematical Logic Foundations

* **Propositional & First-Order Logic (FOL):** Extends boolean logic with quantifiers ($\forall, \exists$), predicates, and functions, decidable over background theories (linear arithmetic, bit-vectors, arrays, uninterpreted functions).
* **Temporal Logics (LTL, CTL, CTL\*):**
  * *Linear Temporal Logic (LTL):* Reasons over single execution paths using **G** (*Globally/always*), **F** (*Finally/eventually*), **X** (*Next*), and **U** (*Until*).
  * *Computation Tree Logic (CTL):* Branches over all possible future paths using path quantifiers **A** (*For all paths*) and **E** (*There exists a path*), e.g., `AG(req -> AF ack)`.
* **Hoare Logic & Weakest Preconditions:** Axiomatizes state transitions via `{P} C {Q}`. Loops require an inductive **loop invariant** `I` and a well-founded **termination metric**.
* **Separation Logic (SL) & Concurrent Separation Logic (CSL):** Extends Hoare logic with the **separating conjunction (`P * Q`)**, asserting that `P` and `Q` hold on *disjoint* regions of the heap. The **Frame Rule** allows verifying a function locally without knowing about unrelated global memory.
* **Dependent Type Theory (CiC):** Types can depend on runtime values (e.g., `Vector α n`). Under the Curry-Howard correspondence, type-checking a proof term verifies mathematical truth.

### 3. Automated Reasoning Technologies

1. **CDCL SAT Solvers (Conflict-Driven Clause Learning):** Combine unit propagation (BCP), watched literals, non-chronological backjumping, and conflict clause learning to solve boolean CNF formulas with millions of variables.
2. **SMT Solvers (Satisfiability Modulo Theories — Z3, CVC5):** Use the **DPLL(T)** architecture, where a core SAT solver proposes boolean truth assignments and specialized theory solvers check consistency and return theory lemmas on conflict.
3. **Binary Decision Diagrams (BDDs) & IC3/PDR:**
   * *ROBDDs:* Canonical directed acyclic graphs representing boolean functions compactly for symbolic reachability analysis.
   * *IC3 / Property-Directed Reachability (PDR):* Incremental SAT-based algorithm that constructs inductive invariants frame-by-frame without unrolling the transition relation across deep steps.
4. **Superposition & E-Graph Equality Saturation:** Used in first-order automated theorem provers (**Vampire**, **E**, **Zipperposition**) and rewrite engines (**egg**) via congruence closure over E-graphs.

### 4. Verification Languages & Ecosystems

| Language / Tool | Paradigm | Underlying Logic / Engine | Primary Use Case |
| :--- | :--- | :--- | :--- |
| **TLA+ / PlusCal** | Model Checking & Proof | Temporal Logic of Actions + TLC / TLAPS | Distributed protocols, consensus algorithms, concurrent state machines. |
| **Lean 4** | Interactive Theorem Prover & FPL | Dependent Type Theory (CiC) + Typeclass Resolution | Formalizing modern mathematics (Mathlib), verified programming, metaprogramming. |
| **Rocq (Coq)** | Interactive Theorem Prover | Calculus of Inductive Constructions | Verified compilers (CompCert), cryptographic primitives, concurrent separation logic (Iris). |
| **Isabelle/HOL** | Interactive Theorem Prover | Higher-Order Logic + Sledgehammer (ATP/SMT bridge) | OS microkernels (seL4), security protocols, mathematical formalization. |
| **Dafny** | Deductive Verification | Hoare Logic + Boogie IR + Z3 SMT | Writing imperative/functional code with embedded contracts compiling to C#/Go/Rust/Java. |
| **F*** | Dependent FPL + SMT | Dependent Types + Dijkstra Monads + Z3 | High-assurance cryptography (HACL*, EverCrypt used in Firefox/Linux/Windows). |
| **Verus / Aeneas / Kani** | Rust Verification | Linear Ghost Types + Z3 (Verus), Lean 4 translation (Aeneas), CBMC (Kani) | Verifying safe and `unsafe` Rust systems code without sacrificing performance. |
| **Frama-C / CBMC** | C Verification | ACSL contracts + Abstract Interpretation / Bounded SMT | Safety-critical embedded C code (avionics, nuclear, automotive, Linux kernel). |

### 5. Internal Implementation Details

* **LCF Trusted Computing Base:** Proof assistants (**Lean 4**, **Rocq**, **Isabelle**) isolate soundness inside a small, audited **Kernel** implementing only primitive inference rules and type checking. Tactics and external SMT hammers live outside the kernel and must construct explicit proof terms checked by the kernel.
* **Deductive Verification Pipeline (VC Generation):**
  ```text
  [ Annotated Source ] ──> [ Intermediate Verification Language ] ──> [ VC Generator ] ──> [ SMT Solver ]
    (Dafny / Verus)               (Boogie / WhyML / VIR)               (WP Calculus)        (Z3 / CVC5)
  ```
  1. High-level code is lowered into an IVL (**Boogie**, **WhyML**) where loops are cut at invariants.
  2. Weakest Precondition calculus computes a monolithic First-Order Logic formula `VC`.
  3. The verifier negates `VC` (`¬VC`) and queries **Z3**: `UNSAT` proves correctness; `SAT` yields a counterexample model.
* **Model Checking State-Space Reduction:** Explicit-state model checkers (**TLC**, **SPIN**) use **64/128-bit state fingerprinting**, **Partial Order Reduction (POR)**, and **Symmetry Reduction** to prevent RAM exhaustion.

### 6. Real-World Industrial Applications

* **Cloud & Distributed Systems (AWS):** **TLA+** verifies replication and consensus in S3, DynamoDB, and EBS; **Zelkova** and **Cedar** translate IAM access policies into SMT formulas (CVC5/Z3) to mathematically prove security properties.
* **Operating Systems & Microkernels:** **seL4** provides a machine-checked Isabelle/HOL proof of functional correctness down to the ARM/RISC-V/x86 binary.
* **Compilers & Cryptography:** **CompCert** (verified C compiler in Rocq) is used in Airbus flight-control software; **HACL* / EverCrypt** (verified in F*) powers cryptography in Mozilla Firefox (NSS), Linux WireGuard, and Windows.
* **Hardware & Safety-Critical Systems:** Intel, AMD, NVIDIA, and ARM use **Sequential Equivalence Checking (SEC)**; **Astrée** and **SPARK Ada** certify DO-178C aviation and EN 50128 rail software.

---

## Part III: Limited-Scope Undergraduate Agenda — Concurrent & Distributed Systems

> **24-Week Focused Curriculum:** Tailored exclusively to temporal logic, distributed consensus model checking, linearizability, stateless concurrency testing, unbounded protocol proofs, and concurrent separation logic.

### Phase 1: State Machines, Temporal Logic & Protocol Model Checking (Weeks 1–6)

* **Core Books & Interactive Guides:**
  * *Specifying Systems: The TLA+ Language and Tools for Hardware and Software Engineers* — Leslie Lamport
  * *Practical TLA+: Planning Driven Development* — Hillel Wayne
  * *Principles of Model Checking* — Christel Baier & Joost-Pieter Katoen (Chapters 1–5 & 8)
  * *Software Abstractions: Logic, Language, and Analysis* — Daniel Jackson (relational model finding in **Alloy**)
* **Landmark Papers & Articles:**
  * *The Temporal Logic of Programs* — Amir Pnueli (1977)
  * *Time, Clocks, and the Ordering of Events in a Distributed System* — Leslie Lamport (1978)
  * *How Amazon Web Services Uses Formal Methods* — Chris Newcombe et al., *CACM* (2015)
  * *Teaching Concurrency* — Leslie Lamport (2009)
* **Phase 1 Checkpoint (End of Week 6):**
  * **Deliverable:** Model **Two-Phase Commit (2PC)** and **Raft Leader Election** in **TLA+** (or **Quint**). Specify both **safety invariants** (e.g., *Election Safety*: at most one leader per term) and **liveness properties** under weak/strong fairness, and verify them with the **TLC** model checker.

### Phase 2: Shared-Memory Concurrency, Linearizability & Stateless Model Checking (Weeks 7–12)

* **Core Books & Guides:**
  * *The Art of Multiprocessor Programming* (2nd Ed.) — Maurice Herlihy, Nir Shavit, Victor Luchangco, & Michael Spear (Chapters 1–6 & 10–11)
  * *The SPIN Model Checker: Primer and Reference Manual* — Gerard J. Holzmann
  * *Rust Atomics and Locks* — Mara Bos & *The Rustonomicon* (Concurrency & Atomics chapters)
* **Landmark Papers:**
  * *Linearizability: A Correctness Condition for Concurrent Objects* — Maurice P. Herlihy & Jeannette M. Wing (1990)
  * *Dynamic Partial-Order Reduction for Model Checking Software* — Cormac Flanagan & Patrice Godefroid (2005)
  * *GenMC: A Model Checker for Weak Memory Models* — Michalis Kokologiannakis & Viktor Vafeiadis (2021)
* **Hands-On Tools:** **Loom** (Rust) or **GenMC** (C/C++)
* **Phase 2 Checkpoint (End of Week 12):**
  * **Deliverable:** Implement a **Treiber Lock-Free Stack** and a **Michael-Scott Lock-Free Queue** in Rust or C++, deliberately inject an ABA or memory-ordering bug, catch it automatically using **Loom** or **GenMC**, then fix the bug and prove all thread interleavings pass.

### Phase 3: Deductive Verification of Distributed Systems (Weeks 13–18)

* **Core Readings & Tutorials:**
  * *Program Proofs* — K. Rustan M. Leino (Chapters 10–14)
  * *Distributed Systems Verification in Dafny* (UW & VMware Research Lecture Notes on state-machine refinement)
* **Landmark Distributed Verification Papers:**
  * *IronFleet: Proving Practical Distributed Systems Correct* — Chris Hawblitzel et al. (2015)
  * *Verdi: A Framework for Implementing and Formally Verifying Distributed Systems* — James R. Wilcox et al. (2015)
  * *Ivy: Safety Verification by Interactive Generalization* — Oded Padon et al. (2016)
  * *Protocol-Aware Recovery for Consensus-Based Storage* — Ramnatthan Alagappan et al. (2018)
  * *Anvil: Verifying Liveness of Cluster Management Controllers* — Xudong Sun et al. (2024)
* **Phase 3 Checkpoint (End of Week 18):**
  * **Deliverable:** Verify an unbounded distributed key-value store or primary-backup replication protocol in **Dafny** or **Ivy**, proving an inductive safety invariant across arbitrary node counts and message drops/reorderings.

### Phase 4: Concurrent Separation Logic & Weak Memory Models (Weeks 19–24)

* **Core Monographs & Tutorials:**
  * *Resources, Concurrency, and Local Reasoning* — Peter W. O’Hearn (2007)
  * *Iris from the Ground Up: A Modular Foundation for Higher-Order Concurrent Separation Logic* — Ralf Jung et al. (2018)
  * *A Primer on Memory Consistency and Cache Coherence* (2nd Ed.) — Vijay Nagarajan, Daniel J. Sorin, Mark D. Hill, & David A. Wood
* **Landmark Papers:**
  * *Rely-Guarantee Reasoning* — Cliff B. Jones (1983)
  * *x86-TSO: A Rigorous and Usable Programmer's Model for x86 Multiprocessors* — Peter Sewell et al. (2010)
  * *RustBelt: Securing the Foundations of the Rust Programming Language* — Ralf Jung et al. (2017)
  * *Verus: Verifying Rust Programs using Linear Ghost Types* — Andrea Lattuada et al. (2023)
* **Phase 4 Capstone Checkpoint (End of Week 24):**
  * **Choose one capstone project:**
    1. **Lock-Free Verification:** Formally verify the linearizability and memory safety of a lock-free concurrent data structure (e.g., an atomic reference counter `Arc` or lock-free queue) in **Verus** (Rust) or **Rocq/Iris**.
    2. **Verified Consensus Node:** Build a runnable, network-capable Raft or Paxos node in **Dafny** or **Verus** whose core state-transition logic is formally verified against safety violations and compiled to executable code.

### Limited-Scope Study Schedule Summary (10–12 Hours/Week)

| Weeks | Domain Focus | Key Readings | Hands-On Verification Artifact |
| :--- | :--- | :--- | :--- |
| **1–6** | Distributed Protocols & Temporal Logic | *Specifying Systems* + *Principles of Model Checking* + Pnueli (1977) + AWS (2015) | Verified 2PC & Raft leader election in TLA+ |
| **7–12** | Shared-Memory & Stateless Model Checking | *Art of Multiprocessor Programming* + Herlihy & Wing (1990) + Flanagan & Godefroid (2005) | Bug-caught & verified lock-free stack/queue in Loom/GenMC |
| **13–18** | Unbounded Distributed Proofs | *IronFleet* (2015) + *Verdi* (2015) + *Ivy* (2016) + *Anvil* (2024) | Unbounded primary-backup or KV protocol in Dafny/Ivy |
| **19–24** | Concurrent Separation Logic & Weak Memory | O'Hearn (2007) + *Iris from the Ground Up* (2018) + Sewell (2010) + *Verus* (2023) | Verified lock-free structure in Verus/Iris OR runnable verified consensus node |

---

## Part IV: Full Undergraduate Agenda — Broad Formal Verification

> **24-Week Comprehensive Curriculum:** Covers the full spectrum of formal verification across programming language semantics, interactive theorem proving, SAT/SMT internals, model checking, static analysis, and verified systems.

### Phase 1: Foundations of Logic, Types & Interactive Theorem Proving (Weeks 1–6)

* **Core Books & Interactive Textbooks:**
  * *Software Foundations* (Vol. 1: *Logical Foundations*, Vol. 2: *Programming Language Foundations*, Vol. 3: *Verified Functional Algorithms*) — Benjamin C. Pierce et al.
  * *Theorem Proving in Lean 4* — Jeremy Avigad, Leonardo de Moura, Soonho Kong, & Sebastian Ullrich
  * *The Hitchhiker’s Guide to Logical Verification* — Anne Baanen, Alexander Bentkamp, Jasmin Blanchette, Johannes Hölzl, & Jannis Limperg
  * *Types and Programming Languages (TAPL)* — Benjamin C. Pierce (Chapters 1–13)
  * *Concrete Semantics: With Isabelle/HOL* — Tobias Nipkow & Gerwin Klein
* **Landmark & Historical Papers:**
  * *Checking a Large Routine* — Alan Turing (1949)
  * *Assigning Meanings to Programs* — Robert W. Floyd (1967) & *An Axiomatic Basis for Computer Programming* — C.A.R. Hoare (1969)
  * *Guarded Commands, Nondeterminacy and Formal Derivation of Programs* — Edsger W. Dijkstra (1975)
  * *Propositions as Types* — Philip Wadler (2015)
* **Interactive Labs:** *The Natural Number Game* (Lean 4)
* **Phase 1 Checkpoint (End of Week 6):**
  * **Deliverable:** Formalize a small imperative language (Imp) with operational semantics, prove deterministic evaluation, and prove soundness of basic constant-folding optimizations in **Lean 4** or **Rocq** without using `sorry`/`Admitted`.

### Phase 2: SAT/SMT Solvers, E-Graphs & Deductive Verification (Weeks 7–12)

* **Core Books & Guides:**
  * *Decision Procedures: An Algorithmic Point of View* — Daniel Kroening & Ofer Strichman
  * *Handbook of Satisfiability* (2nd Ed.) — Edited by Armin Biere, Marijn Heule, Hans van Maaren, & Toby Walsh (Selected chapters: CDCL, MaxSAT, QBF, and SMT)
  * *Program Proofs* — K. Rustan M. Leino
  * *Programming Z3* — Nikolaj Bjørner, Leonardo de Moura, Lev Nachmanson, & Christoph Wintersteiger
  * *The Calculus of Computation* — Aaron R. Bradley & Zohar Manna
* **Landmark Papers:**
  * *GRASP: A Search Algorithm for Propositional Satisfiability* — João Marques-Silva & Karem A. Sakallah (1999) & *Chaff: Engineering an Efficient SAT Solver* — Matthew Moskewicz et al. (2001)
  * *DPLL(T): Fast Decision Procedures* — Harald Ganzinger et al. (2004)
  * *Boogie: A Modular Reusable Verifier for Object-Oriented Programs* — Mike Barnett et al. (2005)
  * *egg: Fast and Extensible Equality Saturation* — Max Willsey et al. (2021)
  * *Verus: Verifying Rust Programs using Linear Ghost Types* — Andrea Lattuada et al. (2023)
* **Phase 2 Checkpoint (End of Week 12):**
  * **Deliverable 1 (Solver Internals):** Implement a basic **CDCL SAT solver** (~400–600 lines of Rust, C++, or Python) supporting unit propagation, watched literals, and conflict clause learning.
  * **Deliverable 2 (Verification):** Write and formally verify binary search, mergesort, and a ring-buffer queue in **Dafny** or **Verus**, proving both functional correctness and termination.

### Phase 3: Temporal Logic, Model Checking & Distributed Protocols (Weeks 13–18)

* **Core Books & Resources:**
  * *Principles of Model Checking* — Christel Baier & Joost-Pieter Katoen
  * *Model Checking* (2nd Ed.) — Edmund M. Clarke, Orna Grumberg, Daniel Kroening, Doron Peled, & Helmut Veith
  * *Specifying Systems: The TLA+ Language and Tools for Hardware and Software Engineers* — Leslie Lamport
  * *Practical TLA+: Planning Driven Development* — Hillel Wayne
  * *Logic in Computer Science: Modelling and Reasoning about Systems* — Michael Huth & Mark Ryan (Chapters 3 & 6)
* **Landmark Papers:**
  * *The Temporal Logic of Programs* — Amir Pnueli (1977)
  * *Symbolic Model Checking: $10^{20}$ States and Beyond* — J.R. Burch, E.M. Clarke, K.L. McMillan et al. (1992)
  * *Symbolic Model Checking without BDDs* — Armin Biere, Alessandro Cimatti, Edmund Clarke, & Yunshan Zhu (1999)
  * *Counterexample-Guided Abstraction Refinement (CEGAR)* — Edmund Clarke et al. (2000)
  * *Understanding IC3* — Aaron R. Bradley (2012)
  * *How Amazon Web Services Uses Formal Methods* — Chris Newcombe et al., *CACM* (2015)
* **Phase 3 Checkpoint (End of Week 18):**
  * **Deliverable:** Model a fault-tolerant distributed protocol—such as **Two-Phase Commit (2PC)** or simplified **Raft leader election**—in **TLA+**, specify safety invariants (e.g., at most one leader per term) and liveness properties under message loss, and verify them with the **TLC** model checker.

### Phase 4: Separation Logic, Abstract Interpretation & Industrial Systems (Weeks 19–24)

* **Core Articles, Books & Monographs:**
  * *Static Program Analysis* — Anders Møller & Michael I. Schwartzbach (Free lecture notes)
  * *Principles of Program Analysis* — Flemming Nielson, Hanne Riis Nielson, & Chris Hankin
  * *Software Foundations Vol. 6: Separation Logic Foundations* — Arthur Charguéraud
  * *Separation Logic: A Logic for Shared Mutable Data Structures* — John C. Reynolds (2002) & *Separation Logic* — Peter O'Hearn (*CACM* Primer, 2019)
  * *Iris from the Ground Up: A Modular Foundation for Higher-Order Concurrent Separation Logic* — Ralf Jung et al. (2018)
* **Landmark Systems & Industrial Verification Papers:**
  * *Abstract Interpretation: A Unified Lattice Model for Static Analysis of Programs* — Patrick Cousot & Radhia Cousot (1977)
  * *Formal Certification of a Compiler Back-end, or: Programming a Compiler with a Proof Assistant* — Xavier Leroy (2006) (**CompCert**)
  * *seL4: Formal Verification of an OS Kernel* — Gerwin Klein et al. (2009)
  * *RustBelt: Securing the Foundations of the Rust Programming Language* — Ralf Jung et al. (2017)
  * *EverCrypt: A Fast, Verified, Cross-Platform Cryptographic Provider* — Jonathan Protzenko et al. (2020)
  * *Authorization Policy Verification with Zelkova / Cedar* — John Backes et al. (2018) & Joseph W. Cutler et al. (2024)
* **Phase 4 Capstone Checkpoint (End of Week 24):**
  * **Choose one capstone project:**
    1. **Static Analyzer:** Build an interval-domain abstract interpreter in Python/Rust/OCaml that detects potential array out-of-bounds accesses and division-by-zero bugs on a toy C-like language.
    2. **Systems Verification:** Verify a lock-free concurrent data structure (e.g., Treiber stack) or a low-level memory allocator in **Verus**, **Viper**, or **Rocq/Iris**.

### Full-Scope Study Schedule Summary (10–12 Hours/Week)

| Weeks | Phase & Core Theme | Primary Readings | Hands-On Milestone |
| :--- | :--- | :--- | :--- |
| **1–6** | Logic, Semantics & ITP | *Software Foundations* Vol. 1–2 OR *Hitchhiker's Guide to Lean 4* + Hoare (1969) | Verified Imp optimizer in Lean 4 / Rocq |
| **7–12** | SAT/SMT, E-Graphs & Deductive | *Decision Procedures* + *Program Proofs* + Ganzinger (2004) + Willsey (2021) | Custom CDCL SAT solver + verified Dafny/Verus algorithms |
| **13–18** | Temporal Logic & Model Checking | *Principles of Model Checking* + *Specifying Systems* + Pnueli (1977) + Biere (1999) | Verified 2PC or Raft consensus spec in TLA+ |
| **19–24** | Separation Logic, Static Analysis & Systems | *Static Program Analysis* + *Iris from the Ground Up* + CompCert / seL4 / RustBelt | Interval abstract interpreter OR verified concurrent stack |

# Appendix

## > brief introduction to TLA+, Quint, ...

Here is a concise, structured overview of those eleven formal verification tools, languages, and frameworks—grouped by their primary verification paradigm.

---

1. Model Checking & Protocol Specification

These tools focus on exploring state spaces and thread interleavings to catch design flaws and concurrency bugs automatically.

- [TLA+](https://github.com/tlaplus) **(Temporal Logic of Actions):** A formal specification language created by Leslie Lamport for modeling concurrent and distributed systems as mathematical state machines (`Init` and `Next` relations). It pairs with the **TLC** explicit-state model checker to verify safety invariants and temporal liveness properties before writing production code.
- [Quint](https://github.com/quint-co/quint)**:** A modern, developer-friendly specification language built on the exact same mathematical foundation as TLA+. It replaces TLA+’s LaTeX-inspired math syntax with familiar programming constructs (resembling TypeScript/Rust), adds static type checking, and integrates with Apalache (symbolic model checking) and randomized simulators.
- Loom**:** A stateless model checker and concurrency testing library for **Rust**. It replaces standard library concurrency primitives (`Arc`, `Mutex`, `AtomicUsize`) with instrumented equivalents and uses **Dynamic Partial-Order Reduction (DPOR)** to systematically explore every valid thread interleaving and weak-memory execution.
- [GenMC](https://plv.mpi-sws.org/genmc/)**:** A stateless model checker for **C and C++** concurrent programs. It executes code directly at the LLVM IR level using optimal DPOR algorithms to verify lock-free data structures under weak memory models (such as C11/C++11, RC11, and IMM) without suffering from state-space explosion.

---

2. Deductive Verification (SMT-Backed)

These languages and intermediate frameworks embed formal contracts (`requires`, `ensures`, `invariant`) directly into code and rely on automated SMT solvers (like Z3) to discharge proof obligations.

- Dafny**:** A verification-aware programming language created by K. Rustan M. Leino. You write imperative or functional code alongside preconditions, postconditions, and termination metrics; Dafny verifies the proofs via Boogie and Z3, then compiles the verified code to C#, Go, Rust, Java, or Python.
- [Ivy](https://link.springer.com/chapter/10.1007/978-3-030-53291-8_12)**:** A specification and verification language designed specifically for **unbounded distributed protocols**. It restricts specifications to a decidable fragment of First-Order Logic (**Effectively Propositional Logic / EPR**), guaranteeing that Z3 never times out and always returns either a proof or a concrete counterexample.
- [Verus](https://verus.io/)**:** A deductive verification tool for **Rust** that allows developers to prove functional correctness and memory safety of low-level systems code. Instead of heavy separation logic annotations, Verus leverages Rust’s native ownership system combined with **linear ghost types** (tracked permissions) discharged by Z3.
- Viper **(Verification Infrastructure for Permission-Based Reasoning):** An intermediate verification language and toolchain (developed at ETH Zurich) based on **Implicit Dynamic Frames** (a variant of Separation Logic). It acts as a reusable backend for front-end verifiers targeting Rust (Prusti), Python (Nagini), Go (Gobra), and Java.

---

3. Interactive Theorem Proving & Separation Logic Frameworks

These systems use expressive type theories and tiny trusted kernels to construct machine-checked mathematical proofs for unbounded software, compilers, and complex concurrency.

- [Rocq](https://rocq-prover.org/) **(formerly Coq):** An industrial-strength interactive theorem prover based on the **Calculus of Inductive Constructions (CiC)**. Users write specifications and tactic-based proofs checked by a small kernel, and can extract verified functional programs to OCaml or Haskell. Famous for powering **CompCert** (verified C compiler) and **Verdi** (verified Raft).
- [Iris](https://rocq-prover.org/p/rocq-iris/4.5.0)**:** A foundational framework for **Higher-Order Concurrent Separation Logic**, implemented primarily inside Rocq. It provides modular abstractions—such as user-defined ghost state, impredicative invariants, and step-indexing—to prove linearizability and memory safety of fine-grained lock-free algorithms and language type systems (such as **RustBelt**).
- [Lean 4](https://github.com/leanprover/lean4)**:** Both a general-purpose functional programming language and a modern interactive theorem prover based on Dependent Type Theory. Built in C++ and Lean itself with fast elaboration, tabled typeclass resolution, and metaprogramming, it powers the massive **Mathlib** formal mathematics library as well as software verification projects (e.g., via **Aeneas** for Rust).

---

Quick Comparison Matrix

|Tool / Language|Primary Paradigm|Target Domain|Core Reasoning Engine|
|---|---|---|---|
|**TLA+ / Quint**|Model Checking|Distributed & concurrent protocols|Explicit-state (TLC) / Symbolic (Apalache)|
|**Loom / GenMC**|Stateless Model Checking|Shared-memory Rust / C++ atomics|Dynamic Partial-Order Reduction (DPOR)|
|**Dafny**|Deductive Verification|General algorithms & distributed systems|Boogie IVL + Z3 SMT|
|**Ivy**|Deductive / Protocol Verifier|Unbounded distributed protocols|Decidable First-Order Logic (EPR) + Z3|
|**Verus**|Deductive Verification|Systems & concurrent Rust code|Rust Ownership + Linear Ghost Types + Z3|
|**Viper**|Intermediate Verifier|Heap-manipulating OO/imperative code|Implicit Dynamic Frames + Z3 / Symbolic Exec|
|**Rocq**|Interactive Theorem Prover|Compilers, cryptography, deep math|Calculus of Inductive Constructions (Kernel)|
|**Iris**|Concurrent Separation Logic|Fine-grained lock-free concurrency|Higher-Order Separation Logic inside Rocq|
|**Lean 4**|Interactive Theorem Prover|Formal mathematics & verified software|Dependent Type Theory (Kernel) + Tactics|

Quick Comparison Matrix

If you'd like to see how these compare on a concrete example, let me know:

**Side-by-side code comparison:** Verifying a simple concurrent counter or lock-free stack across **TLA+/Quint**, **Verus**, and **Iris****Toolchain setup guide:** Getting started with **Quint**, **Verus**, or **Lean 4** locally

## 24-Week Formal Verification Study Agenda: Concurrent & Distributed Systems

**Target Pace:** 10–12 hours/week  
**Scope:** Temporal logic, distributed consensus model checking, linearizability, stateless concurrency testing, unbounded protocol proofs, and concurrent separation logic.

---

### Schedule Overview

| Weeks | Domain Focus | Key Readings | Hands-On Verification Artifact |
| :--- | :--- | :--- | :--- |
| **1–6** | Distributed Protocols & Temporal Logic | *Specifying Systems* + *Principles of Model Checking* + Pnueli (1977) + AWS (2015) | Verified 2PC & Raft leader election in TLA+ |
| **7–12** | Shared-Memory & Stateless Model Checking | *Art of Multiprocessor Programming* + Herlihy & Wing (1990) + Flanagan & Godefroid (2005) | Bug-caught & verified lock-free stack/queue in Loom/GenMC |
| **13–18** | Unbounded Distributed Proofs | *IronFleet* (2015) + *Verdi* (2015) + *Ivy* (2016) + *Anvil* (2024) | Unbounded primary-backup or KV protocol in Dafny/Ivy |
| **19–24** | Concurrent Separation Logic & Weak Memory | O'Hearn (2007) + *Iris from the Ground Up* (2018) + Sewell (2010) + *Verus* (2023) | Verified lock-free structure in Verus/Iris OR runnable verified consensus node |

---

### Phase 1: State Machines, Temporal Logic & Protocol Model Checking (Weeks 1–6)

#### Core Books & Landmark Papers
* **Books:** *Specifying Systems* (Leslie Lamport); *Practical TLA+* (Hillel Wayne); *Principles of Model Checking* (Baier & Katoen, Ch. 1–5 & 8); *Software Abstractions* (Daniel Jackson).
* **Papers:** *The Temporal Logic of Programs* (Pnueli, 1977); *Time, Clocks, and the Ordering of Events in a Distributed System* (Lamport, 1978); *How Amazon Web Services Uses Formal Methods* (Newcombe et al., 2015); *Teaching Concurrency* (Lamport, 2009).

#### Week-by-Week Breakdown

* **Week 1: Transition Systems & State-Machine Thinking**
  * **Readings:** *Specifying Systems* (Ch. 1–2); *Teaching Concurrency* (Lamport, 2009); *Principles of Model Checking* (Ch. 1–2).
  * **Focus:** Modeling concurrent systems as state-transition systems (`Init` and `Next`), stuttering invariance, and nondeterminism.
  * **Lab:** Install the TLA+ Toolbox (or VS Code TLA+ extension / Quint) and model a simple concurrent counter and a mutual exclusion mutex (Peterson’s algorithm).
* **Week 2: Temporal Logic (LTL, CTL & TLA)**
  * **Readings:** *The Temporal Logic of Programs* (Pnueli, 1977); *Principles of Model Checking* (Ch. 3–5); *Specifying Systems* (Ch. 8).
  * **Focus:** Linear Temporal Logic (LTL) vs. Computation Tree Logic (CTL), Temporal Logic of Actions (TLA), safety vs. liveness decomposition, and fairness (`WF` and `SF`).
  * **Lab:** Add fairness constraints to Week 1's mutex specification and verify starvation freedom (liveness) with the TLC model checker.
* **Week 3: Logical Time, Asynchrony & Relational Modeling**
  * **Readings:** *Time, Clocks, and the Ordering of Events in a Distributed System* (Lamport, 1978); *Software Abstractions* (Ch. 1–3).
  * **Focus:** Happens-before relations, Lamport timestamps, asynchronous message passing (drops, duplicates, reorderings), and bounded relational model finding with Alloy.
  * **Lab:** Model Lamport logical clocks in TLA+ and use Alloy to check structural invariants on a small distributed ring topology.
* **Week 4: Model Checking Algorithms & Industrial TLA+**
  * **Readings:** *Principles of Model Checking* (Ch. 8); *Practical TLA+* (Ch. 1–6); *How Amazon Web Services Uses Formal Methods* (Newcombe et al., 2015).
  * **Focus:** Explicit-state exploration, symmetry reduction, state-space explosion mitigation, and how AWS verified DynamoDB and S3 protocols.
  * **Lab:** Model an asynchronous network with unreliable channels in TLA+ and practice using symmetry sets to shrink TLC’s state graph.
* **Week 5: Two-Phase Commit (2PC) Specification**
  * **Readings:** *Specifying Systems* (Ch. 5–7); *Practical TLA+* (Ch. 7–9).
  * **Focus:** Atomic commitment, Transaction Manager vs. Resource Manager state machines, and crash/recovery transitions.
  * **Lab:** Write a complete TLA+ specification of **Two-Phase Commit (2PC)**, including RM failures, and verify *Consistency* (no two RMs decide differently).
* **Week 6: Phase 1 Checkpoint — Raft Leader Election**
  * **Readings:** Diego Ongaro’s Raft TLA+ specification (reference guide).
  * **Focus:** Terms, split votes, randomized election timeouts abstracted as nondeterminism, and quorum intersection.
  * **Checkpoint Deliverable:** Complete and verify **2PC** and **Raft Leader Election** in TLA+ (or Quint), proving both *Election Safety* (at most one leader per term) and *Eventual Leader Election* (liveness under weak fairness) in TLC.

---

### Phase 2: Shared-Memory Concurrency, Linearizability & Stateless Model Checking (Weeks 7–12)

#### Core Books & Landmark Papers
* **Books:** *The Art of Multiprocessor Programming* (2nd Ed., Herlihy et al., Ch. 1–6 & 10–11); *The SPIN Model Checker* (Holzmann); *Rust Atomics and Locks* (Mara Bos) & *The Rustonomicon* (Atomics).
* **Papers:** *Linearizability: A Correctness Condition for Concurrent Objects* (Herlihy & Wing, 1990); *Dynamic Partial-Order Reduction for Model Checking Software* (Flanagan & Godefroid, 2005); *GenMC: A Model Checker for Weak Memory Models* (Kokologiannakis & Vafeiadis, 2021).

#### Week-by-Week Breakdown

* **Week 7: Shared-Memory Foundations & Consensus Numbers**
  * **Readings:** *The Art of Multiprocessor Programming* (Ch. 1–2 & 5).
  * **Focus:** Mutual exclusion, lock-freedom vs. wait-freedom vs. obstruction-freedom, and Herlihy’s consensus hierarchy (why CAS has consensus number ∞).
  * **Lab:** Implement a basic spinlock and a consensus object using atomic Compare-And-Swap (CAS) in Rust or C++.
* **Week 8: Linearizability & Quiescent Consistency**
  * **Readings:** *The Art of Multiprocessor Programming* (Ch. 3); *Linearizability: A Correctness Condition for Concurrent Objects* (Herlihy & Wing, 1990).
  * **Focus:** Sequential specifications, histories, invocation/response events, composability (locality) of linearizability, and identifying linearization points.
  * **Lab:** Trace execution histories of a concurrent FIFO queue by hand and identify valid vs. invalid linearization points.
* **Week 9: Hardware Memory Models & Rust/C++ Atomics**
  * **Readings:** *The Art of Multiprocessor Programming* (Ch. 4); *Rust Atomics and Locks* (Ch. 1–3) or *The Rustonomicon* (Atomics).
  * **Focus:** Sequential consistency, relaxed atomics, Acquire/Release semantics, memory fences, and happens-before edges in C++11/Rust memory models.
  * **Lab:** Write a small Seqlock or SPSC ring buffer using `Acquire`/`Release` orderings and test it under different ordering choices.
* **Week 10: Stateless Model Checking & Dynamic Partial-Order Reduction (DPOR)**
  * **Readings:** *Dynamic Partial-Order Reduction for Model Checking Software* (Flanagan & Godefroid, 2005); *The SPIN Model Checker* (Ch. 1–3).
  * **Focus:** Why stateful model checking struggles with real systems code, independent transitions, Mazurkiewicz traces, and how DPOR explores only non-equivalent thread interleavings.
  * **Lab:** Set up **Loom** (for Rust) or **GenMC** (for C/C++) and run a toy multi-threaded counter test to inspect explored interleavings.
* **Week 11: Weak Memory Model Checking & Lock-Free Stacks**
  * **Readings:** *The Art of Multiprocessor Programming* (Ch. 11); *GenMC: A Model Checker for Weak Memory Models* (Kokologiannakis & Vafeiadis, 2021).
  * **Focus:** Treiber’s lock-free stack, the ABA problem, and how GenMC verifies programs directly under weak memory semantics (RC11/IMM).
  * **Lab:** Implement a **Treiber Lock-Free Stack** in Rust (with Loom) or C++ (with GenMC), deliberately omit tag/epoch protection to trigger an ABA bug, and catch it automatically.
* **Week 12: Phase 2 Checkpoint — Lock-Free Queues & Bug Verification**
  * **Readings:** *The Art of Multiprocessor Programming* (Ch. 10).
  * **Focus:** Michael-Scott lock-free queue, helping mechanisms (advancing lagging tail pointers), and linearizability of failed/helping CAS operations.
  * **Checkpoint Deliverable:** Implement both the **Treiber Stack** and **Michael-Scott Queue**, inject an ABA or weak memory-ordering bug (`Relaxed` instead of `Acquire`/`Release`), catch it with **Loom** or **GenMC**, fix it, and verify all interleavings pass.

---

### Phase 3: Deductive Verification of Distributed Systems (Weeks 13–18)

#### Core Books & Landmark Papers
* **Readings:** *Program Proofs* (K. Rustan M. Leino, Ch. 10–14); *Distributed Systems Verification in Dafny* (UW & VMware Research Lecture Notes).
* **Papers:** *IronFleet* (Hawblitzel et al., 2015); *Verdi* (Wilcox et al., 2015); *Ivy* (Padon et al., 2016); *Protocol-Aware Recovery for Consensus-Based Storage* (Alagappan et al., 2018); *Anvil* (Sun et al., 2024).

#### Week-by-Week Breakdown

* **Week 13: Deductive Verification & State-Machine Refinement**
  * **Readings:** *Program Proofs* (Leino, Ch. 10–12); *Distributed Systems Verification in Dafny* (UW/VMware Lecture Notes, Part 1).
  * **Focus:** Hoare triples, weakest preconditions, inductive invariants, and refinement mappings (proving a low-level distributed implementation refines an abstract atomic spec).
  * **Lab:** Install Dafny and prove functional correctness and termination of a sequential key-value store specification.
* **Week 14: IronFleet Methodology (TLA-Style Refinement in Dafny)**
  * **Readings:** *Program Proofs* (Ch. 13–14); *IronFleet: Proving Practical Distributed Systems Correct* (Hawblitzel et al., 2015).
  * **Focus:** Layering distributed proofs into three tiers (Protocol Layer, Distributed Implementation Layer, Verified Executable Layer) and avoiding quantifier instantiation blowups in Z3.
  * **Lab:** Model a simple distributed lock server in Dafny with an explicit network state (`SentPackets`) and prove its safety invariant across unbounded nodes.
* **Week 15: Verified Executable Implementations (Verdi)**
  * **Readings:** *Verdi: A Framework for Implementing and Formally Verifying Distributed Systems* (Wilcox et al., 2015).
  * **Focus:** Verified System Transformers (VSTs) that lift proofs from idealized fault-free networks to asynchronous networks with message loss, reordering, and crash-recovery.
  * **Lab:** Extend your Week 14 Dafny lock server to handle duplicated and reordered packets without breaking mutual exclusion.
* **Week 16: Decidable Fragments & Interactive Generalization (Ivy)**
  * **Readings:** *Ivy: Safety Verification by Interactive Generalization* (Padon et al., 2016).
  * **Focus:** Effectively Propositional Logic (EPR), avoiding undecidable SMT queries by restricting quantifier alternation, and interactively strengthening inductive invariants from counterexamples.
  * **Lab:** Install Ivy and verify a simple leader election or cache-coherence protocol using EPR and counterexample-guided invariant strengthening.
* **Week 17: Crash Recovery & Liveness in Cluster Controllers (Anvil)**
  * **Readings:** *Protocol-Aware Recovery for Consensus-Based Storage* (Alagappan et al., 2018); *Anvil: Verifying Liveness of Cluster Management Controllers* (Sun et al., 2024).
  * **Focus:** Modeling disk persistence vs. volatile memory across node reboots, and proving temporal liveness properties for real-world Kubernetes-style controllers.
  * **Lab:** Add a crash-and-reboot action with persistent state to your Dafny or Ivy protocol and verify recovery safety.
* **Week 18: Phase 3 Checkpoint — Unbounded Distributed Protocol Proof**
  * **Readings:** Review *IronFleet* Section 4 and *Ivy* Section 3.
  * **Focus:** Structuring inductive invariants for unbounded node counts and unbounded message histories.
  * **Checkpoint Deliverable:** Verify an **unbounded primary-backup replication protocol** or **distributed key-value store** in **Dafny** or **Ivy**, proving safety across arbitrary node counts, message drops, and reorderings.

---

### Phase 4: Concurrent Separation Logic & Weak Memory Models (Weeks 19–24)

#### Core Monographs & Landmark Papers
* **Monographs:** *Resources, Concurrency, and Local Reasoning* (O’Hearn, 2007); *Iris from the Ground Up* (Jung et al., 2018); *A Primer on Memory Consistency and Cache Coherence* (2nd Ed., Nagarajan et al.).
* **Papers:** *Rely-Guarantee Reasoning* (Jones, 1983); *x86-TSO* (Sewell et al., 2010); *RustBelt* (Jung et al., 2017); *Verus* (Lattuada et al., 2023).

#### Week-by-Week Breakdown

* **Week 19: Separation Logic & Concurrent Resource Ownership**
  * **Readings:** *Resources, Concurrency, and Local Reasoning* (O’Hearn, 2007); *Rely-Guarantee Reasoning* (Jones, 1983).
  * **Focus:** Separating conjunction ($P * Q$), the frame rule, disjoint heap ownership, resource invariants, and comparing Rely-Guarantee with Concurrent Separation Logic (CSL).
  * **Lab:** Work through small paper-and-pencil CSL proofs for a pointer-transferring producer/consumer buffer.
* **Week 20: Higher-Order CSL & Ghost State (Iris)**
  * **Readings:** *Iris from the Ground Up* (Jung et al., 2018, Sections 1–5).
  * **Focus:** Partial Commutative Monoids (PCMs / resource algebras), ghost state, invariants, and view shifts ($\Rrightarrow$).
  * **Lab:** Set up Rocq/Iris (or review the Iris tutorial exercises) and verify a concurrent spinlock using a custom PCM for lock ownership.
* **Week 21: Hardware Memory Consistency & x86-TSO**
  * **Readings:** *A Primer on Memory Consistency and Cache Coherence* (Ch. 1–4 & 7); *x86-TSO: A Rigorous and Usable Programmer's Model for x86 Multiprocessors* (Sewell et al., 2010).
  * **Focus:** Store buffers, Total Store Order (TSO) vs. Relaxed Memory Orders (ARM/POWER), and how cache coherence protocols enforce Single-Writer-Multiple-Reader invariants.
  * **Lab:** Analyze litmus tests (Store Buffering, Message Passing, Load Buffering) under x86-TSO vs. ARM and determine where fences are required.
* **Week 22: RustBelt & Verus (Linear Ghost Types in Rust)**
  * **Readings:** *RustBelt: Securing the Foundations of the Rust Programming Language* (Jung et al., 2017); *Verus: Verifying Rust Programs using Linear Ghost Types* (Lattuada et al., 2023).
  * **Focus:** Semantic soundness of Rust’s `Send`/`Sync` traits via Iris, and how Verus encodes separation-logic permissions directly into Rust’s ownership and linear ghost type system.
  * **Lab:** Install **Verus** and verify a Rust function manipulating mutable references and ghost permissions (`Tracked<T>`).
* **Week 23: Logical Atomicity & Capstone Design**
  * **Readings:** *Iris from the Ground Up* (Sections 6–8 on Logical Atomicity); Verus concurrency examples (`AtomicU64` invariants).
  * **Focus:** Proving linearizability inside separation logic using logically atomic triples (Hoare triples with atomic updates) or ghost-state state machines in Verus.
  * **Lab:** Scaffold your chosen capstone project (either a lock-free concurrent data structure in Verus/Iris or a verified consensus node in Dafny/Verus) and define its state-machine invariants.
* **Week 24: Phase 4 Capstone Checkpoint — Final Verification & Artifact**
  * **Readings:** Targeted documentation for Verus/Iris or Dafny code extraction.
  * **Focus:** Discharging final proof obligations, eliminating trusted `assume` blocks, and compiling/testing the verified artifact.
  * **Capstone Deliverable (Choose One):**
    1. **Lock-Free Verification:** Formally verify the memory safety and linearizability of a lock-free structure (e.g., an atomic reference counter `Arc` or Treiber stack) in **Verus** or **Rocq/Iris**.
    2. **Verified Consensus Node:** Build a runnable, network-capable Raft or Paxos node in **Dafny** or **Verus** with formally verified state-transition logic compiled to executable code.
