# CPlusKit

CPlusKit is a small C++ utility library made for common string and math operations.
It is designed to be simple, beginner-friendly, and easy to use in small projects.

## What is included?

- String helpers for checking, transforming, and trimming text
- Math helpers for prime checks, digit operations, and comparisons
- Easy-to-read function names inspired by practical coding use cases

## Main namespaces

- `cpk::string` for string and character-array utilities
- `cpk::math` for numeric and mathematical helpers

## Example

```cpp# CPlusKit

<p align="center">
  <img src="assets/cpluskit.png" alt="CPlusKit — C++ Utility Library by Varun Mangwani" width="100%" />
</p>

<p align="center">
  <strong>Simplifying C++ Development, One Utility at a Time.</strong>
  <br />
  A lightweight, beginner-friendly C++ utility library for string manipulation and mathematical operations.
</p>

<p align="center">
  <a href="https://github.com/Varun-Mangwani/CPlusKit">GitHub Repository</a>
  ·
  <a href="LICENSE">MIT License</a>
</p>

---

## Overview

**CPlusKit** is a reusable C++ utility library that brings together commonly used string and mathematical operations under a simple, namespace-based interface.

The project is designed to make everyday programming tasks easier to write and understand. It provides helpers for working with C-style character arrays, inspecting and transforming text, performing arithmetic, analyzing digits, checking number properties, exploring factors and prime numbers, and generating mathematical sequences.

CPlusKit is organized into two primary modules:

| Module | Namespace | Description | Functions |
|---|---|---|---:|
| String Utilities | `cpk::string` | Character-array inspection, validation, transformation, searching, and cleanup | 44 |
| Mathematical Utilities | `cpk::math` | Arithmetic, comparisons, number properties, digit analysis, factors, primes, and sequences | 95 |

The library is intended for learning, small projects, and situations where a compact collection of reusable utilities is useful.

## Highlights

- **Two focused modules:** string and mathematical utilities are separated into dedicated namespaces.
- **Simple function interface:** descriptive function names make common operations easy to identify.
- **C-style string helpers:** utilities for validating, searching, editing, and cleaning null-terminated character arrays.
- **Number analysis:** helpers for digit processing, prime factors, and special-number checks.
- **Sequence calculations:** functions for Fibonacci, arithmetic, geometric, triangular, square, and cube sequences or sums.
- **Easy integration:** include the umbrella header and compile your program with C++17 support.
- **Examples and tests:** the repository includes demonstration programs and an assertion-based test file.

## Modules and Features

### 1. String Utilities — `cpk::string`

The string module contains **44 functions** for working with null-terminated C-style character arrays (`char[]`). Its functions cover inspection, validation, case conversion, searching, editing, and text cleanup.

#### String length and inspection

- `strl()` — returns the length of a C-style string.
- `Is_Empty()` — checks whether the string is empty.
- `wordCount()` — counts words in a string.
- `FindChar()` — finds the first occurrence of a character.
- `Contains()` — checks whether a string contains a substring.

#### Character and text validation

- `Is_Alpha()` — checks whether all characters are alphabetic.
- `Is_Digit()` and `isDigit()` — check whether characters are numeric digits.
- `Is_Alnum()` — checks for alphanumeric content.
- `Is_Space()` and `isSpace()` — inspect space characters.
- `Is_Lower()` and `Is_Upper()` — inspect letter case.
- `isVowel()` and `isConsonant()` — detect vowels and consonants.
- `isSpecialchar()` — detects special characters.
- `isLetter()` and `isNumeric()` — detect letters and numeric characters.
- `isBinary()` and `isHexadecimal()` — validate binary and hexadecimal characters.

#### Case conversion and formatting

- `To_Upper()` and `To_Lower()` — convert text to uppercase or lowercase.
- `To_Title()` — converts text to title case.
- `upperFirst()` and `lowerFirst()` — change the case of the first character.
- `upperWords()` and `lowerWords()` — change the first character of each word.
- `toggleCase()`, `isUpper()`, `isLower()`, and `isMixedCase()` — provide additional case transformations.

#### Searching and editing

- `append()` — appends one character array to another.
- `prepend()` — prepends text to a character array.
- `replace()` — replaces occurrences of a character.
- `Ltrim()`, `Rtrim()`, and `Trim()` — remove leading, trailing, or surrounding spaces.

#### Cleaning and normalization

- `removeSpaces()` — removes spaces.
- `removeExtraSpaces()` — collapses consecutive spaces.
- `removeDigits()` — removes numeric digits.
- `removeLetters()` — removes alphabetic characters.
- `removeSpecialChars()` — removes special characters.
- `cleanString()` — removes special characters and reduces repeated spaces.
- `normalizeString()` — cleans the string and converts letters to lowercase.

> **Important:** The string functions are built around mutable C-style character arrays. Functions that modify text change the supplied buffer. Make sure the destination array has enough capacity before using operations such as `append()` or `prepend()`. This module is not a replacement for the standard `std::string` type.

### 2. Mathematical Utilities — `cpk::math`

The math module contains **95 numbered functions** for common arithmetic tasks and number analysis.

#### Basic arithmetic and calculations

Examples include:

- `abs()`, `min()`, `max()`, and `clamp()` — basic value operations.
- `factorial()`, `square()`, `cube()`, and `power()` — common mathematical calculations.
- `squareRoot()` and `cubeRoot()` — integer root helpers.
- `remainder()` and `quotient()` — integer division operations.
- `percentage()` and `average()` — basic calculations.
- `sumRange()` and `productRange()` — calculate a sum or product over a range.
- `swapValues()` — swaps two values.

#### Number comparisons and classification

- Sign checks: `sign()`, `Is_Positive()`, `Is_Negative()`, and `Is_Zero()`.
- Comparisons: `Is_equal()`, `Is_Greater()`, `Is_Less()`, and `Is_Between()`.
- Divisibility helpers: `Is_Multiple()`, `Is_Factor()`, and `Is_divisible()`.
- Parity checks: `IsEven()`, `IsOdd()`, and `Is_Positive_Even()`.

#### Special number properties

The library includes checks for several mathematical number types, including:

- Prime and composite numbers: `IsPrime()` and `Is_Composite()`.
- Perfect numbers: `IsPerfect()`.
- Armstrong numbers: `Is_Armstrong()`.
- Palindrome numbers: `Is_Palindrome()`.
- Strong numbers: `Is_Strong()`.
- Harshad numbers: `Is_Harshad()`.
- Automorphic numbers: `Is_Automorphic()`.
- Neon numbers: `Is_Neon()`.
- Spy numbers: `Is_SpyNumber()`.
- Happy numbers: `IsHappyNumber()`.
- Twin-prime and co-prime checks: `isTwinPrime()` and `isCoPrime()`.

#### Digit extraction and analysis

- `digits()` — returns a vector containing the digits of a number.
- `countDigits()` — counts the digits in a number.
- `sumdigits()` and `productdigits()` — calculate the sum and product of digits.
- `ReverseDigits()` — reverses a number's digits.
- `firstDigit()`, `lastDigit()`, and `middleDigit()` — access digit positions.
- `largestDigit()` and `smallestDigit()` — find the largest and smallest digit.
- `evenDigitCount()`, `oddDigitCount()`, and `zeroDigitCount()` — count digit types.
- `digitFrequency()` — counts a selected digit.
- `removeDigit()` — removes a selected digit from a number.

#### Factors, HCF, LCM, and prime operations

- `HCF()` and `lcm()` — calculate the highest common factor and least common multiple.
- `gcdMultiple()` and `lcmMultiple()` — additional GCD/LCM helpers.
- `countFactors()`, `sumFactors()`, `largestFactor()`, and `smallestFactor()` — analyze factors.
- `nextPrime()`, `previousPrime()`, `NthPrime()`, and `primeCount()` — work with prime numbers.
- `primeFactorsCount()`, `primeFactors()`, and `sumPrimeFactors()` — analyze prime factorization.
- `largestPrimeFactor()` and `smallestPrimeFactor()` — find prime factor boundaries.

#### Sequences and powers

- Fibonacci: `Fibonacci()` and `FibonacciSum()`.
- Triangular numbers: `TriangularNumber()` and `IsTriangular()`.
- Arithmetic sequences: `ArithmeticTerm()` and `ArithmeticSum()`.
- Geometric sequences: `GeometricTerm()` and `GeometricSum()`.
- Powers: `PowerOfTwo()`, `IsPowerOfTwo()`, `IsPowerOfThree()`, and `NextPowerOfTwo()`.
- Series: `SquareSum()`, `CubeSum()`, and `NaturalSum()`.

> **Note:** The math module primarily uses `int` values. Very large calculations can exceed the range of `int`, and division-based functions require a non-zero divisor. Check input ranges and function preconditions in the source before using them with untrusted or production data.

## Project Structure

```text
CPlusKit/
├── assets/
│   └── cpluskit.png           # Project poster/banner
│
├── CPlusKit/
│   ├── cpluskit.hpp            # Umbrella header
│   ├── Maths.hpp               # Mathematical utilities
│   ├── string.hpp              # String utilities
│   └── Example/
│       ├── Maths.cpp           # Math usage examples
│       ├── str.cpp             # String usage examples
│       └── Test.cpp             # Assertion-based tests
│
├── LICENSE                     # MIT License
├── Makefile                    # Build and run targets
└── README.md
```

## Requirements

- A C++ compiler with **C++17** support (the Makefile uses `g++`).
- `make` to use the provided Makefile targets.
- Git to clone the repository.

The library uses standard C++ headers such as `<iostream>`, `<vector>`, and `<algorithm>`. No third-party package installation is required by the current source files.

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Varun-Mangwani/CPlusKit.git
cd CPlusKit
```

### 2. Include the umbrella header

Create a `main.cpp` file in the repository root:

```cpp
#include <iostream>
#include "CPlusKit/cpluskit.hpp"

int main()
{
    char message[50] = "hello world";

    std::cout << cpk::string::To_Upper(message) << '\n';
    std::cout << "Is 13 prime? " << cpk::math::IsPrime(13) << '\n';

    return 0;
}
```

### 3. Compile your program

Run this command from the repository root:

```bash
g++ -std=c++17 -Wall -Wextra -I. main.cpp -o app
```

### 4. Run it

```bash
./app
```

Expected output:

```text
HELLO WORLD
Is 13 prime? 1
```

## Build and Run the Included Examples

The repository includes a Makefile with targets for building and running the examples.

| Command | Action |
|---|---|
| `make` | Builds the string demo, math demo, and test executable |
| `make str` | Builds the string example |
| `make maths` | Builds the math example |
| `make test` | Builds the test executable |
| `make run-str` | Builds and runs the string example |
| `make run-maths` | Builds and runs the math example |
| `make run-test` | Builds and runs the assertion-based tests |
| `make clean` | Removes the generated example executables |

Run the test target with:

```bash
make run-test
```

A successful run exits without an assertion failure. The current test program covers representative string and mathematical operations; it is not a claim that every one of the library's functions has exhaustive test coverage.

## Usage Notes

- Include `CPlusKit/cpluskit.hpp` to access both modules.
- Use `cpk::string::` for string functions and `cpk::math::` for mathematical functions.
- Most string operations expect null-terminated `char[]` buffers. Ensure buffers are writable and large enough for the result.
- Some mathematical routines return `int`; large values may overflow.
- Review the corresponding header implementation for input constraints, edge cases, and return-value conventions before using a function in a critical application.

## Roadmap Ideas

Potential directions for future development include:

- Add safer overloads for `std::string` and `std::string_view`.
- Improve bounds and input validation for mutable character-array operations.
- Expand tests to cover edge cases and every public function.
- Add support for wider numeric types and overflow-aware calculations.
- Improve API consistency and provide generated function reference documentation.
- Add packaging or installation instructions for easier reuse in external projects.

These are possible improvements, not features currently promised by the library.

## Contributing

Contributions, bug reports, and suggestions are welcome.

1. Fork the repository.
2. Create a branch for your change.
3. Make the change and add or update tests where appropriate.
4. Build and run the examples or tests.
5. Open a pull request with a clear description of the change.

## License

CPlusKit is distributed under the **MIT License**. See the [`LICENSE`](LICENSE) file for the complete license text.

## Developer

**Varun Mangwani**  
GitHub: [@Varun-Mangwani](https://github.com/Varun-Mangwani)

---

<p align="center">
  <strong>CPlusKit</strong><br />
  Build · Learn · Innovate
</p>

#include <iostream>
#include "CPlusKit/cpluskit.hpp"

int main() {
    char name[50] = "hello world";

    std::cout << cpk::string::To_Upper(name) << std::endl;
    std::cout << cpk::math::IsPrime(13) << std::endl;

    return 0;
}
```

## String utilities

The string module includes functions such as:

- `strl()` to get the length of a C-style string
- `Is_Empty()` to check whether a string is empty
- `Is_Alpha()` to check if the string contains only letters
- `Is_Digit()` to check if the string contains only digits
- `Is_Alnum()` to check if the string contains letters and numbers only
- `Is_Space()` to detect spaces in the string
- `To_Upper()` and `To_Lower()` to change letter case
- `To_Title()` to convert text to title case
- `Ltrim()`, `Rtrim()`, and `Trim()` to remove spaces around text

## Math utilities

The math module includes functions such as:

- `abs()` for absolute value
- `min()` and `max()` to compare numbers
- `clamp()` to keep a value within a range
- `IsEven()` and `IsOdd()` for parity checks
- `factorial()` to calculate factorials
- `IsPrime()` to check if a number is prime
- `digits()` to split a number into digits
- `sumdigits()` to add all digits together
- `productdigits()` to multiply all digits together
- `ReverseDigits()` to reverse a number's digits

## Notes

This library works with C-style strings like `char text[]`, which is useful for simple and educational projects. For larger applications, standard C++ containers like `std::string` are often preferred.

## Build example

```bash
g++ -std=c++17 your_program.cpp -ICPlusKit -o your_program
```
