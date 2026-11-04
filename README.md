# Pascal Compiler (Python, PLY)

Group project for the **Language Processing** course (BSc in Software Engineering, University of Minho).

A compiler for a subset of Pascal written in Python with [PLY](https://www.dabeaz.com/ply/) (Lex/Yacc). It reads a
`.pas` file, builds an abstract syntax tree and generates assembly for a stack-based virtual machine.

## Pipeline

1. **Lexer** (`pascal_lex.py`): tokens for keywords, identifiers, literals and operators
2. **Parser** (`pascal_sin.py`): grammar rules that build the AST
3. **Code generator** (`codegen.py`): walks the AST and emits stack-machine instructions

## Run

```bash
pip install ply
cd PL_24_25_Grupo_32-main
python3 main.py        # asks for the .pas file and writes the .asm next to it
```

## Examples

The folder includes test programs with their generated assembly: `helloworld`, `adiciona`, `fatorial`, `maior3`,
`while`, `testeCase` and others (binary/decimal conversion, prime check).

`Relatório_PL_32.pdf` is the project report (Portuguese).
