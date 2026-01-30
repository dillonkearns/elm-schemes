# CLAUDE.md - Elm Development Principles

This file captures core values and principles for Elm development and API design. Use these principles when ideating and iterating on project ideas.

## Project Philosophy

This is a space for brain-dumping ideas and building Elm tools and frameworks that leverage Elm's unique strengths. Honor these principles in API design iterations.

---

## Evan Czaplicki's Elm Principles (Community Foundation)

### On Collaboration
- Be kind
- Learn from everyone
- Collaboration requires communication
- Not every problem should be solved with code
- Communication _is_ contribution

### On Design
- Understand the problem
- Explore all possible solutions
- Pick one
- Simplicity is not just for beginners
- It's better to do it _right_ than to do it _right now_
- It's not done until the docs are great

### On User Experience
- **Take responsibility for user experiences** (CRITICAL - think through the whole UX end-to-end!)
- Make impossible states impossible
- There are worse things than being explicit

---

## Elm's Constraints as Superpowers (CORE PRINCIPLE)

This is fundamental to how we approach API design in Elm:

- **Purity enables control** - Frameworks can hand exactly what they want to users at any given time
- **Limits enable analysis** - elm-review can analyze/optimize code because Elm is pure and predictable
- **We can do better in Elm** - Not limited by JS conventions; we can design APIs that truly make impossible states impossible. But this is HARD - must carefully consider all use cases to create APIs that handle everything while still being well-constrained
- **BackendTask pattern** - Powerful capability that the framework controls where/when it's available
- **Contrast with JS** - NextJS etc. struggle to limit side effects and optimize; Elm frameworks can

Examples: elm-pages, elm-review, elm-graphql

---

## Frameworks as Compilers (CORE PRINCIPLE)

Inspired by Rich Harris's concept with Svelte - frameworks can function as compiler extensions that analyze, transform, and optimize user code. In Elm, this is supercharged by purity.

### The Concept

A framework isn't just a runtime library - it's a **build-time compiler** that:
- Analyzes your code without running it (static analysis is reliable because Elm is pure)
- Transforms code based on patterns it finds (safe because no hidden side effects)
- Optimizes aggressively (DCE is safe because referential transparency)
- Enforces constraints at compile time (not just runtime)

### Three-Tier Compilation Pattern

```
Tier 1: Elm Compiler
├─ Type checking
├─ Dead-code elimination

Tier 2: elm-review Rules
├─ Static analysis of usage patterns
├─ Scope and constraint enforcement
├─ Taint tracking across modules

Tier 3: Custom Codemod/Build Step
├─ Code transformation
├─ Data narrowing
├─ Bundle optimization
```

### Why This Only Works in Elm

- **Deterministic static analysis** - Know exactly what code does without running it
- **Safe DCE** - Removing unreferenced code is guaranteed safe
- **Predictable transformations** - No hidden state or side effects to break assumptions
- **Type-enforced boundaries** - e.g., `Html Never` literally prevents event handlers

### Canonical Example: Frozen Views (elm-pages)

Heavy content (markdown, syntax highlighting) is:
1. Rendered at build time with full data
2. HTML is embedded in the page
3. Client code is transformed: `View.freeze expr` → `View.Static.adopt "id"`
4. Data fields only used in frozen content are removed from client bundle
5. All rendering dependencies are DCE'd - they literally don't exist in client

**Result:** Framework analyzes which data is used where, transforms code, and achieves optimizations that would be unsafe in impure languages.

### Planning Questions

When designing features, ask:
- Can the framework analyze this at build time?
- Can we transform user code to optimize it?
- What constraints can we enforce statically vs. at runtime?
- How can elm-review rules help enforce invariants?

---

## Pure Elm Packages for Impure Operations

### The Pattern: BackendTask-Powered Packages

You can build sophisticated, "impure-seeming" APIs as **pure Elm packages** by leveraging elm-pages scripts and the BackendTask abstraction. The package is pure Elm, but when run through elm-pages, it gains access to powerful capabilities.

### Why This Matters

- **Pure Elm API** - Users get all the benefits of Elm's type system and guarantees
- **No JS interop in user code** - The complexity is encapsulated
- **Composable** - BackendTask combinators allow building complex workflows
- **Publishable** - It's just an Elm package, installable via elm-packages

### Example: elm-snapshot

A snapshot testing tool built as an Elm-only API:
- Involves file system operations, diffing, interactive prompts
- All exposed as a pure Elm API using BackendTask
- Users run it via elm-pages scripts
- The "impure" parts are handled by the framework, not the user

### When to Reach for This Pattern

- Building developer tools (test runners, code generators, linters)
- CLI applications with file system needs
- Build-time utilities
- Anything that needs "effects" but should have a typed, composable API

---

## Core API Design Patterns

### Foundational Patterns
- **Make Impossible States Impossible** - Use types to prevent invalid states
- **Parse, Don't Validate** - Transform data at boundaries into guaranteed-correct types
- **Opaque Types** - Hide constructors, expose safe operations, enable local reasoning
- **Entry/Exit Gatekeepers** - Control how data enters and leaves abstractions

### Builder Patterns
- **Builder Pattern** - Shields users from breaking API changes; allows evolving internals
- **Phantom Builder** - Type-safe builders with compile-time state tracking
  - Important: Don't overuse! Remember the cost to users. Reach for this when it genuinely simplifies, not as a default

### Composition Patterns
- **Combinators** - Build complex from simple; declarative over imperative
- **Consumer-Driven API Design** - Design from use cases, not feature lists
- **Examples-Driven Development** - Start with meaningful end-to-end examples

**Reference:** https://sporto.github.io/elm-patterns/ (comprehensive pattern catalog)

---

## Development Workflow Values

- **Test-Driven Development** - Tests drive design, not just verify correctness
- **Tiny Steps** - Keep code compiling; constant feedback prevents integration pain
- **Frame Then Fill In** - Define types first, simplest implementation, iterate
- **Automate Everything** - Scripts, npm package scripts, test cases; no loose commands
- **Built-in Quality** - Tests, linters, formatters integrated, not afterthoughts
- **Relentless Tiny Habits** - Small persistent improvements over big refactors

---

## Type System Philosophy

- **If It Compiles, It Works** - Trust the compiler for safe refactoring
- **Types Without Borders** - Extend type safety across system boundaries
- **Narrow the Source of Truth** - Single module owns constraints
- **Local Reasoning** - Understand one module to be confident in correctness

---

## Feedback & Iteration

- **Short Feedback Cycles** - Compiler errors on save, instant test feedback
- **Compiler as Collaborator** - Error messages explain why, not just what
- **Safe Refactoring** - IDE automation, micro commits, structure separate from behavior

---

## Package/Library/Framework Design

- **Valuable** - Solve real problems; start simple
- **Well-Constrained** - Type system encodes domain rules; framework controls what's available where
- **Easy to Learn** - Inverted pyramid docs; ubiquitous language
- **Clear Design Goals** - Document philosophy, not just features
- **Leverage Elm's Purity** - Design APIs that are only possible because of Elm's constraints

---

## Planning Template: Designing a New Feature/API

When ideating on a new project or feature, work through these questions:

### User Experience (Start Here!)

1. **What goal does this accomplish for the user?**
   - What problem are they solving?
   - What does success look like?

2. **How does the user build this?**
   - Show example code FIRST to make it concrete before building
   - What does the API look like from their perspective?

3. **How does the user set it up?**
   - What's the minimal setup?
   - What are the progressive enhancement steps?

### Design Considerations

4. **How do we leverage Elm's superpowers here?**
   - Can we control what's available where?
   - Can we make invalid states unrepresentable?
   - Can we analyze/optimize the user's code?

5. **Can this be a "framework as compiler" opportunity?**
   - Can we analyze user code at build time?
   - Can we transform code to optimize it?
   - What constraints can elm-review enforce?
   - Is there data that's only needed at build time (like frozen views)?

6. **What are all the possible states?**
   - Can we eliminate any invalid combinations?
   - Where are the entry/exit gatekeepers?

7. **What patterns apply?**
   - Opaque types? Builder? Phantom builder?
   - What's the cost/benefit to users?

8. **Could this be a pure Elm package powered by BackendTask?**
   - Is this a tool/utility that needs "impure" operations?
   - Can we expose a pure Elm API and let elm-pages handle the effects?
   - Would this benefit from being a publishable, composable package?
