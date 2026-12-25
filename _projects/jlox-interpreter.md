---
layout: page
title: jlox Interpreter
description: Java tree-walk interpreter for Lox, with lexical resolution, control flow, functions, classes, static methods, and inheritance.
importance: 2
category: Personal Project
github: https://github.com/ARandomGuyTH/jlox-interpreter
---

A Java implementation of the Lox language from _Crafting Interpreters_. It turns source text into an abstract syntax tree and walks that tree to execute the program.

## From source text to execution

The pipeline starts in `Scanner`, which advances through the source one character at a time and records each token's type, original lexeme, optional literal value, and line number. A keyword map distinguishes reserved words such as `class`, `fun`, and `return` from ordinary identifiers. Numeric tokens are converted to Java doubles, string tokens retain their contents without the surrounding quotes, and both line comments and nested block comments are skipped.

`Parser` is a recursive-descent parser: methods correspond to grammar levels and call one another in precedence order. Assignment is parsed above logical `or`/`and`, equality, comparison, addition, multiplication, unary operators, and primary expressions, so an expression such as `a + b * c` becomes a tree where multiplication is evaluated first. Declarations and statements produce separate AST node types, which the interpreter can visit without reparsing the source. A `for` loop is translated into a block and `while` loop during parsing, allowing the runtime to implement fewer statement forms. On malformed input, parser synchronization skips to a likely statement boundary to report additional syntax errors instead of stopping at the first one.

Before a file script runs, `Resolver` walks the syntax tree using a stack of lexical scopes. It checks context-sensitive rules—for example, whether `this` or `super` is valid in the current class—and marks declarations as declared and then defined, which catches self-initialization and duplicate local declarations. For each local variable reference, it records the number of scopes between the current scope and the declaration. `Interpreter` uses that distance to retrieve or assign the variable in the correct enclosing `Environment`. Globals are handled separately from these resolved locals. This static pass keeps lexical lookup predictable and reports many scope errors before any statements execute.

## Functions and object-oriented features

The interpreter implements expression and statement visitors, with expression visits returning values and statement visits performing effects. Environments form parent-linked scopes containing variable bindings. Blocks temporarily install a child environment and restore the previous one afterwards, so declarations do not leak out of their lexical block.

Functions are callable values that capture the environment where they were declared. A call first checks that the target implements the callable interface and that the number of arguments matches its declared arity. It then creates a call environment, binds parameters, and executes the function body. This closure reference allows a function to continue accessing the variables from its declaration scope even after that scope has otherwise finished executing. `return` uses a dedicated control-flow exception to unwind nested statement visitors to the function call; `break` similarly exits a loop and is only accepted by the parser when a loop is active.

Classes and instances use the same environment machinery. An instance stores fields in a map; property lookup checks fields and then looks for a method on the class. A retrieved method is bound by creating an environment whose `this` points at the instance. Initializers return that instance even when their body reaches its end. Subclasses retain a superclass reference, and resolver-created scopes make both `this` and `super` available in the intended class/method contexts. Static methods are stored and called on the class rather than on an instance.

## Running the interpreter

`Lox` is the command-line entry point. With one file argument it reads the complete file, scans and parses it, runs the resolver, and only interprets the program if those earlier stages did not report errors. It sets a non-zero exit status for compile-time or runtime failures. With no arguments it starts a REPL that parses and executes each entered line and prints expression results. The interpreter includes a native `clock` callable backed by Java's current time.

The language is a learning implementation rather than a complete general-purpose runtime. The repository notes that input, file manipulation, richer string operations, collections, a math library, and a user-extensible library framework are not implemented. It is based on the Java implementation in _Crafting Interpreters_, with project-specific additions such as `break` and static methods.

[View the repository on GitHub](https://github.com/ARandomGuyTH/jlox-interpreter).
