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

The pipeline starts in `Scanner`, which reads characters and emits tokens for identifiers, keywords, operators, numbers, strings, and comments. `Parser` consumes those tokens with recursive-descent parsing methods and builds expression and statement nodes. Syntax errors are reported with line information, and parsing can synchronize at statement boundaries so later errors can still be found.

Before a script runs, `Resolver` walks the syntax tree using a stack of lexical scopes. It checks context-sensitive rules—for example, whether `this` or `super` is valid in the current class—and records how many enclosing environments each local variable lookup must traverse. `Interpreter` then visits the nodes and evaluates them against chained `Environment` objects. That separation lets name resolution happen once before execution rather than searching every scope by name on each local access.

## Functions and object-oriented features

Functions are represented as callable values that retain the environment where they were declared. When called, a function creates an environment for its parameters and body, which provides closures and local variables. The interpreter checks callability and argument counts before invoking a function.

Classes and instances build on the same environment model. Instances store fields, methods are bound to an instance through `this`, and subclasses can resolve inherited methods through `super`. The implementation also includes static methods, initializers, `return`, and `break`; loop statements such as `for` are lowered by the parser into the interpreter's `while` and block statements.

## Running the interpreter

Run the `Lox` entry point with a source file to scan, parse, resolve, and execute that file. With no file argument, it starts a read-eval-print loop (REPL) that parses and executes entered lines. The project follows the Java implementation path from _Crafting Interpreters_ and extends it with features including `break` and static methods.

[View the repository on GitHub](https://github.com/ARandomGuyTH/jlox-interpreter).
