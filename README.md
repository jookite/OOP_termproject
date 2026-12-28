# Virtual Machine in C++

**A small virtual machine that runs its own bytecode.**

Write a program in a simple assembly language, encode it to binary, and watch the VM decode and run it one instruction at a time. We built it to see how a program really works below the source code.

## Quick look

`examples/count.txt`

```asm
MOV R0, 3
PRINT R0
SUB R0, 1
BNE 1
PRINT 0
```

```text
3
2
1
0
```

`BNE 1` jumps back to instruction 1 (counting from 0) until the result is zero.

## Run it

You need Python 3 and a C++ compiler, or open `OOP_termproject.sln` in Visual Studio.

```bash
g++ -std=c++17 src/*.cpp -o vm
python3 tools/encode.py examples/count.txt count.bin
./vm count.bin
```

## Instructions

| Group | Instructions |
| :-- | :-- |
| Data and arithmetic | `MOV` `ADD` `SUB` `MUL` |
| Compare | `CMP` |
| Stack | `PUSH` `POP` |
| Control flow | `JMP` `BE` `BNE` |
| Output | `PRINT` |

Each instruction is 32 bits: opcode (6), operand type (2), reserved (8), source (8) and destination (8). Registers hold 8-bit values, and the stack is 256 bytes.

## Design

The VM uses the **Command pattern**. Every instruction is its own class with an `execute()` method, so the run loop doesn't need to know what each one does.

```mermaid
flowchart LR
    A[Assembly] -->|encode.py| B[Bytecode]
    B --> C[VMContext<br/>fetch and decode]
    C --> D[Instruction<br/>execute]
    D -->|registers, stack, flags| C
```

- `VMContext` keeps the registers, stack and program, and runs the main loop
- `Instruction` holds the 11 instruction classes
- `tools/encode.py` turns assembly into bytecode

We checked all 11 instructions with 71 test cases, including overflow, stack underflow and invalid operands.

## Folders

| Folder | Contents |
| :-- | :-- |
| `src` | Virtual machine source code |
| `tools` | Assembler that turns text into bytecode |
| `examples` | Sample programs |
| `tests` | Bytecode files used for testing |

## About

Term project by a team of four for Object-Oriented Design at Chungnam National University, fall 2025.

My role: designed test cases and worked on error handling for invalid operands.
