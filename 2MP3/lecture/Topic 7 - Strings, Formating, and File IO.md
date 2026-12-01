# Topic 7 - Strings, Formatting, and File I/O

[Original PDF](original_slides/Topic%207%20-%20Strings%20and%20File%20IO/Topic%207%20-%20Strings%2C%20Formating%2C%20and%20File%20IO.pdf) · [Source examples](../example/Topic%207%20-%20Strings%20and%20File%20IO/)

Slide numbers match the original PDF. Code and formulas follow the lecture source.

## Slide 1 — Title page

SFWRENG 2MP3 - Programming for Mechatronics

**Topic 7 - Strings, Formatting, and File I/O**\
NCC Moore\
McMaster University\
Fall 2020

Adapted from Chapters 8, 9 and 11 of C: How to Program 8th ed., Deitel & Deitel

<details>
<summary>View original slide 1</summary>

[Open PDF at slide 1](original_slides/Topic%207%20-%20Strings%20and%20File%20IO/Topic%207%20-%20Strings%2C%20Formating%2C%20and%20File%20IO.pdf#page=1)

![Original slide 1](assets/topic-07/001.jpg)

</details>

## Slide 2 — Contents

- Building Some Character

- Ternary Expressions

- Destringing and Restringing

- String Manipulations

- Advanced Formatting

- Permanent Memory Interaction

<details>
<summary>View original slide 2</summary>

[Open PDF at slide 2](original_slides/Topic%207%20-%20Strings%20and%20File%20IO/Topic%207%20-%20Strings%2C%20Formating%2C%20and%20File%20IO.pdf#page=2)

![Original slide 2](assets/topic-07/002.jpg)

</details>

## Slide 3 — A Quick Recap of Characters and Strings

In C, strings are encoded as as **character arrays**, which are *null terminated.*

```c
char foo[] = "bar";
```

In the above declaration, `foo` will be written into memory as:

![Slide 3 figure (string)](assets/topic-07/figures/string.png)

Remember:

- All strings are arrays of `char`s, which have a bit-width of 1 byte.

- Strings are delimited with “double quotes”.

- Characters are delimited with ’single quotes’.

<details>
<summary>View original slide 3</summary>

[Open PDF at slide 3](original_slides/Topic%207%20-%20Strings%20and%20File%20IO/Topic%207%20-%20Strings%2C%20Formating%2C%20and%20File%20IO.pdf#page=3)

![Original slide 3](assets/topic-07/003.jpg)

</details>

## Slide 4 — Introducing a Library for Character Operations

Many useful operations on characters are stored in `<ctype.h>`, one of C’s standard libraries.

- Each function receives an `unsigned char` (represented as an `int`), or an `EOF` command as an argument.

  - `EOF` means “End Of File”, and is typically used to indicate the end of a file in your filesystem.

  - While this is somewhat dependent on your operating system, `EOF` typically has a memory value of -1.

<details>
<summary>View original slide 4</summary>

[Open PDF at slide 4](original_slides/Topic%207%20-%20Strings%20and%20File%20IO/Topic%207%20-%20Strings%2C%20Formating%2C%20and%20File%20IO.pdf#page=4)

![Original slide 4](assets/topic-07/004.jpg)

</details>

## Slide 5 — Character Predicates

**Predicate** is a term in mathematical logic, meaning a function returning a Boolean value. The functions below return True for the indicated valid characters, and False otherwise.

| Prototype              |         Valid Characters         |
|:-----------------------|:--------------------------------:|
| `int isblank(int c);`  |         \[’ ’, ’\\ t’\]          |
| `int isdigit(int c);`  |           \[’0’..’9’\]           |
| `int isalpha(int c);`  |   \[’a’..’z’\] or \[’A’..’Z’\]   |
| `int isalnum(int c);`  |          alphanumerics           |
| `int isxdigit(int c);` | \[’0’..’9’, ’A’..’F’, ’a’..’f’\] |
| `int isupper(int c);`  |           \[’A’..’Z’\]           |
| `int islower(int c);`  |           \[’a’..’z’\]           |

<details>
<summary>View original slide 5</summary>

[Open PDF at slide 5](original_slides/Topic%207%20-%20Strings%20and%20File%20IO/Topic%207%20-%20Strings%2C%20Formating%2C%20and%20File%20IO.pdf#page=5)

![Original slide 5](assets/topic-07/005.jpg)

</details>

## Slide 6 — Character Predicates (cont.)

| Prototype | Valid Characters |
|:---|:--:|
| `int isspace(int c);` | \[’ ’, ’\\ t’, ’\\ n’, ’\\ v’, ’\\ f’, ’\\ r’\] |
| `int iscntrl(int c);` | control characters |
| `int ispunct(int c);` | printed characters other than alphanumerics and spaces |
| `int isprint(int c);` | printed characters |
| `int isgraph(int c);` | characters which are not printed |

- Any character which is printed to your monitor is a printed character.

- The null character is an example of a non-printed or “graph” character.

- You can always test for specific characters using `==`.

<details>
<summary>View original slide 6</summary>

[Open PDF at slide 6](original_slides/Topic%207%20-%20Strings%20and%20File%20IO/Topic%207%20-%20Strings%2C%20Formating%2C%20and%20File%20IO.pdf#page=6)

![Original slide 6](assets/topic-07/006.jpg)

</details>

## Slide 7 — Character Transformers

The `ctype.h` standard library includes two functions which transform characters from one form to another.

- `int tolower(int c);`

  - Accepts a character and returns the lowercase version if the character has one.

- `int toupper(int c);`

  - Accepts a character and returns the uppercase version if the character has one.

- In both cases, if the corresponding lower/upper case character does not exist, the character is returned unchanged.

<details>
<summary>View original slide 7</summary>

[Open PDF at slide 7](original_slides/Topic%207%20-%20Strings%20and%20File%20IO/Topic%207%20-%20Strings%2C%20Formating%2C%20and%20File%20IO.pdf#page=7)

![Original slide 7](assets/topic-07/007.jpg)

</details>

## Slide 8 — And Now for Something Completely Different...

This doesn’t really have to do with characters, but it’s about time we talked about the Ternary Operator!

- If statements are great, but somewhat clunky. There must be a better way!

```c
if (B) {
  x = y;
} else {
  x = z;
}
```

- The above if statment may be expressed in one line using the **Ternary Operator!**

```c
x = B ? y : z;
```

<details>
<summary>View original slide 8</summary>

[Open PDF at slide 8](original_slides/Topic%207%20-%20Strings%20and%20File%20IO/Topic%207%20-%20Strings%2C%20Formating%2C%20and%20File%20IO.pdf#page=8)

![Original slide 8](assets/topic-07/008.jpg)

</details>

## Slide 9 — Terning the Tide

- Ternary is a *trinary operator*.

  - B is a boolean expression, such as a condition.

  - y is an expression, and is the result if B is true.

  - z is an expression, and is the result if B is false.

- The ternary operator is an expression, not a statement, and so may be used in any place an expression is allowable:

```c
const int foo = (a<b) ? b : a;
bar[B ? 5 : 7] = 1337;
printf(( isdigit(c) ? "a digit" : "not a digit"));
```

- If you are the type of person who obsesses of minimizing your lines of code, this is the operator for you!

- Ternary is not faster on modern compilers.

- Whether or not they improve readability seems to be a matter of taste!

<details>
<summary>View original slide 9</summary>

[Open PDF at slide 9](original_slides/Topic%207%20-%20Strings%20and%20File%20IO/Topic%207%20-%20Strings%2C%20Formating%2C%20and%20File%20IO.pdf#page=9)

![Original slide 9](assets/topic-07/009.jpg)

</details>

## Slide 10 — The Importance of Null Termination

The null character has a very important function in C.

- You may have noticed that C does not “know” when an array ends, though it always knows when one begins.

- The null character `\ 0` is used to indicate the end of a string in all standard library functions.

- Using the fact of null termination in your own code is also a very good idea!

- A common pitfall is not allocating enough space in your character array for the null character.

  - If a string is missing it’s null character, the functions in the standard string library will continue operating into memory space not allocated to the character array.

  - This will introduce smelly garbage data into your program, and may even cause a segfault!

<details>
<summary>View original slide 10</summary>

[Open PDF at slide 10](original_slides/Topic%207%20-%20Strings%20and%20File%20IO/Topic%207%20-%20Strings%2C%20Formating%2C%20and%20File%20IO.pdf#page=10)

![Original slide 10](assets/topic-07/010.jpg)

</details>

## Slide 11 — Converting String to `double`

The C standard library `stdlib.h` defines `strtod()`, which converts decimal numbers to double-precision floating point numbers (or `double`s).

```c
double strtod(const char *str, char **endPtr);
```

- `str` is a pointer to the string to be converted.

  - Leading whitespace will be ignored.

- `strtod` converts as much of the string as it can to double format, and then returns that double.

- `endPtr` is the address where `strtod` stores the address of the character that it stopped on.

- This is an example of a function using pointers to, in effect, *return two values*.

<details>
<summary>View original slide 11</summary>

[Open PDF at slide 11](original_slides/Topic%207%20-%20Strings%20and%20File%20IO/Topic%207%20-%20Strings%2C%20Formating%2C%20and%20File%20IO.pdf#page=11)

![Original slide 11](assets/topic-07/011.jpg)

</details>

## Slide 12 — For Example...

*Fig. 8.6 — Using function `strtod`.*

```c
// Fig. 8.6: fig08_06.c
// Using function strtod
#include <stdio.h>
#include <stdlib.h>

int main(void)
{
   const char *string = "51.2% are admitted"; // initialize string
   char *stringPtr; // create char pointer

   double d = strtod(string, &stringPtr);

   printf("The string \"%s\" is converted to the\n", string);
   printf("double value %.2f and the string \"%s\"\n", d, stringPtr);
}
```

```text
The string "51.2% are admitted" is converted to the
double value 51.20 and the string "% are admitted"
```

[View the source figure](assets/topic-07/figures/strtod.png)

If `strtod()` fails to convert a string, it will return `0`.

<details>
<summary>View original slide 12</summary>

[Open PDF at slide 12](original_slides/Topic%207%20-%20Strings%20and%20File%20IO/Topic%207%20-%20Strings%2C%20Formating%2C%20and%20File%20IO.pdf#page=12)

![Original slide 12](assets/topic-07/012.jpg)

</details>

## Slide 13 — Converting String to `int`

Similarly to `strtod()`, `stdlib.h` provides a function for converting strings to integers: `strtol()`

```c
long int strtol(const char *str, char **endptr, int base);
```

- Key Differences:

  - the return type is an 8-byte `long int`.

  - `strtol()` accepts a third argument, the base of the number we are interpretting.

    - 0 $`\leftarrow`$ Octal, Decimal or Hexadecimal

    - 2-32 $`\leftarrow`$ The base indicated.

    - Bases higher than 10 use alphabetic characters in the same manner as Hexadecimal.

<details>
<summary>View original slide 13</summary>

[Open PDF at slide 13](original_slides/Topic%207%20-%20Strings%20and%20File%20IO/Topic%207%20-%20Strings%2C%20Formating%2C%20and%20File%20IO.pdf#page=13)

![Original slide 13](assets/topic-07/013.jpg)

</details>

## Slide 14 — Variations on a Theme in D Minor

There are a number of conversion functions that work in a similar manner.

| Function     |  Converts String To...   |
|:-------------|:------------------------:|
| `strtod()`   |         `double`         |
| `strtof()`   |         `float`          |
| `strtol()`   |        `long int`        |
| `strtoul()`  |   `unsigned long int`    |
| `strtoll()`  |     `long long int`      |
| `strtoull()` | `unsigned long long int` |

- Note the absence of functions to convert to `int` and `short`

- This is possible directly using the unsafe `atoi()` function.

- `atoi()` is unnecessary, as `strtol()` can be easily type-cast to either `int` or `short`.

<details>
<summary>View original slide 14</summary>

[Open PDF at slide 14](original_slides/Topic%207%20-%20Strings%20and%20File%20IO/Topic%207%20-%20Strings%2C%20Formating%2C%20and%20File%20IO.pdf#page=14)

![Original slide 14](assets/topic-07/014.jpg)

</details>

## Slide 15 — Historical Notes on Integer Sizes

To understand why there’s no `strtoi()` in the C standard library, we need some historical context.

- C was created in 1972, for 16-bit architectures. The original `int`s were also 16 bit.

- Shortly thereafter, 32-bit file systems became popular.

- At first, programmers used `int[2]` to bridge the processor / filesystem gap, but this was not the best solution.

- `long` was added as a native data type to C, despite needing multiple 16-bit CPU operations to simulate 32-bit arithmetic.

- Programmers realized they could increase resource efficiency by using `int` where they could get away with it, and `long` only if they really needed the extra bitwidth.

<details>
<summary>View original slide 15</summary>

[Open PDF at slide 15](original_slides/Topic%207%20-%20Strings%20and%20File%20IO/Topic%207%20-%20Strings%2C%20Formating%2C%20and%20File%20IO.pdf#page=15)

![Original slide 15](assets/topic-07/015.jpg)

</details>

## Slide 16 — Historical Notes on Integer Sizes (cont.)

- This prompted the addition of `short`, originally (and still) defined as 16 bits.

  - `int` was therefore freed up to mean “something convenient for performance”.

- Even by 1976, the code-base of C had become so large that changing the definitions of `short`, `int` and `long` was considered highly irresponsible.

- Under 32-bit architectures, `int` and `long` are the same size.

- Under 64-bit architectures, `long` was increased to 64 bits, but `int` remained at 32 bits.

  - In practice, `int` values rarely exceed 32 bits, so memory considerations became the performance bottleneck.

In short, for `strtol()`, `long int` did the job, and is easily castable to `int`, so nobody thought a `strtoi()` was necessary.

<details>
<summary>View original slide 16</summary>

[Open PDF at slide 16](original_slides/Topic%207%20-%20Strings%20and%20File%20IO/Topic%207%20-%20Strings%2C%20Formating%2C%20and%20File%20IO.pdf#page=16)

![Original slide 16](assets/topic-07/016.jpg)

</details>

## Slide 17 — Converting Things to Strings

Now that we know how to read numeric values from strings, the question remains, how do we write numeric values into strings?

- Trick Question! We’ve been doing this all along!

- `printf()` writes to `stdout`, but `snprintf()` writes to a specified memory address.

```c
int snprintf(char *str, size_t size, const char *format, ...);
```

- `str` is a pointer to the memory address the characters will be written to

- `size` sets a maximum number of characters to write.

  - Remember to leave enough space in both of the above for null termination!

- Every argument past the second is used precisely the same as `printf()`.

<details>
<summary>View original slide 17</summary>

[Open PDF at slide 17](original_slides/Topic%207%20-%20Strings%20and%20File%20IO/Topic%207%20-%20Strings%2C%20Formating%2C%20and%20File%20IO.pdf#page=17)

![Original slide 17](assets/topic-07/017.jpg)

</details>

## Slide 18 — Converting Things to Strings (cont.)

- The return value of `snprintf()` is the size of the format string after substitution.

  - Note, that this may be distinct from the size of the string written into memory.

  - This means that we can check to see if the string had to be truncated by comparing the input size to the output size.

```c
int i = 1337;
int size = (int)((ceil(log10(i))+1);
char *buffer = (char*) malloc(size*sizeof(char));
int j = snprintf(buffer, size, "%d", i);
if (j > size) {
  printf("Write operation was truncated!");
}
```

<details>
<summary>View original slide 18</summary>

[Open PDF at slide 18](original_slides/Topic%207%20-%20Strings%20and%20File%20IO/Topic%207%20-%20Strings%2C%20Formating%2C%20and%20File%20IO.pdf#page=18)

![Original slide 18](assets/topic-07/018.jpg)

</details>

## Slide 19 — String.h: Manipulation Tactics

![Slide 19 figure (foxtrot)](assets/topic-07/figures/foxtrot.jpg)

<details>
<summary>View original slide 19</summary>

[Open PDF at slide 19](original_slides/Topic%207%20-%20Strings%20and%20File%20IO/Topic%207%20-%20Strings%2C%20Formating%2C%20and%20File%20IO.pdf#page=19)

![Original slide 19](assets/topic-07/019.jpg)

</details>

## Slide 20 — Soliciting `strcpy()` to Switch String Spots

Have you ever wanted to copy a string? Well `strcpy()` and `strncpy()` are the functions for you!

```c
char *strcpy(char *s1, const char *s2);
char *strncpy(char *s1, const char *s2, size_t n);
```

- Both take the string stored at `s2` and copy it to `s1`.

- The extra argument in `strncpy()` is similar to `size` in `snprintf()`.

  - `strncpy()` will copy *at most* `n` characters.

  - This guards against buffer overflow, making `strncpy()` the “safe version” of `strcpy()`.

- Once again, *you* must make sure:

  - `s1` is large enough to contain `s2`

  - `n` takes null termination into account.

<details>
<summary>View original slide 20</summary>

[Open PDF at slide 20](original_slides/Topic%207%20-%20Strings%20and%20File%20IO/Topic%207%20-%20Strings%2C%20Formating%2C%20and%20File%20IO.pdf#page=20)

![Original slide 20](assets/topic-07/020.jpg)

</details>

## Slide 21 — Yet More Functions!

```c
char *strcat(char *s1, const char *s2);
char *strncat(char *s1, const char *s2, size_t n);
char *strerror(int errornum);
size_t strlen(const char *s);
```

- `strcat()` usage is similar to `strcpy()`

  - The null character terminating `s1` is overwritten with the first character of `s2`.

- `strerror()` accepts and error number, finds your computer / compiler’s corresponding error message, and returns it.

- `strlen()` accepts a string and produces the number of characters in it, null character excluded.

<details>
<summary>View original slide 21</summary>

[Open PDF at slide 21](original_slides/Topic%207%20-%20Strings%20and%20File%20IO/Topic%207%20-%20Strings%2C%20Formating%2C%20and%20File%20IO.pdf#page=21)

![Original slide 21](assets/topic-07/021.jpg)

</details>

## Slide 22 — My String’s Better Than Your String... `strcmp`

Ever needed to tell if two strings are the same string? Try `strcmp()` on for size!

```c
int strcmp(const char *s1, const char *s2);
int strncmp(const char *s1, const char *s2, size_t n);
```

- Inputs are the same as previously

- Compares the characters in each string sequentially and returns:

  - `0` if the strings are the same.

  - A value less than 0 if s1 is “less than” s2

  - A value greater than 0 if s1 is “greater than” s2.

- In this context, strings are ordered by the ASCII values of their characters, using alphabetization rules.

- This is known as **Lexographical Ordering.**

<details>
<summary>View original slide 22</summary>

[Open PDF at slide 22](original_slides/Topic%207%20-%20Strings%20and%20File%20IO/Topic%207%20-%20Strings%2C%20Formating%2C%20and%20File%20IO.pdf#page=22)

![Original slide 22](assets/topic-07/022.jpg)

</details>

## Slide 23 — Search, Destroy, and Tokenize

*Fig. 8.19 — Search functions of the string-handling library (part 1 of 2).*

| Function prototype | Description |
| --- | --- |
| `char *strchr(const char *s, int c);` | Locates the first occurrence of character `c` in string `s`. If `c` is found, a pointer to `c` in `s` is returned. Otherwise, a `NULL` pointer is returned. |
| `size_t strcspn(const char *s1, const char *s2);` | Determines and returns the length of the initial segment of string `s1` consisting of characters not contained in string `s2`. |
| `size_t strspn(const char *s1, const char *s2);` | Determines and returns the length of the initial segment of string `s1` consisting only of characters contained in string `s2`. |
| `char *strpbrk(const char *s1, const char *s2);` | Locates the first occurrence in string `s1` of any character in string `s2`. If a character from string `s2` is found, a pointer to the character in string `s1` is returned. Otherwise, a `NULL` pointer is returned. |
| `char *strrchr(const char *s, int c);` | Locates the last occurrence of `c` in string `s`. If `c` is found, a pointer to `c` in `s` is returned. Otherwise, a `NULL` pointer is returned. |

[View the source figure](assets/topic-07/figures/search1.png)

<details>
<summary>View original slide 23</summary>

[Open PDF at slide 23](original_slides/Topic%207%20-%20Strings%20and%20File%20IO/Topic%207%20-%20Strings%2C%20Formating%2C%20and%20File%20IO.pdf#page=23)

![Original slide 23](assets/topic-07/023.jpg)

</details>

## Slide 24 — Search, Destroy, and Tokenize (cont.)

*Fig. 8.19 — Search functions of the string-handling library (part 2 of 2).*

| Function prototype | Description |
| --- | --- |
| `char *strstr(const char *s1, const char *s2);` | Locates the first occurrence in string `s1` of string `s2`. If the string is found, a pointer to the string in `s1` is returned. Otherwise, a `NULL` pointer is returned. |
| `char *strtok(char *s1, const char *s2);` | A sequence of calls to `strtok` breaks string `s1` into tokens (logical pieces such as words in a line of text) separated by characters contained in string `s2`. The first call contains `s1` as the first argument, and subsequent calls to continue tokenizing the same string contain `NULL` as the first argument. A pointer to the current token is returned by each call. If there are no more tokens when the function is called, `NULL` is returned. |

[View the source figure](assets/topic-07/figures/search2.png)

<details>
<summary>View original slide 24</summary>

[Open PDF at slide 24](original_slides/Topic%207%20-%20Strings%20and%20File%20IO/Topic%207%20-%20Strings%2C%20Formating%2C%20and%20File%20IO.pdf#page=24)

![Original slide 24](assets/topic-07/024.jpg)

</details>

## Slide 25 — A Table with Equivalent Python Operations

| C function   | Rough Python Equivalent  |
|:-------------|:------------------------:|
| `strtol()`   |     `int(myString)`      |
| `snprintf()` |       `str(myInt)`       |
| `strcpy()`   |   `copy.deepcopy(foo)`   |
| `strcat()`   |       `foo + bar`        |
| `strlen()`   |        `len(foo)`        |
| `strcmp()`   | \[`==`, `<`, `>`, etc.\] |
| `strchr()`   |     `foo.index(bar)`     |
| `strtok()`   |     `foo.split(bar)`     |

<details>
<summary>View original slide 25</summary>

[Open PDF at slide 25](original_slides/Topic%207%20-%20Strings%20and%20File%20IO/Topic%207%20-%20Strings%2C%20Formating%2C%20and%20File%20IO.pdf#page=25)

![Original slide 25](assets/topic-07/025.jpg)

</details>

## Slide 26 — Surely This is Generalizable.

Given that in C, data types as a concept are somewhat ephemeral, it should be the case that the above operations on `char*`s should be reasonably generalizable.

- `string.h` contains a set of memory operations which are highly similar to the operations on strings previously discussed.

- Rather than accepting and returning `char*` pointers, these functions use `void*` pointers.

<details>
<summary>View original slide 26</summary>

[Open PDF at slide 26](original_slides/Topic%207%20-%20Strings%20and%20File%20IO/Topic%207%20-%20Strings%2C%20Formating%2C%20and%20File%20IO.pdf#page=26)

![Original slide 26](assets/topic-07/026.jpg)

</details>

## Slide 27 — Search, Destroy, and Tokenize (cont.)

*Fig. 8.27 — Memory functions of the string-handling library (part 1 of 2).*

| Function prototype | Function description |
| --- | --- |
| `void *memcpy(void *s1, const void *s2, size_t n);` | Copies `n` bytes from the object pointed to by `s2` into the object pointed to by `s1`. A pointer to the resulting object is returned. |
| `void *memmove(void *s1, const void *s2, size_t n);` | Copies `n` bytes from the object pointed to by `s2` into the object pointed to by `s1`. The copy is performed as if the bytes were first copied from the object pointed to by `s2` into a temporary array and then from the temporary array into the object pointed to by `s1`. A pointer to the resulting object is returned. |
| `int memcmp(const void *s1, const void *s2, size_t n);` | Compares the first `n` bytes of the objects pointed to by `s1` and `s2`. The function returns 0, less than 0 or greater than 0 if `s1` is equal to, less than or greater than `s2`. |
| `void *memchr(const void *s, int c, size_t n);` | Locates the first occurrence of `c` (converted to `unsigned char`) in the first `n` bytes of the object pointed to by `s`. If `c` is found, a pointer to `c` in the object is returned. Otherwise, `NULL` is returned. |

[View the source figure](assets/topic-07/figures/mem1.png)

<details>
<summary>View original slide 27</summary>

[Open PDF at slide 27](original_slides/Topic%207%20-%20Strings%20and%20File%20IO/Topic%207%20-%20Strings%2C%20Formating%2C%20and%20File%20IO.pdf#page=27)

![Original slide 27](assets/topic-07/027.jpg)

</details>

## Slide 28 — Search, Destroy, and Tokenize (cont.)

*Fig. 8.27 — Memory functions of the string-handling library (part 2 of 2).*

| Function prototype | Function description |
| --- | --- |
| `void *memset(void *s, int c, size_t n);` | Copies `c` (converted to `unsigned char`) into the first `n` bytes of the object pointed to by `s`. A pointer to the result is returned. |

[View the source figure](assets/topic-07/figures/mem2.png)

<details>
<summary>View original slide 28</summary>

[Open PDF at slide 28](original_slides/Topic%207%20-%20Strings%20and%20File%20IO/Topic%207%20-%20Strings%2C%20Formating%2C%20and%20File%20IO.pdf#page=28)

![Original slide 28](assets/topic-07/028.jpg)

</details>

## Slide 29 — Formatting: What can’t it do?

Up to this point, we have only breifly touched on the advanced features of the string formatting tag `%`. We will discuss the following features:

- Rounding of floating point numbers, and displaying a specified number of decimal places.

- Aligning columns of numbers

- Right and Left Justification of outputs

- Exponential formats for floating point numbers

- Fixed field widths for various data types

All of the format specifiers we are about to discuss are used in `printf()`, `scanf()` and their cousins.

<details>
<summary>View original slide 29</summary>

[Open PDF at slide 29](original_slides/Topic%207%20-%20Strings%20and%20File%20IO/Topic%207%20-%20Strings%2C%20Formating%2C%20and%20File%20IO.pdf#page=29)

![Original slide 29](assets/topic-07/029.jpg)

</details>

## Slide 30 — Format Specifiers for Integer Formats

*Fig. 9.1 — Integer conversion specifiers.*

| Conversion specifier | Description |
| --- | --- |
| `d` | Display as a signed decimal integer. |
| `i` | Display as a signed decimal integer. The `i` and `d` specifiers are different when used with `scanf`. |
| `o` | Display as an unsigned octal integer. |
| `u` | Display as an unsigned decimal integer. |
| `x` or `X` | Display as an unsigned hexadecimal integer. `X` causes the digits `0`–`9` and the uppercase letters `A`–`F` to be used in the display and `x` causes the digits `0`–`9` and the lowercase letters `a`–`f` to be used in the display. |
| `h`, `l` or `ll` (letter “ell”) | Place before any integer conversion specifier to indicate that a `short`, `long` or `long long` integer is displayed, respectively. These are called length modifiers. |

[View the source figure](assets/topic-07/figures/integers.png)

<details>
<summary>View original slide 30</summary>

[Open PDF at slide 30](original_slides/Topic%207%20-%20Strings%20and%20File%20IO/Topic%207%20-%20Strings%2C%20Formating%2C%20and%20File%20IO.pdf#page=30)

![Original slide 30](assets/topic-07/030.jpg)

</details>

## Slide 31 — Printing Integers in Various Ways

*Fig. 9.2 — Using the integer conversion specifiers (part 1 of 2).*

```c
// Fig. 9.2: fig09_02.c
// Using the integer conversion specifiers
#include <stdio.h>

int main(void)
{
   printf("%d\n", 455);
   printf("%i\n", 455); // i same as d in printf
   printf("%d\n", +455); // plus sign does not print
   printf("%d\n", -455); // minus sign prints
   printf("%hd\n", 32000);
   printf("%ld\n", 2000000000L); // L suffix makes literal a long int
   printf("%o\n", 455); // octal
   printf("%u\n", 455);
   printf("%u\n", -455);
   printf("%x\n", 455); // hexadecimal with lowercase letters
   printf("%X\n", 455); // hexadecimal with uppercase letters
}
```

[View the source figure](assets/topic-07/figures/intexample1.png)

<details>
<summary>View original slide 31</summary>

[Open PDF at slide 31](original_slides/Topic%207%20-%20Strings%20and%20File%20IO/Topic%207%20-%20Strings%2C%20Formating%2C%20and%20File%20IO.pdf#page=31)

![Original slide 31](assets/topic-07/031.jpg)

</details>

## Slide 32 — Printing Integers in Various Ways (cont.)

*Fig. 9.2 — Using the integer conversion specifiers (part 2 of 2).*

```text
455
455
455
-455
32000
2000000000
707
455
4294966841
1c7
1C7
```

[View the source figure](assets/topic-07/figures/intexample2.png)

Things of note:

- The literal `2000000000L` is cast as a `long int` with the suffix `L`.

- A negative number, interpreted as an unsigned integer, is very large!

  - This is because negative numbers are stored using **Two’s Complement**, which we’ll be discussing soon.

<details>
<summary>View original slide 32</summary>

[Open PDF at slide 32](original_slides/Topic%207%20-%20Strings%20and%20File%20IO/Topic%207%20-%20Strings%2C%20Formating%2C%20and%20File%20IO.pdf#page=32)

![Original slide 32](assets/topic-07/032.jpg)

</details>

## Slide 33 — Printing Floating Point Numbers

*Fig. 9.3 — Floating-point conversion specifiers.*

| Conversion specifier | Description |
| --- | --- |
| `e` or `E` | Display a floating-point value in exponential notation. |
| `f` or `F` | Display floating-point values in fixed-point notation (`F` is supported in the Microsoft Visual C++ compiler in Visual Studio 2015 and higher). |
| `g` or `G` | Display a floating-point value in either the floating-point form `f` or the exponential form `e` (or `E`), based on the magnitude of the value. |
| `L` | Place before any floating-point conversion specifier to indicate that a `long double` floating-point value should be displayed. |

[View the source figure](assets/topic-07/figures/floats.png)

<details>
<summary>View original slide 33</summary>

[Open PDF at slide 33](original_slides/Topic%207%20-%20Strings%20and%20File%20IO/Topic%207%20-%20Strings%2C%20Formating%2C%20and%20File%20IO.pdf#page=33)

![Original slide 33](assets/topic-07/033.jpg)

</details>

## Slide 34 — Example Floats

*Fig. 9.4 — Using the floating-point conversion specifiers.*

```c
// Fig. 9.4: fig09_04.c
// Using the floating-point conversion specifiers
#include <stdio.h>

int main(void)
{
   printf("%e\n", 1234567.89);
   printf("%e\n", +1234567.89); // plus does not print
   printf("%e\n", -1234567.89); // minus prints
   printf("%E\n", 1234567.89);
   printf("%f\n", 1234567.89); // six digits to right of decimal point
   printf("%g\n", 1234567.89); // prints with lowercase e
   printf("%G\n", 1234567.89); // prints with uppercase E
}
```

```text
1.234568e+006
1.234568e+006
-1.234568e+006
1.234568E+006
1234567.890000
1.23457e+006
1.23457E+006
```

[View the source figure](assets/topic-07/figures/floatsexample.png)

<details>
<summary>View original slide 34</summary>

[Open PDF at slide 34](original_slides/Topic%207%20-%20Strings%20and%20File%20IO/Topic%207%20-%20Strings%2C%20Formating%2C%20and%20File%20IO.pdf#page=34)

![Original slide 34](assets/topic-07/034.jpg)

</details>

## Slide 35 — Floating Some Ideas...

- `e` and `f` show six digits of precision by default.

- `f` will always print at least one digit to the left of the decimal point.

- `g` will select `e` if the exponent would be greater than the specified precision (default 6) or less than -4, and `f` otherwise.

- `g` does not print trailing zeroes.

- `e` and `g` display *rounded* values, `f` displays *truncated* values.

Random Trivia: You can print the `%` character with either `%%`. Note that `\ %` doesn’t work.

<details>
<summary>View original slide 35</summary>

[Open PDF at slide 35](original_slides/Topic%207%20-%20Strings%20and%20File%20IO/Topic%207%20-%20Strings%2C%20Formating%2C%20and%20File%20IO.pdf#page=35)

![Original slide 35](assets/topic-07/035.jpg)

</details>

## Slide 36 — Working with Field Widths

Ever been bummed out because getting C to print a table of values with properly aligned numbers is hard? Fear no more!

- Inserting an integer value between the `%` character and the format specifier sets the **field width**.

- Data will normally be *right justified* within this field.

- Field widths may be used with all format specifiers.

- If your field width is too narrow for your data, that data will “overhang” the specified width, rather than being truncated.

<details>
<summary>View original slide 36</summary>

[Open PDF at slide 36](original_slides/Topic%207%20-%20Strings%20and%20File%20IO/Topic%207%20-%20Strings%2C%20Formating%2C%20and%20File%20IO.pdf#page=36)

![Original slide 36](assets/topic-07/036.jpg)

</details>

## Slide 37 — Field Widths, Baby

*Fig. 9.8 — Right justifying integers in a field (part 1 of 2).*

```c
// Fig. 9.8: fig09_08.c
// Right justifying integers in a field
#include <stdio.h>

int main(void)
{
   printf("%4d\n", 1);
   printf("%4d\n", 12);
   printf("%4d\n", 123);
   printf("%4d\n", 1234);
   printf("%4d\n\n", 12345);

   printf("%4d\n", -1);
   printf("%4d\n", -12);
   printf("%4d\n", -123);
   printf("%4d\n", -1234);
   printf("%4d\n", -12345);
}
```

[View the source figure](assets/topic-07/figures/width.png)

<details>
<summary>View original slide 37</summary>

[Open PDF at slide 37](original_slides/Topic%207%20-%20Strings%20and%20File%20IO/Topic%207%20-%20Strings%2C%20Formating%2C%20and%20File%20IO.pdf#page=37)

![Original slide 37](assets/topic-07/037.jpg)

</details>

## Slide 38 — Field Widths, Baby (cont.)

*Fig. 9.8 — Right justifying integers in a field (part 2 of 2).*

```text
   1
  12
 123
1234
12345

  -1
 -12
-123
-1234
-12345
```

[View the source figure](assets/topic-07/figures/width2.png)

<details>
<summary>View original slide 38</summary>

[Open PDF at slide 38](original_slides/Topic%207%20-%20Strings%20and%20File%20IO/Topic%207%20-%20Strings%2C%20Formating%2C%20and%20File%20IO.pdf#page=38)

![Original slide 38](assets/topic-07/038.jpg)

</details>

## Slide 39 — Field Widths with Precision

We can specify various things for different data types using the `.X` format tag.

- When applied to `int`s, leading zeros are included instead of spaces, to fill the field width.

- When applied to `float`s, this controls the number of decimal places that are displayed (i.e., the precision).

- When applied to strings, this sets the number of characters to display. The rest of the string will be truncated.

  - The `%s` tag looks for a terminating null character.

  - If you aren’t careful, `% s` can produce a segfault!

  - Using `% s` instead of `% c` by mistake can also cause this.

  - Specifying a field width is an effective countermeasure against a non-null-terminated string.

<details>
<summary>View original slide 39</summary>

[Open PDF at slide 39](original_slides/Topic%207%20-%20Strings%20and%20File%20IO/Topic%207%20-%20Strings%2C%20Formating%2C%20and%20File%20IO.pdf#page=39)

![Original slide 39](assets/topic-07/039.jpg)

</details>

## Slide 40 — Let’s be Precise About This!

*Fig. 9.9 — Printing integers, floating-point numbers and strings with precisions (part 1 of 2).*

```c
// Fig. 9.9: fig09_09.c
// Printing integers, floating-point numbers and strings with precisions
#include <stdio.h>

int main(void)
{
   puts("Using precision for integers");
   int i = 873; // initialize int i
   printf("\t%.4d\n\t%.9d\n\n", i, i);

   puts("Using precision for floating-point numbers");
   double f = 123.94536; // initialize double f
   printf("\t%.3f\n\t%.3e\n\t%.3g\n\n", f, f, f);

   puts("Using precision for strings");
   char s[] = "Happy Birthday"; // initialize char array s
   printf("\t%.11s\n", s);
}
```

[View the source figure](assets/topic-07/figures/prec.png)

<details>
<summary>View original slide 40</summary>

[Open PDF at slide 40](original_slides/Topic%207%20-%20Strings%20and%20File%20IO/Topic%207%20-%20Strings%2C%20Formating%2C%20and%20File%20IO.pdf#page=40)

![Original slide 40](assets/topic-07/040.jpg)

</details>

## Slide 41 — Let’s be Precise About This! (cont.)

*Fig. 9.9 — Printing integers, floating-point numbers and strings with precisions (part 2 of 2).*

```text
Using precision for integers
        0873
        000000873

Using precision for floating-point numbers
        123.945
        1.239e+002
        124

Using precision for strings
        Happy Birth
```

[View the source figure](assets/topic-07/figures/prec2.png)

Field widths and precisions may be used together!

```c
printf("%9.6f", 123.456789);
```

```text
__123.456
```

(The underscores above were added to visualize the spaces)

<details>
<summary>View original slide 41</summary>

[Open PDF at slide 41](original_slides/Topic%207%20-%20Strings%20and%20File%20IO/Topic%207%20-%20Strings%2C%20Formating%2C%20and%20File%20IO.pdf#page=41)

![Original slide 41](assets/topic-07/041.jpg)

</details>

## Slide 42 — Various Options

In addition, there are a number of flags that may be included to modify print format.

*Fig. 9.10 — Format-control-string flags.*

| Flag | Description |
| --- | --- |
| `-` (minus sign) | Left justify the output within the specified field. |
| `+` | Display a plus sign preceding positive values and a minus sign preceding negative values. |
| *space* | Print a space before a positive value not printed with the `+` flag. |
| `#` | Prefix `0` to the output value when used with the octal conversion specifier `o`. Prefix `0x` or `0X` to the output value when used with the hexadecimal conversion specifiers `x` or `X`. Force a decimal point for a floating-point number printed with `e`, `E`, `f`, `g` or `G` that does not contain a fractional part. (Normally the decimal point is printed only if a digit follows it.) For `g` and `G` specifiers, trailing zeros are not eliminated. |
| `0` (zero) | Pad a field with leading zeros. |

[View the source figure](assets/topic-07/figures/flags.png)

<details>
<summary>View original slide 42</summary>

[Open PDF at slide 42](original_slides/Topic%207%20-%20Strings%20and%20File%20IO/Topic%207%20-%20Strings%2C%20Formating%2C%20and%20File%20IO.pdf#page=42)

![Original slide 42](assets/topic-07/042.jpg)

</details>

## Slide 43 — Selective Hearing Using `scanf()`

We can also use format options to modify our inputs.

- If we wish only to read specified characters, we may use a **scan set**, using square braces.

  - The formatter will stop at the first element not in the scan set.

- The scan set may be inverted by making the `^` character the first element of the scan set.

Sometimes the string you are reading will contain characters that can be safely skipped.

- The format specifier option `*` tells scanf() to skip the assignment proceedure for the specified format tag.

- This may be used in combination with other options to specify the type and number of characters to be skipped.

<details>
<summary>View original slide 43</summary>

[Open PDF at slide 43](original_slides/Topic%207%20-%20Strings%20and%20File%20IO/Topic%207%20-%20Strings%2C%20Formating%2C%20and%20File%20IO.pdf#page=43)

![Original slide 43](assets/topic-07/043.jpg)

</details>

## Slide 44 — Selective Hearing Using `scanf()` (cont.)

*Fig. 9.21 — Using a scan set.*

```c
// Fig. 9.21: fig09_21.c
// Using a scan set
#include <stdio.h>

// function main begins program execution
int main(void)
{
   char z[9]; // define array z

   printf("%s", "Enter string: ");
   scanf("%8[aeiou]", z); // search for set of characters

   printf("The input was \"%s\"\n", z);
}
```

```text
Enter string: ooeeooahah
The input was "ooeeooa"
```

[View the source figure](assets/topic-07/figures/scanset.png)

<details>
<summary>View original slide 44</summary>

[Open PDF at slide 44](original_slides/Topic%207%20-%20Strings%20and%20File%20IO/Topic%207%20-%20Strings%2C%20Formating%2C%20and%20File%20IO.pdf#page=44)

![Original slide 44](assets/topic-07/044.jpg)

</details>

## Slide 45 — Discarding Characters Using `scanf()`

*Fig. 9.24 — Reading and discarding characters from the input stream.*

```c
// Fig. 9.24: fig09_24.c
// Reading and discarding characters from the input stream
#include <stdio.h>

int main(void)
{
   int month = 0;
   int day = 0;
   int year = 0;
   printf("%s", "Enter a date in the form mm-dd-yyyy: ");
   scanf("%d%*c%d%*c%d", &month, &day, &year);
   printf("month = %d  day = %d  year = %d\n\n", month, day, year);

   printf("%s", "Enter a date in the form mm/dd/yyyy: ");
   scanf("%d%*c%d%*c%d", &month, &day, &year);
   printf("month = %d  day = %d  year = %d\n", month, day, year);
}
```

```text
Enter a date in the form mm-dd-yyyy: 11-18-2012
month = 11  day = 18  year = 2012

Enter a date in the form mm/dd/yyyy: 11/18/2012
month = 11  day = 18  year = 2012
```

[View the source figure](assets/topic-07/figures/wildcard.png)

<details>
<summary>View original slide 45</summary>

[Open PDF at slide 45](original_slides/Topic%207%20-%20Strings%20and%20File%20IO/Topic%207%20-%20Strings%2C%20Formating%2C%20and%20File%20IO.pdf#page=45)

![Original slide 45](assets/topic-07/045.jpg)

</details>

## Slide 46 — Remember Kids, Don’t Drink and Code!

![Slide 46 figure (comments)](assets/topic-07/figures/comments.png)

<details>
<summary>View original slide 46</summary>

[Open PDF at slide 46](original_slides/Topic%207%20-%20Strings%20and%20File%20IO/Topic%207%20-%20Strings%2C%20Formating%2C%20and%20File%20IO.pdf#page=46)

![Original slide 46](assets/topic-07/046.jpg)

</details>

## Slide 47 — File Operations

The following five functions are the essential operations for reading from and writing to files.

- `fopen()`, `fclose()`, `fscanf()`, `fread()`, `fwrite()`, `fprintf`, `feof()`

Using these files requires knowledge of the `FILE` structure, which is defined in `<stdio.h>`. Think of it as a structure containing all the inforation relevant to a file that is currently being streamed.

- It will probably make more sense when we cover `struct` next week.

- This section assumes you at least vaguely remember how to do this in python.

<details>
<summary>View original slide 47</summary>

[Open PDF at slide 47](original_slides/Topic%207%20-%20Strings%20and%20File%20IO/Topic%207%20-%20Strings%2C%20Formating%2C%20and%20File%20IO.pdf#page=47)

![Original slide 47](assets/topic-07/047.jpg)

</details>

## Slide 48 — `fopen()` for business!

Opening a file stream requires an invokation of `fopen()`.

```c
FILE *fopen(const char *filename, const char *mode);
```

- As you may expect, `filename` is a string, containing the name of the file to be opened.

  - The file may be specified by either absolute or relative addressing.

- `mode` is a string specifying, among other things, whether the file will be opened in read or write mode.

- The output of this function is a `FILE` pointer to the data stream object. You don’t have to worry about direct manipulation of this pointer, it is only interacted with via the file operation functions.

<details>
<summary>View original slide 48</summary>

[Open PDF at slide 48](original_slides/Topic%207%20-%20Strings%20and%20File%20IO/Topic%207%20-%20Strings%2C%20Formating%2C%20and%20File%20IO.pdf#page=48)

![Original slide 48](assets/topic-07/048.jpg)

</details>

## Slide 49 — Modus Operandi

*Fig. 11.5 — File opening modes (part 1 of 2).*

| Mode | Description |
| --- | --- |
| `r` | Open an existing file for reading. |
| `w` | Create a file for writing. If the file already exists, discard the current contents. |
| `a` | Open or create a file for writing at the end of the file (write operations append data to the file). |
| `r+` | Open an existing file for update (reading and writing). |
| `w+` | Create a file for reading and writing. If the file already exists, discard the current contents. |
| `a+` | Open or create a file for reading and updating. All writing is done at the end of the file (write operations append data to the file). |

[View the source figure](assets/topic-07/figures/modes.png)

<details>
<summary>View original slide 49</summary>

[Open PDF at slide 49](original_slides/Topic%207%20-%20Strings%20and%20File%20IO/Topic%207%20-%20Strings%2C%20Formating%2C%20and%20File%20IO.pdf#page=49)

![Original slide 49](assets/topic-07/049.jpg)

</details>

## Slide 50 — `fclose()` but no cigar!

Just as a dynamically allocated pointer needs to be freed when it is no longer needed, a file stream must be closed when you’re finished with it.

```c
int fclose(FILE *stream)
```

- This one’s pretty straightforward. Takes the file stream as an argument.

- Returns 0 on success, EOF on failure.

<details>
<summary>View original slide 50</summary>

[Open PDF at slide 50](original_slides/Topic%207%20-%20Strings%20and%20File%20IO/Topic%207%20-%20Strings%2C%20Formating%2C%20and%20File%20IO.pdf#page=50)

![Original slide 50](assets/topic-07/050.jpg)

</details>

## Slide 51 — `fscanf()` is difficult to write a pun for...

If you want to treat your file like you are reading information from `stdin`, consider using `fscanf()` and `fprintf()`.

```c
int fscanf(FILE *stream, const char *format, ...)
```

- While the first argument is the file stream we are reading from, the rest of the arguments are used exactly like `scanf()`.

- The return value is the number of input items successfully matched and assigned.

  - i.e., the number of format specifiers in the format string that were successful.

<details>
<summary>View original slide 51</summary>

[Open PDF at slide 51](original_slides/Topic%207%20-%20Strings%20and%20File%20IO/Topic%207%20-%20Strings%2C%20Formating%2C%20and%20File%20IO.pdf#page=51)

![Original slide 51](assets/topic-07/051.jpg)

</details>

## Slide 52 — `fprintf()` is equally difficult to write a pun for...

```c
int fprintf(FILE *stream, const char *format, ...)
```

- Writes characters into a file in exactly the manner you would expect.

- First argument is the filestream.

- Returns the number of characters written if successful, and a negative number upon failure.

- nuff said.

<details>
<summary>View original slide 52</summary>

[Open PDF at slide 52](original_slides/Topic%207%20-%20Strings%20and%20File%20IO/Topic%207%20-%20Strings%2C%20Formating%2C%20and%20File%20IO.pdf#page=52)

![Original slide 52](assets/topic-07/052.jpg)

</details>

## Slide 53 — `fread()` any good books lately?

If repeatedly invoking `fscanf()` isn’t your style, perhaps you’d prefer writing chunks of files directly into arrays?

```c
size_t fread(void *ptr, size_t size, size_t nmemb, FILE *stream)
```

- `ptr` is a pointer to the memory block you’re writing to. It needs to be at least as big as `size*nmemb`

- `size` is the size in bytes of each element to be read.

  - So, using `sizeof()` would be a good idea!

- `nmemb` is the number of elements to read, each the size of `size`.

- `stream` is, of course, the file stream.

- `fread()` returns the total number of elements successfully read.

<details>
<summary>View original slide 53</summary>

[Open PDF at slide 53](original_slides/Topic%207%20-%20Strings%20and%20File%20IO/Topic%207%20-%20Strings%2C%20Formating%2C%20and%20File%20IO.pdf#page=53)

![Original slide 53](assets/topic-07/053.jpg)

</details>

## Slide 54 — `fwrite()` me like one of your french girls

And in reverse...

```c
size_t fwrite(const void *ptr, size_t size, size_t nmemb, FILE *stream)
```

- `ptr` is a pointer to the array of elements to be written.

- `size` is the size, in bytes, of each element of `ptr`

- `nmemb` is the number of elements to be written.

- `stream` is, obviously, our old friend the file stream.

- `fwrite()` returns the total number of elements successfully written to the file stream.

<details>
<summary>View original slide 54</summary>

[Open PDF at slide 54](original_slides/Topic%207%20-%20Strings%20and%20File%20IO/Topic%207%20-%20Strings%2C%20Formating%2C%20and%20File%20IO.pdf#page=54)

![Original slide 54](assets/topic-07/054.jpg)

</details>

## Slide 55 — `feof()` World Cup!

So all this reading from files is fine, but how do we know when we’re finished?

```c
int feof(FILE *stream)
```

- `feof()` tests to see if the file stream has reached the end of the file.

- Input is the file stream (naturally)

- Output is non-zero if the end of the file has been reached, zero otherwise.

<details>
<summary>View original slide 55</summary>

[Open PDF at slide 55](original_slides/Topic%207%20-%20Strings%20and%20File%20IO/Topic%207%20-%20Strings%2C%20Formating%2C%20and%20File%20IO.pdf#page=55)

![Original slide 55](assets/topic-07/055.jpg)

</details>

## Slide 56 — An Example!

*Fig. 11.6 — Reading and printing a sequential file (part 1 of 2).*

[Related C source in `example/`](../example/Topic%207%20-%20Strings%20and%20File%20IO/fig11_06.c)

```c
// Fig. 11.6: fig11_06.c
// Reading and printing a sequential file
#include <stdio.h>

int main(void)
{
   FILE *cfPtr; // cfPtr = clients.txt file pointer

   // fopen opens file; exits program if file cannot be opened
   if ((cfPtr = fopen("clients.txt", "r")) == NULL) {
      puts("File could not be opened");
   }
   else { // read account, name and balance from file
      unsigned int account; // account number
      char name[30]; // account name
      double balance; // account balance

      printf("%-10s%-13s%s\n", "Account", "Name", "Balance");
      fscanf(cfPtr, "%d%29s%lf", &account, name, &balance);
```

[View the source figure](assets/topic-07/figures/ioex.png)

<details>
<summary>View original slide 56</summary>

[Open PDF at slide 56](original_slides/Topic%207%20-%20Strings%20and%20File%20IO/Topic%207%20-%20Strings%2C%20Formating%2C%20and%20File%20IO.pdf#page=56)

![Original slide 56](assets/topic-07/056.jpg)

</details>

## Slide 57 — An Example! (cont.)

*Fig. 11.6 — Reading and printing a sequential file (part 2 of 2).*

```c
      // while not end of file
      while (!feof(cfPtr)) {
         printf("%-10d%-13s%7.2f\n", account, name, balance);
         fscanf(cfPtr, "%d%29s%lf", &account, name, &balance);
      }

      fclose(cfPtr); // fclose closes the file
   }
}
```

```text
Account   Name         Balance
100       Jones          24.98
200       Doe           345.67
300       White           0.00
400       Stone         -42.16
500       Rich          224.62
```

[View the source figure](assets/topic-07/figures/ioex2.png)

*Cue Demo!*

<details>
<summary>View original slide 57</summary>

[Open PDF at slide 57](original_slides/Topic%207%20-%20Strings%20and%20File%20IO/Topic%207%20-%20Strings%2C%20Formating%2C%20and%20File%20IO.pdf#page=57)

![Original slide 57](assets/topic-07/057.jpg)

</details>

## Slide 58 — The Last Slide Comic

![Slide 58 figure (uncomfortable)](assets/topic-07/figures/uncomfortable.png)

<details>
<summary>View original slide 58</summary>

[Open PDF at slide 58](original_slides/Topic%207%20-%20Strings%20and%20File%20IO/Topic%207%20-%20Strings%2C%20Formating%2C%20and%20File%20IO.pdf#page=58)

![Original slide 58](assets/topic-07/058.jpg)

</details>
