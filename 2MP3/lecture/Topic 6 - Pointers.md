# Topic 6 - Pointers

[Original PDF](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf) · [Source examples](../example/Topic%206%20-%20Pointers/)

Slide numbers match the original PDF. Code and formulas follow the lecture source.

## Slide 1 — Title page

SFWRENG 2MP3 - Programming for Mechatronics

**Topic 6 - Pointers**\
NCC Moore\
McMaster University\
Fall 2020

Adapted from Chapter 7 of C: How to Program 8th ed., Deitel & Deitel

<details>
<summary>View original slide 1</summary>

[Open PDF at slide 1](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf#page=1)

![Original slide 1](assets/topic-06/001.jpg)

</details>

## Slide 2 — Contents

- Working with Pointers

- Pointer Operations!

- Base Systems

- The Wonderful World of Passing by Reference

- Pointer Expressions and Arithmetic

- Pointers to Functions

- Dynamic Memory Allocation

<details>
<summary>View original slide 2</summary>

[Open PDF at slide 2](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf#page=2)

![Original slide 2](assets/topic-06/002.jpg)

</details>

## Slide 3 — Pointers in C

![Slide 3 figure (DCPointers)](assets/topic-06/figures/dcpointers.png)\
"When a wise man points at the moon\
the imbecile examines the finger"\
– A person a lot of quotes get attributed to –

<details>
<summary>View original slide 3</summary>

[Open PDF at slide 3](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf#page=3)

![Original slide 3](assets/topic-06/003.jpg)

</details>

## Slide 4 — So what the heck’s a pointer and why should I care?

Pointers are one of the most powerful constructs in C.

- A **pointer** is a variable whose value is a **memory address**.

- Where most variables directly reference the value stored at some position in memory, pointers are **indirect references**.

- In this set of slides we’re going to talk about:

  - Pointer Data Types

  - Pointer Operations

  - Applications of Pointers

<details>
<summary>View original slide 4</summary>

[Open PDF at slide 4](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf#page=4)

![Original slide 4](assets/topic-06/004.jpg)

</details>

## Slide 5 — Pointerization!

A pointer is not declared as a new datatype, but as a modifier to existing data types.

```c
int* ptr;
```

The `*` character indicates that `ptr` is an **integer pointer**.

- This is to say, `ptr` points to a segment of memory the size of an `int`.

The `*` character may be applied to either the data type or the identifier itself:

```c
int *countPtr, count;
```

- `*` only pointerizes `countPtr` in this example.

- If `*` were applied to `int`, `countPtr` would still be the only variable that was pointerized.

<details>
<summary>View original slide 5</summary>

[Open PDF at slide 5](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf#page=5)

![Original slide 5](assets/topic-06/005.jpg)

</details>

## Slide 6 — In Blue Block-o-vision...

![Slide 6 figure (tba)](assets/topic-06/figures/tba.png)

<details>
<summary>View original slide 6</summary>

[Open PDF at slide 6](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf#page=6)

![Original slide 6](assets/topic-06/006.jpg)

</details>

## Slide 7 — Pointer Facts

- You can create a pointer out of *any* datatype, including custom ones.

- `*` means something different when you’re not declaring a pointer... *it’s not part of the identifier!*

- Since pointers are a more direct manipulation of memory, you can squeeze out some efficiencies by squeezing in some pointers!

Stylistic Points

- To avoid the confusion on the previous slide, it’s better to declare pointers and direct variables on separate lines.

- Putting some indication that a variable is a pointer in the identifier is a good way to be able to tell which variables are pointers later on.

<details>
<summary>View original slide 7</summary>

[Open PDF at slide 7](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf#page=7)

![Original slide 7](assets/topic-06/007.jpg)

</details>

## Slide 8 — Initial Pointing

Like a lot of things in C, uninitialized pointers contain junk data.

- A pointer will initially point to a random memory cell!

- Pointers should be initialized to either 0, `NULL` or a value that makes sense.

  - `NULL` is a **symbolic constant**, which is defined in a number of header files (such as `stdio.h` and ` stddef.h`)

  - `NULL` is the same thing as zero, but it’s preferred for stylistic reasons.

```c
int* ptr = NULL;
if (ptr != NULL) {
  // do stuff
}
```

<details>
<summary>View original slide 8</summary>

[Open PDF at slide 8](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf#page=8)

![Original slide 8](assets/topic-06/008.jpg)

</details>

## Slide 9 — We’ve done the nouns, here come the verbs...

Now we know how to store a memory address, but what good is it if we have no addresses to store?

- Memory Adresses are accessed using `&`, the “address of” operator.

- Applied to any identifier, it returns the physical memory address of that identifier.

- This includes pointers!

```c
int y = 5;
int* yPtr;
// store the address of y in yPtr
yPtr = &y;
```

<details>
<summary>View original slide 9</summary>

[Open PDF at slide 9](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf#page=9)

![Original slide 9](assets/topic-06/009.jpg)

</details>

## Slide 10 — Address of Operator in Box-O-Vision

![Slide 10 figure (tbb)](assets/topic-06/figures/tbb.png)

<details>
<summary>View original slide 10</summary>

[Open PDF at slide 10](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf#page=10)

![Original slide 10](assets/topic-06/010.jpg)

</details>

## Slide 11 — Dereferencing for Fun and Profit

The inverse operation of `&` is **pointer dereferencing**

- This is a little confusing, but it’s `*`.

- Also, the formatter for pointers is `%p`.

```c
int y = 5;
int* yPtr;
// store the address of y in yPtr
yPtr = &y;
printf("The pointer's value is %p\n", yPtr);
printf("The value pointed to is %d", *yPtr);
```

```text
The pointer's value is 0x7ffe0fba22fc
The value pointed to is 5
```

<details>
<summary>View original slide 11</summary>

[Open PDF at slide 11](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf#page=11)

![Original slide 11](assets/topic-06/011.jpg)

</details>

## Slide 12 — The Deadly and Dreaded SEGFAULT

Dereferencing a pointer that points to memory outside your program’s allocated memory space causes a fatal runtime error called a **segmentation fault**.

![Slide 12 figure (compiler complaint)](assets/topic-06/figures/compiler_complaint.png)

This is most common with `NULL` pointers, but can also happen if you mess up your pointer arithmetic.

<details>
<summary>View original slide 12</summary>

[Open PDF at slide 12](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf#page=12)

![Original slide 12](assets/topic-06/012.jpg)

</details>

## Slide 13 — `&` and `*` are Inverse Operations

```c
#include <stdio.h>
int main(void) {
  int a = 7;
  int *aPtr = &a;
  printf("a = %d\n", a);
  printf("&a = %p\n", &a);
  printf("aPtr = %p\n", aPtr);
  printf("*aPtr = %d\n", *aPtr);
  printf("Generating a memory address and dereferencing it\nleaves you where you started.\n");
  printf("*&a = %d\n", *&a);
  printf("The other way around causes an actual compiler error...\n");
//  printf("&*a = %d", &*a);
}
```

<details>
<summary>View original slide 13</summary>

[Open PDF at slide 13](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf#page=13)

![Original slide 13](assets/topic-06/013.jpg)

</details>

## Slide 14 — `&` and `*` are Inverse Operations (Output)

```text
a = 7
&a = 0x7ffe08ed2edc
aPtr = 0x7ffe08ed2edc
*aPtr = 7
Generating a memory address and then dereferencing it
leaves you where you started.
*&a = 7
The other way around causes an actual compiler error...
```

<details>
<summary>View original slide 14</summary>

[Open PDF at slide 14](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf#page=14)

![Original slide 14](assets/topic-06/014.jpg)

</details>

## Slide 15 — Arrays of Pointers!

It can be easy to think of pointers entirely symbolically, and forget that they too have concrete values in memory.

- Pointers may be collected and organized in arrays, just like other data types.

```c
const char *suit[4]
    = {"Hearts", "Diamonds", "Clubs", "Spades"};
```

- Each element in the array is a pointer to a character array.

- The fact that our array contains pointers, instead of the character arrays themselves, means the character arrays’ memory is managed separately from the array of pointers.

- Whereas a 2D array must be rectangular, each character array pointed to by the array of pointers may have a unique length!

<details>
<summary>View original slide 15</summary>

[Open PDF at slide 15](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf#page=15)

![Original slide 15](assets/topic-06/015.jpg)

</details>

## Slide 16 — Arrays of Pointers in Block-O-Vision

![Slide 16 figure (tbf)](assets/topic-06/figures/tbf.png)

<details>
<summary>View original slide 16</summary>

[Open PDF at slide 16](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf#page=16)

![Original slide 16](assets/topic-06/016.jpg)

</details>

## Slide 17 — All Your Base!

When we print a pointer, the memory address is formatted in **hexadecimal**, so we should probably talk about base systems!

- Binary - Base 2

  - Digits : 0, 1

- Octal - Base 8

  - Digits : 0, 1, 2, 3, 4, 5, 6, 7

- Decimal - Base 10

  - Digits : 0, 1, 2, 3, 4, 5, 6, 7, 8, 9

- Hexadecimal - Base 16

  - Digits : 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, A, B, C, D, E, F

<details>
<summary>View original slide 17</summary>

[Open PDF at slide 17](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf#page=17)

![Original slide 17](assets/topic-06/017.jpg)

</details>

## Slide 18 — Converting from Hexadecimal to Decimal (cont.)

The base system used by a numeric representation tells you the value of each place value in the number.

| $`10^7`$ | $`10^6`$ | $`10^5`$ | $`10^4`$ | $`10^3`$ | $`10^2`$ | $`10^1`$ | $`10^0`$ |
|:--------:|:--------:|:--------:|:--------:|:--------:|:--------:|:--------:|:--------:|
|    9     |    6     |    1     |    8     |    3     |    4     |    9     |    2     |

```math
9\times10^7 + 6\times10^6 + 1\times10^5 + 8\times10^4 + 3\times10^3 + 4\times10^2 + 9\times10^1 + 2\times10^0
```
```math
= 96,183,492
```

| $`16^7`$ | $`16^6`$ | $`16^5`$ | $`16^4`$ | $`16^3`$ | $`16^2`$ | $`16^1`$ | $`16^0`$ |
|:--------:|:--------:|:--------:|:--------:|:--------:|:--------:|:--------:|:--------:|
|    9     |    6     |    1     |    8     |    3     |    4     |    9     |    2     |

```math
9\times16^7 + 6\times16^6 + 1\times16^5 + 8\times16^4 + 3\times16^3 + 4\times16^2 + 9\times16^1 + 2\times16^0
```
```math
= 2,518,168,722
```

<details>
<summary>View original slide 18</summary>

[Open PDF at slide 18](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf#page=18)

![Original slide 18](assets/topic-06/018.jpg)

</details>

## Slide 19 — Converting to Hexadecimal

Encoding a decimal number in hexadecimal is much more complicated on paper than in a computer!

- If you are converting from decimal, each hexadecimal digit may be expressed as:

```math
d_{n} = \frac{N \% 16^n}{16^{n-1}}
```
Where $`n`$ is the place value, $`N`$ is the number we are converting, and $`\%`$ is the modulus operator.

- One hexadecimal digit expresses four binary digits in one character.

- Therefore, if the number is binary encoded, we can convert to hexadecimal by considering each group of four bits a single digit.

<details>
<summary>View original slide 19</summary>

[Open PDF at slide 19](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf#page=19)

![Original slide 19](assets/topic-06/019.jpg)

</details>

## Slide 20 — The first 16 Integers in Various Bases

| Dec | Bin  | Oct | Hex | Dec | Bin  | Oct | Hex |
|:---:|:----:|:---:|:---:|:---:|:----:|:---:|:---:|
|  0  | 0000 | 00  |  0  |  8  | 1000 | 10  |  8  |
|  1  | 0001 | 01  |  1  |  9  | 1001 | 11  |  9  |
|  2  | 0010 | 02  |  2  | 10  | 1010 | 12  |  A  |
|  3  | 0011 | 03  |  3  | 11  | 1011 | 13  |  B  |
|  4  | 0100 | 04  |  4  | 12  | 1100 | 14  |  C  |
|  5  | 0101 | 05  |  5  | 13  | 1101 | 15  |  D  |
|  6  | 0110 | 06  |  6  | 14  | 1110 | 16  |  E  |
|  7  | 0111 | 07  |  7  | 15  | 1111 | 17  |  F  |

<details>
<summary>View original slide 20</summary>

[Open PDF at slide 20](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf#page=20)

![Original slide 20](assets/topic-06/020.jpg)

</details>

## Slide 21 — Literal Prefixes

While writing a program, we need to tell the computer if our numbers are in hexadecimal, or other base notations.

| Base System |       Prefix       |    Example    |
|:-----------:|:------------------:|:-------------:|
|   Binary    | `0b---` or `0B---` | `0b010101110` |
|    Octal    |       `0---`       |    `0777`     |
|   Decimal   | Any digit but `0`  |     1337      |
| Hexadecimal | `0x---` or `0X---` |  0xB9A243D0   |

Hexadecimal allows us to express numbers much more compactly than in binary, while maintaining a straightforward relationship to the underlying memory representation.

<details>
<summary>View original slide 21</summary>

[Open PDF at slide 21](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf#page=21)

![Original slide 21](assets/topic-06/021.jpg)

</details>

## Slide 22 — Proud and Practical Pointer Passing

- All arguments are passed by value by C... Unless the value you pass is a memory address!

- Passing by reference allows functions to modify the referred data in the calling function, which can be useful!

  ```c
  int foo;
  int bar[];
  myFunc(&foo, bar);
  ```

- We use `&` to pass the address of `foo`, but `bar` is already a memory address.

- In C, `someArray` $`\equiv`$ `&someArray[0]`.

- Inside the function definition, `foo` will need to be dereferenced, but `bar` will not.

<details>
<summary>View original slide 22</summary>

[Open PDF at slide 22](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf#page=22)

![Original slide 22](assets/topic-06/022.jpg)

</details>

## Slide 23 — Example: Cube By Reference

```c
#include <stdio.h>

void cubeByReference(int *nPtr);

int main(void) {
  int num = 5;
  printf("num = %d\n", num);
  cubeByReference(&num);
  printf("num = %d\n", num);
}

void cubeByReference(int *nPtr){
  *nPtr = *nPtr * *nPtr * *nPtr;
}
```

<details>
<summary>View original slide 23</summary>

[Open PDF at slide 23](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf#page=23)

![Original slide 23](assets/topic-06/023.jpg)

</details>

## Slide 24 — In Block-O-Vision...

![Slide 24 figure (tbc)](assets/topic-06/figures/tbc.png)

<details>
<summary>View original slide 24</summary>

[Open PDF at slide 24](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf#page=24)

![Original slide 24](assets/topic-06/024.jpg)

</details>

## Slide 25 — In Block-O-Vision...

![Slide 25 figure (tbd)](assets/topic-06/figures/tbd.png)

<details>
<summary>View original slide 25</summary>

[Open PDF at slide 25](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf#page=25)

![Original slide 25](assets/topic-06/025.jpg)

</details>

## Slide 26 — Example: Cube By Reference

- In order to accept a memory address as an argument, the fact must be specified in the argument’s type information.

- In this example, we replace the following operations:

  - Pass `num` by value to `cubeByReference`

  - Compute the cube and return it to `main`

  - Assign the return value of `cubeByReference` to `num`

- With this:

  - Pass the address of `num` to `cubeByReference`

  - Compute the cube and store it in the memory address directly

- Stylistically, pass by value is preferred unless the situation explicitly calls for pass by reference.

  - Passing by reference in this way violates the **principle of least privilege**.

<details>
<summary>View original slide 26</summary>

[Open PDF at slide 26](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf#page=26)

![Original slide 26](assets/topic-06/026.jpg)

</details>

## Slide 27 — Arrays Are Pointers!

The syntax for passing an array as an argument to a function is the same as passing a variable by reference.

- This is because the compiler does not differentiate between pointers and one-dimensional arrays.

  - Like so many things in C, that means it’s your job!

  - It’s up to you to write your functions so that they are using their arguments as intended!

  - Documentation becomes critical!

- An array is actually a pointer to it’s own first element.

- We can perform arithmetic to traverse arrays without the indexing operator!

<details>
<summary>View original slide 27</summary>

[Open PDF at slide 27](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf#page=27)

![Original slide 27](assets/topic-06/027.jpg)

</details>

## Slide 28 — `const` and the Art of Mental Stillness

Problem: Whenever we work with pointers, there’s a possibility of pointer misuse resulting in a segfault!

- We can prevent arguments from being modified by using the `const` qualifier.

```c
void myFunc (const int *foo, float *bar);
```

- Trying to modify a `const` argument will result in the following compiler error using gcc:

```text
error: assignment of read-only location
```

- Using `const` to restrict functions from modifying things they shouldn’t modify is *good software design!*

- In general, a program should have only enough data access to accomplish it’s task, and not one smidgeon more!

<details>
<summary>View original slide 28</summary>

[Open PDF at slide 28](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf#page=28)

![Original slide 28](assets/topic-06/028.jpg)

</details>

## Slide 29 — Pointer Arithmetic

![Slide 29 figure (c os files)](assets/topic-06/figures/c_os-files.png)\
No clever quote this time, though I did learn the internet seems to think “indirect” means “passive aggressive.”\
– The Prof –

<details>
<summary>View original slide 29</summary>

[Open PDF at slide 29](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf#page=29)

![Original slide 29](assets/topic-06/029.jpg)

</details>

## Slide 30 — A Program Illustrating Array Addressing

```c
#include<stdio.h>

int main(void){
  int foo[] = {0,1,2,3,4};
  short int bar[] = {0.0,1.0,2.0,3.0,4.0};
  printf("-----------------\n");
  for (int i = 0; i < 5; i++) {
    printf("&foo[%d] = %p\n", i, &foo[i]);
  }
  printf("-----------------\n");
  for (int i = 0; i < 5; i++) {
    printf("&bar[%d] = %p\n", i, &bar[i]);
  }
}
```

<details>
<summary>View original slide 30</summary>

[Open PDF at slide 30](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf#page=30)

![Original slide 30](assets/topic-06/030.jpg)

</details>

## Slide 31 — Output of a Program Illustrating Array Addressing

```text
-----------------
&foo[0] = 0x7fff2f07b190
&foo[1] = 0x7fff2f07b194
&foo[2] = 0x7fff2f07b198
&foo[3] = 0x7fff2f07b19c
&foo[4] = 0x7fff2f07b1a0
-----------------
&bar[0] = 0x7fff2f07b186
&bar[1] = 0x7fff2f07b188
&bar[2] = 0x7fff2f07b18a
&bar[3] = 0x7fff2f07b18c
&bar[4] = 0x7fff2f07b18e
```

<details>
<summary>View original slide 31</summary>

[Open PDF at slide 31](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf#page=31)

![Original slide 31](assets/topic-06/031.jpg)

</details>

## Slide 32 — In Block-O-Vision

![Slide 32 figure (tbe)](assets/topic-06/figures/tbe.png)

<details>
<summary>View original slide 32</summary>

[Open PDF at slide 32](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf#page=32)

![Original slide 32](assets/topic-06/032.jpg)

</details>

## Slide 33 — Our Old Friend `++`

- Notice in the previous slide how `foo`’s memory addresses are 4 bytes apart, and `bar`’s are 2 bytes apart.

- The array is continuous memory, and each element is allocated the size of the base data type of the array.

- If we wish to perform pointer arithmetic to traverse an array, we need to how big the steps are!

Operators can mean different things when applied to arguments of different types.

- Float vs Int division, for example.

- `++`, when applied to a pointer, will automatically take the size of the data type its operating on!

<details>
<summary>View original slide 33</summary>

[Open PDF at slide 33](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf#page=33)

![Original slide 33](assets/topic-06/033.jpg)

</details>

## Slide 34 — Traversing an Array with Pointer Arithmetic

```c
#include<stdio.h>
int main(void){
  char foo[] = "Dated Reference";
  char *fooPtr = foo;
  while (*fooPtr != '\0') {
    printf("(%c)", *fooPtr++);
  }
  printf("\n");
}
```

Output:

```text
(D)(a)(t)(e)(d)( )(R)(e)(f)(e)(r)(e)(n)(c)(e)
```

<details>
<summary>View original slide 34</summary>

[Open PDF at slide 34](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf#page=34)

![Original slide 34](assets/topic-06/034.jpg)

</details>

## Slide 35 — Other Pointer Operations

The following are valid operations on pointers:

- `++`, `--`, `+`, `-`, `+=`, `-=`

In each of these cases, the number you are adding/subtracting to/from the pointer is *implicitly multiplied by the byte-width of the data type*.

- For example, if `ptr` points to an `int`, then `ptr += 4` would move the pointer by 16 bytes, since the bit-width of an `int` is 4 bytes.

Pointers may also be subtracted from one another, but only meaningfully if they point to the same array.

- `ptrA - ptrB` yields the number of *array elements* difference between the two pointers, *not* the number of bytes difference.

<details>
<summary>View original slide 35</summary>

[Open PDF at slide 35](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf#page=35)

![Original slide 35](assets/topic-06/035.jpg)

</details>

## Slide 36 — A Word to the Wise...

- In the previous example tracing a character array, we used our knowledge that strings are null terminated to set a stopping condition for our loop.

- Pointer arithmetic can easily place a pointer outside the bounds of its original data structure.

- There is no in-built protection against out-of-bounds pointers, so we can easily use them to assign to memory outside the array bounds.

- This could overwrite other variables, cause segmentation faults, and many other troubles!

- While desktop operating systems protect against this sort of thing, embedded systems do not always have these sorts of protections (especially older ones).

<details>
<summary>View original slide 36</summary>

[Open PDF at slide 36](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf#page=36)

![Original slide 36](assets/topic-06/036.jpg)

</details>

## Slide 37 — Wildcard Pointers

Normally, pointers require compatible types to be assigned to each other.

- The exception to this is a **void pointer**

```c
void *wildcard;
```

- This is a generic pointer that can point to any data type.

- A void pointer is compatible with all data types, and may be used in assignment operations freely

- The catch is a void pointer may not be dereferenced.

- This is because the dereferencing operation uses the byte width of the pointer’s data type to select the area of memory to return.

<details>
<summary>View original slide 37</summary>

[Open PDF at slide 37](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf#page=37)

![Original slide 37](assets/topic-06/037.jpg)

</details>

## Slide 38 — Operator Miscellany

Equality and relational operators work on pointers!

- Relation operators are only meaningful if the pointers refer to the same data structure!

- Equality comparison with `NULL` is common.

Array indexing is actually syntactic sugar for pointer arithmetic!

- `foo[3]` $`\equiv`$ `*(foo + 3)`

- Therefore, it is also possible to index pointers in the same way as arrays!

- One of the few differences between pointers and array identifiers is that a array identifiers may not be assigned to.

  - We can think of them as *read only pointers*.

<details>
<summary>View original slide 38</summary>

[Open PDF at slide 38](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf#page=38)

![Original slide 38](assets/topic-06/038.jpg)

</details>

## Slide 39 — How can I Function without Pointers?

Things that are true:

- Pointers point to memory addresses

- Functions are stored in memory

- Ergo, pointers can point to functions!

In C, a function name is really the starting address of the function’s instructions! Pointers to functions may be:

- Passed to functions

- Returned from functions

- Stored in arrays

- Assigned to other function pointers

Pointer arithmetic doesn’t make a lot of sense for them though...

<details>
<summary>View original slide 39</summary>

[Open PDF at slide 39](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf#page=39)

![Original slide 39](assets/topic-06/039.jpg)

</details>

## Slide 40 — Functions as Arguments to Functions

In some programming languages (notably Haskell), passing functions as arguments to functions is commonplace.

- Just like most things, C can do this too, you just need to be willing to use some elbow grease.

```c
void bubblesort ( int work[]
                , size_t size
                , int (*compare)(int a, int b)
                );
```

- The third argument is declared as a pointer to a function taking two `int` arguments and returning an `int`.

- `compare` is the identifier we are giving the function, and the parentheses bind `*` to the function name.

  - Without them, this would be interpretted as a function returning an integer pointer.

<details>
<summary>View original slide 40</summary>

[Open PDF at slide 40](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf#page=40)

![Original slide 40](assets/topic-06/040.jpg)

</details>

## Slide 41 — A Big Bubblesort Example

*Fig. 7.26 — Multipurpose sorting program using function pointers (part 1 of 4).*

```c
// Fig. 7.26: fig07_26.c
// Multipurpose sorting program using function pointers.
#include <stdio.h>
#define SIZE 10

// prototypes
void bubble(int work[], size_t size, int (*compare)(int a, int b));
int ascending(int a, int b);
int descending(int a, int b);

int main(void)
{
   // initialize unordered array a
   int a[SIZE] = { 2, 6, 4, 8, 10, 12, 89, 68, 45, 37 };

   printf("%s", "Enter 1 to sort in ascending order,\n"
           "Enter 2 to sort in descending order: ");
   int order; // 1 for ascending order or 2 for descending order
   scanf("%d", &order);

   puts("\nData items in original order");
```

[View the source figure](assets/topic-06/figures/tbg.png)

<details>
<summary>View original slide 41</summary>

[Open PDF at slide 41](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf#page=41)

![Original slide 41](assets/topic-06/041.jpg)

</details>

## Slide 42 — A Big Bubblesort Example

*Fig. 7.26 — Multipurpose sorting program using function pointers (part 2 of 4).*

```c
   // output original array
   for (size_t counter = 0; counter < SIZE; ++counter) {
      printf("%5d", a[counter]);
   }

   // sort array in ascending order; pass function ascending as an
   // argument to specify ascending sorting order
   if (order == 1) {
      bubble(a, SIZE, ascending);
      puts("\nData items in ascending order");
   }
   else { // pass function descending
      bubble(a, SIZE, descending);
      puts("\nData items in descending order");
   }

   // output sorted array
   for (size_t counter = 0; counter < SIZE; ++counter) {
      printf("%5d", a[counter]);
   }

   puts("\n");
}
```

[View the source figure](assets/topic-06/figures/tbh.png)

<details>
<summary>View original slide 42</summary>

[Open PDF at slide 42](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf#page=42)

![Original slide 42](assets/topic-06/042.jpg)

</details>

## Slide 43 — A Big Bubblesort Example

*Fig. 7.26 — Multipurpose sorting program using function pointers (part 3 of 4).*

```c
// multipurpose bubble sort; parameter compare is a pointer to
// the comparison function that determines sorting order
void bubble(int work[], size_t size, int (*compare)(int a, int b))
{
   void swap(int *element1Ptr, int *element2ptr); // prototype

   // loop to control passes
   for (unsigned int pass = 1; pass < size; ++pass) {

      // loop to control number of comparisons per pass
      for (size_t count = 0; count < size - 1; ++count) {

         // if adjacent elements are out of order, swap them
         if ((*compare)(work[count], work[count + 1])) {
            swap(&work[count], &work[count + 1]);
         }
      }
   }
}
```

[View the source figure](assets/topic-06/figures/tbi.png)

<details>
<summary>View original slide 43</summary>

[Open PDF at slide 43](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf#page=43)

![Original slide 43](assets/topic-06/043.jpg)

</details>

## Slide 44 — A Big Bubblesort Example

*Fig. 7.26 — Multipurpose sorting program using function pointers (part 4 of 4).*

```c
// swap values at memory locations to which element1Ptr and
// element2Ptr point
void swap(int *element1Ptr, int *element2Ptr)
{
   int hold = *element1Ptr;
   *element1Ptr = *element2Ptr;
   *element2Ptr = hold;
}

// determine whether elements are out of order for an ascending
// order sort
int ascending(int a, int b)
{
   return b < a; // should swap if b is less than a
}

// determine whether elements are out of order for a descending
// order sort
int descending(int a, int b)
{
   return b > a; // should swap if b is greater than a
}
```

[View the source figure](assets/topic-06/figures/tbj.png)

<details>
<summary>View original slide 44</summary>

[Open PDF at slide 44](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf#page=44)

![Original slide 44](assets/topic-06/044.jpg)

</details>

## Slide 45 — A Big Bubblesort Example

*Fig. 7.27 — The outputs of the bubble sort program in Fig. 7.26.*

```text
Enter 1 to sort in ascending order,
Enter 2 to sort in descending order: 1

Data items in original order
    2    6    4    8   10   12   89   68   45   37
Data items in ascending order
    2    4    6    8   10   12   37   45   68   89
```

```text
Enter 1 to sort in ascending order,
Enter 2 to sort in descending order: 2

Data items in original order
    2    6    4    8   10   12   89   68   45   37
Data items in descending order
   89   68   45   37   12   10    8    6    4    2
```

[View the source figure](assets/topic-06/figures/tbk.png)

<details>
<summary>View original slide 45</summary>

[Open PDF at slide 45](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf#page=45)

![Original slide 45](assets/topic-06/045.jpg)

</details>

## Slide 46 — So what’s going on here?

- Line 7 - the third argument of `bubble` is declared as a pointer to a function taking two integers and returning an integer (which is being used as a Boolean in this example).

- Lines 16 to 44 - The user is prompted whether to sort in ascending or descending order. Based on their choice, either the function `ascending` or `descending` is passed to `bubble`.

- Line 60 - To invoke a passed function, we once again bind `*` to the function name with parentheses.

- Lines 78 to 88 - The definitions of `ascending` and `descending` have no special syntax. The only requirement is that they have the same type signature as the function pointer.

<details>
<summary>View original slide 46</summary>

[Open PDF at slide 46](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf#page=46)

![Original slide 46](assets/topic-06/046.jpg)

</details>

## Slide 47 — Arrays of Function Pointers!

Just like everything else, we can organize function pointers using arrays.

```c
int (*f[3])(int, int) = {function1, function2, function3};
```

- To declare an array of function pointers, once again, we bind `*` to the identifier with parentheses.

- Additionally, a list of argument types is provided immediately afterwards

- The three `int`’s above indicate the functions’ typing information. In this case, all functions in the array accept two integer arguments, and return an integer.

- Array sizing follows normal rules

- Since function identifiers are pointers to functions, we can use them directly to initialize the array.

<details>
<summary>View original slide 47</summary>

[Open PDF at slide 47](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf#page=47)

![Original slide 47](assets/topic-06/047.jpg)

</details>

## Slide 48 — A Menu-Based Interface Example

*Fig. 7.28 — Demonstrating an array of pointers to functions (part 1 of 3).*

```c
// Fig. 7.28: fig07_28.c
// Demonstrating an array of pointers to functions.
#include <stdio.h>

// prototypes
void function1(int a);
void function2(int b);
void function3(int c);

int main(void)
{
   // initialize array of 3 pointers to functions that each take an
   // int argument and return void
   void (*f[3])(int) = { function1, function2, function3 };

   printf("%s", "Enter a number between 0 and 2, 3 to end: ");
   size_t choice; // variable to hold user's choice
   scanf("%u", &choice);
```

[View the source figure](assets/topic-06/figures/tbl.png)

<details>
<summary>View original slide 48</summary>

[Open PDF at slide 48](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf#page=48)

![Original slide 48](assets/topic-06/048.jpg)

</details>

## Slide 49 — A Menu-Based Interface Example

*Fig. 7.28 — Demonstrating an array of pointers to functions (part 2 of 3).*

```c
   // process user's choice
   while (choice >= 0 && choice < 3) {

      // invoke function at location choice in array f and pass
      // choice as an argument
      (*f[choice])(choice);

      printf("%s", "Enter a number between 0 and 2, 3 to end: ");
      scanf("%u", &choice);
   }

   puts("Program execution completed.");
}

void function1(int a)
{
   printf("You entered %d so function1 was called\n\n", a);
}

void function2(int b)
{
   printf("You entered %d so function2 was called\n\n", b);
}
```

[View the source figure](assets/topic-06/figures/tbm.png)

<details>
<summary>View original slide 49</summary>

[Open PDF at slide 49](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf#page=49)

![Original slide 49](assets/topic-06/049.jpg)

</details>

## Slide 50 — A Menu-Based Interface Example

*Fig. 7.28 — Demonstrating an array of pointers to functions (part 3 of 3).*

```c
void function3(int c)
{
   printf("You entered %d so function3 was called\n\n", c);
}
```

```text
Enter a number between 0 and 2, 3 to end: 0
You entered 0 so function1 was called

Enter a number between 0 and 2, 3 to end: 1
You entered 1 so function2 was called

Enter a number between 0 and 2, 3 to end: 2
You entered 2 so function3 was called

Enter a number between 0 and 2, 3 to end: 3
Program execution completed.
```

[View the source figure](assets/topic-06/figures/tbn.png)

<details>
<summary>View original slide 50</summary>

[Open PDF at slide 50](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf#page=50)

![Original slide 50](assets/topic-06/050.jpg)

</details>

## Slide 51 — Dynamic Memory Allocation!

Up to now, our array sizes have been hard-coded (that is, set in the program code itself, not at runtime).

- In this section, we will learn how to allocate memory dynamically, allowing us to expand or contract arrays as needed at runtime.

  - When we use static arrays, these memory operations are *implicit*.

  - The general proceedure is to declare a pointer, invoke a memory allocation operation, and store the resultant memory address in the declared pointer.

We will learn about the following functions, contained in `stdlib.h`

- `malloc()`

- `free()`

- `calloc()`

- `realloc()`

<details>
<summary>View original slide 51</summary>

[Open PDF at slide 51](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf#page=51)

![Original slide 51](assets/topic-06/051.jpg)

</details>

## Slide 52 — `malloc()` - Memory Allocation

Dynamic allocation of a single, large block of memory, given a specified size.

```c
int *ptr = (int*) malloc(100*sizeof(int));
```

- `malloc()` accepts as an argument the number of bytes to allocate, expressed as an integer.

- It produces a void pointer, which may be type-cast to the type of the pointer you wish to store the address in.

- `malloc()` may fail, if the requested memory is larger than the available memory.

  - In this case, a `NULL` pointer will be returned.

  - You should always check a pointer returned from `malloc()` for null status before using it.

<details>
<summary>View original slide 52</summary>

[Open PDF at slide 52](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf#page=52)

![Original slide 52](assets/topic-06/052.jpg)

</details>

## Slide 53 — `malloc()` Broken Down

![Slide 53 figure (Malloc function in c)](assets/topic-06/figures/malloc-function-in-c.png)

<details>
<summary>View original slide 53</summary>

[Open PDF at slide 53](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf#page=53)

![Original slide 53](assets/topic-06/053.jpg)

</details>

## Slide 54 — No `free()` Lunches

We now know how to allocate memory, so let’s talk about how to deallocate memory.

- Memory manually allocated using `malloc()` *must* be deallocated manually as well.

  - To **deallocate** is to take memory allocated to a program, and return control of that memory to the operating system.

  - If no program deallocated the memory it used, you would have to restart your computer *very frequently!*

- The `free()` function accepts a pointer as an argument, and deallocates the memory pointed to.

- While it is not enforced by the compiler, freeing dynamic memory is the same as closing filestreams: Very good practice.

<details>
<summary>View original slide 54</summary>

[Open PDF at slide 54](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf#page=54)

![Original slide 54](assets/topic-06/054.jpg)

</details>

## Slide 55 — No `free()` Lunches (cont.)

![Slide 55 figure (Free function in c)](assets/topic-06/figures/free-function-in-c.png)

<details>
<summary>View original slide 55</summary>

[Open PDF at slide 55](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf#page=55)

![Original slide 55](assets/topic-06/055.jpg)

</details>

## Slide 56 — An example using `malloc()` and `free()`

```c
void mallocDemo (int n) {
  int* ptr = malloc(n*sizeof(int));
  if (ptr == NULL) {
    printf("Runtime Error!");
    return;
  }
  printf("The memory location allocated is %p\n", ptr);
  for (int i = 0; i < n ; i ++) {
    ptr[i] = i;
  }
  printf("The allocated array is : ");
  printArray(ptr, n);
  free(ptr); return;
}
```

<details>
<summary>View original slide 56</summary>

[Open PDF at slide 56](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf#page=56)

![Original slide 56](assets/topic-06/056.jpg)

</details>

## Slide 57 — `calloc()` : Memory Allocation For the Hygiene Obsessed

An alternative to `malloc()` is `calloc()`

- `calloc()` accepts two arguments:

  - The first is the number of chunks of contiguous memory to allocate

  - The second is the size of these chunks of memory in bytes.

- Additionally, `calloc()` wipes all allocated memory (i.e., writes 0 to each chunk).

- Aside from this, usage is exactly the same as `malloc()`.

  ```c
  int n = 100;
  int *ptr = calloc(n, sizeof(float));
  ```

- `calloc()` is slower than `malloc()`, however, as overwriting the allocated memory takes time.

<details>
<summary>View original slide 57</summary>

[Open PDF at slide 57](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf#page=57)

![Original slide 57](assets/topic-06/057.jpg)

</details>

## Slide 58 — `calloc()` : Memory Allocation For the Hygiene Obsessed

![Slide 58 figure (calloc function in c)](assets/topic-06/figures/calloc-function-in-c.png)

<details>
<summary>View original slide 58</summary>

[Open PDF at slide 58](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf#page=58)

![Original slide 58](assets/topic-06/058.jpg)

</details>

## Slide 59 — `realloc()` : Change It! Because I Said So!

So what if we need to dynamically change memory that’s been dynamically allocated?

- `realloc()` allows us to change the amount of memory allocated to a pointer, while keeping the data already in it!

  ```c
  int *ptr = calloc(40, sizeof(float));
  ptr = realloc(ptr, 100*sizeof(float));
  ```

  - The first argument is the pointer to be resized.

  - The second argument is the new size, following `malloc()` rules.

- `realloc()` returns a pointer to the newly allocated memeory

- New chunks of memory will be filled with smelly garbage!

<details>
<summary>View original slide 59</summary>

[Open PDF at slide 59](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf#page=59)

![Original slide 59](assets/topic-06/059.jpg)

</details>

## Slide 60 — `realloc()` : Change It! Because I Said So!

![Slide 60 figure (realloc function in c)](assets/topic-06/figures/realloc-function-in-c.png)

<details>
<summary>View original slide 60</summary>

[Open PDF at slide 60](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf#page=60)

![Original slide 60](assets/topic-06/060.jpg)

</details>

## Slide 61 — `realloc()` Example

```c
void reallocDemo () {
  int* ptr = malloc(5*sizeof(int));
  if (ptr == NULL) {
    printf("Runtime Error!");
    return;
  }
  for (int i = 0; i < 5 ; i ++) {
    ptr[i] = 2*i;
  }
  printf("%p before reallocation : ", ptr);
  printArray (ptr, 5);
  ptr = realloc(ptr,10*sizeof(int));
  printf("%p after reallocation : ", ptr);
  printArray (ptr, 10);
  free(ptr);
}
```

<details>
<summary>View original slide 61</summary>

[Open PDF at slide 61](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf#page=61)

![Original slide 61](assets/topic-06/061.jpg)

</details>

## Slide 62 — `realloc()` Example

Output:

```text
0x56081e723260 before reallocation : {0, 2, 4, 6, 8}
0x56081e723690 after reallocation :
  {0, 2, 4, 6, 8, 0, 0, 0, 0, 0}
```

<details>
<summary>View original slide 62</summary>

[Open PDF at slide 62](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf#page=62)

![Original slide 62](assets/topic-06/062.jpg)

</details>

## Slide 63 — The Last Slide Comic

![Slide 63 figure (pointers)](assets/topic-06/figures/pointers.png)

<details>
<summary>View original slide 63</summary>

[Open PDF at slide 63](original_slides/Topic%206%20-%20Pointers/Topic%206%20-%20Pointers.pdf#page=63)

![Original slide 63](assets/topic-06/063.jpg)

</details>
