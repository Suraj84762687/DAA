# Design and Analysis of Algorithms (DAA) — C Programs

A collection of standalone C programs for practicing common algorithmic problems. These examples demonstrate array traversal, nested loops, iteration, recursion, and basic time and space complexity analysis.

## Algorithms included

### 1. Element Uniqueness

Checks whether an integer array contains duplicate values by comparing each element with the elements that follow it.

- Returns `0` if a duplicate is found.
- Returns `1` if all elements are distinct.
- **Time complexity:** O(n²)
- **Auxiliary space:** O(1), excluding the input array.
- **Input:** Array size followed by the integer elements.

### 2. Factorial

Calculates `n!` by multiplying the integers from 1 through `n`. Negative input is reported as invalid. The factorial of zero is `1`.

- **Time complexity:** O(n)
- **Auxiliary space:** O(1)
- **Input:** A non-negative integer.

### 3. Find the Maximum in an Array

Scans the example array `{1, 3, 7, 0, 5, 9, 2}` and returns its largest value, which is `9`.

- **Time complexity:** O(n)
- **Auxiliary space:** O(1)
- **Input:** The example array is defined in the program.

### 4. Tower of Hanoi

Prints the steps for moving `n` disks from rod A to rod C using rod B, following the recursive Tower of Hanoi algorithm.

- **Number of moves:** `2ⁿ − 1`
- **Time complexity:** O(2ⁿ)
- **Recursion stack space:** O(n)
- **Input:** A positive number of disks.

## Build and run

Each program has its own `main()` function, so compile and run one C source file at a time. With GCC installed:

```bash
gcc -std=c11 -Wall -Wextra -O2 source_file.c -o program
./program
```

Replace `source_file.c` with the name of the C file you want to run. The Element Uniqueness, Factorial, and Tower of Hanoi programs ask for input. The maximum-value program uses its built-in example array.

## Notes and limitations

- Enter a positive array size for Element Uniqueness and a positive disk count for Tower of Hanoi.
- The maximum-finding function assumes the array is not empty.
- Factorial uses the C `int` type, which can overflow for large inputs. On a typical system with a 32-bit `int`, `13!` is too large to represent.
- The programs expect valid integer input and do not include comprehensive input-error handling.
