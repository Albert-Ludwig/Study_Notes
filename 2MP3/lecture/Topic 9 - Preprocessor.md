# Topic 9 - Preprocessor

[Original PDF](original_slides/Topic%209%20-%20Preprocessor/Topic%209%20-%20Preprocessor.pdf) · [Source examples](../example/Topic%209%20-%20Preprocessor/)

Slide numbers match the original PDF. Code and formulas follow the lecture source.

## Slide 1 — Title page

SFWRENG 2MP3 - Programming for Mechatronics

**Topic 9 - The C Preprocessor and Miscellaneous Appendices**\
NCC Moore\
McMaster University\
Fall 2020

Adapted from Chapters 13 and 14 of C: How to Program 8th ed., Deitel & Deitel

<details>
<summary>View original slide 1</summary>

[Open PDF at slide 1](original_slides/Topic%209%20-%20Preprocessor/Topic%209%20-%20Preprocessor.pdf#page=1)

![Original slide 1](assets/topic-09/001.jpg)

</details>

## Slide 2 — Contents

- Preprocessor Directives

- Using Command Line Arguments

- Signal Handling

<details>
<summary>View original slide 2</summary>

[Open PDF at slide 2](original_slides/Topic%209%20-%20Preprocessor/Topic%209%20-%20Preprocessor.pdf#page=2)

![Original slide 2](assets/topic-09/002.jpg)

</details>

## Slide 3 — So what’s left?

Not much! We need to go over some of the advanced preprocessor commands:

- `#define`

- `#undef`

- `#if` and `#endif`

- `#error` and `#pragma`

- `#line`

The C preprocessor is responsible for handling all of the operations that need to occur before a source file can be tokenized, an abstract syntax tree produced, and an executable generated.

- Comments must be removed

- Preprocessor directives must be processed.

  - A preprocessor directive is some manipulation of the text of the source file.

<details>
<summary>View original slide 3</summary>

[Open PDF at slide 3](original_slides/Topic%209%20-%20Preprocessor/Topic%209%20-%20Preprocessor.pdf#page=3)

![Original slide 3](assets/topic-09/003.jpg)

</details>

## Slide 4 — Macro, Macro Man! (Reprisal)

At the beginning of the course we explained how macros can set symbolic constants, but we can do more with them than just specifying the size of an array!

```c
#define <identifier> <replacement text>
```

- Remember that a macro is a *character substitution operation*

- This means that a macro can be used to insert *anything* into a C source file. Including:

  - Semicolons and curly braces, complete or partial expressions, assignments, argument lists and function calls

- Macros have no grammatical limitations, though the substitutions they make must result in grammatically correct C code.

- It is recommended to keep these substitutions to one line.

- Macros are named in all-caps by convention.

<details>
<summary>View original slide 4</summary>

[Open PDF at slide 4](original_slides/Topic%209%20-%20Preprocessor/Topic%209%20-%20Preprocessor.pdf#page=4)

![Original slide 4](assets/topic-09/004.jpg)

</details>

## Slide 5 — Macro, Macro Man! (Reprisal, cont.)

```c
// A syntactically correct C program:
#include<stdio.h>

#define BEGIN (){
#define TWICE(x) x x
#define INT_PRINT(x) printf("%d\n", x);
#define AREA(x,y) ((x)*(y))

int main BEGIN
  if (1 == 1) {
    INT_PRINT(AREA(8,10));
TWICE(})
```

```text
80
```

<details>
<summary>View original slide 5</summary>

[Open PDF at slide 5](original_slides/Topic%209%20-%20Preprocessor/Topic%209%20-%20Preprocessor.pdf#page=5)

![Original slide 5](assets/topic-09/005.jpg)

</details>

## Slide 6 — Macros with Arguments!

You may have noticed the program on the previous slide contained macros with a function-like construction.

- Yes! You can make your macros take arguments!

- The process somewhat resembles lambdas in Python:

```python
(lambda x y : x*y)(8,10)
```

- The main difference of course is that we are performing *character substitutions only*, so the arguments to a pragma may be *any group of characters*, so long as the operation results in valid C code.

- For example, the macro `TWICE(x) x x` takes the input `x` and inserts two of them into the file.

- This is used to duplicate the closing curly brace, ending both `main` and it’s if-statement.

<details>
<summary>View original slide 6</summary>

[Open PDF at slide 6](original_slides/Topic%209%20-%20Preprocessor/Topic%209%20-%20Preprocessor.pdf#page=6)

![Original slide 6](assets/topic-09/006.jpg)

</details>

## Slide 7 — Undefined Reference

If you want to restrict the applicability of your macro, you can use the following to remove macros:

```c
#undef <identifier>
```

- Remember that macros are also imported when you include a library or one of your own source files.

- By using `#undef`, you can prevent macros you define in one file from being applied to another.

- Once a macro has been undefined, it can subsequently be redefined, so it can also be useful if you want a macro to perform different substitutions in different parts of your source file.

  - The above does not seem an advisable use-case, as it seems rather spaghetti-code-like.

<details>
<summary>View original slide 7</summary>

[Open PDF at slide 7](original_slides/Topic%209%20-%20Preprocessor/Topic%209%20-%20Preprocessor.pdf#page=7)

![Original slide 7](assets/topic-09/007.jpg)

</details>

## Slide 8 — Shampoo and Conditioner

We can hide code from the compiler conditionally using `#if` and `#endif`

```c
#if <condition>
Code which may be deleted
#endif
```

- Any code between `#if` and `#endif` will be deleted if the condition evaluates to 0, and will be kept otherwise.

- The conditional expression must have integral type and can include only integer constants, character constants, and the “defined” operator.

  - Remember! This command is being executed before your program compiles. As such, functions, variables, enumerations, and typedefs should not be used!

  - Best to stick to Macros, integer literals and the standard operators.

<details>
<summary>View original slide 8</summary>

[Open PDF at slide 8](original_slides/Topic%209%20-%20Preprocessor/Topic%209%20-%20Preprocessor.pdf#page=8)

![Original slide 8](assets/topic-09/008.jpg)

</details>

## Slide 9 — When to be Iffy

Common use-cases of `#if` includes:

- Preventing a header file from being included multiple times in the same project.

- Giving a program a debug mode.

  - Typically, in debug mode a program will execute many printf() statements which reveal internal data, or generate a log file.

- Setting different constants / executing different statements, depending on system-defined values.

  - This could be the word size of the processor, the version number of the operating system, or any number of things.

  - This assumes the program will be compiled from source on multiple different systems.

<details>
<summary>View original slide 9</summary>

[Open PDF at slide 9](original_slides/Topic%209%20-%20Preprocessor/Topic%209%20-%20Preprocessor.pdf#page=9)

![Original slide 9](assets/topic-09/009.jpg)

</details>

## Slide 10 — If Variants

Here are some quality of life improvements!

- The `defined(<Macro>)` operator returns 1 if the specified macro is defined, 0 otherwise.

- `#elif` and `#else` may be used in the same way as `else if` and `if` to create additional branches.

- `#ifdef x` is shorthand for `#if defined(x)`

- `#ifndef x` is shorthand for `#if !defined(x)`

You can also use `#if` to comment out blocks of code.

- Using `/*` and `*/` doesn’t allow for nesting, but `#if` and `#endif` do!

<details>
<summary>View original slide 10</summary>

[Open PDF at slide 10](original_slides/Topic%209%20-%20Preprocessor/Topic%209%20-%20Preprocessor.pdf#page=10)

![Original slide 10](assets/topic-09/010.jpg)

</details>

## Slide 11 — Miscellaneous Directives

- `#error <tokens>` prints an error message

  - What the error message says depends on your system and C implementation

  - Halts compilation upon execution.

- `#pragma <tokens>` performs miscellaneous commands

  - Which pragmas are available depends on your system and C implementation.

  - Using pragmas may make your code les portable!

- `#line <integer>` manually changes the line number of the source file.

  - Generally used to generate more meaningful compiler warnings and errors.

<details>
<summary>View original slide 11</summary>

[Open PDF at slide 11](original_slides/Topic%209%20-%20Preprocessor/Topic%209%20-%20Preprocessor.pdf#page=11)

![Original slide 11](assets/topic-09/011.jpg)

</details>

## Slide 12 — Command Line Arguments!

You may have noticed that most of the programs you use in command-line environments take command line arguments! Let’s learn how to do that!

- Up to now, we have always left the arguments of `main` blank.

- By setting up `main` as follows, we allow our program to read **command line arguments!**

```c
int main(int argc, char* argv[]) {
```

- Where `argc` is the number of provided arguments, and `argv` is an array of strings, which are the actual provided arguments.

- The types of arguments commonly provided to programs are:

  - Names of files and/or folders to be operated on

  - Modes of operation for the program

<details>
<summary>View original slide 12</summary>

[Open PDF at slide 12](original_slides/Topic%209%20-%20Preprocessor/Topic%209%20-%20Preprocessor.pdf#page=12)

![Original slide 12](assets/topic-09/012.jpg)

</details>

## Slide 13 — Example!

```c
#include <stdio.h>

int main (int argc, char* argv[]) {
  printf("The number of arguments provided is %d.\n", argc);
  printf("Those arguments are: {");
  for (int i = 0; i < argc; i++) {
    printf("\"%s\"", argv[i]);
    if (i < argc-1) {
      printf(", ");
    }
  }
  printf("}\nNow leave me alone!\n\n");
}
```

<details>
<summary>View original slide 13</summary>

[Open PDF at slide 13](original_slides/Topic%209%20-%20Preprocessor/Topic%209%20-%20Preprocessor.pdf#page=13)

![Original slide 13](assets/topic-09/013.jpg)

</details>

## Slide 14 — Example! (cont.)

```text
bash-prompt$ ./myProgram good boys deserve fudge always
The number of arguments provided is 6.
Those arguments are: {"./myProgram", "good", "boys",
   "deserve", "fudge", "always"}
Now leave me alone!
```

Really the only thing tricky about this is that the invokation of the program itself is considered an argument to itself, so the command line arguments as we would think of them start at the second element of `argv`.

<details>
<summary>View original slide 14</summary>

[Open PDF at slide 14](original_slides/Topic%209%20-%20Preprocessor/Topic%209%20-%20Preprocessor.pdf#page=14)

![Original slide 14](assets/topic-09/014.jpg)

</details>

## Slide 15 — Sending out Signals

C DOES NOT SUPPORT EXCEPTION HANDLING

- It handles **signals** instead, which, as with most things in C, are not quite the same thing.

- For each process, the operating system maintains 2 integers which indicate the status of various signals.

  - One is for pending signals

  - The other blocks pending signals.

- The signal handling library of C is `<signal.h>`

- This library contains a number of defined values, which indicate various signal types.

- Most of these signals correspond closely to the types of exceptions you saw in python.

<details>
<summary>View original slide 15</summary>

[Open PDF at slide 15](original_slides/Topic%209%20-%20Preprocessor/Topic%209%20-%20Preprocessor.pdf#page=15)

![Original slide 15](assets/topic-09/015.jpg)

</details>

## Slide 16 — Signal Types

*Fig. 14.5 — `signal.h` standard signals.*

| Signal | Explanation |
| --- | --- |
| `SIGABRT` | Abnormal termination of the program (such as a call to function `abort`). |
| `SIGFPE` | An erroneous arithmetic operation, such as a divide-by-zero or an operation resulting in overflow. |
| `SIGILL` | Detection of an illegal instruction. |
| `SIGINT` | Receipt of an interactive attention signal (`<Ctrl> c` or `<command> c`). |
| `SIGSEGV` | An attempt to access memory that is not allocated to a program. |
| `SIGTERM` | A termination request sent to the program. |

[View the source figure](assets/topic-09/figures/signals.png)

<details>
<summary>View original slide 16</summary>

[Open PDF at slide 16](original_slides/Topic%209%20-%20Preprocessor/Topic%209%20-%20Preprocessor.pdf#page=16)

![Original slide 16](assets/topic-09/016.jpg)

</details>

## Slide 17 — Not Handling Not Exceptions

- In order to handle a signal, you must register a function to activate for an incoming signal of a particular type.

```c
signal(<signal>, <function pointer>)
```

- The `signal()` function is provided in `<signal.h>`.

- The function associates an incoming signal type with a function.

- If the signal is received during program execution, execution is paused, and the function is immediately entered.

- Once the function is terminated, the association between signal and function is broken.

  - Fortunately, it is possible to call `signal()` from within the signal-handling function.

<details>
<summary>View original slide 17</summary>

[Open PDF at slide 17](original_slides/Topic%209%20-%20Preprocessor/Topic%209%20-%20Preprocessor.pdf#page=17)

![Original slide 17](assets/topic-09/017.jpg)

</details>

## Slide 18 — A Somewhat Long but Humorous Example

```c
#include<stdio.h>
#include<signal.h>
#include <unistd.h>

int finish = 0;

void handle_sigint (int signal_Value) {
  finish = 1;
}

int main() {
  signal(SIGINT, handle_sigint);
  printf("Let me tell you a joke...\n");
    sleep(1);
//...
```

<details>
<summary>View original slide 18</summary>

[Open PDF at slide 18](original_slides/Topic%209%20-%20Preprocessor/Topic%209%20-%20Preprocessor.pdf#page=18)

![Original slide 18](assets/topic-09/018.jpg)

</details>

## Slide 19 — A Somewhat Long but Humorous Example (cont.)

```c
//...
    while (1)
    {
      if (finish) {
        printf("  A: Knock Knock\n"); sleep(1);
          printf("  B: Who's there?\n"); sleep(1);
          printf("  A: Orange.\n"); sleep(1);
          printf("  B: Orange who?\n"); sleep(1);
          printf("  A: Orange you glad I didn't say Banana?\n"); sleep(1);
          break;
      } else {
          printf("  A: Knock Knock\n"); sleep(1);
          printf("  B: Who's there?\n"); sleep(1);
          printf("  A: Banana.\n"); sleep(1);
          printf("  B: Banana who?\n"); sleep(1);
//...
```

<details>
<summary>View original slide 19</summary>

[Open PDF at slide 19](original_slides/Topic%209%20-%20Preprocessor/Topic%209%20-%20Preprocessor.pdf#page=19)

![Original slide 19](assets/topic-09/019.jpg)

</details>

## Slide 20 — A Somewhat Long but Humorous Example (cont.)

```c
/...
      printf("  A: Ba-na\n"); sleep(1);
          printf("        na\n"); sleep(1);
          printf("        na\n"); sleep(1);
          printf("        na\n"); sleep(1);
          printf("        na-na\n"); sleep(1);
        }
    }
    return 0;
}
```

Cue Demo!

<details>
<summary>View original slide 20</summary>

[Open PDF at slide 20](original_slides/Topic%209%20-%20Preprocessor/Topic%209%20-%20Preprocessor.pdf#page=20)

![Original slide 20](assets/topic-09/020.jpg)

</details>

## Slide 21

Thus concludes our discussion of the C programming language.

CONGRATULATIONS YOU MAGNIFICENT HUMAN BEINGS\
![Slide 21 figure (weredone)](assets/topic-09/figures/weredone.jpg)

<details>
<summary>View original slide 21</summary>

[Open PDF at slide 21](original_slides/Topic%209%20-%20Preprocessor/Topic%209%20-%20Preprocessor.pdf#page=21)

![Original slide 21](assets/topic-09/021.jpg)

</details>
