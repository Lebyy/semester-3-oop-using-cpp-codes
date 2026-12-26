# Semester 3 OOP in C++

![Semester 3 OOP in C++ banner](assets/banner.svg)

![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Programs](https://img.shields.io/badge/programs-14-6D28D9?style=for-the-badge)
![Lines](https://img.shields.io/badge/lines-499-0EA5E9?style=for-the-badge)
![License](https://img.shields.io/badge/license-MIT-22C55E?style=for-the-badge)

Fourteen standalone C++ console programs from a Semester 3 Object-Oriented
Programming course: **499 lines** covering classes, static members, friend
functions, arrays, loops, and interactive input.

## Repository map

| Path | Programs | What they demonstrate |
|---|---:|---|
| `Experiment 6/` | 2 | A `Book` class that compares two objects by price, and a `staff` class that calculates DA, HRA, and gross salary. |
| `Experiment 9/` | 1 | A `Number` class with arithmetic methods for addition, subtraction, multiplication, and division. |
| `Misc/` | 11 | Classes with data members, static data and static functions, a friend-function swap, smallest/second-smallest search, 2×2 matrix transpose, leap year, palindrome, and a number pattern. |

## How it runs

![Compile and run flow](assets/flow.svg)

Each source file is a complete program. There is no shared build system,
package manifest, or test suite. Compile one file at a time with `g++`:

```sh
g++ "Misc/leap_year.cpp" -o leap_year
./leap_year
```

The programs read from the console, so run them interactively one at a time.
All of them are small coursework examples rather than production utilities;
they do not validate input or handle cases such as division by zero.

## Scope and notes

- **14 source files, 499 lines** in total.
- Uses standard C++ headers and `using namespace std` throughout.
- File and class names are kept as written for the original coursework.
- `Misc/Tranpose_of_2x2_Matrix.cpp` contains the matrix-transpose exercise
  (the filename spelling is preserved).

## License

MIT — see [LICENSE](LICENSE).
