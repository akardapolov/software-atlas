# Programming Paradigms

## Contents

- [Part I. A Map of Paradigms](#part-i-a-map-of-paradigms)
    1. [What is a paradigm](#1-what-is-a-paradigm)
    2. [Six complementary questions](#2-six-complementary-questions) (diagram, notes, how to read the chart)
    3. [The dimensions in detail](#3-the-dimensions-in-detail) (A–F)
    4. [Additional dimensions](#4-additional-dimensions)
    5. [Declarative techniques and DSLs](#5-declarative-techniques-and-dsls)
    6. [Language summary table](#6-language-summary-table)
    7. [Key takeaways](#7-key-takeaways)
    8. [Brief timeline](#8-brief-timeline)
    9. [Further reading](#9-further-reading)
- [Part II. Type Discipline: A Detailed Analysis](#part-ii-type-discipline-a-detailed-analysis)
    - [Map of the seven axes](#map-of-the-seven-axes)
    1. [Time of checking](#1-time-of-checking)
    2. [Annotations and type inference](#2-annotations-and-type-inference)
    3. [Nominal and structural compatibility](#3-nominal-and-structural-compatibility)
    4. [Polymorphism](#4-polymorphism)
    5. [Expressiveness](#5-expressiveness)
    6. [Guarantees](#6-guarantees)
    7. [Gradual integration](#7-gradual-integration)
- [Appendix A. Does Java have gradual and optional typing?](#appendix-a-does-java-have-gradual-and-optional-typing)
- [Further Reading](#further-reading)
- [Related Topics](#related-topics)



# Part I. A Map of Paradigms


## 1. What is a paradigm


A **paradigm** is a programming style based on a set of concepts, abstractions, and conventions about computation. The term in this sense was introduced by Floyd (Turing Award lecture, 1978). Van Roy ("Programming Paradigms for Dummies", the book *CTM*) treats a paradigm as a set of kernel concepts from which a language is assembled.


- Paradigms **overlap**, so it is better to picture them as regions on a multidimensional map rather than branches of a tree.
- Not every property of a language is a paradigm. Typing, garbage collection, and compilation strategy answer different questions.
- It is important to distinguish:
    - the **language** (constructs and their meaning);
    - the **implementation** (compiler, interpreter, runtime);
    - the **style** (how developers use the language's features);
    - **libraries and frameworks** (they can add models: actors, reactive streams, declarative configuration).


Example: "Java with immutable domain objects, Reactor, and HotSpot" is a more accurate description than just "Java is OOP".


---


## 2. Six complementary questions


```mermaid
block-beta
    columns 6


    R0["<b>How to understand a programming language or style?</b>"]:6


    A["<b>A · Control<br/>and description</b>"]
    B["<b>B · Organization<br/>and abstraction</b>"]
    C["<b>C · State<br/>and effects</b>"]
    D["<b>D · Concurrency<br/>and coordination</b>"]
    E["<b>E · Type<br/>discipline</b>"]
    F["<b>F · Implementation<br/>strategy</b> [F1]"]


    A1["<b>Imperative</b><br/><i>C, Go, Ruby</i>"]
    B1["<b>Procedural</b><br/><i>C, Pascal</i>"]
    C1["<b>Immutability</b><br/><i>Clojure</i>"]
    D1["<b>Execution:<br/>concurrency</b> [D1]<br/><i>Go, Erlang</i>"]
    E1["<b>Static</b><br/><i>Java, Rust</i>"]
    F1["<b>Compilation</b><br/><i>AOT: C, Rust, Go<br/>JIT: V8, HotSpot</i>"]


    A2["<b>Declarative</b> [A1]<br/><i>SQL, Prolog, Terraform</i>"]
    B2["<b>OOP</b> [B1]<br/><i>Java, Smalltalk, JavaScript</i>"]
    C2["<b>Purity</b> [C1]<br/><i>Haskell</i>"]
    D2["<b>Execution:<br/>parallelism</b> [D2]<br/><i>Rayon, CUDA</i>"]
    E2["<b>Dynamic</b><br/><i>Python, Ruby</i>"]
    F2["<b>Interpretation</b><br/><i>CPython</i>"]


    A3["<b>Structured<br/>programming</b><br/><i>Pascal, C</i>"]
    B3["<b>Functional</b><br/><i>Haskell, OCaml, Clojure</i>"]
    C3["<b>Isolation</b><br/><i>Erlang</i>"]
    D3["<b>Execution:<br/>async/await</b> [D3]<br/><i>JS, C#, Rust</i>"]
    E3["<b>Gradual /<br/>optional</b> [E1]<br/><i>TypeScript, mypy, Sorbet</i>"]
    F3["<b>Translation<br/>target</b><br/><i>machine code, bytecode,<br/>IR, JS</i>"]


    A4["<b>Control<br/>abstractions</b> [A2]<br/><i>exceptions, generators</i>"]
    B4["<b>Logic</b><br/><i>Prolog, Datalog</i>"]
    C4["<b>Ownership</b> [C2]<br/><i>Rust</i>"]
    D4["<b>Communication:<br/>shared memory</b><br/><i>Java threads, pthreads</i>"]
    E4["<b>Type inference</b><br/><i>OCaml, Rust</i>"]
    F4["<b>Runtime<br/>adaptation</b><br/><i>HotSpot, V8</i>"]


    A5["<b>Evaluation<br/>strategy</b> [A3]<br/><i>ML: strict<br/>Haskell: lazy</i>"]
    B5["<b>Component-based</b> [B2]<br/><i>OSGi, COM</i>"]
    C5["<b>Update<br/>coordination</b> [C3]<br/><i>Clojure: STM, atoms</i>"]
    D5["<b>Communication:<br/>actors</b> [D4]<br/><i>Erlang, Akka</i>"]
    E5["<b>Compatibility</b><br/><i>nominal: Java<br/>structural: TS, Go</i>"]
    F5["<b>Runtime<br/>services</b><br/><i>JVM, BEAM, Go</i>"]


    space
    B6["<b>Concatenative</b> [B3]<br/><i>Forth, Factor</i>"]
    C6["<b>Resource<br/>lifecycle</b><br/><i>C++ RAII, try-with-resources</i>"]
    D6["<b>Communication:<br/>CSP / channels</b> [D5]<br/><i>Go, core.async</i>"]
    E6["<b>Polymorphism</b> [E2]<br/><i>Java, Haskell, Rust</i>"]
    space


    space
    B7["<b>Array-oriented</b> [B4]<br/><i>APL, J, NumPy</i>"]
    C7["<b>Error handling</b> [C4]<br/><i>Java, Rust, Go</i>"]
    D7["<b>Triggers:<br/>event-driven</b><br/><i>GUI, Node.js</i>"]
    E7["<b>Expressiveness</b><br/><i>ADTs, Idris</i>"]
    space


    space
    B8["<b>Generic</b> [B5]<br/><i>C++ STL, Ada</i>"]
    space
    D8["<b>Triggers:<br/>reactive / dataflow</b> [D6]<br/><i>spreadsheets, Rx</i>"]
    E8["<b>Guarantees</b> [E3]<br/><i>safe Rust, unsafe</i>"]
    space


    space
    B9["<b>Aspect-oriented</b> [B6]<br/><i>AspectJ, Spring AOP</i>"]
    space
    space
    space
    space


    classDef root fill:#000000,color:#ffffff,stroke:#ffffff,stroke-width:3px
    classDef aH fill:#4a148c,color:#ffffff,stroke:#e1bee7,stroke-width:3px
    classDef aM fill:#6a1b9a,color:#ffffff,stroke:#e1bee7,stroke-width:1.5px
    classDef bH fill:#002f6c,color:#ffffff,stroke:#bbdefb,stroke-width:3px
    classDef bM fill:#01579b,color:#ffffff,stroke:#bbdefb,stroke-width:1.5px
    classDef cH fill:#880e4f,color:#ffffff,stroke:#f8bbd0,stroke-width:3px
    classDef cM fill:#ad1457,color:#ffffff,stroke:#f8bbd0,stroke-width:1.5px
    classDef dH fill:#0d3b12,color:#ffffff,stroke:#c8e6c9,stroke-width:3px
    classDef dM fill:#1b5e20,color:#ffffff,stroke:#c8e6c9,stroke-width:1.5px
    classDef eH fill:#7c2d00,color:#ffffff,stroke:#ffe0b2,stroke-width:3px
    classDef eM fill:#a33a00,color:#ffffff,stroke:#ffe0b2,stroke-width:1.5px
    classDef fH fill:#263238,color:#ffffff,stroke:#cfd8dc,stroke-width:3px
    classDef fM fill:#455a64,color:#ffffff,stroke:#cfd8dc,stroke-width:1.5px


    class R0 root
    class A aH
    class A1,A2,A3,A4,A5 aM
    class B bH
    class B1,B2,B3,B4,B5,B6,B7,B8,B9 bM
    class C cH
    class C1,C2,C3,C4,C5,C6,C7 cM
    class D dH
    class D1,D2,D3,D4,D5,D6,D7,D8 dM
    class E eH
    class E1,E2,E3,E4,E5,E6,E7,E8 eM
    class F fH
    class F1,F2,F3,F4,F5 fM
```


### Notes on the diagram


A `[X#]` marker in a block refers to the note with the same number. The letter is the dimension.


**A · Control and description**
- **[A1] Declarative.** This is a scale, not a ranking: loops and state updates → transformation pipelines → relations and constraints. The degree of declarativeness depends on the construct and the problem domain. Haskell is declarative only in the broad sense (expressions instead of commands). In the narrow sense (relations, constraints, desired state) these are SQL, Prolog, Terraform.
- **[A2] Control abstractions.** Exceptions, generators, coroutines, continuations, and backtracking allow control flow to be managed by means other than `if` and loops. async/await and Prolog's search are built on them.
- **[A3] Evaluation strategy.** Call-by-value, call-by-name, call-by-need; strict and non-strict semantics. Haskell is non-strict (usually call-by-need), but this does not give automatic parallelism.


**B · Organization and abstraction**
- **[B1] OOP.** There are two lines: Kay/Smalltalk (messages, hidden state, late binding) and Simula (classes, inheritance, virtual methods). Classes are not mandatory: prototype-based OOP (Self, JavaScript) uses delegation.
- **[B2] Component-based.** This is more of an architectural level: components are connected through contracts (ports, interfaces, lifecycle).
- **[B3] Concatenative.** Program composition is expressed by juxtaposing fragments. An implicit stack is typical but not required.
- **[B4] Array-oriented.** Operations are applied to whole arrays (implicit iteration, broadcasting). This is the style of the APL/J/K languages and libraries such as NumPy.
- **[B5] Generic.** Algorithms are written over abstract requirements on types (concepts, iterators), without binding to concrete types. This is broader than "generics" as a type-system mechanism.
- **[B6] Aspect-oriented.** Cross-cutting concerns (logging, security, transactions) are moved into separate modules (aspects). Spring AOP implements them through proxies.
- The B models are not mutually exclusive and sit at different levels.


**C · State and effects**
- **[C1] Purity.** No observable effects; the result depends only on the inputs. In Haskell, effects are expressed through types (`IO`).
- **[C2] Ownership.** Control over responsibility for a value or resource and access to it. It does not necessarily forbid mutation (in Rust, `&mut` is exclusive access).
- **[C3] Update coordination.** Locks, atomics, transactions (STM), message passing.
- **[C4] Error handling.** Exceptions, result values (`Result`/`Either`/`error`), return codes, conditions and restarts (Common Lisp), "let it crash" (Erlang).


**D · Concurrency and coordination**
- **[D1] Concurrency** is the organization of several logical activities, while **parallelism** is their physically simultaneous execution. A program can be both.
- **[D2] Parallelism.** Multicore, SIMD, GPU. A distinction is made between data parallelism (one operation over many data items) and task parallelism (different tasks).
- **[D3] Async/await.** Asynchronous code looks sequential; it is compiled into a state machine or coroutine over a future/promise. It is not the same as threads. Structured concurrency restricts the lifetime of tasks to a lexical scope.
- **[D4] Actors.** Asynchronous messages, addressing by identity. Erlang processes are actor-like, although Erlang was not created following Hewitt.
- **[D5] CSP.** Classically this is a rendezvous over shared events. Go channels and core.async are **CSP-inspired**.
- **[D6] Reactive/dataflow.** Dependencies and change-propagation rules are specified explicitly. Event-driven and reactive programming overlap but are not synonyms.


**E · Type discipline**
- **[E1] Gradual / optional.** Gradual typing (Siek, Taha) inserts checks at boundaries; optional typing (pluggable types) is checked by an external analyzer and does not affect execution. More details in Part II, §7.
- **[E2] Polymorphism.** Parametric (generics), subtyping, ad hoc (overloading, type classes, traits), variance. More details in Part II, §4.
- **[E3] Guarantees.** Three different questions about correctness (soundness, precision, coverage). More details in Part II, §6.


**F · Implementation strategy**
- **[F1] Implementation does not determine semantics.** A JIT does not imply dynamic typing, bytecode does not imply interpretation, native compilation does not imply manual memory management, laziness does not imply interpretation.


### How to read the chart


- Color denotes the dimension (A–F). A block contains a name and characteristic languages or technologies; explanations are in the notes.
- Blocks in a column are not mutually exclusive. One language runs through several columns, for example Java: A (imperative + declarative APIs) → B (OOP) → D (threads, async libraries, reactive libraries) → E (static, nominal) → F (bytecode + JIT).
- Blocks within a single column are also not necessarily alternatives. In D, the column is grouped into sublevels: *Execution* → *Communication* → *Triggers*. Concurrency and parallelism can be combined; in B, different models are mixed within one program.
- Column E is ordered the same way as the axes in Part II.


| | Dimension | Question |
|---|---|---|
| **A** | Control and manner of description | How is the computation described? |
| **B** | Organization and abstraction | What concepts is the code built around? |
| **C** | State and effects | How are changes and interaction with the outside world represented? |
| **D** | Concurrency and coordination | How do activities coexist and communicate? |
| **E** | Type discipline | What constraints are expressed and when are they checked? |
| **F** | Implementation strategy | How is the program translated and executed? |


The dimensions are not strictly orthogonal: a paradigm can affect several of them at once.


---


## 3. The dimensions in detail


### A. Control and manner of description


- **Imperative style** — commands, state changes, control flow.
- **Declarative style** — a description of relations or of the desired result. Some operational decisions are left to the evaluator, solver, or framework.
- **Structured programming** — sequence, branching, and loops instead of arbitrary jumps (`goto`). The foundation of procedural languages.
- **Control abstractions** — exceptions, generators, coroutines, continuations, backtracking. They weaken the linearity of flow without making the style declarative.
- **Evaluation strategy** — call-by-value (strict), by name, by need (lazy).


Imperative and declarative styles are not two separate boxes but two ends of one axis (see [A1]).


Examples:
- A loop with an accumulator in Java is imperative. `stream().map().filter().reduce()` is more declarative as far as traversal goes, but the order of transformations is still specified.
- SQL leaves the choice of execution plan to the DBMS, but it still specifies the relational operation.
- Laziness (Haskell) makes it possible to describe infinite structures, but it does not give automatic parallelism.


### B. Organization and abstraction


| Model | Idea | Key abstractions |
|---|---|---|
| **Procedural** | Procedures operate on data | Procedures, functions, modules |
| **OOP** | Objects provide behavior through interfaces | Objects, methods, messages, interfaces |
| **Functional** | Functions and expressions compose transformations | First-class functions, composition, values |
| **Logic** | Relations describe what is true; queries search for solutions | Predicates, facts, rules, logic variables |
| **Component-based** | Components are connected through contracts | Components, ports, interfaces, lifecycle |
| **Concatenative** | Program fragments are composed by juxtaposition | Words, quotations, composition |
| **Array-oriented** | Operations on whole arrays | Rank, array shapes, broadcasting, reductions |
| **Generic** | Algorithms over abstract requirements on types | Templates/generics, concepts, iterators |
| **Aspect-oriented** | Cross-cutting concerns are extracted into separate modules | Aspects, pointcuts, advice, join points |


The models are not mutually exclusive and sit at different levels.


**Procedural.** The unit of organization is the procedure, often within a module. Languages: C, Pascal, Fortran, BASIC. Relies on structured programming.


**OOP.** A program is a set of objects that encapsulate state and expose behavior through methods or messages.
- *Kay/Smalltalk line:* message passing, hidden state, the latest possible binding.
- *Simula line:* classes, inheritance, virtual methods, modeling of the problem domain (influenced C++, Java, C#).
- Classes are not mandatory: in **prototype-based OOP** (Self, JavaScript), reuse is built on objects and delegation.
- Objects can be immutable, and methods can be free of side effects.
- Languages: Simula, Smalltalk, Self, C++, Java, C#, Python, Ruby, JavaScript, Kotlin.


**Functional.** Functions are values, and a program is a composition of expressions.
- A **pure function** has no side effects and depends only on its arguments.
- **Referential transparency:** an expression can be replaced by its value without changing behavior.
- **Immutable and persistent data structures:** old and new versions coexist, sharing the unchanged part.
- **Algebraic data types and pattern matching** (especially in statically typed languages).
- Functional style allows mutability, exceptions, and I/O. "Pure" FP restricts effects strictly.
- Languages: Lisp, Scheme, ML, Haskell, OCaml, Erlang, Clojure, F#, Scala, Elixir.


**Logic.** A program is facts and rules; execution is answering a query.
- There is a *declarative reading* (which relations hold) and an *operational* one (how the implementation searches for an answer).
- In Prolog: unification, depth-first search with backtracking. The order of clauses and goals affects performance, the order of answers, and termination.
- Practical Prolog contains `cut`, I/O, and effects. Negation as failure is not classical negation.
- **Constraint logic programming** combines relations with specialized constraint solvers.
- Datalog usually evaluates rules to a fixed point rather than by backtracking search.
- Languages and systems: Prolog, Datalog, miniKanren, core.logic.


**Applicative and concatenative style** (the manner of application and composition):
- *Applicative:* a function is applied to explicit arguments — `f(g(x))`. Not to be confused with applicative evaluation order or with the `Applicative` type class in Haskell.
- *Concatenative:* joining program fragments means composing them. An implicit stack is often (but not necessarily) used: `3 4 + 2 *`. Languages: Forth, Factor, Joy, PostScript.
- Related but not identical concepts: **stack-based** (an operand model) and **point-free/tacit** (an expression without explicit arguments, e.g. `filter positive . map double`).


**Array-oriented.** The basic unit is the array, and operations act on it as a whole; index loops become implicit.
- Key ideas: array rank and shape, element-wise operations, broadcasting, reductions and scans.
- Languages: APL (Iverson), J, K/q, MATLAB, R. As a library style — NumPy, Julia (in particular).
- Often combined with the tacit style (APL/J). Maps well onto SIMD and GPUs, but "vectorization" is also an optimization technique, not just a paradigm.


**Generic.** The idea of Musser and Stepanov: write algorithms over abstract requirements on types ("what is needed from a type") while preserving the efficiency of concrete implementations.
- Implementations: templates and concepts in C++ (STL), generics in Ada, traits in Rust, type classes in Haskell.
- Not the same as "generics" as a construct: parametric polymorphism is a mechanism, while generic programming is a style of designing libraries around concepts (iterators, ranges).


**Aspect-oriented (AOP).** Isolates *cross-cutting* concerns that do not fit into a single module hierarchy: logging, security, transactions, caching.
- Terms: aspect, join point (a point in the program), pointcut (a selection of points), advice (code at those points), weaving (injection).
- Implementations: AspectJ (bytecode weaving), Spring AOP (proxies and interceptors), decorators and middleware as lightweight analogues.
- Risk: implicit control flow — it is hard to understand what is executed on a call.


### C. State and effects


An **effect** is an observable interaction beyond returning a value: mutation, I/O, an exception.


- **Immutability** — a value does not change after creation.
- **Purity** — computation without observable effects; the result depends only on the inputs.
- **Isolation** — restricting the set of computations that have access to state.
- **Ownership** — control over responsibility for a value or resource and access to it. It does not necessarily forbid mutation.


| Aspect | Approaches |
|---|---|
| Data mutation | Mutable objects and arrays; immutable values and persistent structures |
| State sharing | Shared references; an actor's local state; access under ownership control |
| Expressing effects | Ordinary calls with effects; explicit effectful computations; effect systems |
| Update coordination | Locks, atomics, transactions (STM), message passing |
| Resource lifecycle | Explicit cleanup, RAII, scoped management (`try-with-resources`, `with`), ownership |
| Error handling | Exceptions; result values; return codes; conditions and restarts; "let it crash" |


**Error handling** is also an effect, and its styles differ greatly:


| Approach | Essence | Examples |
|---|---|---|
| Exceptions | Non-local exit up the stack | Java, Python, C# |
| Checked exceptions | Exceptions are part of the signature | Java `throws` |
| Result values | An error is an ordinary value, the type reminds you to check | Rust `Result`, Haskell `Either`, Go `error` |
| Return codes | An error is encoded as a value, checking is up to the programmer | C, `errno` |
| Conditions and restarts | A handler can offer a way to continue | Common Lisp |
| Isolation and restart | A process crashes, a supervisor restarts it | Erlang/Elixir |


Immutability does not protect against stale snapshots, bugs in update logic, and races on external resources.


### D. Concurrency and coordination


| Concept | Essence | Examples |
|---|---|---|
| Sequential computation | No simultaneous progress at the level under consideration | A simple batch algorithm |
| **Concurrency** | Several logical activities can make progress | Goroutines, Erlang processes, async tasks |
| **Parallelism** | Computations are executed physically simultaneously | Multicore, SIMD, GPU |
| **Async/await** | Asynchronous code in sequential form over a future/promise | JS, C#, Rust, Python, Kotlin |
| Communication | Information exchange or access coordination | Shared memory, actors, channels |
| Event-driven organization | Events trigger handlers or state transitions | GUI, Node.js |
| Reactive/dataflow | Dependencies or streams drive change propagation | Spreadsheets, reactive streams |


- **Concurrency ≠ parallelism:** the former is the organization of activities, the latter is simultaneous execution.
- A program can be event-driven, concurrent, and parallel at the same time.
- Event-driven and reactive programming overlap but are not synonyms: in reactive programming, dependencies and propagation rules are explicit.


**Data and task parallelism.**
- *Data parallelism:* one operation is applied to many elements (SIMD, GPU, `parallel streams`, Rayon, array operations).
- *Task parallelism:* different tasks are executed simultaneously (fork-join, thread pools).
- Parallelism does not require a concurrency model: a pure `map` over an array is parallelized without shared state.


**Async/await and future/promise.**
- A future/promise is an object meaning "the value will appear later". `async/await` is syntax that the compiler turns into a state machine (a coroutine).
- This is not threads: on one thread (JS) or on a pool (C#, Rust runtimes), many tasks are executed, switching at `await` points.
- A typical problem is "function coloring": asynchronous and synchronous functions mix poorly.
- **Structured concurrency:** the lifetime of spawned tasks is bounded by a scope, and errors and cancellation propagate predictably (Kotlin coroutine scopes, Trio, Swift task groups, in the JDK — `StructuredTaskScope`, a preview API).


**Software transactional memory (STM).** A group of updates to shared memory is executed as a transaction with rollback and retry on conflict (Clojure refs, Haskell STM). It works only for updates controlled by the STM itself; external effects inside a transaction are not allowed.


**The actor model** (Hewitt, Bishop, Steiger, 1973). In response to a message, an actor can send messages, create actors, and define its behavior for subsequent messages. Communication is asynchronous, and the recipient is determined by the actor's identity. Usually an actor has private state and processes messages sequentially. The semantics of delivery, ordering, and failures depends on the implementation. Examples: Akka; Erlang/Elixir processes are actor-like (Erlang developed independently of Hewitt's work).


**CSP** (Hoare, 1978). Independent sequential processes synchronize through shared events. In the classical model this is a rendezvous. The occam language directly embodies the ideas of CSP; Go and core.async provide channels (including buffered ones) and are called **CSP-inspired**.


| | Actors | CSP / channels |
|---|---|---|
| Point of connection | Actor identity/address | Channel or shared event |
| Interaction | Asynchronous send | Rendezvous or buffered operations |
| Synchronization | Through message protocols | Tied to the communication itself |


Neither model by itself solves the problems of distributed systems, deadlocks, and overload. Safe Rust rules out data races (and ensures memory safety), but not deadlocks or logical races.


### E. Type discipline


In brief (details in Part II):
- **Static typing:** constraints are checked before the code runs. **Dynamic typing:** type properties are checked at run time.
- Static languages also perform run-time checks, and dynamic ones can receive static analysis.
- The terms "strong/weak typing" are defined inconsistently. It is better to speak concretely: about conversions, checks, memory safety, type-system guarantees.


| Dimension | Question | Examples |
|---|---|---|
| Time of checking | When constraints are checked | Java, Python |
| Annotations and type inference | What must be written and what is inferred | Local inference in Java and Rust; extended in the ML family |
| Nominal/structural compatibility | Whether compatibility is determined by declaration, by structure, or both | Java classes; TypeScript object types; Go interfaces |
| Polymorphism | How one piece of code works with different types | Generics, subtypes, type classes, traits |
| Expressiveness | What can be described with types | ADTs, dependent types, effect types |
| Guarantees | What a successful check establishes | Type safety in the safe subset |
| Gradual integration | How typed and unknown values interact | Python typing, TypeScript, Sorbet |


Comparison of ecosystems:


| Ecosystem | Mechanism | Runtime behavior | Limitation |
|---|---|---|---|
| Python + mypy/Pyright | External static analysis | Annotations are usually not checked | `Any`, untyped code |
| TypeScript | Static structural checking | Types are erased | Intentional unsoundness (not only `any`) |
| Java (javac + JVM) | Static nominal checking, local inference; optional pluggable checkers (JSR 308); no gradual typing | Class types are preserved; casts are checked; bytecode verifier | Type erasure in generics, `null`, unchecked casts, reflection, `Object` |
| Ruby + Sorbet | Static analysis + `sig`, checked by `sorbet-runtime` at call time | Checks are performed by default, behavior is configurable | `T.untyped`, code without `sig` |
| Clojure + spec | Validation, instrumentation, generative testing | Checks where enabled | Not a static guarantee for the whole program |
| Elixir | Evolving compiler analysis, set-theoretic types | BEAM runtime | Depends on the release |
| Haskell | Static checking, broad inference | Types are erased, no checks at boundaries | Exceptions, non-termination, unsafe |


### F. Implementation strategy


- A **compiler** translates a program from one representation to another.
- An **interpreter** executes a program by processing its representation.
- These are mechanisms, not mutually exclusive categories of languages. A system can compile to one representation and interpret the next. One language can have implementations with different strategies.


| Property | Options |
|---|---|
| Compilation time | AOT (ahead of time), JIT (at run time), combinations |
| Translation target | Machine code, bytecode, another intermediate representation, another source language |
| Level of interpretation | Syntax tree, bytecode, other |
| Runtime adaptation | Profiling, specialization, tiered compilation, deoptimization |
| Runtime services | Garbage collection, scheduler, dynamic loading, exceptions |


Typical pipelines (not an essence of the language):
- **C (GCC/Clang):** source → IR → native object code → executable.
- **Rust (rustc + LLVM):** source → AST → HIR → THIR → MIR → LLVM IR → object code → executable. MIR is used for the borrow checker, analysis, and optimizations. Miri interprets MIR to look for undefined behavior.
- **Go (gc):** source → SSA → machine code; the runtime (GC, goroutine scheduler) is linked into the binary.
- **Java (HotSpot):** source → JVM bytecode → interpretation and tiered JIT. **GraalVM Native Image:** bytecode → "closed world" analysis → native executable (AOT).
- **Python (CPython):** source → AST → bytecode → its execution. **PyPy:** an interpreter plus a tracing JIT.
- **JavaScript (V8):** source → bytecode → interpretation and tiered JIT.
- **TypeScript:** type checking plus JS generation, then the JS engine's pipeline; types are erased.
- **WebAssembly:** C/Rust, etc. → Wasm module → execution in an engine (interpretation, JIT, or AOT).
- **Haskell (GHC):** source → Core → STG → native code (interactive modes exist as well).
- **Erlang/Elixir:** source → BEAM code → interpreter or the BeamAsm JIT.
- **Clojure:** reading forms → macro expansion → JVM bytecode, usually on the fly (AOT compilation is also possible).
- **SQL (DBMS):** text → parsing → logical plan → optimization → physical plan → executor.


Implementation does not determine semantics (see [F1]).


---


## 4. Additional dimensions


- **Memory and resource management:** manual, tracing GC, reference counting, ownership and borrowing, deterministic cleanup.
- **Modularity:** modules, interfaces, traits, functors, separate compilation.
- **Metaprogramming:** macros, reflection, code generation, compile-time computation.
- **Determinism and search:** deterministic computation, nondeterministic choice, backtracking, probabilistic computation.
- **Problem domain:** general-purpose languages, DSLs, query, modeling, and configuration languages.


(Evaluation strategy has been moved to section A.)


---


## 5. Declarative techniques and DSLs


| Technique | Area | Declarative element |
|---|---|---|
| SQL | Data access | Relations, filtering, grouping |
| GraphQL | API queries | The shape of the desired result |
| HTML/CSS | Documents and presentation | Structure, semantics, style |
| Regular expressions | Text matching | Patterns of acceptable text |
| Build systems | Dependencies | Targets and dependencies |
| Infrastructure as code (Terraform, Kubernetes) | Deployment | Desired state; controllers bring the system to it (reconciliation) |
| Constraint programming, ASP, SAT/SMT | Search and optimization | Variables, domains, constraints, formulas |
| Reactive/dataflow systems | Change propagation | Dependencies and stream transformations |


In practice, styles are mixed: a Makefile combines dependencies with imperative recipes, the Gradle DSL can execute arbitrary code, and SQL has procedural extensions. **Annotations** are a mechanism, not a paradigm (Spring: `@Transactional` works through proxies and interceptors; this technique belongs to the aspect-oriented style, see [B6]).


---


## 6. Language summary table


Typical styles and capabilities, not an exclusive classification. The values in column B are taken from the diagram; "—" means a model outside the diagram's list.


| Language | A: control | B: organization | C: state | D: concurrency | E: types | F: implementation |
|---|---|---|---|---|---|---|
| **C** | Imperative, structured | Procedural, modular | Explicit mutation, manual resources | Threads, atomics, libraries | Static, explicit declarations | AOT, native code |
| **C++** | Imperative | Procedural, OOP, generic | Mutation, RAII, move semantics | Threads, atomics, `std::async`, C++20 coroutines | Static, nominal; templates checked at instantiation, concepts (C++20) | AOT, native code |
| **Java** | Imperative + declarative APIs | Class-based OOP, functional elements | Mutable and immutable objects | Threads, executors, virtual threads, reactive libraries | Static, nominal, partial inference | JVM bytecode, interpretation/JIT |
| **C#** | Imperative + LINQ | OOP, functional elements | Mutable objects, `record` | `Task`, async/await, threads | Static, nominal, `var`; `dynamic` is a gradual feature | IL, CLR: JIT or AOT |
| **Kotlin** | Imperative + functional | OOP, functional elements | `val`/`var`, data classes | Coroutines, structured concurrency | Static, null-safety in types, local inference | JVM, JS, Native |
| **Scala** | Mixed | OOP + functional | Immutable collections, `val` | `Future`, effect libraries, actors (Akka) | Static, rich, inference, `given`/`implicit` | JVM (also JS, Native) |
| **Swift** | Imperative | OOP, protocols, functional elements, generic | Value types, ARC | async/await, actors, task groups | Static, nominal, local inference | AOT (LLVM) |
| **Haskell** | Expressions, declarative in the broad sense | Functional | Pure expressions, explicit effects | Explicit concurrency, STM, parallel abstractions | Static, broad inference | GHC, native code |
| **OCaml** | Expressions, imperative elements | Functional, modules, object layer | Immutability by default, `ref` | Domains (OCaml 5), effects | Static, Hindley–Milner inference | Bytecode and native compiler |
| **Lisp / Scheme** | Mixed | Functional, macros; CLOS (Common Lisp) | Mutability available | Implementation-dependent | Dynamic (in CL — optional declarations) | Interpreter and compiler |
| **Erlang/Elixir** | Expressions, pattern matching | Functional | Immutable values, process-local state | Lightweight processes, asynchronous messages | Dynamic at its core; Elixir is developing analysis | BEAM |
| **Go** | Imperative | Procedural, interfaces and methods | Mutation, shared memory or channels | Goroutines, channels | Static, structural interfaces | AOT + runtime |
| **Rust** | Imperative + expressions | Procedural, functional elements, traits, generic | Ownership and borrowing | Threads, channels, atomics, async | Static, nominal, local inference | rustc + LLVM |
| **Clojure** | Functional transformations | Functional | Persistent values, atoms, refs, agents | JVM concurrency, STM | Dynamic, optional spec | JVM |
| **SQL** | Declarative | — (relational queries) | Queries read, statements modify | Planning and parallelism are up to the DBMS | Typed, dialect-dependent | DBMS planner and executor |
| **Prolog** | Relations + operational search | Logic | Logic bindings, practical effects | Usually sequential search | Usually dynamic | Implementation-dependent |
| **Python** | Mixed | Procedural, OOP, functional elements | Mutable and immutable values | Threads, processes, async | Dynamic, optional analysis | CPython: bytecode |
| **JavaScript** | Mixed | OOP (prototypes), functional elements | Mutable objects, closures | Event loop, promises, async/await, workers | Dynamic | JIT engines (V8, etc.) |
| **TypeScript** | Mixed | OOP, functional | State and effects of JS | Events, promises, workers | Static structural, gradual features | JS generation + JS engine |
| **Ruby** | Imperative + functional idioms | OOP, blocks, modules | Mutable objects | Threads, fibers, processes | Dynamic, Sorbet/RBS | Interpreter, VM, JIT |
| **APL / J** | Expressions over arrays | Array-oriented, tacit | Array values | Implementation-dependent | Dynamic | Interpreter |
| **Forth** | Explicit stack operations | Concatenative | Stack, memory, I/O | Implementation-dependent | Usually no static checking | Threaded code, native compilation, interpretation |


---


## 7. Key takeaways


- A paradigm is a region on a map, not a mutually exclusive label. One language supports several styles.
- Imperative/declarative, FP/OOP, actor/CSP, typing, and implementation are **different questions**.
- For types, it is more important to ask not "which system is better" but "what guarantees are given, at which boundaries, under what assumptions, and at what cost".
- **Functional Core / Imperative Shell** (Gary Bernhardt): business logic in a pure core, I/O and coordination at the boundaries.
- No paradigm by itself guarantees readability, performance, testability, and maintainability.


## 8. Brief timeline


| Year | Event |
|---|---|
| 1930s | Lambda calculus (Church) |
| 1936 | Turing machine |
| 1957 | Fortran |
| 1958 | Lisp |
| 1960 | ALGOL 60 |
| 1962 | APL (Iverson's book) |
| 1967 | Simula 67 |
| 1968 | Dijkstra: "Go To Statement Considered Harmful" |
| 1970 | Pascal; the relational model (Codd); Forth around the same time |
| 1972 | Prolog, Smalltalk-72, C |
| 1973 | The actor model; ML |
| 1974 | SEQUEL (predecessor of SQL) |
| 1975 | Scheme |
| 1977–1978 | Backus's lecture on the von Neumann style (1977, published 1978); CSP (1978); Milner's polymorphic type inference (1978) |
| 1983–1984 | C++ gets its name; PostScript |
| 1986 | Erlang |
| 1989 | Hughes: "Why Functional Programming Matters" |
| 1990 | Haskell 1.0 |
| 1991 | Python |
| 1995 | Java; JavaScript; Ruby |
| 1996 | OCaml |
| 1997 | Aspect-oriented programming (Kiczales et al.) |
| 2001–2003 | Publications on Joy; Factor; Scala |
| 2006 | Gradual typing (Siek, Taha) |
| 2007 | Clojure |
| 2009–2010 | Go; Rust announced |
| 2011 | Elixir; Kotlin (announced) |
| 2012 | TypeScript |
| 2014 | Swift |
| 2015 | Rust 1.0 |
| since 2024 | Incremental type analysis in the Elixir compiler |


Labels such as "the first functional language" or "the invention of OOP" oversimplify history: it is worth remembering earlier experiments and later refinements.


## 9. Further reading


**Books and papers**
- Van Roy, Haridi — *Concepts, Techniques, and Models of Computer Programming*; Van Roy — "Programming Paradigms for Dummies"
- Floyd — "The Paradigms of Programming" (1978)
- Abelson, Sussman — *Structure and Interpretation of Computer Programs*
- Backus — "Can Programming Be Liberated from the von Neumann Style?" (1978)
- Hughes — "Why Functional Programming Matters" (1989)
- Hickey — "Simple Made Easy" (2011)
- Pike — "Concurrency Is Not Parallelism"
- Nystrom — "What Color is Your Function?"
- Pierce — *Types and Programming Languages*
- Siek, Taha — *Gradual Typing for Functional Languages*
- Bracha — "Pluggable Types" (2004)
- Takikawa et al. — "Is Sound Gradual Typing Dead?" (2016)
- Amin, Tate — "Java and Scala's Type Systems are Unsound" (2016)


**Resources**
- Rust Compiler Development Guide
- concatenative.org


---


# Part II. Type Discipline: A Detailed Analysis


## Map of the seven axes


```mermaid
block-beta
    columns 8


    L0[" "]
    H1["<b>1 · Time<br/>of checking</b>"]
    H2["<b>2 · Annotations<br/>and inference</b>"]
    H3["<b>3 · Nominal /<br/>structural</b>"]
    H4["<b>4 · Polymorphism</b>"]
    H5["<b>5 · Expressiveness</b>"]
    H6["<b>6 · Guarantees</b>"]
    H7["<b>7 · Gradual<br/>integration</b>"]


    L1["<b>Question</b>"]
    Q1["When are<br/>constraints checked?"]
    Q2["What do we write,<br/>and what is inferred?"]
    Q3["Compatibility<br/>by name or by shape?"]
    Q4["How does one piece of code work<br/>with different types?"]
    Q5["What can be described<br/>with types?"]
    Q6["What does a successful<br/>check promise?"]
    Q7["How do types and unknown<br/>values coexist?"]


    L2["<b>Scale</b>"]
    V1["static ↔ dynamic"]
    V2["everything explicit → local inference → Hindley–Milner"]
    V3["nominal ↔ structural"]
    V4["parametric · subtyping · ad hoc"]
    V5["generics → ADTs → dependent types"]
    V6["soundness · precision · coverage"]
    V7["gradual ↔ optional"]


    L3["<b>Examples</b>"]
    E1["Java ↔ Python"]
    E2["Java var, Rust, OCaml"]
    E3["Java ↔ TypeScript, Go"]
    E4["Java generics, Haskell type classes"]
    E5["Rust enum, Idris"]
    E6["safe Rust ↔ unsafe"]
    E7["TypeScript, mypy, Typed Racket"]


    L4["<b>Risk</b>"]
    R1["late errors or<br/>rejected correct programs"]
    R2["error far from the cause"]
    R3["accidental compatibility"]
    R4["variance, unexpected overload choice"]
    R5["complexity, slow checking"]
    R6["type erasure, any, unsafe"]
    R7["errors at boundaries"]


    classDef lbl fill:#eceff1,color:#263238,stroke:#b0bec5
    classDef h1 fill:#4a148c,color:#fff,stroke:#e1bee7,stroke-width:2px
    classDef h2 fill:#002f6c,color:#fff,stroke:#bbdefb,stroke-width:2px
    classDef h3 fill:#880e4f,color:#fff,stroke:#f8bbd0,stroke-width:2px
    classDef h4 fill:#0d3b12,color:#fff,stroke:#c8e6c9,stroke-width:2px
    classDef h5 fill:#7c2d00,color:#fff,stroke:#ffe0b2,stroke-width:2px
    classDef h6 fill:#263238,color:#fff,stroke:#cfd8dc,stroke-width:2px
    classDef h7 fill:#004d40,color:#fff,stroke:#b2dfdb,stroke-width:2px
    classDef c1 fill:#f3e5f5,color:#000,stroke:#8e24aa
    classDef c2 fill:#e3f2fd,color:#000,stroke:#0277bd
    classDef c3 fill:#fce4ec,color:#000,stroke:#c2185b
    classDef c4 fill:#e8f5e9,color:#000,stroke:#2e7d32
    classDef c5 fill:#fff3e0,color:#000,stroke:#a33a00
    classDef c6 fill:#eceff1,color:#000,stroke:#455a64
    classDef c7 fill:#e0f2f1,color:#000,stroke:#00796b


    class L0,L1,L2,L3,L4 lbl
    class H1 h1
    class H2 h2
    class H3 h3
    class H4 h4
    class H5 h5
    class H6 h6
    class H7 h7
    class Q1,V1,E1,R1 c1
    class Q2,V2,E2,R2 c2
    class Q3,V3,E3,R3 c3
    class Q4,V4,E4,R4 c4
    class Q5,V5,E5,R5 c5
    class Q6,V6,E6,R6 c6
    class Q7,V7,E7,R7 c7
```


---


## 1. Time of checking


> **Question:** when are type constraints checked?


- **Static:** before execution (compilation, a separate analyzer).
- **Dynamic:** when operations are executed.
- Values always have types (in dynamic languages, in the form of tags). The question is not "are there types" but "when does the check happen".


```python
def f(x): return x + 1
f("a")            # TypeError — only when the call is executed
```


```java
int f(int x) { return x + 1; }
f("a");           // compilation error
```


| | Pros | Cons |
|---|---|---|
| **Static** | Early errors, documentation, IDE support, optimizations | Rejects some correct programs, more formalities |
| **Dynamic** | Flexibility, quick prototyping, REPL, metaprogramming | Errors show up at run time |


**Subtleties**
- Static languages also check at run time: casts, array bounds, `null`.
- Dynamic languages get static analysis (linters, mypy, Sorbet).
- Being static does not mean being compiled: there are statically typed interpreted languages and dynamic compiled ones.


---


## 2. Annotations and type inference


> **Question:** how much about types does the programmer write, and how much does the compiler reconstruct?


This is the "verbosity ↔ inference" axis. It has nothing to do with being static: with inference, types remain static; they are just not written explicitly.


| Level | What is written | Examples |
|---|---|---|
| Everything explicit | Types of variables, parameters, results | C, Java before 10 |
| Local inference | Types of local variables are inferred, signatures are written | Java `var`, Go `:=`, Rust |
| Extended (Hindley–Milner) | Almost nothing, function types are inferred too | OCaml, Haskell, SML |


```java
var names = new ArrayList<String>();   // Java: the type is taken from the right-hand side
```


```rust
fn total() -> u32 {
    let mut v = Vec::new();   // element type is not yet known
    v.push(5u32);             // inferred: Vec<u32>
    v.iter().sum()
}
```


```haskell
add x y = x + y   -- GHC will infer: Num a => a -> a -> a
```


**Subtleties**
- Local inference in Java and Rust differs. Java looks only at the initializer, while Rust takes the variable's later use into account.
- Hindley–Milner coexists poorly with subtyping and overloading, which is why inference in OOP languages is usually local.
- Top-level signatures are customarily written even in Haskell: this serves as documentation and gives clearer errors.


---


## 3. Nominal and structural compatibility


> **Question:** does a type fit by a declared relationship or by the composition of its members?


```java
// Java — nominal
interface Drawable { void draw(); }
class Circle { public void draw() {} }
Drawable d = new Circle();          // error: no implements
```


```typescript
// TypeScript — structural
interface Drawable { draw(): void }
class Circle { draw() {} }
const d: Drawable = new Circle();   // OK
```


```go
// Go — interfaces are structural
type Drawer interface { Draw() }
type Circle struct{}
func (Circle) Draw() {}
var d Drawer = Circle{}             // OK
```


| | Pros | Cons |
|---|---|---|
| **Nominal** | Explicit intent, `Meters` ≠ `Feet` | Must be declared in advance, hard to adapt foreign types |
| **Structural** | Flexibility, loose coupling | Accidental compatibility |


**Subtleties**
- Pure systems are rare. Go's interfaces are structural, while `type UserID int` is nominal. TypeScript has "branding": `string & { __brand: 'UserId' }`.
- Rust traits are nominal (an explicit `impl` is needed). Python has both options: ABCs and `typing.Protocol`.


---


## 4. Polymorphism


> **Question:** how does one piece of code work with values of different types?


| Kind | Essence | Examples |
|---|---|---|
| **Parametric** | One piece of code for any type `T`, behavior does not depend on `T` | Java generics, `fn id<T>`, `forall a.` in Haskell |
| **Subtyping** | A value of a subtype can be used where a supertype is expected | Inheritance, Java interfaces |
| **Ad hoc** | Different behavior for different types | Overloading, type classes (Haskell), traits (Rust) |


```haskell
class Shape a where
  area :: a -> Double            -- ad hoc: its own implementation for each type
```


```rust
fn largest<T: PartialOrd>(xs: &[T]) -> &T { /* parametric + a bound */ }
```


**Variance.** If `Cat <: Animal`, what is the relationship between `List<Cat>` and `List<Animal>`?
- *Covariance* (reading) is safe for immutable collections.
- *Contravariance* (writing) is needed for function arguments.
- *Invariance* — safe by default for mutable containers.


```java
Object[] a = new String[1];
a[0] = 42;                     // ArrayStoreException: arrays in Java are covariant
List<Object> l = new ArrayList<String>();   // error: generics are invariant
List<? extends Object> w = new ArrayList<String>();   // wildcard: a covariant view
```


**Subtleties**
- Subtyping and ad hoc polymorphism make type inference worse and complicate overload resolution.
- Java's generics erasure and Rust/C++ monomorphization are different implementation strategies for the same kind of polymorphism.
- Type classes and traits select an implementation by type statically (or through an explicit trait object), while virtual methods do so dynamically by value.


---


## 5. Expressiveness


> **Question:** which properties of a program can be written down with types and made checkable by the compiler?


```mermaid
flowchart LR
    S1["<b>1. Simple</b><br/>int, string"] --> S2["<b>2. Generics</b><br/>List&lt;T&gt;"]
    S2 --> S3["<b>3. Bounded</b><br/>T: Comparable,<br/>traits"]
    S3 --> S4["<b>4. ADTs</b><br/>sum and product,<br/>match"]
    S4 --> S5["<b>5. Higher-kinded types,<br/>GADTs</b><br/>Functor f"]
    S5 --> S6["<b>6. Dependent</b><br/>Vect n a"]
    S6 --> S7["<b>7. Effects,<br/>linear types</b><br/>Koka, ownership"]


    classDef s fill:#880e4f,color:#fff,stroke:#f8bbd0
    class S1,S2,S3,S4,S5,S6,S7 s
```


The scale is approximate: effects and linear types are not necessarily "higher" than dependent types; they are a separate direction.


```rust
// ADT: an invalid state is unrepresentable
enum Payment {
    Cash,
    Card { number: String },
    Invoice { id: u64 },
}
// match must cover all variants
```


```java
// The same in Java 21: sealed + record + pattern matching
sealed interface Payment permits Cash, Card, Invoice {}
record Cash() implements Payment {}
record Card(String number) implements Payment {}
record Invoice(long id) implements Payment {}


String describe(Payment p) {
    return switch (p) {                       // the compiler checks exhaustiveness
        case Cash c    -> "cash";
        case Card c    -> "card " + c.number();
        case Invoice i -> "invoice " + i.id();
    };
}
```


```idris
-- Dependent types: the vector's length is part of the type
append : Vect n a -> Vect m a -> Vect (n + m) a
```


**Subtleties**
- "Make invalid states unrepresentable" is already achievable with ADTs; dependent types are not needed for it.
- The price of expressiveness: complex errors, slow checking, a high barrier to entry.
- TypeScript's type system is so rich that it can be used to compute, and checking may not terminate.


---


## 6. Guarantees


> **Question:** what exactly does the compiler assert once the check has passed?


**Types usually do not guarantee:** termination, absence of exceptions, correctness of business logic, absence of deadlocks and logical races. Safe Rust rules out data races, but not deadlocks.


**Where the guarantee "leaks"**


| Place | Example |
|---|---|
| Unsafe subsets | `unsafe` in Rust, `unsafeCoerce` in Haskell, casts in C |
| Erasure and casts | `List<String>` in Java is not checked after compilation |
| System boundaries | FFI, reflection, deserialization, user input |
| Intentional incompleteness | TypeScript |


```java
List raw = new ArrayList<String>();
raw.add(42);                  // only a warning
List<String> s = raw;
String x = s.get(0);          // ClassCastException, already somewhere else
```


```typescript
const user = JSON.parse(text) as User;   // no check, it's merely an assertion
```


**Three different questions about correctness**


| Question | Meaning | What violates it |
|---|---|---|
| **Soundness** | An accepted program will not perform a forbidden operation from the declared class | "Holes" in the type system: `unsafe`, casts, erasure |
| **Precision** (no false alarms) | Only truly erroneous programs are rejected | False positives, excessive conservatism |
| **Coverage** | Which classes of errors are in the model at all: types, `null`, memory, data races, units of measure | Everything outside the model: logic, termination, deadlocks |


- In type theory, *soundness* is precisely safety ("a well-typed program does not get stuck"), while *completeness* means all safe programs are accepted. In static analysis tools, people often say "sound" meaning "does not miss errors", and "precise" meaning "few false alarms".
- Rice's theorem: for non-trivial semantic properties, it is impossible to have an analyzer that always terminates, misses nothing, and raises no false alarms. So a system either rejects some correct programs, or misses some errors, or limits its coverage.
- The absence of warnings does not prove correctness.


---


## 7. Gradual integration


> **Question:** how do typed code and values of unknown type coexist?


```mermaid
flowchart TB
    Q{{"How to deal with<br/>an unknown type?"}}
    Q --> G["<b>Gradual</b><br/>Siek, Taha, 2006"]
    Q --> O["<b>Optional</b><br/>pluggable types"]


    G --> G1["There is a type ? / dynamic"]
    G --> G2["Run-time checks are inserted<br/>at the boundary"]
    G --> G3["An error can be attributed<br/>to a side of the boundary (blame)"]
    G --> G4["<i>Typed Racket</i>"]


    O --> O1["An external analyzer<br/>checks the annotations"]
    O --> O2["They do not affect<br/>execution"]
    O --> O3["Types are erased<br/>or ignored"]
    O --> O4["<i>mypy, Checker Framework</i>"]


    classDef q fill:#000,color:#fff,stroke:#fff
    classDef g fill:#7c2d00,color:#fff,stroke:#ffe0b2
    classDef gl fill:#fff3e0,color:#000,stroke:#a33a00
    classDef o fill:#01579b,color:#fff,stroke:#bbdefb
    classDef ol fill:#e3f2fd,color:#000,stroke:#0277bd
    class Q q
    class G g
    class G1,G2,G3,G4 gl
    class O o
    class O1,O2,O3,O4 ol
```


```python
def double(x: int) -> int:
    return x * 2


double("ab")   # mypy: error; the interpreter: returns "abab"
```


| Ecosystem | "Unknown" type | At run time |
|---|---|---|
| Python + mypy/Pyright | `Any` | Annotations are not checked |
| TypeScript | `any`, the safer `unknown` | Types are erased |
| Ruby + Sorbet | `T.untyped` | `sig`s are checked by `sorbet-runtime` at call time (hybrid) |
| Typed Racket | `Any` | Contracts at boundaries |


**Subtleties**
- The "gradual/optional" dichotomy is not absolute. TypeScript with `any` is close in spirit to a gradual system (a consistency relation with the unknown type), but it has no run-time checks and is intentionally unsound. Sorbet is a hybrid of static analysis and run-time signature checks.
- The main value lies in gradual migration (JS → TypeScript, Python module by module).
- The main risk is at the boundaries: the error shows up far from the place where the value entered typed code.
- Sound gradual systems pay for the checks in performance (see "Is Sound Gradual Typing Dead?"), which is why mainstream languages more often choose the optional model.


---


# Appendix A. Does Java have gradual and optional typing?


**In short:**
- **Gradual** typing in the strict sense (Siek–Taha) is **not** present in Java: there is no `?`/`dynamic` type, no automatic checks at boundaries, and no blame.
- **Optional** typing exists, but not in the language itself; it comes as **pluggable type systems** on top of Java. Their foundation is type annotations from JSR 308 (Java 8).
- There are also dynamic "loopholes" within the static system: `Object` with a cast, reflection, and others. They resemble gradual typing but are not it.


```mermaid
flowchart LR
    J(["<b>Java</b>"])
    J --> G["<b>Gradual</b><br/>Siek–Taha"]
    J --> O["<b>Optional</b><br/>pluggable types"]
    J --> D["<b>Dynamic<br/>loopholes</b>"]


    G --> G1["❌ Not in the language<br/>no ? type, no blame"]
    O --> O1["✅ Through external checkers<br/>JSR 308: Checker Framework,<br/>NullAway, JSpecify"]
    D --> D1["⚠️ Imitation<br/>Object + cast, raw types,<br/>reflection, Proxy"]


    classDef root fill:#000,color:#fff,stroke:#fff
    classDef no fill:#b71c1c,color:#fff,stroke:#ffcdd2
    classDef yes fill:#1b5e20,color:#fff,stroke:#c8e6c9
    classDef mid fill:#e65100,color:#fff,stroke:#ffe0b2
    classDef cat fill:#263238,color:#fff,stroke:#cfd8dc
    class J root
    class G,O,D cat
    class G1 no
    class O1 yes
    class D1 mid
```


## Optional typing: Checker Framework


The `@Nullable` annotation is just metadata. The `javac` compiler does not check it; the check is done by an external processor.


```java
import org.checkerframework.checker.nullness.qual.Nullable;


class Users {
    @Nullable String find(String key) { /* may return null */ return null; }


    int nameLength() {
        String name = find("alice");
        return name.length();   // Checker: dereference of possibly-null reference
    }
}
```


```bash
# Normal compilation passes without errors, the annotations are ignored
javac Users.java


# With the checker, the same program does not compile
# (simplified: in practice -processorpath and checker-qual on the classpath are needed)
javac -processor org.checkerframework.checker.nullness.NullnessChecker Users.java
```


This is optionality in its pure form: types are checked **only if the tool is plugged in**, and they do not affect execution.


| Tool | What it checks |
|---|---|
| **Checker Framework** | Null, immutability, keys, units of measure, locks, etc. |
| **NullAway** (an Error Prone plugin) | Fast null checking |
| **JSpecify** | A standard of `@Nullable` / `@NonNull` annotations for different tools |


## Dynamic loopholes: similar to gradual typing, but not it


**1. `Object` + explicit cast.** The closest imitation of an "unknown type":


```java
Object x = readFromSomewhere();   // "unknown"
String s = (String) x;            // boundary: run-time check (checkcast)
```


Differences from genuine gradual typing:
- the cast has to be written by hand; `Object` is not implicitly turned into `String`;
- there is no blame mechanism: a `ClassCastException` does not say which side of the boundary is at fault;
- the check does not work for generic types because of erasure: `(List<String>) x` will check only `List`.


**2. Raw types and unchecked casts.** This is a pre-Java 5 legacy that punches a hole in the type system (see the `raw.add(42)` example in Part II, §6). The check is deferred to an unpredictable place, and this is not a controlled boundary.


**3. Reflection, `MethodHandle`, `Proxy`.** Calls by a string name, errors only at run time:


```java
Object result = obj.getClass()
                   .getMethod("foo", String.class)
                   .invoke(obj, "arg");   // no such method → exception at run time
```


## What is not relevant here (common confusions)


| Construct | Why it doesn't fit |
|---|---|
| `var` | This is type inference; the type remains static |
| `Optional<T>` | A container for "a value or nothing", unrelated to optional typing |
| Generics | Parametric polymorphism; because of erasure it weakens guarantees, but it does not introduce an "unknown" type |
| Wildcard `List<?>` | This is "some unknown but fixed type" (existential), not the dynamic `?` of gradual systems |


## If you need gradual typing


It is provided not by Java but by other languages:


```groovy
// Groovy: dynamic by default, static on demand
def x = "abc"
x.foo()                 // error only at run time


@groovy.transform.TypeChecked      // turn on static checking for this method
int len(String s) { s.length() }
```


- Groovy has `def` (dynamic) and `@TypeChecked`/`@CompileStatic` (static), so you can transition gradually. This is closer to the gradual model, although without formal blame guarantees.
- On .NET, the analogue in a mainstream language is `dynamic` in C#: a static system with a region of dynamic checking.


## On the limits of Java's type system


- It has been shown that a combination of `null`, wildcards, and generics makes it possible to get a `ClassCastException` without any explicit casts (Amin, Tate, 2016). Formally, the type system of Java (and Scala) is unsound; in practice this is exotic.
- Null-restricted types are being discussed within Project Valhalla; they have not yet made it into the language.


## Summary for Java


| Question | Answer |
|---|---|
| Gradual typing (Siek–Taha) | ❌ No |
| Optional typing | ⚠️ Yes, but through external checkers (JSR 308), not in the language |
| Dynamic loopholes | ✔️ `Object` + cast, reflection, `Proxy` |
| Gradual migration in the style of TS/Python | ⚠️ Possible for null-safety: plug in NullAway and annotate packages one at a time |


In the ecosystem table of section E, the Java row reads: *"Static nominal checking; optional pluggable checkers via JSR 308; no gradual typing"*.

---

## Further Reading

### Paradigms and Program Structure

- Van Roy and Haridi — *Concepts, Techniques, and Models of Computer Programming* (2004)
- Backus — [“Can Programming Be Liberated from the von Neumann Style?”](../../../works/papers/backus-1978-liberated.md) (1978)
- Hughes — [“Why Functional Programming Matters”](../../../works/papers/hughes-1989-why-fp.md) (1989)
- Hickey — [“Simple Made Easy”](../../../works/talks/hickey-2011-simple-made-easy.md) (2011)
- [Alan Kay on object-oriented programming](https://www.purl.org/stefan_ram/pub/doc_kay_oop_en) — correspondence and historical terminology

### Concurrency

- Hewitt, Bishop, and Steiger — *A Universal Modular ACTOR Formalism for Artificial Intelligence* (1973)
- Hoare — *Communicating Sequential Processes* (1978 paper; 1985 book)
- Pike — [“Concurrency Is Not Parallelism”](https://go.dev/blog/waza-talk)

### Types and Gradual Typing

- Pierce — *Types and Programming Languages* (2002)
- Siek and Taha — *Gradual Typing for Functional Languages* (2006)
- Siek — [“What Is Gradual Typing?”](https://wphomes.soic.indiana.edu/jsiek/what-is-gradual-typing/) — explanatory introduction
- [TypeScript: Type Compatibility](https://www.typescriptlang.org/docs/handbook/type-compatibility.html) — including its soundness trade-offs
- [Python typing specification](https://typing.python.org/en/latest/spec/)
- [Sorbet documentation](https://sorbet.org/docs/overview)
- [Clojure spec guide](https://clojure.org/guides/spec)
- [Elixir documentation](https://hexdocs.pm/elixir/) — consult the documentation for the release being discussed

### Implementations and Concatenative Languages

- [Rust Compiler Development Guide](https://rustc-dev-guide.rust-lang.org/)
- [Miri](https://github.com/rust-lang/miri)
- [CPython Developer's Guide](https://devguide.python.org/)
- [V8 documentation](https://v8.dev/docs)
- [concatenative.org](https://concatenative.org/)
- [Factor](https://factorcode.org/)
- [Forth standard](https://forth-standard.org/)

## Related Topics

- [Functional Programming](../functional/index.md) — functions, values, composition, and effects
- [OOP & Design](../../design/index.md) — object models and design principles
- [Concurrency](../concurrency/index.md) — coordination and concurrent execution
- [Type Systems](../types/index.md) — typing, inference, and guarantees
- [Languages](../../../languages/index.md) — concrete embodiments of programming ideas