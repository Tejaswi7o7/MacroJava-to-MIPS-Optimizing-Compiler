# MacroJava-to-MIPS-Optimizing-Compiler

A six-stage compiler that takes **MacroJava** (a Java subset with C-style macros) all the way down to **MIPS assembly** that runs on the SPIM simulator. Each stage is a separate program that reads one language on `stdin` and writes the next one on `stdout`, so the stages chain together with shell redirection.

Built for **CS3300 – Compiler Design** at IIT Madras (Monsoon 2026).

```mermaid
flowchart LR
    A[MacroJava] -->|1 · macro expansion| B[MiniJava]
    B -->|2 · type checking| C[well-typed MiniJava]
    C -->|3 · IR generation| D[miniIR]
    D -->|4 · flattening| E[microIR]
    E -->|5 · register allocation| F[miniRA]
    F -->|6 · code generation| G[MIPS]
    G --> H((SPIM))
```

---

## Stages

| # | Folder | Entry point | Input → Output | Built with | What it does |
|---|---|---|---|---|---|
| 1 | `01_macro_to_mini/` | `A1` | MacroJava → MiniJava | Flex + Bison | Expands `#defineExpr` / `#defineStmt` macros into plain MiniJava |
| 2 | `02_typechecker/` | `P1` | MiniJava → verdict | JavaCC + JTB | Prints `Program type checked successfully`, `Type error` or `Symbol not found` |
| 3 | `03_mini_to_miniIR/` | `P2` | MiniJava → miniIR | JavaCC + JTB | Lowers classes, objects, dynamic dispatch and arrays to procedures over unbounded temporaries |
| 4 | `04_miniIR_to_microIR/` | `P3` | miniIR → microIR | JavaCC + JTB | Flattens nested expressions into three-address code |
| 5 | `05_micro_to_miniRA/` | `P4` | microIR → miniRA | JavaCC + JTB | Liveness analysis and linear-scan register allocation onto MIPS registers, with spilling |
| 6 | `06_miniRA_to_mips/` | `P5` | miniRA → MIPS | JavaCC + JTB | Stack frames, calling convention and SPIM syscalls |

The entry-point names are one behind the stage numbers. That's the course's naming convention, kept so each folder stays a valid submission.

### How the intermediate languages differ

| Level | Operands | Storage | Calls |
|---|---|---|---|
| **miniIR** | arbitrarily nested expressions, `BEGIN … RETURN … END` blocks | unbounded `TEMP n`, heap via `HLOAD`/`HSTORE` | `CALL f (args)` is an expression |
| **microIR** | temps, literals and labels only (one operation per instruction) | unbounded `TEMP n` | `MOVE TEMP t CALL f (temps)` |
| **miniRA** | registers | 24 machine registers + numbered stack slots (`SPILLEDARG i`) | `CALL` is a statement; args in `a0`–`a3`, the rest via `PASSARG` |
| **MIPS** | registers and immediates | a real stack frame per procedure | `jal` / `jalr` |

---

## Quick start

### Prerequisites

- JDK 8 or newer (`javac`, `java`)
- `flex`, `bison` and a C/C++ compiler (stage 1)
- `spim`, to run the generated assembly
- JavaCC and JTB 1.3.2, only if you want to regenerate a parser. The generated parser and AST classes are already in each folder.

```bash
# Ubuntu / WSL
sudo apt install build-essential flex bison libfl-dev spim default-jdk
# macOS
brew install flex bison spim openjdk
```

### Build every stage

```bash
# Stage 1: Flex + Bison
cd 01_macro_to_mini
bison -d A1.y && flex A1.l
cc A1.tab.c lex.yy.c -lfl -o A1      # macOS: use -ll instead of -lfl
                                     # C++ actions: g++ A1.tab.c lex.yy.c -o A1
cd ..

# Stages 2–6: one javac per folder
for s in 02_typechecker:P1 03_mini_to_miniIR:P2 04_miniIR_to_microIR:P3 \
         05_micro_to_miniRA:P4 06_miniRA_to_mips:P5; do
  (cd "${s%%:*}" && javac "${s##*:}.java")
done
```

Each Java stage folder also has a `Makefile`: `make`, `make run FILE=<input>`, `make clean`.

### Compile a program end to end

```bash
P=Factorial
mkdir -p build
./01_macro_to_mini/A1             < $P.java            > build/$P.mini.java
java -cp 02_typechecker       P1  < build/$P.mini.java       # Program type checked successfully
java -cp 03_mini_to_miniIR    P2  < build/$P.mini.java  > build/$P.miniIR
java -cp 04_miniIR_to_microIR P3  < build/$P.miniIR     > build/$P.microIR
java -cp 05_micro_to_miniRA   P4  < build/$P.microIR    > build/$P.miniRA
java -cp 06_miniRA_to_mips    P5  < build/$P.miniRA     > build/$P.s
spim -file build/$P.s
```

Each Java stage has its own `syntaxtree` and `visitor` packages, so run each one with its own folder as the classpath (`-cp <folder>`), as above.

---

## Repository layout

```
.
├── 01_macro_to_mini/        A1.l, A1.y
├── 02_typechecker/          P1.java + visitors
├── 03_mini_to_miniIR/       P2.java + visitors
├── 04_miniIR_to_microIR/    P3.java + visitors
├── 05_micro_to_miniRA/      P4.java + visitors
├── 06_miniRA_to_mips/       P5.java + visitors
└── README.md
```

Every Java stage has the same shape:

```
06_miniRA_to_mips/
├── P5.java                  # entry point: parse stdin, run the visitor(s)
├── visitor/GJDepthFirst.java  # the hand-written translation
├── visitor/…                # JTB-generated base visitors
├── syntaxtree/              # JTB-generated AST node classes
├── miniRA.jj, jtb.out.jj    # grammar; *Parser*.java are generated from it
└── Makefile
```

---

## How each stage works

### 1 · MacroJava → MiniJava (Flex + Bison)

- The lexer tokenizes Java keywords, operators and the macro directives (`#defineExpr0/1/2`, `#defineExpr`, `#defineStmt0/1/2`, `#defineStmt`). Comments are dropped here.
- The Bison grammar builds the output text bottom up: every non-terminal's semantic value is the MiniJava string for that subtree.
- A macro definition is stored in a table with its parameter list and body, and produces no output.
- At a call site, the arguments are substituted for the parameters:
  - **Expression macros** expand with the body and each argument wrapped in parentheses, so operator precedence survives the expansion.
  - **Statement macros** expand into a `{ … }` block.
- Input that doesn't parse prints `//Failed to parse input code`.

### 2 · Type checker

Two passes over the JTB syntax tree:

1. **Symbol table.** Every class gets an entry with its superclass, its fields, and its methods (return type, parameter list, locals).
2. **Checking.** Each method body is walked and every expression's type is computed bottom up. Subtyping follows the `extends` chain, so assignments, arguments and `return` values accept subclasses.

Output is exactly one line:

| Output | When |
|---|---|
| `Symbol not found` | a class, variable or method isn't declared in scope |
| `Type error` | incompatible types, duplicate declarations, invalid overriding (covariant return types are allowed), cyclic inheritance, … |
| `Program type checked successfully` | no static-semantic errors |

### 3 · MiniJava → miniIR

- **Methods → procedures.** `class A { int m(int x) }` becomes procedure `A_m [2]`, with `TEMP 0` = `this` and `TEMP 1…k` = parameters. Locals become fresh temps.
- **Object layout.** An object is `[ vtable pointer | fields… ]` and a vtable is a table of method labels.
- **Inheritance.** A subclass's layout extends its parent's: inherited fields keep their offsets, and an overriding method reuses the parent's vtable slot. A method call is therefore always *load vtable → load slot → `CALL`*, whatever the runtime class.
- **Arrays.** `new int[n]` allocates `n + 1` words with the length in word 0.
- **Control flow.** `if` and `while` become `CJUMP` / `JUMP` with fresh labels.

### 4 · miniIR → microIR

- The input is scanned for its highest `TEMP` number first, so every temporary invented here is numbered above it and never collides.
- Every nested expression is evaluated into a fresh temp before its parent uses it. For example, `MOVE TEMP 3 HALLOCATE 4` becomes `MOVE TEMP 2 4` followed by `MOVE TEMP 3 HALLOCATE TEMP 2`.
- `BEGIN … RETURN e END` blocks are spliced inline and their result is left in a temp.
- A `CALL`'s target and each of its arguments are reduced to temps.

The result is straight-line three-address code: every instruction does one operation on temps or literals.

### 5 · microIR → miniRA (linear-scan register allocation)

1. **CFG.** Number the statements and map each label to its statement, then build successor edges: fall-through, `JUMP` and both sides of `CJUMP`.
2. **Liveness.** Iterate backwards to a fixed point with `in = use ∪ (out − def)`.
3. **Live intervals.** Each temp's interval runs from the first to the last statement where it is defined, used or live.
4. **Linear scan.** Walk the intervals in order of start point, freeing the registers of intervals that have ended. There are 18 allocatable registers (`t0`–`t9`, `s0`–`s7`); when none is free, the temp is spilled to a stack slot.
5. **Rewrite.**
   - Allocated temps become registers.
   - Spilled temps are loaded and stored through `v0`/`v1` with `ALOAD`/`ASTORE`.
   - Callee-saved `s0`–`s7` are saved on entry and restored on exit.
   - Caller-saved `t0`–`t9` are saved around every `CALL`.
   - The first four arguments go in `a0`–`a3` and the rest via `PASSARG`; results come back in `v0`.
   - Each procedure header is `[args] [stack slots] [max args of any call it makes]`.

### 6 · miniRA → MIPS

**Stack frame**, built from the three header numbers:

```
             higher addresses
  $fp ─────► ┌───────────────────────────┐  (= caller's $sp at the call)
             │ incoming stack args       │  0($fp), 4($fp), …  → SPILLEDARG 0 … inXs-1
             ├───────────────────────────┤  (live in the caller's frame)
   -4($fp)   │ saved $ra                 │
   -8($fp)   │ saved caller $fp          │
             ├───────────────────────────┤
             │ local slots               │  SPILLEDARG i (i ≥ inXs) at 4·(outXs + i − inXs)($sp)
             ├───────────────────────────┤
             │ outgoing stack args       │  PASSARG k at 4·(k − 1)($sp)
  $sp ─────► └───────────────────────────┘
             lower addresses

  inXs  = max(0, args − 4)      outXs = max(0, maxCallArgs − 4)
  frame = 4 · (outXs + (slots − inXs) + 2)
```

**Instruction mapping**

| miniRA | MIPS |
|---|---|
| `MOVE r 5` / `MOVE r L` / `MOVE r1 r2` | `li` / `la` / `move` |
| `MOVE r OP r1 x` | `LE`→`sle`, `NE`→`sne`, `PLUS`→`addu`, `MINUS`→`subu`, `TIMES`→`mul`, `DIV`→`div`, with `x` as a register or an immediate |
| `HLOAD r1 r2 k` / `HSTORE r1 k r2` | `lw r1, k(r2)` / `sw r2, k(r1)` |
| `CJUMP r L` / `JUMP L` | `beqz r, L` / `j L` |
| `ALOAD r SPILLEDARG i` / `ASTORE SPILLEDARG i r` | `lw` / `sw` on the slot above |
| `PASSARG k r` | `sw r, 4·(k−1)($sp)` |
| `CALL r` / `CALL L` | `jalr r` / `jal L` |
| `HALLOCATE x` | syscall 9 (sbrk) |
| `PRINT x` | syscall 1, then a newline |
| `ERROR` | print a message, syscall 10 |

**Details that matter for correctness**

- **Wraparound arithmetic.** `PLUS`/`MINUS` use `addu`/`subu`, so overflow wraps like Java `int` instead of trapping.
- **Literal operands as immediates.** Literals are passed as immediates rather than loaded into `$v0`. miniRA uses `v0`/`v1` as ordinary registers, so a scratch load could overwrite a live value.
- **Inline syscalls.** `PRINT` and `HALLOCATE` are emitted inline and save/restore `$a0`/`$v0` around the syscall, so no register other than the destination changes.
- **Defensive frame sizing.** Each body is pre-scanned for the largest `SPILLEDARG`/`PASSARG` index, so a header that under-reports can't make slots overlap.
- **Clean exit.** `MAIN` ends with syscall 10 (exit).

---

## Testing

Every stage is checked the same way: run the stage's output and compare what it prints against what its input prints.

```bash
java -jar interp-miniIR.jar  < A.miniIR      # stages 3 and 4
java -jar interp-microIR.jar < A.microIR     # stage 4
java -jar interp-miniRA.jar  < A.miniRA      # stages 5 and 6
spim -file A.s                               # stage 6
```

The interpreters come with the course materials.

---
