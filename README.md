# Loot Exceptions Compiler

A Racket-based interpreter and compiler for a small functional programming language, developed as part of CMSC 430: Design and Implementation of Programming Languages at the University of Maryland.

The project culminates in **Loot with Exceptions**, a language supporting functional programming constructs including closures, pattern matching, and exception handling. Source programs are parsed, interpreted, or compiled to a86, a simplified x86-64 assembly representation used throughout the course.

## Overview

This repository contains the final implementation of a semester-long language implementation project. Throughout the course, the language was extended incrementally across multiple assignments, each introducing new syntax, runtime behavior, and compiler functionality.

The final implementation includes support for:

- Primitive arithmetic and comparisons
- Conditional expressions
- Lexical bindings and variables
- Lists and pairs
- Vectors and strings
- Function definitions and calls
- Closures and free-variable capture
- Pattern matching
- Tail-call optimization
- Exception handling

## My Contributions

The course provided language specifications, runtime infrastructure, testing frameworks, and assignment scaffolding.

My implementation work focused primarily on:

- Parser construction and language syntax extensions
- Interpreter implementation and evaluation semantics
- Compiler development and code generation
- Closure compilation and free-variable analysis
- Pattern matching support
- Exception handling support

Most development occurred in:

```text
parse.rkt
interp.rkt
compile.rkt
compile-ops.rkt
fv.rkt
lambdas.rkt
```

## Language Evolution

The compiler was developed incrementally through the following assignment sequence:

```text
AS1  Racket Basics
AS2  a86 Basics
AS3  Dupe+
AS4  Dupe++
AS5  Fraud+
AS6  Iniquity+
AS7  Knock+
AS8  Loot Exceptions
```

Each assignment extended the previous language rather than creating an entirely separate compiler. This repository contains the final implementation that incorporates the accumulated functionality from all stages.

## Compiler Pipeline

```text
Source Program
      ↓
Parser
      ↓
Abstract Syntax Tree (AST)
      ↓
Interpreter
      or
Compiler
      ↓
a86 Assembly
      ↓
x86-64 Assembly
      ↓
Executable Program
```

## Concepts Demonstrated

- Compiler Construction
- Interpreter Design
- Recursive-Descent Parsing
- Abstract Syntax Trees (ASTs)
- Free-Variable Analysis
- Closure Conversion
- Lexical Scoping
- Pattern Matching
- Exception Handling
- Tail-Call Optimization
- Assembly Code Generation
- Functional Programming Languages

## Dependencies

This project depends on the CMSC 430 `langs` package and cannot be executed independently without the course infrastructure.

The package provides:

- The a86 assembly language abstraction
- Assembly instruction definitions and utilities
- Program validation and assembly generation tools
- An interpreter for executing a86 programs
- Infrastructure for translating a86 programs into executable x86-64 assembly

Rather than generating raw x86-64 assembly directly, the compiler targets a86, a simplified assembly language developed for the course.

## Repository Scope

This repository contains only the portions of the project that I implemented or substantially modified.

The original course project also relied on:

- Runtime support code written in C
- Testing infrastructure
- The CMSC 430 `langs` package
- Additional course-provided scaffolding

Those components are not included here because they were provided by the course staff and are not necessary for demonstrating the compiler and interpreter implementation work.

## Notes

This project was completed in an academic setting. The primary purpose of this repository is to demonstrate understanding of:

- Programming language implementation
- Compiler construction
- Interpreter design
- Functional language semantics
- Closure compilation
- Low-level code generation

While the repository is not intended to be built independently outside of the CMSC 430 environment, it preserves the core implementation work involved in extending and compiling a functional programming language.
