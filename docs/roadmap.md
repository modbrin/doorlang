# Doorlang — Development Roadmap

## Overview

Doorlang is a statically-typed, compiled language focused on safety, expressiveness, and ergonomics.
Inspired by Rust (safety, ADTs, traits), Kotlin (concise syntax, null safety), C# (properties, LINQ-style),
and C++ (templates, performance control).

Target: compile to native code via LLVM (or C as an intermediate step for early phases).

---

## Phase 0 — Language Design  ✍️ [current]

- [ ] Core design goals and non-goals
- [ ] Syntax specification (grammar sketch)
- [ ] Type system design
- [ ] Sample programs covering all major features
- [ ] Memory model decision (ownership-lite vs GC vs explicit)

**Deliverables:** `docs/design.md`, `docs/grammar.md`, `docs/samples/`

---

## Phase 1 — Lexer

- [ ] Define all token types (keywords, literals, operators, punctuation)
- [ ] Implement scanner (character → token stream)
- [ ] String interpolation tokenization (`"Hello ${expr}"`)
- [ ] Line/column tracking for error reporting
- [ ] Tests: unit test each token category

**Key crates:** none required (hand-rolled)

---

## Phase 2 — Parser / AST

- [ ] Define AST node types (`src/ast.rs`)
- [ ] Recursive descent parser for statements and declarations
- [ ] Pratt parser for expressions (operator precedence)
- [ ] Parse: functions, types, traits, impls, match, lambdas, generics
- [ ] Pretty-printer for AST (for debugging)
- [ ] Tests: parse sample programs, round-trip via pretty-printer

---

## Phase 3 — Semantic Analysis

- [ ] Symbol table and scope resolution
- [ ] Type inference (Hindley-Milner inspired, local)
- [ ] Type checking: assignments, function calls, generics
- [ ] Trait resolution and coherence
- [ ] Exhaustiveness checking for `match`
- [ ] Null safety: enforce `Type?` vs `Type` distinction
- [ ] Error recovery: collect multiple errors before aborting

---

## Phase 4 — Code Generation (v1: C backend)

Start with C as the codegen target — easier to iterate, readable output.

- [ ] Lower AST to a simple IR (three-address code or direct C AST)
- [ ] Emit C for: functions, structs, enums (tagged unions), generics (monomorphize)
- [ ] Emit C for: match (switch + struct field access)
- [ ] Emit C for: closures (struct + function pointer)
- [ ] Link against a minimal runtime (panic, allocator)
- [ ] End-to-end test: compile and run sample programs

---

## Phase 5 — Code Generation (v2: LLVM)

Once the language is stable, replace C backend with LLVM IR via `inkwell`.

- [ ] Set up `inkwell` crate
- [ ] Lower IR to LLVM IR
- [ ] Optimization passes
- [ ] Debug info (DWARF)

---

## Phase 6 — Standard Library (stdlib)

- [ ] Primitive types: `I8`–`I64`, `U8`–`U64`, `Int`, `UInt`, `F32`, `F64`, `Bool`, `Char`, `String`
- [ ] Collections: `List<T>`, `Map<K, V>`, `Set<T>`
- [ ] `Option<T>`, `Result<T, E>` built-in types
- [ ] Basic I/O: `println`, `readLine`, file I/O
- [ ] String operations and interpolation runtime

---

## Phase 7 — Tooling

- [ ] `door check` — type-check without compiling
- [ ] `door build` — compile to binary
- [ ] `door run` — compile and run
- [ ] Friendly error messages with source spans
- [ ] REPL (stretch goal)
- [ ] LSP server (stretch goal)

---

## Milestone Summary

| Milestone | Description                          |
|-----------|--------------------------------------|
| M0        | Language spec + samples complete     |
| M1        | Lex + parse sample programs          |
| M2        | Type-check sample programs           |
| M3        | Compile + run "Hello, World!"        |
| M4        | Compile + run all sample programs    |
| M5        | Self-hosting subset (stretch goal)   |
