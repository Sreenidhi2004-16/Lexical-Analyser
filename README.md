# ➗ Arbitrary Precision Calculator (APC)

## 1. Project Title
**Arbitrary Precision Calculator using Doubly Linked Lists in C**

## 2. Project Overview
C's built-in types overflow quickly (a `long long` holds about 19 digits). This calculator performs addition, subtraction, multiplication and division on integers of **any length** by storing each number as a doubly linked list, one decimal digit per node, and doing the arithmetic digit by digit like on paper. Numbers and the operator are given as command-line arguments.

## 3. Features
- Add, subtract, multiply and divide very large integers
- Supports negative numbers (sign handling)
- Integer division, with the quotient truncated toward zero
- Detects invalid numbers, invalid operators and division by zero
- Frees all allocated memory before exiting
- Modular design: one source file per operation

## 4. Technologies Used
- C programming language
- GCC compiler and `make`
- Linux / Unix terminal

## 5. Concepts Used
- Doubly linked lists
- Dynamic memory allocation (`malloc`, `free`)
- Command-line arguments (`argc`, `argv`)
- Structures and pointers
- Digit-by-digit arithmetic with carry and borrow
- Long division (repeated subtraction per digit)
- Absolute-value comparison and sign handling
- Multi-file programs and Makefile

## 6. Project Structure
```
APC/
├── main.c      # Argument parsing and operation dispatch
├── main.h      # BigInt / Dlist structures and shared prototypes
├── bigint.c    # Parse, print, append/prepend, compare, normalize helpers
├── add.c / add.h
├── sub.c / sub.h
├── mul.c / mul.h
├── div.c / div.h
└── makefile
```

## 7. Compilation Instructions
```bash
make
./output.exe <num1> <operator> <num2>
```
Quote `*` so the shell does not expand it:
```bash
./output.exe 123 "*" 456
```
To clean up: `make clean`

## 8. Sample Output
```
$ ./output.exe 123456789012345678901234567890 + 987654321098765432109876543210
1111111110111111111011111111100

$ ./output.exe 99999999999999999999 - 1
99999999999999999998

$ ./output.exe 12345678901234567890 "*" 98765432109876543210
1219326311370217952237463801111263526900

$ ./output.exe 100000000000000000000 / 7
14285714285714285714

$ ./output.exe -250 + 100
-150

$ ./output.exe 5 / 0
Error: Invalid operator or division by zero


