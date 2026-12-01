# Topic 4 - Functions and Recursion

[Original PDF](original_slides/Topic%204%20-%20Functions%20and%20Recursion/Topic%204%20-%20Functions%20and%20Recursion.pdf) · [Source examples](../example/Topic%204%20-%20Functions%20and%20Recursion/)

Slide numbers match the original PDF. Code and formulas follow the lecture source.

## Slide 1 — Title page

SFWRENG 2MP3 - Programming for Mechatronics

**Topic 4 - Functions, Library Architecture and Recursion in C**\
NCC Moore\
McMaster University\
Fall 2021

(Loosely) Adapted from Chapter 5 of C: How to Program 8th ed., Deitel & Deitel

<details>
<summary>View original slide 1</summary>

[Open PDF at slide 1](original_slides/Topic%204%20-%20Functions%20and%20Recursion/Topic%204%20-%20Functions%20and%20Recursion.pdf#page=1)

![Original slide 1](assets/topic-04/001.jpg)

</details>

## Slide 2 — Contents

- The Grammar of Functions

- Header Files, Libraries, and The Existential Plight of Humanity

- Functions: How Do They REALLY Work?

- An Example of the Call Stack

- Storage Classes, Scoping and a Few Other Things

- Recursion

<details>
<summary>View original slide 2</summary>

[Open PDF at slide 2](original_slides/Topic%204%20-%20Functions%20and%20Recursion/Topic%204%20-%20Functions%20and%20Recursion.pdf#page=2)

![Original slide 2](assets/topic-04/002.jpg)

</details>

## Slide 3 — Abstraction Satisfaction

**Functions** are the basic unit of abstraction in C.

- They are highly similar to how Python implements functions, however there are some important differences.

  - The return type of the function must be indicated where Python uses the `def` keyword.

    - In the absence of a return type declaration, gcc will give a warning, and the return type will default to `int`.

  - Curly braces are used instead of a colon and indentation.

  - The arguments must also have their types declared.

    - Again, the default is `int`.

  - While a return statement is not required, gcc will complain if one isn’t present...

<details>
<summary>View original slide 3</summary>

[Open PDF at slide 3](original_slides/Topic%204%20-%20Functions%20and%20Recursion/Topic%204%20-%20Functions%20and%20Recursion.pdf#page=3)

![Original slide 3](assets/topic-04/003.jpg)

</details>

## Slide 4 — For Example...

Python:

```python
def max (x,y) :
  if (x > y) :
    return x
  else
    return y
```

C:

```c
int max (int x, int y) {
  if (x > y) {
    return x;
  } else {
    return y;
  }
}
```

<details>
<summary>View original slide 4</summary>

[Open PDF at slide 4](original_slides/Topic%204%20-%20Functions%20and%20Recursion/Topic%204%20-%20Functions%20and%20Recursion.pdf#page=4)

![Original slide 4](assets/topic-04/004.jpg)

</details>

## Slide 5 — Some Function-Related Warnings

Let’s take a look at the following poorly written function:

```c
max (x, y) {
  if (x > y) { // return x;
} else { // return y;
} }
```

while this will *technically* compile, the following warnings are found:

```text
warning: return type defaults to 'int'
 max (x, y) {
 ^~~
In function 'max':
warning: type of 'x' defaults to 'int'
warning: type of 'y' defaults to 'int'
warning: control reaches end of non-void function
 }
```

<details>
<summary>View original slide 5</summary>

[Open PDF at slide 5](original_slides/Topic%204%20-%20Functions%20and%20Recursion/Topic%204%20-%20Functions%20and%20Recursion.pdf#page=5)

![Original slide 5](assets/topic-04/005.jpg)

</details>

## Slide 6 — Function Prototypes

In C, as in Python, in order for a function to be in scope, it must be defined before it is used.

- In the previous example, if the function `max` is defined after `main`, gcc produces the following warning.

- Early versions of C did not check for correct function usage at compile time, so the error would show up at runtime.

- Function prototypes solve the issue of having function typing information available, while maintaining C’s back-compatability with programs written before static function checking was added to the standard.

- That is why this is a warning and not an error:

```text
warning: implicit declaration of function 'max';
      did you mean 'main'?
  int q = max(4,5);
          ^~~
          main
```

<details>
<summary>View original slide 6</summary>

[Open PDF at slide 6](original_slides/Topic%204%20-%20Functions%20and%20Recursion/Topic%204%20-%20Functions%20and%20Recursion.pdf#page=6)

![Original slide 6](assets/topic-04/006.jpg)

</details>

## Slide 7 — Function Prototypes (cont.)

To solve this problem, C has borrowed **function prototypes** from C++.

```c
int max (int x, int y);
```

- A function prototype is syntactically the first line of a function declaration, terminated by `;`

- It is good practice to put function prototypes immediately after your preprocessor commands (i.e., `#include`’s)

- This “declares” the function up front, so it’s definition may now occur anywhere in the file without generating any warnings.

<details>
<summary>View original slide 7</summary>

[Open PDF at slide 7](original_slides/Topic%204%20-%20Functions%20and%20Recursion/Topic%204%20-%20Functions%20and%20Recursion.pdf#page=7)

![Original slide 7](assets/topic-04/007.jpg)

</details>

## Slide 8 — Library Architecture

![Slide 8 figure (minecraftlibrary)](assets/topic-04/figures/minecraftlibrary.png)\
***Computer Architecture** is a set of rules and methods that describe the functionality, organization, and implementation of computer systems.*\
– Wikipedia –

<details>
<summary>View original slide 8</summary>

[Open PDF at slide 8](original_slides/Topic%204%20-%20Functions%20and%20Recursion/Topic%204%20-%20Functions%20and%20Recursion.pdf#page=8)

![Original slide 8](assets/topic-04/008.jpg)

</details>

## Slide 9 — Header Files vs Libraries

Things that are useful:

- The ability to call functions defined outside of a source code file.

- The ability to pre-compile these functions

- The ability to share library functions among many programs.

These purposes are served by the library system.

- **Header Files** - files containing the prototypes of functions made available by a specific library.

- **Library** - files in which the functions specified in the header file are implemented. There are two main types: **Static** and **Dynamic** (see the next slide).

Because their functionality is so closely linked, when a person says “a library”, they usually mean both the library and header file taken in combination.

<details>
<summary>View original slide 9</summary>

[Open PDF at slide 9](original_slides/Topic%204%20-%20Functions%20and%20Recursion/Topic%204%20-%20Functions%20and%20Recursion.pdf#page=9)

![Original slide 9](assets/topic-04/009.jpg)

</details>

## Slide 10 — Static vs Dynamic Libraries

- **Static** - Derived from the Greek “statikos”, meaning “causing to stand”

  - Contain object code linked with a program, which then is integrated into the executable.

  - Included at compile time (i.e., up front)

  - Consequentially, the compiler needs to be able to find it.

- **Dynamic** - Derived from the Greek “dunamikos”, meaning “powerful”

  - Linked to the executable at compile time, but the implementation of the linked function is loaded at *run-time*.

  - Linking resolves undefined references in the source file

  - May be shared with many programs.

<details>
<summary>View original slide 10</summary>

[Open PDF at slide 10](original_slides/Topic%204%20-%20Functions%20and%20Recursion/Topic%204%20-%20Functions%20and%20Recursion.pdf#page=10)

![Original slide 10](assets/topic-04/010.jpg)

</details>

## Slide 11 — Find it in Your Local Library

There are two ways to include files.

```c
#include <stdio.h>
#include "myheader.c"
```

- If the filename is enclosed in quotation marks, gcc will search both the first relative directory of the current file and a preconfigured list of standard system directories.

- If angle braces are used, *only* the standard system directories are searched.

- Technically this means you could use quotes for everything, but by convention, if it’s a standard library header, use angle braces.

<details>
<summary>View original slide 11</summary>

[Open PDF at slide 11](original_slides/Topic%204%20-%20Functions%20and%20Recursion/Topic%204%20-%20Functions%20and%20Recursion.pdf#page=11)

![Original slide 11](assets/topic-04/011.jpg)

</details>

## Slide 12 — Header files for miles!

From the gcc documentation:

- Header files serve two purposes.

  - **System header files** declare the interfaces to parts of the operating system. You include them in your program to supply the definitions and declarations you need to invoke system calls and libraries.

  - Your own header files contain declarations for interfaces between the source files of your program. Each time you have a group of related declarations and macro definitions all or most of which are needed in several different source files, it is a good idea to create a header file for them.

By convention, header files have the \*.h file extension.

<details>
<summary>View original slide 12</summary>

[Open PDF at slide 12](original_slides/Topic%204%20-%20Functions%20and%20Recursion/Topic%204%20-%20Functions%20and%20Recursion.pdf#page=12)

![Original slide 12](assets/topic-04/012.jpg)

</details>

## Slide 13 — Some Standard Library Headers

*Fig. 5.10 — Some of the standard library headers (part 1 of 2).*

| Header | Explanation |
| --- | --- |
| `<assert.h>` | Contains information for adding diagnostics that aid program debugging. |
| `<ctype.h>` | Contains function prototypes for functions that test characters for certain properties, and function prototypes for functions that can be used to convert lowercase letters to uppercase letters and vice versa. |
| `<errno.h>` | Defines macros that are useful for reporting error conditions. |
| `<float.h>` | Contains the floating-point size limits of the system. |
| `<limits.h>` | Contains the integral size limits of the system. |
| `<locale.h>` | Contains function prototypes and other information that enables a program to be modified for the current locale on which it’s running. The notion of locale enables the computer system to handle different conventions for expressing data such as dates, times, currency amounts and large numbers throughout the world. |
| `<math.h>` | Contains function prototypes for math library functions. |
| `<setjmp.h>` | Contains function prototypes for functions that allow bypassing of the usual function call and return sequence. |
| `<signal.h>` | Contains function prototypes and macros to handle various conditions that may arise during program execution. |

[View the source figure](assets/topic-04/figures/headers1.png)

<details>
<summary>View original slide 13</summary>

[Open PDF at slide 13](original_slides/Topic%204%20-%20Functions%20and%20Recursion/Topic%204%20-%20Functions%20and%20Recursion.pdf#page=13)

![Original slide 13](assets/topic-04/013.jpg)

</details>

## Slide 14 — Some Standard Library Headers

*Fig. 5.10 — Some of the standard library headers (part 2 of 2).*

| Header | Explanation |
| --- | --- |
| `<stdarg.h>` | Defines macros for dealing with a list of arguments to a function whose number and types are unknown. |
| `<stddef.h>` | Contains common type definitions used by C for performing calculations. |
| `<stdio.h>` | Contains function prototypes for the standard input/output library functions, and information used by them. |
| `<stdlib.h>` | Contains function prototypes for conversions of numbers to text and text to numbers, memory allocation, random numbers and other utility functions. |
| `<string.h>` | Contains function prototypes for string-processing functions. |
| `<time.h>` | Contains function prototypes and types for manipulating the time and date. |

[View the source figure](assets/topic-04/figures/headers2.png)

<details>
<summary>View original slide 14</summary>

[Open PDF at slide 14](original_slides/Topic%204%20-%20Functions%20and%20Recursion/Topic%204%20-%20Functions%20and%20Recursion.pdf#page=14)

![Original slide 14](assets/topic-04/014.jpg)

</details>

## Slide 15 — Library Example

```c
// ><><><><>< top.c ><><><><><
#include <stdio.h>
#include "mylib.h"
int main () {
  int q = max(4,5);
  printf("The maximum is %d\n", q);
}
```

```c
// ><><><><>< mylib.h ><><><><><
int max (int x, int y);
```

```c
// ><><><><>< mylib.c ><><><><><
int max (int x, int y) {
  if (x > y) { return x;
  } else { return y;
} }
```

<details>
<summary>View original slide 15</summary>

[Open PDF at slide 15](original_slides/Topic%204%20-%20Functions%20and%20Recursion/Topic%204%20-%20Functions%20and%20Recursion.pdf#page=15)

![Original slide 15](assets/topic-04/015.jpg)

</details>

## Slide 16 — Static Compilation

- Note that `lib.c` does not contain a `main` function!

All three of these files are compiled and linked with a single invokation of gcc:

```text
gcc -Wall top.c mylib.c -o top
```

- Runnning gcc on only `top.c` (omitting `mylib.c`) will result in an undefined reference, which is an **error**!

<details>
<summary>View original slide 16</summary>

[Open PDF at slide 16](original_slides/Topic%204%20-%20Functions%20and%20Recursion/Topic%204%20-%20Functions%20and%20Recursion.pdf#page=16)

![Original slide 16](assets/topic-04/016.jpg)

</details>

## Slide 17 — An Alternative Proceedure

It is a stylistic recommendation to write header files for your C files below the top-level. Especially if they are **Large!**

- This emulates the way other programming languages use **packages** and **modules**.

However, the header file may be successfully omitted. In the previous example:

- Change `mylib.h` to `mylib.c` on line 3 of `top.c`

- Omit `mylib.c` from the gcc invokation.

<details>
<summary>View original slide 17</summary>

[Open PDF at slide 17](original_slides/Topic%204%20-%20Functions%20and%20Recursion/Topic%204%20-%20Functions%20and%20Recursion.pdf#page=17)

![Original slide 17](assets/topic-04/017.jpg)

</details>

## Slide 18 — Dynamic Libraries

- The procedure for creating a dynamic library is operating system dependent, but the goal is to create:

  - A shared object file (`*.so`) \[Mac/Linux\]

  - Or a dynamically linked library file (`*.dll`) \[Windows\]

- The general procedure is to perform a special compilation to generate the file, and then to put the file somewhere your specific operating system can find it.

- If set up properly, a dynamic library can be used by programs written in *languages other than C!*

- **BE WARNED!!** Messing around in your operating system’s hidden folders can have **SERIOUS CONSEQUENCES**!

  - Never mess around with a computer like this if you don’t have your data backed up

  - Don’t say your professor didn’t warn you!

<details>
<summary>View original slide 18</summary>

[Open PDF at slide 18](original_slides/Topic%204%20-%20Functions%20and%20Recursion/Topic%204%20-%20Functions%20and%20Recursion.pdf#page=18)

![Original slide 18](assets/topic-04/018.jpg)

</details>

## Slide 19 — Introducing the **Call Stack!**

Have you ever wondered how your computer keeps track of all those function calls?

- function calls are stored in your system’s **function call stack** or just **call stack**, or, reverently, **The Stack**.

- The call stack has a fixed, or *static* size.

- If too many items are added to the call stack, this can result in an error called **stack overflow** (which what <https://stackoverflow.com/> is referencing!)

- In order to understand the call stack, we need to know some rudimentary data structures!

<details>
<summary>View original slide 19</summary>

[Open PDF at slide 19](original_slides/Topic%204%20-%20Functions%20and%20Recursion/Topic%204%20-%20Functions%20and%20Recursion.pdf#page=19)

![Original slide 19](assets/topic-04/019.jpg)

</details>

## Slide 20 — Stacks of Stacks

- A **stack** is a data structure that always returns the most recently added element.

- This is also known as LIFO (last-in, first-out)

- There are two primary operations on stacks:

  - **Push** - An element is added to the stack

  - **Pop** - The element in the stack that was added most recently is removed from the stack and returned.

- The kitchen metaphor is a stack of plates. How you use a stack of dishes in your cupboard is how your computer uses stacks for data.

- Undo/redo actions in many programs are also stored in a stack.

<details>
<summary>View original slide 20</summary>

[Open PDF at slide 20](original_slides/Topic%204%20-%20Functions%20and%20Recursion/Topic%204%20-%20Functions%20and%20Recursion.pdf#page=20)

![Original slide 20](assets/topic-04/020.jpg)

</details>

## Slide 21 — A Stack in Operation

![Slide 21 figure (Lifo stack)](assets/topic-04/figures/lifo_stack.png)

<details>
<summary>View original slide 21</summary>

[Open PDF at slide 21](original_slides/Topic%204%20-%20Functions%20and%20Recursion/Topic%204%20-%20Functions%20and%20Recursion.pdf#page=21)

![Original slide 21](assets/topic-04/021.jpg)

</details>

## Slide 22 — Call Stack Functionalities

The call stack:

- enables programs to “step into” functions while keeping their place in the program that called the function.

  - Functions are properly thought of as *sub-programs*

- supports the creation, maintenance, and destruction of each function’s local variables. This is also known as **namespace**.

- keeps track of the return addresses that each function needs to return control to the invoking function.

Think of the previous stack example, but replace the numbers with all of the data necessary to execute a function, including variables. These are known as **stack frames**.

<details>
<summary>View original slide 22</summary>

[Open PDF at slide 22](original_slides/Topic%204%20-%20Functions%20and%20Recursion/Topic%204%20-%20Functions%20and%20Recursion.pdf#page=22)

![Original slide 22](assets/topic-04/022.jpg)

</details>

## Slide 23 — A Cooking Metaphor

Let’s imagine we are baking a pie with recipe cards, and the recipe card for the pie references 3 other recipies in the same card box (we’ll call them complex ingredients):

- Flaky Pastry Dough, Lemon Custard and Simple Meringue

The algorithm for completing the task would be as follows:

1.  Proceed until a complex ingredient is called for.

2.  Take the corresponding recipe card, and place it on top of the card which uses it.

3.  Follow the new recipe. If another recipe is required, go to step 2. If finished, go to step 4

4.  Remove the completed recipe from the stack of recipies and put it back in the box.

5.  Resume the recipe underneath, at the step that called for the complex ingredient.

<details>
<summary>View original slide 23</summary>

[Open PDF at slide 23](original_slides/Topic%204%20-%20Functions%20and%20Recursion/Topic%204%20-%20Functions%20and%20Recursion.pdf#page=23)

![Original slide 23](assets/topic-04/023.jpg)

</details>

## Slide 24 — An Example!

*Fig. 5.6 — Demonstrating the function call stack and stack frames using a function `square`.*

```c
// Fig. 5.6: fig05_06.c
// Demonstrating the function call stack
// and stack frames using a function square.
#include <stdio.h>

int square(int); // prototype for function square

int main()
{
   int a = 10; // value to square (local automatic variable in main)

   printf("%d squared: %d\n", a, square(a)); // display a squared
}

// returns the square of an integer
int square(int x) // x is a local variable
{
   return x * x; // calculate square and return result
}
```

```text
10 squared: 100
```

[View the source figure](assets/topic-04/figures/callstackexcode.png)

<details>
<summary>View original slide 24</summary>

[Open PDF at slide 24](original_slides/Topic%204%20-%20Functions%20and%20Recursion/Topic%204%20-%20Functions%20and%20Recursion.pdf#page=24)

![Original slide 24](assets/topic-04/024.jpg)

</details>

## Slide 25 — An Example (cont.)!

![Slide 25 figure (callstack1)](assets/topic-04/figures/callstack1.png)

<details>
<summary>View original slide 25</summary>

[Open PDF at slide 25](original_slides/Topic%204%20-%20Functions%20and%20Recursion/Topic%204%20-%20Functions%20and%20Recursion.pdf#page=25)

![Original slide 25](assets/topic-04/025.jpg)

</details>

## Slide 26 — An Example (cont.)!

![Slide 26 figure (callstack2)](assets/topic-04/figures/callstack2.png)

<details>
<summary>View original slide 26</summary>

[Open PDF at slide 26](original_slides/Topic%204%20-%20Functions%20and%20Recursion/Topic%204%20-%20Functions%20and%20Recursion.pdf#page=26)

![Original slide 26](assets/topic-04/026.jpg)

</details>

## Slide 27 — An Example (cont.)!

![Slide 27 figure (callstack3)](assets/topic-04/figures/callstack3.png)

<details>
<summary>View original slide 27</summary>

[Open PDF at slide 27](original_slides/Topic%204%20-%20Functions%20and%20Recursion/Topic%204%20-%20Functions%20and%20Recursion.pdf#page=27)

![Original slide 27](assets/topic-04/027.jpg)

</details>

## Slide 28 — An Example (cont.)!

![Slide 28 figure (callstack4)](assets/topic-04/figures/callstack4.png)

<details>
<summary>View original slide 28</summary>

[Open PDF at slide 28](original_slides/Topic%204%20-%20Functions%20and%20Recursion/Topic%204%20-%20Functions%20and%20Recursion.pdf#page=28)

![Original slide 28](assets/topic-04/028.jpg)

</details>

## Slide 29 — Pass By Reference vs Pass By Value

There are two main ways that a programming language will pass data into its functions:

- **By Reference** - Perl, VB, Fortran

  - Variables are passed into functions as references to data, rather than the data itself.

  - Modifying the function argument inside the function will modify the variable passed into the function, within the context of the calling program.

- **By Value** - C, Java, Python\*

  - The bit values of the variables are passed into functions, rather than references to the memory contained in them.

  - Modifying an argument does not effect anything outside the function’s local context.

C can pass by reference using pointers, but you have to do the legwork yourself ;-)

<details>
<summary>View original slide 29</summary>

[Open PDF at slide 29](original_slides/Topic%204%20-%20Functions%20and%20Recursion/Topic%204%20-%20Functions%20and%20Recursion.pdf#page=29)

![Original slide 29](assets/topic-04/029.jpg)

</details>

## Slide 30 — Creating Our Own Types!

The `typedef` keyword allows us to define type synonyms:

```c
typedef unsigned char BYTE;
```

This allows us to use the new type `BYTE` anywhere a type must be declared:

```c
...
  BYTE foo = 0;
...
```

The compiler will swap in the type’s synonym at compile time. Type synonyms can be very useful for improving the readability of your code, as they allow for more descriptive type information!\
*By convention, data types are capitalized!*

<details>
<summary>View original slide 30</summary>

[Open PDF at slide 30](original_slides/Topic%204%20-%20Functions%20and%20Recursion/Topic%204%20-%20Functions%20and%20Recursion.pdf#page=30)

![Original slide 30](assets/topic-04/030.jpg)

</details>

## Slide 31 — `enum` With Terror!

Another way we can define custom types in C is with **enumerations**

```c
enum PKMN_STATUS {FNT, SLP, PRZ, PSN, FRZ, BRN, None};
```

Not only is the type available, but the enumerats may also be used as literals:

```c
...
  PKMN_STATUS stat = None;
  if (stat == PSN) {
    hp = hp - hp / 16;
  }
  if (hp <= 0) {
    stat = FNT;
  }
...
```

<details>
<summary>View original slide 31</summary>

[Open PDF at slide 31](original_slides/Topic%204%20-%20Functions%20and%20Recursion/Topic%204%20-%20Functions%20and%20Recursion.pdf#page=31)

![Original slide 31](assets/topic-04/031.jpg)

</details>

## Slide 32 — `enum` With Terror! (cont.)

In reality, each of the enumerats is an alias for a literal bit value. We can expose these with the following program:

```c
#include <stdio.h>
enum PKMN_STATUS {FNT, SLP, PRZ, PSN, FRZ, BRN, None};
int main() {
  printf("FNT = %d\n", FNT);
  printf("SLP = %d\n", SLP);
  printf("PRZ = %d\n", PRZ);
}
```

Just like typedefs, the main purpose of enumerations is *code readability!*

<details>
<summary>View original slide 32</summary>

[Open PDF at slide 32](original_slides/Topic%204%20-%20Functions%20and%20Recursion/Topic%204%20-%20Functions%20and%20Recursion.pdf#page=32)

![Original slide 32](assets/topic-04/032.jpg)

</details>

## Slide 33 — Don’t be a Dope, Consider the Scope!

The **Scope** of an identifier denotes what parts of a program that identifier is accessible in.

- Levels of Scope are often called **contexts** or **namespaces**.

- We are often taught that scopes can be **local** or **global**, depending on whether the identifier is available only within a particular function (local), or throughout the whole program (global).

- This is a *grammar-based* understanding of scope, since we tell the scope of something by looking at the program’s structure.

- Note that **Public** and **Private** objects in Object Oriented are related but distinct!

<details>
<summary>View original slide 33</summary>

[Open PDF at slide 33](original_slides/Topic%204%20-%20Functions%20and%20Recursion/Topic%204%20-%20Functions%20and%20Recursion.pdf#page=33)

![Original slide 33](assets/topic-04/033.jpg)

</details>

## Slide 34 — Relating Scope to the Call Stack

A better way of thinking about scope is to think about how the call stack works.

- The top-level frame in the call stack is the local context for the program that’s currently being executed. (Functions are here considered programs).

  - This is the *most local* context

- The reason local variables are not accessible in a more global context is that they are deallocated before program control returns to the calling program.

- This is why local contexts can access less local contexts, but not vice versa.

<details>
<summary>View original slide 34</summary>

[Open PDF at slide 34](original_slides/Topic%204%20-%20Functions%20and%20Recursion/Topic%204%20-%20Functions%20and%20Recursion.pdf#page=34)

![Original slide 34](assets/topic-04/034.jpg)

</details>

## Slide 35 — Storage Class Modification

We can change the scope of identifiers in C using **Storage Class Modifiers**:

- `auto`, `register`, `extern`, `static`

| Storage specifier | Storage | Initial value | Scope | Life |
| --- | --- | --- | --- | --- |
| `auto` | Stack | Garbage | Within block | End of block |
| `extern` | Data segment | Zero | Global, multiple files | Till end of program |
| `static` | Data segment | Zero | Within block | Till end of program |
| `register` | CPU register | Garbage | Within block | End of block |

[View the source figure](assets/topic-04/figures/storage-classes-in-c.png)

<details>
<summary>View original slide 35</summary>

[Open PDF at slide 35](original_slides/Topic%204%20-%20Functions%20and%20Recursion/Topic%204%20-%20Functions%20and%20Recursion.pdf#page=35)

![Original slide 35](assets/topic-04/035.jpg)

</details>

## Slide 36 — Storage Classes Continued

- `auto`

  - Explicitly declares a variable to use default scoping rules.

  - As such, the `auto` keyword is rarely (if ever) used!

- `extern`

  - Declares a variable as having global scope.

  - Implicit when the variable declaration is outside of all functions in a C file.

<details>
<summary>View original slide 36</summary>

[Open PDF at slide 36](original_slides/Topic%204%20-%20Functions%20and%20Recursion/Topic%204%20-%20Functions%20and%20Recursion.pdf#page=36)

![Original slide 36](assets/topic-04/036.jpg)

</details>

## Slide 37 — Storage Classes Continued

- `static`

  - Visibility rules from `auto` combined with data persistence of `extern`.

  - visible only inside the block it’s declared in, but the variable’s value is persistent between different executions of the same function

- `register`

  - Follows local scoping rules

  - “Suggests” that the compiler place the variable in register memory, rather than RAM memory.

  - The compiler has the right to say “no”, and will perform this sort of optimization automatically if you ask it nicely (use the -O3 flag).

<details>
<summary>View original slide 37</summary>

[Open PDF at slide 37](original_slides/Topic%204%20-%20Functions%20and%20Recursion/Topic%204%20-%20Functions%20and%20Recursion.pdf#page=37)

![Original slide 37](assets/topic-04/037.jpg)

</details>

## Slide 38 — R(e(c(u(r(s(i(o(n()))))))))

![Slide 38 figure (recursion)](assets/topic-04/figures/recursion.png)

“If you already know what recursion is, just remember the answer. Otherwise, find someone who is standing closer to Douglas Hofstadter than you are; then ask him or her what recursion is.”

– Andrew Plotkin –

<details>
<summary>View original slide 38</summary>

[Open PDF at slide 38](original_slides/Topic%204%20-%20Functions%20and%20Recursion/Topic%204%20-%20Functions%20and%20Recursion.pdf#page=38)

![Original slide 38](assets/topic-04/038.jpg)

</details>

## Slide 39 — Inductive Definition, Reductive Effort!

**Recursive Algorithms** are a class of methods of solving a problem where the solution depends on solutions to smaller instances of the same problem.

- **Inductive** problems naturally lend themselves to recursive analysis.

  - Factorial

    ```math
    n! = \begin{cases}
      n(n-1)! & n \geq 1 \\
      1 & n = 0 \\
    \end{cases}
    ```

  - Fibbonaci Sequence

    ```math
    Fib(n) = \begin{cases}
      Fib(n-1) + Fib(n-2) & n \geq 2 \\
      1 & n = 1 \vee n = 0 \\
    \end{cases}
    ```

A recursive function is *a function which calls itself!*

<details>
<summary>View original slide 39</summary>

[Open PDF at slide 39](original_slides/Topic%204%20-%20Functions%20and%20Recursion/Topic%204%20-%20Functions%20and%20Recursion.pdf#page=39)

![Original slide 39](assets/topic-04/039.jpg)

</details>

## Slide 40 — Recursion Diversion

Recursive functions will generally have:

- An **iterative case**

  - Makes a decision, performs an operation, or in some way modifies the data passed into the function, and calls the function again with modified inputs.

  - The inputs of subsequent function calls should travel in the direction of the base case.

- A **base case**

  - Does not require the function to call itself to return a value.

  - Without a base case, your recursive function will call itself forever!

There are programming languages (like Haskell) that use recursion exclusively, as a replacement for loops!

<details>
<summary>View original slide 40</summary>

[Open PDF at slide 40](original_slides/Topic%204%20-%20Functions%20and%20Recursion/Topic%204%20-%20Functions%20and%20Recursion.pdf#page=40)

![Original slide 40](assets/topic-04/040.jpg)

</details>

## Slide 41 — Recursion Example!

```c
int factorial (int n) {
  if (n == 0) {
    return 1;
  } else {
    return (n * factorial(n - 1));
  }
}
```

```c
int fibonnaci (int n) {
  if (n == 0 || n == 1) {
    return 1;
  } else {
    return (fibonnaci(n-1) + fibonnaci(n-2));
  }
}
```

<details>
<summary>View original slide 41</summary>

[Open PDF at slide 41](original_slides/Topic%204%20-%20Functions%20and%20Recursion/Topic%204%20-%20Functions%20and%20Recursion.pdf#page=41)

![Original slide 41](assets/topic-04/041.jpg)

</details>

## Slide 42 — Final notes about Recursion...

- In C, all our function calls are going straight onto the system call stack.

- If the recursion depth is too great, you can easily cause **stack overflow**.

- This is particularily true of recursions like `fibonnaci`, which call themselves *twice*!

- Everything a loop can do, recursion can do, and *vice versa*!

- Many useful data structures have recursive definitions, such as trees, heaps, lists, and linked lists.

  - We’ll get to these eventually when we learn about `struct`...

<details>
<summary>View original slide 42</summary>

[Open PDF at slide 42](original_slides/Topic%204%20-%20Functions%20and%20Recursion/Topic%204%20-%20Functions%20and%20Recursion.pdf#page=42)

![Original slide 42](assets/topic-04/042.jpg)

</details>

## Slide 43 — The Last Comic Slide

![Slide 43 figure (tabletop roleplaying)](assets/topic-04/figures/tabletop_roleplaying.png)

<details>
<summary>View original slide 43</summary>

[Open PDF at slide 43](original_slides/Topic%204%20-%20Functions%20and%20Recursion/Topic%204%20-%20Functions%20and%20Recursion.pdf#page=43)

![Original slide 43](assets/topic-04/043.jpg)

</details>
