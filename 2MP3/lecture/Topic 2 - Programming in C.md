# Topic 2 - Programming in C

[Original PDF](original_slides/Topic%202%20-%20Programming%20in%20C/Topic%202%20-%20Programming%20in%20C.pdf)

Slide numbers match the original PDF. Code and formulas follow the lecture source.

## Slide 1 — Title page

SFWRENG 2MP3 - Programming for Mechatronics

**Topic 2 - Basic Constructs in C**\
NCC Moore\
McMaster University\
Fall 2020

(Loosely) Adapted from C: How to Program 8th ed., Deitel & Deitel

<details>
<summary>View original slide 1</summary>

[Open PDF at slide 1](original_slides/Topic%202%20-%20Programming%20in%20C/Topic%202%20-%20Programming%20in%20C.pdf#page=1)

![Original slide 1](assets/topic-02/001.jpg)

</details>

## Slide 2 — Contents

- Getting Started

- Simple Input/Output

- Fundamental Data Types

- More Memory Concepts

- Operator Roundup

- Selective Structures

- Iterative Structures

<details>
<summary>View original slide 2</summary>

[Open PDF at slide 2](original_slides/Topic%202%20-%20Programming%20in%20C/Topic%202%20-%20Programming%20in%20C.pdf#page=2)

![Original slide 2](assets/topic-02/002.jpg)

</details>

## Slide 3 — A Simple Program

```c
// A REALLY simple program in C
#include <stdio.h>

// the 'main' function begins program execution
int main(void) {
  printf("Hello World!\n");
} // end function main
```

<details>
<summary>View original slide 3</summary>

[Open PDF at slide 3](original_slides/Topic%202%20-%20Programming%20in%20C/Topic%202%20-%20Programming%20in%20C.pdf#page=3)

![Original slide 3](assets/topic-02/003.jpg)

</details>

## Slide 4 — Comment Your Code! (Or Else!)

- In Python, `#` designates a single-line comment.

  - In C, `//` is used.

- C also has Multi-line comments!

```c
/* This is a multi-line comment!
 *
 *
 * Yup, still going...
 *
 */
```

- **`/*`** begins a multi-line comment.

- **`*/`** ends the comment.

<details>
<summary>View original slide 4</summary>

[Open PDF at slide 4](original_slides/Topic%202%20-%20Programming%20in%20C/Topic%202%20-%20Programming%20in%20C.pdf#page=4)

![Original slide 4](assets/topic-02/004.jpg)

</details>

## Slide 5 — Comment Your Code! (Or Else!) (cont.)

Here are some guidelines for commenting code in C:

- At the top of the file, indicate:

  - The author

  - The date the program was created

  - The date the program was last modified

  - The purpose of the program

- Comment each function to indciate what its purpose is. This includes any assumptions about the inputs, properties of the outputs and invariants that will hold throughout execution.

- Comment the end of each function with something like “end of function x”. This will make it much easier to navigate your code.

<details>
<summary>View original slide 5</summary>

[Open PDF at slide 5](original_slides/Topic%202%20-%20Programming%20in%20C/Topic%202%20-%20Programming%20in%20C.pdf#page=5)

![Original slide 5](assets/topic-02/005.jpg)

</details>

## Slide 6 — Preprocessor Directives

- In Python, we access libraries using `import ...`

- In C, we use `#include<...>`

  - Lines beginning with \# are **preprocessor directives**

  - Preprocessor directives are processed before the program is parsed.

  - **\*.h** files are known as **header files**. Many of C’s most important libraries are stored in header files.

  - `stdio.h` contains the definition for `printf` (and much more besides!)

  - Adding the line `#include<stdio.h>` to the beginning of each C program should become reflexive!

<details>
<summary>View original slide 6</summary>

[Open PDF at slide 6](original_slides/Topic%202%20-%20Programming%20in%20C/Topic%202%20-%20Programming%20in%20C.pdf#page=6)

![Original slide 6](assets/topic-02/006.jpg)

</details>

## Slide 7 — Terminating Statements

In Python, whitespace is used to determine program structure. In C, special characters are used instead!

- In Python, each line contains one statement, unless they are separated by `;`

  ```python
  x = 3 ; y = 7
  ```

- In C, each statement must be terminated with `;`

  ```c
  x = 3; y = 7;
  ```

<details>
<summary>View original slide 7</summary>

[Open PDF at slide 7](original_slides/Topic%202%20-%20Programming%20in%20C/Topic%202%20-%20Programming%20in%20C.pdf#page=7)

![Original slide 7](assets/topic-02/007.jpg)

</details>

## Slide 8 — Being a Blockhead

- In Python, statement blocks are indicated using `:` and indentation.

  ```python
  def max2(x,y) :
    if (x > y) :
      return x
    else :
      return y
  ```

- In C, statement blocks are indicated using $`\{`$ and $`\}`$

  ```c
  int max2(int x, int y) {
    if (x > y) {
      return x;
    } else {
      return y;
    }
  }
  ```

<details>
<summary>View original slide 8</summary>

[Open PDF at slide 8](original_slides/Topic%202%20-%20Programming%20in%20C/Topic%202%20-%20Programming%20in%20C.pdf#page=8)

![Original slide 8](assets/topic-02/008.jpg)

</details>

## Slide 9 — Whitespace Doesn’t Matter!

This C program...

```c
#include<stdio.h>

int main (void) {
  int x = 17;
  bool y = False;
  if (y == False) {
    return x;
  } else {
    return -1;
  }
}
```

<details>
<summary>View original slide 9</summary>

[Open PDF at slide 9](original_slides/Topic%202%20-%20Programming%20in%20C/Topic%202%20-%20Programming%20in%20C.pdf#page=9)

![Original slide 9](assets/topic-02/009.jpg)

</details>

## Slide 10 — Whitespace Doesn’t Matter! (cont.)

Is *identical* to this C program...

```c
#include<stdio.h>
int main (void) { /* Midline comments! */ int x = 17; bool y
= False;

          if (y ==         False){return x;
} else { return -1;}}
```

At least as far as the compiler is concerned!

(Clearly, one of these is preferrable...)

<details>
<summary>View original slide 10</summary>

[Open PDF at slide 10](original_slides/Topic%202%20-%20Programming%20in%20C/Topic%202%20-%20Programming%20in%20C.pdf#page=10)

![Original slide 10](assets/topic-02/010.jpg)

</details>

## Slide 11 — The `main` Event

- In Python, execution begins at the first line of the script, and terminates on the last line.

- In C, execution begins at the first line of the `main` function(!), and terminates either when execution reaches a `return` statement inside of `main`, or when the program reaches the last line of `main`.

- A `main` function is required for compilation

- Trying to put regular statements in the global namespace will result in *Syntax Errors A’Plenty!*

We’ll talk about functions in C in excruciating depth in the next few weeks.

<details>
<summary>View original slide 11</summary>

[Open PDF at slide 11](original_slides/Topic%202%20-%20Programming%20in%20C/Topic%202%20-%20Programming%20in%20C.pdf#page=11)

![Original slide 11](assets/topic-02/011.jpg)

</details>

## Slide 12 — The `main` Event (cont.)

```c
...
int main (void) {
  ...
}
...
```

- The `int` keyword indicates that `main` returns an integer value.

  - A return value of 0 indicates the program exited normally (i.e., without runtime errors).

  - Any other return value typically indicates the program exited abnormally (i.e., errors happened!)

- Giving `void` as an argument indicates that this program is ignoring any passed arguments. The `void` keyword may be omitted.

<details>
<summary>View original slide 12</summary>

[Open PDF at slide 12](original_slides/Topic%202%20-%20Programming%20in%20C/Topic%202%20-%20Programming%20in%20C.pdf#page=12)

![Original slide 12](assets/topic-02/012.jpg)

</details>

## Slide 13 — `printf()` and `stdout`

Printing strings should be nothing new, but let’s go over it anyways.

- `printf()` is equivalent to Python’s `print()` function

  - The biggest difference is that `printf()` does *not* automatically append `\ n` to the end of a string.

```c
  printf("From one string ");
  printf("to the next,\nEveryone Lo");
  printf("ves Lisp!");
```

Will produce the output:

```text
From one string to the next,
Everyone Loves Lisp!
```

<details>
<summary>View original slide 13</summary>

[Open PDF at slide 13](original_slides/Topic%202%20-%20Programming%20in%20C/Topic%202%20-%20Programming%20in%20C.pdf#page=13)

![Original slide 13](assets/topic-02/013.jpg)

</details>

## Slide 14 — String Formatting!

String formatting should also be nothing new, but there are some important differences.

- In Python, strings are delimited by either double or single quotes (`"Hello World"` $`\equiv`$ `'Hello World'`)

- In C, single and double quotes have different meanings!

  - Double quotes are *string* delimiters.

  - Single quotes are *character* delimiters.

*Fig. 2.2 — Some common escape sequences.*

| Escape sequence | Description |
| --- | --- |
| `\n` | Newline. Position the cursor at the beginning of the next line. |
| `\t` | Horizontal tab. Move the cursor to the next tab stop. |
| `\a` | Alert. Produces a sound or visible alert without changing the current cursor position. |
| `\\` | Backslash. Insert a backslash character in a string. |
| `\"` | Double quote. Insert a double-quote character in a string. |

[View the source figure](assets/topic-02/figures/escape.png)

<details>
<summary>View original slide 14</summary>

[Open PDF at slide 14](original_slides/Topic%202%20-%20Programming%20in%20C/Topic%202%20-%20Programming%20in%20C.pdf#page=14)

![Original slide 14](assets/topic-02/014.jpg)

</details>

## Slide 15 — Reading from `stdin`

The following program uses the `scanf` standard library function to read keystrokes from the `stdin` buffer.

```c
// Program to add two numbers with user prompts
#include <stdio.h>

int main (void) {
  int i1;
  int i2;
  printf("Enter your first integer\n");
  scanf("%d", &i1);
  printf("Enter your second integer\n");
  scanf("%d", &i2);
  printf("The sum is %d\n", (i1 + i2));
} // end of main
```

<details>
<summary>View original slide 15</summary>

[Open PDF at slide 15](original_slides/Topic%202%20-%20Programming%20in%20C/Topic%202%20-%20Programming%20in%20C.pdf#page=15)

![Original slide 15](assets/topic-02/015.jpg)

</details>

## Slide 16 — Reading from `stdin` (cont.)

When executed, the following output is produced.

```text
Enter your first integer
5
Enter your second integer
9
The sum is 14
```

<details>
<summary>View original slide 16</summary>

[Open PDF at slide 16](original_slides/Topic%202%20-%20Programming%20in%20C/Topic%202%20-%20Programming%20in%20C.pdf#page=16)

![Original slide 16](assets/topic-02/016.jpg)

</details>

## Slide 17 — Declaring Variables

You may have noticed that the above program uses variables

- Variables in C work the same as in other C-based languages.

- In contrast to Python, C variables require explicit declaration.

- A variable must be declared with a data type (in this case `int`), like so:

  ```c
    int x, y;
    float z;
  ```

- Variables may also be declared with an initial value:

  ```c
    int x = 7, y = 8;
    float z = 3.14;
  ```

- This is known as **instantiation**.

<details>
<summary>View original slide 17</summary>

[Open PDF at slide 17](original_slides/Topic%202%20-%20Programming%20in%20C/Topic%202%20-%20Programming%20in%20C.pdf#page=17)

![Original slide 17](assets/topic-02/017.jpg)

</details>

## Slide 18 — Identifier Naming Conventions

- Identifiers are legal if they contain only letters, digits, and underscores, and do not start with a digit.

- Identifiers are case sensitive

- Here are some good practices:

  - Starting identifiers with underscores may cause conflicts with identifiers generated by the compiler or with the standard library.

  - You should always use meaningful variable and function names (unlike the preceeding slide).

  - By convention, variables and functions begin with a lower-case letter.

  - Multi-word variable names can be:

    - `separated_by_underscores`

    - `orWrittenInCamelCase`

<details>
<summary>View original slide 18</summary>

[Open PDF at slide 18](original_slides/Topic%202%20-%20Programming%20in%20C/Topic%202%20-%20Programming%20in%20C.pdf#page=18)

![Original slide 18](assets/topic-02/018.jpg)

</details>

## Slide 19 — `scanf` and `stdin`

The standard library function `scanf` reads characters from the standard input buffer `stdin`.

```c
scanf("%d", &i1);
```

- The first argument is a **format control string**, which indicates the data type that should be input by the user. (`%d` means `int`)

- The second argument is the variable we want `scanf` to put the data in, prepended with the **adress of operator** `&`.

- We will be covering `&` in depth when we talk about **pointers**...

<details>
<summary>View original slide 19</summary>

[Open PDF at slide 19](original_slides/Topic%202%20-%20Programming%20in%20C/Topic%202%20-%20Programming%20in%20C.pdf#page=19)

![Original slide 19](assets/topic-02/019.jpg)

</details>

## Slide 20 — Revisiting `printf`

```c
printf("The sum is %d", (i1 + i2));
```

- To print the value of a variable, you must:

  - use a **format specifying placeholder** in the first argument

  - supply the variable as the second argument

- Each data type has it’s own placeholder.

<details>
<summary>View original slide 20</summary>

[Open PDF at slide 20](original_slides/Topic%202%20-%20Programming%20in%20C/Topic%202%20-%20Programming%20in%20C.pdf#page=20)

![Original slide 20](assets/topic-02/020.jpg)

</details>

## Slide 21 — Fundamental Data Types

|       Declaration        | Size (bytes) | placeholder |     |
|:------------------------:|:------------:|:-----------:|:---:|
|       `short int`        |      2       |     %hd     |     |
|   `unsigned short int`   |      2       |     %hu     |     |
|      `unsigned int`      |      4       |     %u      |     |
|          `int`           |      4       |     %d      |     |
|        `long int`        |      8       |     %ld     |     |
|   `unsigned long int`    |      8       |     %lu     |     |
|     `long long int`      |      8       |    %lld     |     |
| `unsigned long long int` |      8       |    %llu     |     |
|      `signed char`       |      1       |     %c      |     |
|     `unsigned char`      |      1       |     %c      |     |
|         `float`          |      4       |     %f      |     |
|         `double`         |      8       |     %lf     |     |
|      `long double`       |      16      |     %Lf     |     |

<details>
<summary>View original slide 21</summary>

[Open PDF at slide 21](original_slides/Topic%202%20-%20Programming%20in%20C/Topic%202%20-%20Programming%20in%20C.pdf#page=21)

![Original slide 21](assets/topic-02/021.jpg)

</details>

## Slide 22 — Don’t give me that Bool!

You may have noticed that the foregoing slide didn’t have booleans on it!

- Boolean support was added to C in ISO/IEC 9899:1999, which came out in 1999.

- Unlike most other languages, booleans are not part of the C prelude! In order to use them, you have to include the standard boolean library.

- Add this line to your set of include statements:

  ```c
  #include<stdbool.h>
  ```

- Before this library, C programmers would use `int`’s to represent boolean values.

  - 0 $`\equiv`$ False

  - All other values $`\equiv`$ True (1 is typically used).

<details>
<summary>View original slide 22</summary>

[Open PDF at slide 22](original_slides/Topic%202%20-%20Programming%20in%20C/Topic%202%20-%20Programming%20in%20C.pdf#page=22)

![Original slide 22](assets/topic-02/022.jpg)

</details>

## Slide 23 — More Memory Concepts

- **Variables** are units of memory that have been assigned an identifier.

- The amount of memory allocated is dependent on the data type the variable is declared with.

- The specific arrangement of 1’s and 0’s at the memory location the variable indicates is the value of that variable.

- A variable may be read from without disturbing the underlying memory

- When a new value is assigned to a variable, the underlying memory is overwritten with the new value.

<details>
<summary>View original slide 23</summary>

[Open PDF at slide 23](original_slides/Topic%202%20-%20Programming%20in%20C/Topic%202%20-%20Programming%20in%20C.pdf#page=23)

![Original slide 23](assets/topic-02/023.jpg)

</details>

## Slide 24 — Even More Memory Concepts

- In Python, variables don’t need to be declared with a data type (**Dynamic Typing**)

  - The Python interpreter manages the memory representation of variables

  - The user is protected from these (and other) low-level details

- In C, the type declaration tells the memory system how much memory to reserve for the variable, so the information must be present!

- This is known as **Static Typing**.

- Variables in the same program will not necessarily be allocated adjacent memory cells!

<details>
<summary>View original slide 24</summary>

[Open PDF at slide 24](original_slides/Topic%202%20-%20Programming%20in%20C/Topic%202%20-%20Programming%20in%20C.pdf#page=24)

![Original slide 24](assets/topic-02/024.jpg)

</details>

## Slide 25 — Operator? Get me Chicago!

|       Description        | Syntax  |
|:------------------------:|:-------:|
|   Increment (postfix)    | `x ++`  |
|   Decrement (postfix)    | `x --`  |
|    Increment (prefix)    | `++ x`  |
|    Decrement (prefix)    | `-- x`  |
|         Negation         |  `-x`   |
|   Arithmetic Addition    | `x + y` |
|  Arithmetic Subtraction  | `x - y` |
| Aritmetic Multiplication | `x * y` |
|    Aritmetic Division    | `x / y` |
|    Aritmetic Modulus     | `x % y` |

<details>
<summary>View original slide 25</summary>

[Open PDF at slide 25](original_slides/Topic%202%20-%20Programming%20in%20C/Topic%202%20-%20Programming%20in%20C.pdf#page=25)

![Original slide 25](assets/topic-02/025.jpg)

</details>

## Slide 26 — Incremental Improvement

- The increment and decrement operators (`++` and `--` respectively) either add or subtract 1 from the operand.

- `++` and `--` use **implicit assignment**, so no assignment operator is required!

- Whether the operator is prefix or postfix effects the semantics

  - If the operator is prefix (`++x`), the increment/decrement is executed *before* the containing expression.

  - If the operator is postfix (`x--`), the increment/decrement is executed *after* the containing expression.

- Because of this implicit assignment, using `++` or `--` on an integer literal is a *syntax error*!

<details>
<summary>View original slide 26</summary>

[Open PDF at slide 26](original_slides/Topic%202%20-%20Programming%20in%20C/Topic%202%20-%20Programming%20in%20C.pdf#page=26)

![Original slide 26](assets/topic-02/026.jpg)

</details>

## Slide 27 — Incremental Example

```c
#include <stdio.h>
int main() {
   int var1 = 5, var2 = 5;

   // var1 is displayed
   // Then, var1 is increased to 6.
   printf("Variable 1 = %d\n", var1++);

   // var2 is increased to 6
   // Then, it is displayed.
   printf("Variable 2 = %d\n", ++var2);

   return 0;
}
```

```text
Variable 1 = 5
Variable 2 = 6
```

<details>
<summary>View original slide 27</summary>

[Open PDF at slide 27](original_slides/Topic%202%20-%20Programming%20in%20C/Topic%202%20-%20Programming%20in%20C.pdf#page=27)

![Original slide 27](assets/topic-02/027.jpg)

</details>

## Slide 28 — A Bitwise guy, eh?

| Bitwise One’s Complement |   `~x`   |     |
|:------------------------:|:--------:|:---:|
|        Left shift        | `x << y` |     |
|       Right shift        | `x >> y` |     |
|       Bitwise and        | `x & y`  |     |
|        Bitwise or        |  `x y`   |     |
|       Bitwise xor        | `x ^ y`  |     |

<details>
<summary>View original slide 28</summary>

[Open PDF at slide 28](original_slides/Topic%202%20-%20Programming%20in%20C/Topic%202%20-%20Programming%20in%20C.pdf#page=28)

![Original slide 28](assets/topic-02/028.jpg)

</details>

## Slide 29 — Recapitulating Bitwise Operations

|   `x`    |  1  |  1  |  1  |  1  |  0  |  0  |  0  |  0  |
|:--------:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
|   `y`    |  1  |  1  |  0  |  0  |  1  |  1  |  0  |  0  |
|   ` x`   |  0  |  0  |  0  |  0  |  1  |  1  |  1  |  1  |
| `x << 2` |  1  |  1  |  0  |  0  |  0  |  0  |  0  |  0  |
| `x >> 2` |  0  |  0  |  1  |  1  |  1  |  1  |  0  |  0  |
| `x & y`  |  1  |  1  |  0  |  0  |  0  |  0  |  0  |  0  |
|  `x y`   |  1  |  1  |  1  |  1  |  1  |  1  |  0  |  0  |
| `x ^ y`  |  0  |  0  |  1  |  1  |  1  |  1  |  0  |  0  |

<details>
<summary>View original slide 29</summary>

[Open PDF at slide 29](original_slides/Topic%202%20-%20Programming%20in%20C/Topic%202%20-%20Programming%20in%20C.pdf#page=29)

![Original slide 29](assets/topic-02/029.jpg)

</details>

## Slide 30 — It’s All Relational

|   Relational Operators   |  Syntax  |     |
|:------------------------:|:--------:|:---:|
|         Equality         | `x == y` |     |
|        Inequality        | `x != y` |     |
|       Greater than       | `x > y`  |     |
| Greater than or equal to | `x >= y` |     |
|        Less than         | `x < y`  |     |
|  Less than or equal to   | `x <= y` |     |
|    Logical Operators     |  Syntax  |     |
|           Not            |   `!x`   |     |
|           And            | `x && y` |     |
|            Or            |  `x y`   |     |

<details>
<summary>View original slide 30</summary>

[Open PDF at slide 30](original_slides/Topic%202%20-%20Programming%20in%20C/Topic%202%20-%20Programming%20in%20C.pdf#page=30)

![Original slide 30](assets/topic-02/030.jpg)

</details>

## Slide 31 — For Your Next Assignment...

|          Description           |  Syntax   | Equivalent to |
|:------------------------------:|:---------:|:-------------:|
|           Assignment           |  `x = y`  |       –       |
|    Assignment plus addition    | `x += y`  |  `x = x + y`  |
|  Assignment plus subtraction   | `x -= y`  |  `x = x - y`  |
| Assignment plus multiplication | `x *= y`  |  `x = x * y`  |
|    Assignment plus division    | `x /= y`  |  `x = x / y`  |
|    Assignment plus modulus     | `x %= y`  |  `x = x % y`  |
|   Assignment plus left shift   | `x <<= y` | `x = x << y`  |
|  Assignment plus right shift   | `x >>= y` | `x = x >> y`  |
|  Assignment plus bitwise and   | `x &= y`  |  `x = x & y`  |
|   Assignment plus bitwise or   |  `x = y`  |   `x = x y`   |
|  Assignment plus bitwise xor   | `x ^= y`  |  `x = x ^ y`  |

<details>
<summary>View original slide 31</summary>

[Open PDF at slide 31](original_slides/Topic%202%20-%20Programming%20in%20C/Topic%202%20-%20Programming%20in%20C.pdf#page=31)

![Original slide 31](assets/topic-02/031.jpg)

</details>

## Slide 32 — Under Lock and Keywords

*Fig. 2.15 — C’s keywords.*

| Standard | Keywords in the figure |
| --- | --- |
| Original keywords | `auto`, `break`, `case`, `char`, `const`, `continue`, `default`, `do`, `double`, `else`, `enum`, `extern`, `float`, `for`, `goto`, `if`, `int`, `long`, `register`, `return`, `short`, `signed`, `sizeof`, `static`, `struct`, `switch`, `typedef`, `union`, `unsigned`, `void`, `volatile`, `while` |
| Added in C99 | `_Bool`, `_Complex`, `_Imaginary`, `inline`, `restrict` |
| Added in C11 | `_Alignas`, `_Alignof`, `_Atomic`, `_Generic`, `_Noreturn`, `_Static_assert`, `_Thread_local` |

[View the source figure](assets/topic-02/figures/keywords.png)

<details>
<summary>View original slide 32</summary>

[Open PDF at slide 32](original_slides/Topic%202%20-%20Programming%20in%20C/Topic%202%20-%20Programming%20in%20C.pdf#page=32)

![Original slide 32](assets/topic-02/032.jpg)

</details>

## Slide 33 — `if`fy Subject Matter

If statements are a bit different in C vs Python.

```c
  if (<condition>) {
    <statments>
  } else {
    <statements>
  }
```

In particular, elif is replaced with:

```c
  if (<condition1>) {
    <statements>
  } else if (<condition2>) {
    <statements>
  } else {
    <statements>
  }
```

<details>
<summary>View original slide 33</summary>

[Open PDF at slide 33](original_slides/Topic%202%20-%20Programming%20in%20C/Topic%202%20-%20Programming%20in%20C.pdf#page=33)

![Original slide 33](assets/topic-02/033.jpg)

</details>

## Slide 34

![Slide 34 figure (ifstatement)](assets/topic-02/figures/ifstatement.jpg)

<details>
<summary>View original slide 34</summary>

[Open PDF at slide 34](original_slides/Topic%202%20-%20Programming%20in%20C/Topic%202%20-%20Programming%20in%20C.pdf#page=34)

![Original slide 34](assets/topic-02/034.jpg)

</details>

## Slide 35 — Let’s `switch`, just in `case`

Python dropped `switch` blocks in favour of `elif`.

```c
  switch (x) {
    case 1: // executes if x == 1
      break;
    case 2: // executes if x == 2
      // no break means control flows to next case
    case 3: // executes if x == 2 || x == 3
      break;
    default: // executes if x != 1, 2 or 3
  }
```

<details>
<summary>View original slide 35</summary>

[Open PDF at slide 35](original_slides/Topic%202%20-%20Programming%20in%20C/Topic%202%20-%20Programming%20in%20C.pdf#page=35)

![Original slide 35](assets/topic-02/035.jpg)

</details>

## Slide 36 — Let’s `switch`, just in `case` (cont.)

- In this example, `x` is the **controlling expression**.

- The value of the controlling expression is compared to each **case label**, which is a literal of the return type of the controlling expression.

- Execution jumps to the corresponding case, and exits the switch block when it hits a `break` statement.

- This means that execution may pass through *mulitple cases* before exiting the switch block.

- `default` functions like the terminating `else` in an if-else chain. If no case matches the value of the controlling expression, execution jumps to the default clause.

<details>
<summary>View original slide 36</summary>

[Open PDF at slide 36](original_slides/Topic%202%20-%20Programming%20in%20C/Topic%202%20-%20Programming%20in%20C.pdf#page=36)

![Original slide 36](assets/topic-02/036.jpg)

</details>

## Slide 37 — Let’s `switch`, just in `case` (cont.)

![Slide 37 figure (switchflowchart)](assets/topic-02/figures/switchflowchart.png)

<details>
<summary>View original slide 37</summary>

[Open PDF at slide 37](original_slides/Topic%202%20-%20Programming%20in%20C/Topic%202%20-%20Programming%20in%20C.pdf#page=37)

![Original slide 37](assets/topic-02/037.jpg)

</details>

## Slide 38 — Let’s `switch` to an example!

```c
#include<stdio.h>

int main (void) {
  char grade;
  printf("Enter your grade: \n");
  scanf("%c", &grade);
  switch (grade) {
    case 'A':
      printf("Amazing! A smart person! ");
    case 'B':
      printf("You have met expectations.\n");
      break;
    case 'C':
      printf("You need to study harder! ");
    case 'D':
      printf("At least you passed!\n");
      break;
```

<details>
<summary>View original slide 38</summary>

[Open PDF at slide 38](original_slides/Topic%202%20-%20Programming%20in%20C/Topic%202%20-%20Programming%20in%20C.pdf#page=38)

![Original slide 38](assets/topic-02/038.jpg)

</details>

## Slide 39 — Let’s `switch` to an example!

```c
    case 'F':
      printf("Well, they're always hiring in the army.\n")
      break;
    default :
      printf("That's not even a proper grade!\n");
      break;
  }
}
```

*Cue Demonstration*

<details>
<summary>View original slide 39</summary>

[Open PDF at slide 39](original_slides/Topic%202%20-%20Programming%20in%20C/Topic%202%20-%20Programming%20in%20C.pdf#page=39)

![Original slide 39](assets/topic-02/039.jpg)

</details>

## Slide 40 — A Historical Note on `goto` Statements

- At one point, there was no such thing as an if-statement.

- Program execution was controlled using `goto` statements.

- A `goto` statement changes the value of the program pointer to some other spot in the code.

- In BASIC, this was done using line numbers (lines had to be numbered manually).

- This generally made code just about impossible to read, and originates the pejorative “Spaghetti Code”.

- If-statements and while loops are syntactic sugar for specific `goto` structures. Technically, modern control flow is less flexible, but much easier to use and reuse.

- C has `goto` statements, but their use is discouraged in the strongest possible terms.

<details>
<summary>View original slide 40</summary>

[Open PDF at slide 40](original_slides/Topic%202%20-%20Programming%20in%20C/Topic%202%20-%20Programming%20in%20C.pdf#page=40)

![Original slide 40](assets/topic-02/040.jpg)

</details>

## Slide 41 — Forbidden Knowledge

To use `goto` statements (which you should never ever do), do the following.

- Create **labels** within your program.

  - A label is any valid identifier followed by `:`

- Create **goto** statements referencing the labels.

<details>
<summary>View original slide 41</summary>

[Open PDF at slide 41](original_slides/Topic%202%20-%20Programming%20in%20C/Topic%202%20-%20Programming%20in%20C.pdf#page=41)

![Original slide 41](assets/topic-02/041.jpg)

</details>

## Slide 42 — Speak not its name lest ye go mad!

```c
#include <stdio.h>

// This program implements a do-while loop
// using goto.
int main() {
     int n = 1;
label:
    printf("%d ",n);
    n++;
    if (n <= 10) {
        goto label;
    }
    return 0;
}
```

<details>
<summary>View original slide 42</summary>

[Open PDF at slide 42](original_slides/Topic%202%20-%20Programming%20in%20C/Topic%202%20-%20Programming%20in%20C.pdf#page=42)

![Original slide 42](assets/topic-02/042.jpg)

</details>

## Slide 43 — Going Loopy

In C, there are three types of loops:

- `while`

- `do while`

- `for`

There are also two control statements for use in loops:

- `break;`

- `continue;`

<details>
<summary>View original slide 43</summary>

[Open PDF at slide 43](original_slides/Topic%202%20-%20Programming%20in%20C/Topic%202%20-%20Programming%20in%20C.pdf#page=43)

![Original slide 43](assets/topic-02/043.jpg)

</details>

## Slide 44 — `do while` I think of Another Pun

- `while` loops in C work the same way as in Python

- `do while` loops are a slight variation:

  ```c
    // <Initializing Statement>
    do {
      // <Body Statements>
      // <Update Statement>
    } while (/*<Condition>*/);
  ```

- `while` loops test their conditions *before* each loop iteration.

- `do while` loops test their conditions *after* each loop iteration.

- This means that a `do while` loop must execute *at least one* loop iteration.

- Aside from that, there is no semantic difference between `while` and `do while` loops.

<details>
<summary>View original slide 44</summary>

[Open PDF at slide 44](original_slides/Topic%202%20-%20Programming%20in%20C/Topic%202%20-%20Programming%20in%20C.pdf#page=44)

![Original slide 44](assets/topic-02/044.jpg)

</details>

## Slide 45 — `for`midable Coding

- In Python, a for loop is used to iterate over the elements of a data structure (lists, dictionaries, etc.)

- In C, for loops are just syntactic sugar for the most common loop structure.

  ```c
    for (<Initializer>; <Condition>; <Update>) {
      // Body Statements
    }
  ```

- For example:

  ```c
    printf("T minus ");
    for (int i = 10; i >= 0; i--) {
      printf("%d...\n",i);
    }
    printf("Blastoff!\n");
  ```

<details>
<summary>View original slide 45</summary>

[Open PDF at slide 45](original_slides/Topic%202%20-%20Programming%20in%20C/Topic%202%20-%20Programming%20in%20C.pdf#page=45)

![Original slide 45](assets/topic-02/045.jpg)

</details>

## Slide 46 — `continue`... and `break` for lunch!

Two statements may be used to control loop execution outside of the loop’s main conditional.

- `break` - exits the loop

  - When the program pointer hits a `break` statement, the top-level loop the program is iterating is immediately terminated, as if it’s conditional test had returned false.

  - `break` can be very useful for programs with complex logic

  - The truth literal can even be used as the loop conditional if the program breaks correctly.

  - `break` is also used in `switch case` blocks.

- `continue` - starts next iteration

  - Jumps immediately to the next iteration of a loop.

  - The applications are not as numerous, most people use if-branching to not execute the rest of the code inside a loop, but `continue` can reduce the indentation level of your code.

<details>
<summary>View original slide 46</summary>

[Open PDF at slide 46](original_slides/Topic%202%20-%20Programming%20in%20C/Topic%202%20-%20Programming%20in%20C.pdf#page=46)

![Original slide 46](assets/topic-02/046.jpg)

</details>

## Slide 47 — The last slide comic...

![Slide 47 figure (goto)](assets/topic-02/figures/goto.png)

<details>
<summary>View original slide 47</summary>

[Open PDF at slide 47](original_slides/Topic%202%20-%20Programming%20in%20C/Topic%202%20-%20Programming%20in%20C.pdf#page=47)

![Original slide 47](assets/topic-02/047.jpg)

</details>
