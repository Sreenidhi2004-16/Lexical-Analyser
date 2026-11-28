# 🔤 Lexical Analyzer

## 1. Project Title
**Lexical Analyzer for C Source Code**

## 2. Project Overview
A lexical analyzer is the first phase of a compiler. This program reads a C source file character by character, splits it into tokens, and prints each token along with its type.

## 3. Features
- Recognizes and classifies:
  - Keywords (C89 to C11 keyword list)
  - Identifiers
  - Integer constants (including hexadecimal such as `0x1A`)
  - Floating-point constants (such as `3.14f`)
  - String literals and character constants
  - Operators (single and multi-character, such as `++`, `>=`, `&&`, `!=`)
  - Special symbols (`( ) { } [ ] ; , .`)
  - Preprocessor directives (`#include`, `#define`)
  - Single-line (`//`) and multi-line (`/* */`) comments
  - Unknown tokens
- Prints a clean, aligned token table
- Checks the command-line arguments and reports file open errors

## 4. Technologies Used
- C programming language
- GCC compiler
- Linux / Unix terminal

## 5. Concepts Used
- File handling (`fopen`, `fgetc`, `ungetc`)
- Character classification (`isalpha`, `isdigit`, `isalnum`, `isspace`)
- String comparison and lookup in a keyword table
- Finite-state style scanning logic
- Lookahead to detect multi-character operators and comments
- Formatted output (`printf` with width specifiers)

## 6. Project Structure
```
Lexical Analyzer/
├── main.c        # Reads the file name, opens it, prints the heading
├── lexer.c       # Tokenizing and classification logic
├── lexer.h       # Prototypes and constants
└── sample.txt    # Sample C code to test the analyzer
```

## 7. Compilation Instructions
```bash
gcc main.c lexer.c -o lexer
./lexer sample.txt
```

## 8. Sample Output
Input (`sample.txt`):
```c
#include <stdio.h>
int main(void)
{
    int a = 10;
    float b = 3.14f;
    int hex = 0x1A;
    // This is a single-line comment
    a++;
    if (a >= 15 && a != 20)
        printf("Hello World\n");
}
```
Output (excerpt):
```
TOKEN                          : TOKEN TYPE
--------------------------------------------------
#include <stdio.h>             : PREPROCESSOR DIRECTIVE
int                            : KEYWORD
main                           : IDENTIFIER
(                              : SPECIAL SYMBOL
void                           : KEYWORD
)                              : SPECIAL SYMBOL
{                              : SPECIAL SYMBOL
int                            : KEYWORD
a                              : IDENTIFIER
=                              : OPERATOR
10                             : INTEGER CONSTANT
;                              : SPECIAL SYMBOL
b                              : IDENTIFIER
3.14f                          : FLOAT CONSTANT
0x1A                           : INTEGER CONSTANT
// This is a single-line comment : SINGLE-LINE COMMENT
++                             : OPERATOR
>=                             : OPERATOR
&&                             : OPERATOR
!=                             : OPERATOR
"Hello World\n"                : STRING LITERAL
