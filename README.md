# Macro-Java-Compiler

This repository contains a complete, multi-stage implementation of an optimizing compiler for **MiniJava**, developed incrementally through a sequence of assignments. The project covers the entire compiler pipeline, starting from macro expansion and parsing and ending with register allocation and MIPS assembly code generation.

Each phase is implemented as an independent module that reads input from **standard input** and writes output to **standard output**, allowing seamless testing using input/output redirection.

---

## Project Structure and Phases

### P1: Macro Expansion and Parsing (MacroJava → MiniJava)
This phase implements a MacroJava to MiniJava translator using **Flex** and **Bison**. It expands macros, parses MacroJava programs, and produces valid MiniJava output based on the MiniJava grammar. If parsing fails, an appropriate error message is generated.

**Usage**
```bash
bison -d P1.y
flex P1.l
gcc P1.tab.c lex.yy.c -lfl -o P1
./P1 < X.java > Y.java
```

If parsing fails, the output is:
```
// Failed to parse macrojava code.
```

---

### P2: Semantic Analysis – Type Checking
This phase implements semantic analysis for MiniJava using **JTB** and **JavaCC**. It performs type checking and detects undeclared variables, fields, and methods.

**Output**
- Program type checked successfully
- Type error
- Symbol not found

**Usage**
```bash
java P2 < P.java
```

---

### P3: Intermediate Code Generation (MiniJava → MiniIR)
In this phase, type-checked MiniJava programs are translated into **MiniIR**, an intermediate representation. The generated code is semantically equivalent to the source program.

**Usage**
```bash
java P3 < P.java > P.miniIR
```

---

### P4: Simplified Intermediate Representation (MiniIR → MicroIR)
This phase converts MiniIR programs into a simplified **MicroIR** format while preserving program semantics.

**Usage**
```bash
java P4 < P.miniIR > P.microIR
```

---

### P5: Register Allocation (MicroIR → MiniRA)
This phase performs register allocation by translating MicroIR programs into **MiniRA** form using interference analysis and graph-based allocation techniques.

**Usage**
```bash
java P5 < P.microIR > P.miniRA
```

---

### P6: Code Generation (MiniRA → MIPS Assembly)
The final phase generates **MIPS assembly code** from MiniRA programs. The generated assembly is semantically equivalent to the original MiniJava program.

**Usage**
```bash
java P6 < P.miniRA > P.s
```

---

## Highlights
- End-to-end compiler pipeline for MiniJava
- Macro expansion and parsing with Flex and Bison
- Semantic analysis and type checking
- Multiple intermediate representations (MiniIR, MicroIR, MiniRA)
- Register allocation and MIPS code generation
- Visitor-based AST traversal using JTB and JavaCC
