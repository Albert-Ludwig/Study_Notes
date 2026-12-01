# Topic 5 - Arrays

[Original PDF](original_slides/Topic%205%20-%20Arrays/Topic%205%20-%20Arrays.pdf) · [Source examples](../example/Topic%205%20-%20Arrays/)

Slide numbers match the original PDF. Code and formulas follow the lecture source.

## Slide 1 — Title page

SFWRENG 2MP3 - Programming for Mechatronics

**Topic 5 - Arrays and Introductory Algorithms**\
NCC Moore\
McMaster University\
Fall 2020

(Loosely) Adapted from Chapter 6 of C: How to Program 8th ed., Deitel & Deitel

<details>
<summary>View original slide 1</summary>

[Open PDF at slide 1](original_slides/Topic%205%20-%20Arrays/Topic%205%20-%20Arrays.pdf#page=1)

![Original slide 1](assets/topic-05/001.jpg)

</details>

## Slide 2 — Contents

- Arrays: Like Tuples, But More Annoying

- Strings are Character Arrays!

- Bubblesort!

- Big O Notation

- Insertion Sort!

- Shell Sort!

- Search Algorithms

<details>
<summary>View original slide 2</summary>

[Open PDF at slide 2](original_slides/Topic%205%20-%20Arrays/Topic%205%20-%20Arrays.pdf#page=2)

![Original slide 2](assets/topic-05/002.jpg)

</details>

## Slide 3 — Arrays: The Simplest Data Structure

![Slide 3 figure (donald knuth)](assets/topic-05/figures/donald_knuth.png)\
The joke within the joke is that hat guy imagines he has a choice...\
– Your Professor –

<details>
<summary>View original slide 3</summary>

[Open PDF at slide 3](original_slides/Topic%205%20-%20Arrays/Topic%205%20-%20Arrays.pdf#page=3)

![Original slide 3](assets/topic-05/003.jpg)

</details>

## Slide 4 — I see data `Array`ed before me...

In Python, there are many data structures to choose from:

- Tuples

- Lists

- Dictionaries

- Sets

- Strings

In C, the only data structure supported natively is the **Array**. If you need something more complex than an Array, you have to either find a library defining it or define it yourself.

<details>
<summary>View original slide 4</summary>

[Open PDF at slide 4](original_slides/Topic%205%20-%20Arrays/Topic%205%20-%20Arrays.pdf#page=4)

![Original slide 4](assets/topic-05/004.jpg)

</details>

## Slide 5 — So what is an `Array`?

An array is a contiguous segment of memory, which may be accessed via linear indexing.

- All elements of an array have the same type.

- Arrays use **zero-indexing**.

- Arrays are *static*

  - The size of an array does not change during execution

  - This means that the size of the array *must* be known at the time of declaration.

  - There are ways of getting around this, but not without pointers (which we’ll be talking about soon...)

<details>
<summary>View original slide 5</summary>

[Open PDF at slide 5](original_slides/Topic%205%20-%20Arrays/Topic%205%20-%20Arrays.pdf#page=5)

![Original slide 5](assets/topic-05/005.jpg)

</details>

## Slide 6 — Syntax, my friends!

An array is declared in the following manner:

```c
int c[x];
```

- Note, that $`x`$ must be either an integer literal or an expression which evaluates to an integer.

  - This rule applies to array indexing as well as declaration.

- On declaration, an array is filled with *junk data!*

Arrays may be indexed using the array index operator:

```c
c[7] = 5;
```

- Binds at the same level as function calls (so very tightly)

- As we’ll see later, the index operator is syntactic sugar for some pointer operations.

<details>
<summary>View original slide 6</summary>

[Open PDF at slide 6](original_slides/Topic%205%20-%20Arrays/Topic%205%20-%20Arrays.pdf#page=6)

![Original slide 6](assets/topic-05/006.jpg)

</details>

## Slide 7 — Pretty Printing Arrays

```c
#include <stdio.h>
int main () {
  int c[(6+6)];
  float bar[] = {0.0, 0.1, 0.2, 0.3};
  printf("%d\n", c);
  printf("%p\n", c);
  printf("[");
  for (int i = 0; i < 12; i++) {
    if (i < 11) {
      printf("%d, ", c[i]);
    } else {
      printf("%d]\n", c[i]);
    }
  }
}
```

<details>
<summary>View original slide 7</summary>

[Open PDF at slide 7](original_slides/Topic%205%20-%20Arrays/Topic%205%20-%20Arrays.pdf#page=7)

![Original slide 7](assets/topic-05/007.jpg)

</details>

## Slide 8 — Pretty Printing Arrays (Visualization)

![Slide 8 figure (array)](assets/topic-05/figures/array.png)

<details>
<summary>View original slide 8</summary>

[Open PDF at slide 8](original_slides/Topic%205%20-%20Arrays/Topic%205%20-%20Arrays.pdf#page=8)

![Original slide 8](assets/topic-05/008.jpg)

</details>

## Slide 9 — Pretty Printing Arrays (output)

Compiler Warnings:

```text
In function ‘main’:
warning: format ‘%d’ expects argument of type ‘int’,
  but argument 2 has type ‘int *’
  printf("%d\n", c);
          ~^     ~~~
          %ls
```

Output:

```text
-1506989472
0x7ffca62d2a60
[1, 0, 56797197, 22077, 997394928, 32685, 0, 0,
  56797120, 22077, 56796656, 22077]
```

<details>
<summary>View original slide 9</summary>

[Open PDF at slide 9](original_slides/Topic%205%20-%20Arrays/Topic%205%20-%20Arrays.pdf#page=9)

![Original slide 9](assets/topic-05/009.jpg)

</details>

## Slide 10 — Pretty Printing Arrays (Analysis)

Just like with a lot of things in C, there are no free lunches!

- You can’t print a whole array just by passing the array’s name to `printf` as the array identifier is really a **memory address**, or **pointer**.

Initialization!

- An uninitialized array is full of garbage data!

- To initialize an array, provide a comma separated series of type-correct literals or expressions, delimited with curly braces!

- If the initializer is smaller than the declared memory, C backfills with zeros!

- If you initialize the array, you may omit specifying the size (the size of the initializing array will be used).

<details>
<summary>View original slide 10</summary>

[Open PDF at slide 10](original_slides/Topic%205%20-%20Arrays/Topic%205%20-%20Arrays.pdf#page=10)

![Original slide 10](assets/topic-05/010.jpg)

</details>

## Slide 11 — Macro, Macro Man!

It seems like kind of a pain to have to hard-code our array sizes... There has to be a better way!

```c
#define SIZE 256
```

- A **Macro** is preprocessor command which defines a character substitution that occurs prior to compilation.

- Think of it as an automatic find-and-replace operation.

- We may use macros to replace all occurances of the string `SIZE` with the size we wish our array to be, enhancing modularity!

- Macros can actually be used for all kinds of things... which we’ll talk about in a later lecture!

<details>
<summary>View original slide 11</summary>

[Open PDF at slide 11](original_slides/Topic%205%20-%20Arrays/Topic%205%20-%20Arrays.pdf#page=11)

![Original slide 11](assets/topic-05/011.jpg)

</details>

## Slide 12 — Arrays and Functions

Consider the following function prototype:

```c
int* myFun (const int input[]);
```

- `input` is declared as an array by the inclusion of `[]`

  - `int*` is also valid.

- `int*` tells us that this function returns an **integer pointer**

  - Arrays in C are syntactic sugar for pointers.

- the `const` term locks the pointer so that it can’t be modified. This essentially makes it “read-only”

  - This will prevent any of the array’s elements from being modified, as well as the value of the pointer.

  - If you want to be able to modify the array, just leave out the `const` keyword.

  - You can do this with any argument, not just arrays!

<details>
<summary>View original slide 12</summary>

[Open PDF at slide 12](original_slides/Topic%205%20-%20Arrays/Topic%205%20-%20Arrays.pdf#page=12)

![Original slide 12](assets/topic-05/012.jpg)

</details>

## Slide 13 — `sizeof`

In Python, we have the `len()` function to quickly and easily tell us how large our data structures are.

- The equivalent fuction in C is `sizeof()`, but as with most things in C, it’s a bit more complicated.

- `sizeof()` returns the size *in bytes* that the provided argument was declared with.

- `sizeof()` may be used on variables of any type, not just arrays.

- Accordingly, the *declared* length of an array is equal to the size of the array (in bytes) divided by the size of any element of the array (in bytes):

  ```c
  int foo[] = {1,2,3,4,5,6}
  length = sizeof(foo) / sizeof(foo[0]);
  ```

<details>
<summary>View original slide 13</summary>

[Open PDF at slide 13](original_slides/Topic%205%20-%20Arrays/Topic%205%20-%20Arrays.pdf#page=13)

![Original slide 13](assets/topic-05/013.jpg)

</details>

## Slide 14 — Accessing Higher Dimensions

Linear arrays are all well and good, but what if I need to represent a matrix?

```c
// Declaring a 2D array
int foo[][] = {{1, 2}, {3, 4}};
// Declaring a 3D array
int bar[5][5][5];
```

- Dimensionality is indicated by the number of square braces following the identifier.

- These are correctly thought of as *arrays of arrays*.

- Providing $`n-k`$ indexes to an $`n`$ dimensional array will produce a $`k`$ dimensional array.

<details>
<summary>View original slide 14</summary>

[Open PDF at slide 14](original_slides/Topic%205%20-%20Arrays/Topic%205%20-%20Arrays.pdf#page=14)

![Original slide 14](assets/topic-05/014.jpg)

</details>

## Slide 15 — Strings are Character Arrays!

![Slide 15 figure (char Arrays)](assets/topic-05/figures/chararrays.jpg)

<details>
<summary>View original slide 15</summary>

[Open PDF at slide 15](original_slides/Topic%205%20-%20Arrays/Topic%205%20-%20Arrays.pdf#page=15)

![Original slide 15](assets/topic-05/015.jpg)

</details>

## Slide 16 — Character Arrays, not Character Sheets...

As it turns out, C handles strings as **character arrays.** Consider the following declarations:

```c
char foo[] = "bar";
```

`foo` will be written into memory as:

![Slide 16 figure (string)](assets/topic-05/figures/string.png)

If we specify a size of ten,

```c
char foo[10] = "bar"
```

we get the following:

![Slide 16 figure (string2)](assets/topic-05/figures/string2.png)

<details>
<summary>View original slide 16</summary>

[Open PDF at slide 16](original_slides/Topic%205%20-%20Arrays/Topic%205%20-%20Arrays.pdf#page=16)

![Original slide 16](assets/topic-05/016.jpg)

</details>

## Slide 17 — String Things

- `string` isn’t even a keyword in C!

- Character arrays may be indexed, just like regular arrays.

- String literals are always terminated by the **null character** implicitly!

- All strings must be null terminated.

- We can receive strings directly from `scanf` using the`%s` format specifier.

  ```c
  scanf("%14s", foo);
  ```

- By inserting a number, the format specifier may even be used to limit the number of characters that get copied into the character array.

- `foo` is actually a **pointer**, so we don’t need the address-of operator `&` in scanf. `foo` is already a memory address.

<details>
<summary>View original slide 17</summary>

[Open PDF at slide 17](original_slides/Topic%205%20-%20Arrays/Topic%205%20-%20Arrays.pdf#page=17)

![Original slide 17](assets/topic-05/017.jpg)

</details>

## Slide 18 — Overflow Attacks!

A common form of security vulnerablility in C and C++ programs is **array overflow**.

- Arrays are replaced with pointer arithmetic by the compiler, with no bounds checking!

- If you tell C to write 100 characters into a 50 character array, it will happily do so!

- The extra 50 characters will be written into the memory that comes after the character array.

- This can overwrite all kinds of useful things, like other variables. If the character array is stored in the stack, function call informaton can also be vulnerable.

The moral of the story is that you should always limit the things you write into an array to the size of the array MANUALLY!

<details>
<summary>View original slide 18</summary>

[Open PDF at slide 18](original_slides/Topic%205%20-%20Arrays/Topic%205%20-%20Arrays.pdf#page=18)

![Original slide 18](assets/topic-05/018.jpg)

</details>

## Slide 19 — Smash that Stack!

```c
#include <stdio.h>

int main() {
  char query[10];
  printf("Enter A Query : ");
  scanf("%s", query);
  printf("The query is %s\n", query);
}
```

```text
Enter A Query : jjjjjjjjjjjjjjjjjjjjjjjjjjjjjjj
The query is jjjjjjjjjjjjjjjjjjjjjjjjjjjjjjj
*** stack smashing detected ***: <unknown> terminated
  Aborted (core dumped)
```

<details>
<summary>View original slide 19</summary>

[Open PDF at slide 19](original_slides/Topic%205%20-%20Arrays/Topic%205%20-%20Arrays.pdf#page=19)

![Original slide 19](assets/topic-05/019.jpg)

</details>

## Slide 20 — Sort Yourself Out!

![Slide 20 figure (frogsort)](assets/topic-05/figures/frogsort.png)

<details>
<summary>View original slide 20</summary>

[Open PDF at slide 20](original_slides/Topic%205%20-%20Arrays/Topic%205%20-%20Arrays.pdf#page=20)

![Original slide 20](assets/topic-05/020.jpg)

</details>

## Slide 21 — The Importance of Sorting Algorithms

Sorting algorithms are one of the oldest areas of algorithm research

- The first formal analyses began in the 1950s

- Many are necessary because there is no “best algorithm”

- Different sorts perform better in different conditions.

  - How sorted the list is to begin with

  - Whether you optimize for runtime, memory, or call stack usage

Despite the venerable status of sorting algorithm research, advances are still being made!

- **Timsort** (2002) - Python’s standard sorting algorithm: uses ordered subsequences to improve performance

- **librarysort** (2006) - Allocates extra memory to “gaps”, which allow the insertion of entries without reorganizaton of the entire array.

<details>
<summary>View original slide 21</summary>

[Open PDF at slide 21](original_slides/Topic%205%20-%20Arrays/Topic%205%20-%20Arrays.pdf#page=21)

![Original slide 21](assets/topic-05/021.jpg)

</details>

## Slide 22 — So how is a sorting algorithm defined?

A **Sorting Algorithm** is used to rearrange a given array or list elements according to a comparison operator on the elements. The comparison operator is used to decide the new order of element in the respective data structure.

- Input: An array of values of arbitrary size

- Output: An array of values of the same size, in which the values are in ascending order.

![Slide 22 figure (sort)](assets/topic-05/figures/sort.png)

<details>
<summary>View original slide 22</summary>

[Open PDF at slide 22](original_slides/Topic%205%20-%20Arrays/Topic%205%20-%20Arrays.pdf#page=22)

![Original slide 22](assets/topic-05/022.jpg)

</details>

## Slide 23 — Bubblesort!

Bubblesort’s basic operation is to examine two numbers, and swap them if they are in the wrong order.

- Starting at the beginning of the array, bubblesort examines each pair of consecutive elements in the order they occur.

- After one pass through the array, the item at the end of the array is guaranteed to be in the right place.

  - The next pass can safely ignore it.

- Bubblesort will make $`n-1`$ passes, given an array of size $`n`$.

- By the end of the $`(n-1)^{th}`$ pass, the whole array is guaranteed to be sorted!

<details>
<summary>View original slide 23</summary>

[Open PDF at slide 23](original_slides/Topic%205%20-%20Arrays/Topic%205%20-%20Arrays.pdf#page=23)

![Original slide 23](assets/topic-05/023.jpg)

</details>

## Slide 24 — Visualizing Bubblesort

![Slide 24 figure (bubblesort)](assets/topic-05/figures/bubblesort.png)

<details>
<summary>View original slide 24</summary>

[Open PDF at slide 24](original_slides/Topic%205%20-%20Arrays/Topic%205%20-%20Arrays.pdf#page=24)

![Original slide 24](assets/topic-05/024.jpg)

</details>

## Slide 25 — Analyzing Our Example

- The number of swap operations we required in the previous example was 13.

- The total number of examinations was 21, for an array of size 7.

  - For each additional element in the array, we add $`n-1`$ to the total number of examinations.

  - This means that the total number of operations is proportional to the **square** of the size of the array.

  - We say the complexity of this algorithm is $`O(n^2)`$

- Bubblesort can’t tell the number of swaps that are needed before it makes a pass.

  - The same number of examinations will occur, regardless of the orderedness of the array.

  - Therefore, we say that the **best case runtime** is equal to the **worst case runtime**.

<details>
<summary>View original slide 25</summary>

[Open PDF at slide 25](original_slides/Topic%205%20-%20Arrays/Topic%205%20-%20Arrays.pdf#page=25)

![Original slide 25](assets/topic-05/025.jpg)

</details>

## Slide 26 — Big O Notation

The mathematical analysis of the performance characteristics of algorithms is an entire subdiscipline of research within software engineering and computer science.

- It’s quite difficult to measure software runtime

  - Different computers will have different runtimes

  - The same computer with different operating systems will have different runtimes

  - Something like a comprehensive survey of all computer systems is impractical...

- The algorithms community has made some decisions about what is important and what is unimportant with respect to measuring algorithmic efficiency.

- Generally speaking, the time it takes a system to execute an instruction is unimportant, compared to *how quickly the runtime grows, with respect to the size of the input*.

<details>
<summary>View original slide 26</summary>

[Open PDF at slide 26](original_slides/Topic%205%20-%20Arrays/Topic%205%20-%20Arrays.pdf#page=26)

![Original slide 26](assets/topic-05/026.jpg)

</details>

## Slide 27 — Relating Input to Output

So what is meant by “the size of the input”?

- Generally, this refers to the size of the data structure the algorithm is applied to.

- In the case of bubblesort, the size of the input is the number of items that are in the array to be sorted.

In general, the relation of the input to the runtime can be expressed by a mathematical expression. Consider the following equation:
```math
R = an^2 + bn + c
```

- For the purposes of classifying algorithms, we are only concerned with the “largest” term in the expression.

*continued on next slide...*

<details>
<summary>View original slide 27</summary>

[Open PDF at slide 27](original_slides/Topic%205%20-%20Arrays/Topic%205%20-%20Arrays.pdf#page=27)

![Original slide 27](assets/topic-05/027.jpg)

</details>

## Slide 28 — Relating Input to Output (cont.)

- This is because, for large values of n, the runtime will be mostly (even overwhelmingly) determined by the term with the highest power of n.

- We also don’t care about the constants $`a`$, $`b`$, and $`c`$.

  - This is where the individual differences between computer systems will show up

  - The constants are also effected by the specifics of algorithm implementation.

  - Reducing these constant terms is an active and important area of research.

- In terms of bubblesort...

  - the power of $`n`$ is how many times you have to examine/swap

  - the constant term is how long it takes you to examine/swap

<details>
<summary>View original slide 28</summary>

[Open PDF at slide 28](original_slides/Topic%205%20-%20Arrays/Topic%205%20-%20Arrays.pdf#page=28)

![Original slide 28](assets/topic-05/028.jpg)

</details>

## Slide 29 — Back to Big O

An algorithm’s runtime equation is *abbreviated* into Big O notation:
```math
an^2 + bn + c \longrightarrow O(n^2)
```

- We often refer to this as the **complexity** of the algorithm.

- The complexity can be different in the best, worst, and average cases, and this can matter.

- We can often tell what the complexity is by looking at the algorithm:

  - Looping algorithms are $`O(n^k)`$, where $`k`$ is the number of nested loops

  - Recursive algorithms which reduce the size of the input by half every step are generally $`O(log_2(n))`$

<details>
<summary>View original slide 29</summary>

[Open PDF at slide 29](original_slides/Topic%205%20-%20Arrays/Topic%205%20-%20Arrays.pdf#page=29)

![Original slide 29](assets/topic-05/029.jpg)

</details>

## Slide 30 — Visualizing Different Runtime Complexities

![Slide 30 figure (big O)](assets/topic-05/figures/bigo.jpg)

<details>
<summary>View original slide 30</summary>

[Open PDF at slide 30](original_slides/Topic%205%20-%20Arrays/Topic%205%20-%20Arrays.pdf#page=30)

![Original slide 30](assets/topic-05/030.jpg)

</details>

## Slide 31 — Insertion Sort!

Bubblesort works, but it contains redundant examinations!

- Insertion Sort minimizes the number of examinations that do not lead to a swapping operation.

- Insertion sort only makes one pass of the array, sorting as it goes.

- The overall algorithm is to examine each element in the array, passing the element back through the sorted section of the array until the correct spot is found for it.

<details>
<summary>View original slide 31</summary>

[Open PDF at slide 31](original_slides/Topic%205%20-%20Arrays/Topic%205%20-%20Arrays.pdf#page=31)

![Original slide 31](assets/topic-05/031.jpg)

</details>

## Slide 32 — Insertion Sort Pass Back Procedure

- For each element of the array:

  - The unsorted element is compared to the largest element in the sorted array, which will always be adjacent to it.

  - If the unsorted element is smaller than the element it has been compared to, those two elements are swapped, and the unsorted element is then compared to the next largest element in the sorted section.

  - This proceeds until the unsorted element is greater than or equal to the element it has been compared to. This means it has been sorted.

  - At this point, the size of the section of the array we consider sorted increases by one, and we examine the next unsorted element.

<details>
<summary>View original slide 32</summary>

[Open PDF at slide 32](original_slides/Topic%205%20-%20Arrays/Topic%205%20-%20Arrays.pdf#page=32)

![Original slide 32](assets/topic-05/032.jpg)

</details>

## Slide 33 — Visualizing Insertion Sort

![Slide 33 figure (insertionsort)](assets/topic-05/figures/insertionsort.png)

<details>
<summary>View original slide 33</summary>

[Open PDF at slide 33](original_slides/Topic%205%20-%20Arrays/Topic%205%20-%20Arrays.pdf#page=33)

![Original slide 33](assets/topic-05/033.jpg)

</details>

## Slide 34 — Analysis of Insertion Sort

- The number of swap operations we require for insertion sort is 13.

- The total number of examinations was 17, for an array of size 7.

- With bubblesort, the operations it takes to sort each element **decreases** with the size of the sorted section.

- With insertion sort, the operations it takes to sort each element **increases** with the size of the sorted section.

- Insertion sort is an *adaptive* algorithm, since it’s runtime is depended on the **sortedness** of the array

  - Sortedness is a measure of how far off the array is from a sorted configuration.

  - Sortedness is also sometimes called **degree of disorder**.

  - The number of swaps performed in either bubblesort or insertion sort is a direct measure of sortedness.

<details>
<summary>View original slide 34</summary>

[Open PDF at slide 34](original_slides/Topic%205%20-%20Arrays/Topic%205%20-%20Arrays.pdf#page=34)

![Original slide 34](assets/topic-05/034.jpg)

</details>

## Slide 35 — Best-Case / Worst Case Analysis

- One candidate for the worst case scenario is an array in descending order: $`\{9,7,7,6,4,3,1\}`$

  - For bubblesort, every examination would lead to a swap.

  - Insertion sort would need the same number of swaps, so the worst-case runtime for insertion sort is $`O(n^2)`$, the same as bubblesort

- The least disordered array (or best case scenario) is an array that has already been sorted: $`\{1,3,4,6,7,7,9\}`$

  - For bubblesort, no examinations would lead to a swap.

  - Insertion sort only performs one operation per element (checking to see that it’s correct.)

  - This means the number of operations performed is proportional to $`n^1`$, where $`n`$ is the length of the array.

  - The computational complexity is $`O(n)`$

<details>
<summary>View original slide 35</summary>

[Open PDF at slide 35](original_slides/Topic%205%20-%20Arrays/Topic%205%20-%20Arrays.pdf#page=35)

![Original slide 35](assets/topic-05/035.jpg)

</details>

## Slide 36 — Shellsort!

Although insertion sort is an improvement over bubblesort, the number of swap operations that must be performed has not changed.

- This is because each swap addresses one unit of disorder.

- It may be possible to increase our efficiency by performing swaps between array elements that are not adjacent!

- In **shellsort**, we extract a sub-array, sort it, and then put it back.

- By selecting elements that are positionally distant, we can reduce large amounts of disorder quickly.

- Shellsort is often used in embedded systems applications:

  - The code to implement Shellsort is small, it is memory efficient, and does not use the call stack.

<details>
<summary>View original slide 36</summary>

[Open PDF at slide 36](original_slides/Topic%205%20-%20Arrays/Topic%205%20-%20Arrays.pdf#page=36)

![Original slide 36](assets/topic-05/036.jpg)

</details>

## Slide 37 — Interleaving and H-gaps

The key to shellsort is knowing how to break down the array into subarrays.

- Sub arrays are formed by taking every $`h^{th}`$ element, until the end of the array is reached.

- The sequence of h-values used varies by implementation, with different sequences being proposed by different researchers (most recently in 2001).

  - The sequence is $`(1, 4, 10, 23, 57, 132, 301, 701)`$

  - This order was experimentally derived. No equation has yet been discovered which can predict the next number in the sequence.

  - The worst case performance of this sequence is currently unknown.

<details>
<summary>View original slide 37</summary>

[Open PDF at slide 37](original_slides/Topic%205%20-%20Arrays/Topic%205%20-%20Arrays.pdf#page=37)

![Original slide 37](assets/topic-05/037.jpg)

</details>

## Slide 38 — Visualizing H-Gaps 1

![Slide 38 figure (shellsort Slicing)](assets/topic-05/figures/shellsortslicing.png)

<details>
<summary>View original slide 38</summary>

[Open PDF at slide 38](original_slides/Topic%205%20-%20Arrays/Topic%205%20-%20Arrays.pdf#page=38)

![Original slide 38](assets/topic-05/038.jpg)

</details>

## Slide 39 — Visualizing H-Gaps 2

![Slide 39 figure (shellsort Slicing2)](assets/topic-05/figures/shellsortslicing2.png)

<details>
<summary>View original slide 39</summary>

[Open PDF at slide 39](original_slides/Topic%205%20-%20Arrays/Topic%205%20-%20Arrays.pdf#page=39)

![Original slide 39](assets/topic-05/039.jpg)

</details>

## Slide 40 — Shellsort! (cont.)

Once we have our sub-arrays established, we perform insertion sort on each one of them, and then put the elements back into the original array.

- Once all the sub arrays have been sorted and replaced for one h-value, we say that the array is **h-sorted**.

- The success of shellsort hinges on the fact that smaller h-sortings do not disorder larger ones.

  - E.g., if an array is 40-sorted, and we 14-sort it, the finished array is still 40-sorted.

- As long as the last h-value is 1 (which is just insertion sort), the array is guaranteed to be sorted!

<details>
<summary>View original slide 40</summary>

[Open PDF at slide 40](original_slides/Topic%205%20-%20Arrays/Topic%205%20-%20Arrays.pdf#page=40)

![Original slide 40](assets/topic-05/040.jpg)

</details>

## Slide 41 — Visualizing Shellsort

Shellsort, using an h-gap sequence 3, 2, 1.

![Slide 41 figure (shellsort)](assets/topic-05/figures/shellsort.png)

<details>
<summary>View original slide 41</summary>

[Open PDF at slide 41](original_slides/Topic%205%20-%20Arrays/Topic%205%20-%20Arrays.pdf#page=41)

![Original slide 41](assets/topic-05/041.jpg)

</details>

## Slide 42 — Analysing Shellsort

- Total Swaps : 4(!!)

- Total Examinations : 17(!)

- While the previous slide implies the sub-arrays are instantiated separatedly from original array, this does not need to be the case. Shellsort may be performed without allocating new memory beyond the swap space insertion sort uses.

- The worst-case analysis for shellsort is highly dependent on the h-gap sequence.

  - Early versions (1960s) are guaranteed to be no worse than $`O(n^{3/2})`$

  - The best version we have results for are guaranteed to be no worse than $`O(n^{4/3})`$

<details>
<summary>View original slide 42</summary>

[Open PDF at slide 42](original_slides/Topic%205%20-%20Arrays/Topic%205%20-%20Arrays.pdf#page=42)

![Original slide 42](assets/topic-05/042.jpg)

</details>

## Slide 43 — What is a Search Algorithm?

In order to talk about search algorithms, we should first define them.

- Given a data structure composed of elements and an element to search for, a **search algorithm** tests for the presence of the searched-for element in the data structure.

- The output can be either a True/False value, or the index of the searched-for element.

- Search algorithms may be applied to many diverse types of data structures, but we’re going to focus on arrays for now.

<details>
<summary>View original slide 43</summary>

[Open PDF at slide 43](original_slides/Topic%205%20-%20Arrays/Topic%205%20-%20Arrays.pdf#page=43)

![Original slide 43](assets/topic-05/043.jpg)

</details>

## Slide 44 — Linear Search

The most straightforward approach is **Linear Search**

- Beginning at the first element of the array, each element is compared to the searched for element.

- The algorithm returns `True` as soon as the item appears.

- If the end of the array is reached before the item is found, return `False`

  - Worst case complexity is $`O(n)`$ (item isn’t present)

  - The average position of the sought for element is the middle, assuming uniform randomness, thus $`O(n/2)`$

    - Though this is still $`O(n)`$, because we only care about the power, not the constant.

<details>
<summary>View original slide 44</summary>

[Open PDF at slide 44](original_slides/Topic%205%20-%20Arrays/Topic%205%20-%20Arrays.pdf#page=44)

![Original slide 44](assets/topic-05/044.jpg)

</details>

## Slide 45 — Binary Search

We have to use Linear search if we can’t assume anything about the data.

- In algorithm design, if data has *known properties*, we can use this information to come up with better algorithms.

- If the array is already sorted, we can use **Binary Search**, an algorithm that has a worst-case complexity of $`O(log_2(n))`$!

- Rather than looking at each item, binary search narrows the field of search iteratively, until the value is found (or not).

<details>
<summary>View original slide 45</summary>

[Open PDF at slide 45](original_slides/Topic%205%20-%20Arrays/Topic%205%20-%20Arrays.pdf#page=45)

![Original slide 45](assets/topic-05/045.jpg)

</details>

## Slide 46 — Binary Search Procedure

Let’s say we are looking for $`x`$ in $`A`$:

1.  Create two variables to keep track of the search range:

    - $`a`$ to track the lower bound

    - $`b`$ to track the upper bound

2.  Examine the number at index $`m = \lfloor \frac{a+b}{2} \rfloor`$

    1.  If the numbers at $`m`$, $`a`$, or $`b`$ equal to $`x`$, we have found $`x`$!

    2.  If $`m < x`$, we know that the index of $`x`$ must be at a greater than than $`\lfloor \frac{a+b}{2} \rfloor`$.

        - Set $`a`$ to $`\lfloor \frac{a+b}{2} \rfloor + 1`$ and return to step 2.

    3.  If $`m > x`$, we know that $`x`$ must be at a lower index than $`\lfloor \frac{a+b}{2} \rfloor`$.

        - Set $`b`$ to $`\lfloor \frac{a+b}{2} \rfloor - 1`$ and return to step 2.

<details>
<summary>View original slide 46</summary>

[Open PDF at slide 46](original_slides/Topic%205%20-%20Arrays/Topic%205%20-%20Arrays.pdf#page=46)

![Original slide 46](assets/topic-05/046.jpg)

</details>

## Slide 47 — Visualizing Binary Search

![Slide 47 figure (bin Search)](assets/topic-05/figures/binsearch.png)

<details>
<summary>View original slide 47</summary>

[Open PDF at slide 47](original_slides/Topic%205%20-%20Arrays/Topic%205%20-%20Arrays.pdf#page=47)

![Original slide 47](assets/topic-05/047.jpg)

</details>

## Slide 48 — Analysing Binary Search

- Because we are halving the search space with each step, this is a $`O(log_2(n))`$ algorithm

  - This is considered a “good” complexity.

  - Sometimes, $`log_2()`$ is written as $`lg()`$

  - Sometimes, $`log_2()`$ is written as $`log()`$

    - This is sometimes because we’re ignoring the base of the logarithm for Big O reasons

    - This is sometimes because when a computer scientist says “logarithmic”, the base 2 is implied because it’s computer science.

- This means that we can deal with 1000 items in only 10 steps, and we can deal with 1000000 items in only 20!

- This is the *worst case runtime!*

<details>
<summary>View original slide 48</summary>

[Open PDF at slide 48](original_slides/Topic%205%20-%20Arrays/Topic%205%20-%20Arrays.pdf#page=48)

![Original slide 48](assets/topic-05/048.jpg)

</details>

## Slide 49 — The Last Slide Comic

The Travelling Salesman Problem...

![Slide 49 figure (travelling salesman problem)](assets/topic-05/figures/travelling_salesman_problem.png)

<details>
<summary>View original slide 49</summary>

[Open PDF at slide 49](original_slides/Topic%205%20-%20Arrays/Topic%205%20-%20Arrays.pdf#page=49)

![Original slide 49](assets/topic-05/049.jpg)

</details>
