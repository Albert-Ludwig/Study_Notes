# Topic 8 - Data Structures

[Original PDF](original_slides/Topic%208%20-%20Data%20Structures/Topic%208%20-%20Data%20Structures.pdf) · [Source examples](../example/Topic%208%20-%20Data%20Structures/)

Slide numbers match the original PDF. Code and formulas follow the lecture source.

## Slide 1 — Title page

SFWRENG 2MP3 - Programming for Mechatronics

**Topic 7 - Data Structures**\
NCC Moore\
McMaster University\
Fall 2020

Adapted from Chapters 10 and 12 of C: How to Program 8th ed., Deitel & Deitel

<details>
<summary>View original slide 1</summary>

[Open PDF at slide 1](original_slides/Topic%208%20-%20Data%20Structures/Topic%208%20-%20Data%20Structures.pdf#page=1)

![Original slide 1](assets/topic-08/001.jpg)

</details>

## Slide 2 — Contents

- Structured Programming

- Bitwise Operations

- Two’s Complement

- Graph Theory

- Linked Lists

- Example: Binary Trees

<details>
<summary>View original slide 2</summary>

[Open PDF at slide 2](original_slides/Topic%208%20-%20Data%20Structures/Topic%208%20-%20Data%20Structures.pdf#page=2)

![Original slide 2](assets/topic-08/002.jpg)

</details>

## Slide 3 — Gettting Structure in your life

Up to this point, we have had no abstraction mechanisms in C besides functions. Consider the following scenario...

- Let’s imagine we have a database that contains the names, email addresses, and pinball high scores of customers, stored as a CSV file:

```text
"John Boring","john.boring@whatever.com",100000
"Sally Plain","sally.plain@whatever.com",200000
"Nancy Snore","nancy.snore@whatever.com",50000
"Peter Bland","peter.bland@whatever.com",150000
"Thamarias the High Elf","Elder.Cabbage@
  ancientorderofpurplewizards.com",999999999
```

We could group this data by field into arrays, or, we could use `struct` to make a record data type!

<details>
<summary>View original slide 3</summary>

[Open PDF at slide 3](original_slides/Topic%208%20-%20Data%20Structures/Topic%208%20-%20Data%20Structures.pdf#page=3)

![Original slide 3](assets/topic-08/003.jpg)

</details>

## Slide 4 — Introducing... `struct`!

- A structure groups several variables together into a single data type.

- Structures are roughly analogous to classes in Python, if you remove the methods.

```c
struct customer {
  char *name;
  char *email;
  int pinball;
} ;
```

- This creates a new data type, `customer`, with the **fields** `name`, `email` and `pinball`.

<details>
<summary>View original slide 4</summary>

[Open PDF at slide 4](original_slides/Topic%208%20-%20Data%20Structures/Topic%208%20-%20Data%20Structures.pdf#page=4)

![Original slide 4](assets/topic-08/004.jpg)

</details>

## Slide 5 — Working with Structs

The fields of a structure are accessed through **dot syntax**.

```c
  struct customer ma_bois[5];
  ma_bois[0].name = "John Boring";
  ma_bois[0].email = "john.boring@whatever.com";
  ma_bois[0].pinball = 100000;
  struct customer ma_boi = {"Sally Plain"
              ,"sally.plain@whatever.com"
              ,200000 };
  printf("%s, %s, %d\n"
        , ma_bois[0].name
        , ma_bois[0].email
        , ma_bois[0].pinball);
```

You can also initialize a structure in a similar manner to an array (line 5 above).

<details>
<summary>View original slide 5</summary>

[Open PDF at slide 5](original_slides/Topic%208%20-%20Data%20Structures/Topic%208%20-%20Data%20Structures.pdf#page=5)

![Original slide 5](assets/topic-08/005.jpg)

</details>

## Slide 6 — Some Quality of Life Improvements

We can avoid having to invoke the `struct` keyword when declaring a variable using our new structures. Simply include the following in the global namespace:

```c
typedef struct customer Customer;
```

We can also define a default structure variable as follows:

```c
struct customer {
  char *name;
  char *email;
  int pinball;
} cust_def = {"None", "None", 0};
```

This allows us to use `cust_def` whenever we want to initialize or reset a record:

```c
  Customer ma_bois[5] = {cust_def,cust_def,cust_def,cust_def,cust_def} ;
```

<details>
<summary>View original slide 6</summary>

[Open PDF at slide 6](original_slides/Topic%208%20-%20Data%20Structures/Topic%208%20-%20Data%20Structures.pdf#page=6)

![Original slide 6](assets/topic-08/006.jpg)

</details>

## Slide 7 — Additional Notes on Structures

- Structure members may be variables of primitive data types, or aggregate data types, such as arrays or other structures.

- A structure may *not* contain an instance of itself.

- A structure may contain a *pointer to* an object of the same type as the structure

  - Many advanced data structures, such as trees, rely on this.

  - This is a **recursive** ir **self-referential** data structure.

- You may declare any number of variables after a structure definition, not just the default shown on the previous slide.

- You may even omit the strucutre tag (in our case `customer`), and declare all of your variables in the global namespace.

<details>
<summary>View original slide 7</summary>

[Open PDF at slide 7](original_slides/Topic%208%20-%20Data%20Structures/Topic%208%20-%20Data%20Structures.pdf#page=7)

![Original slide 7](assets/topic-08/007.jpg)

</details>

## Slide 8 — Valid Operations on Structures

Unlike classes in Python (and other object oriented languages), structures have a relatively small number of operations which may be performed on them:

- Assignment (`=`)

- Address of (`&`)

- Finding Bit Width with `sizeof()`

  - The size of a structure is (roughly) the sum of the sizes of all its fields.

  - Sometimes, blank space may be included due to the addressing of small variables.

NOTE: These are operations on variables of the structure type, not fields of the structure.

<details>
<summary>View original slide 8</summary>

[Open PDF at slide 8](original_slides/Topic%208%20-%20Data%20Structures/Topic%208%20-%20Data%20Structures.pdf#page=8)

![Original slide 8](assets/topic-08/008.jpg)

</details>

## Slide 9 — A Longer Example

*Fig. 10.2 — Structure member operator and structure pointer operator (part 1 of 2).*

```c
// Fig. 10.2: fig10_02.c
// Structure member operator and
// structure pointer operator
#include <stdio.h>

// card structure definition
struct card {
   char *face; // define pointer face
   char *suit; // define pointer suit
};

int main(void)
{
   struct card aCard; // define one struct card variable

   // place strings into aCard
   aCard.face = "Ace";
   aCard.suit = "Spades";

   struct card *cardPtr = &aCard; // assign address of aCard to cardPtr
```

[View the source figure](assets/topic-08/figures/struct1.png)

<details>
<summary>View original slide 9</summary>

[Open PDF at slide 9](original_slides/Topic%208%20-%20Data%20Structures/Topic%208%20-%20Data%20Structures.pdf#page=9)

![Original slide 9](assets/topic-08/009.jpg)

</details>

## Slide 10 — A Longer Example (cont.)

*Fig. 10.2 — Structure member operator and structure pointer operator (part 2 of 2).*

```c
   printf("%s%s%s\n%s%s%s\n%s%s%s\n", aCard.face, " of ", aCard.suit,
      cardPtr->face, " of ", cardPtr->suit,
      (*cardPtr).face, " of ", (*cardPtr).suit);
}
```

```text
Ace of Spades
Ace of Spades
Ace of Spades
```

[View the source figure](assets/topic-08/figures/struct2.png)

<details>
<summary>View original slide 10</summary>

[Open PDF at slide 10](original_slides/Topic%208%20-%20Data%20Structures/Topic%208%20-%20Data%20Structures.pdf#page=10)

![Original slide 10](assets/topic-08/010.jpg)

</details>

## Slide 11 — Structures + Pointers = Love

In the previous example, you may have noticed a pointer to a structure type.

- When you have a pointer to a structure, you access the fields of the structure pointed to using `->`

- This is syntactic sugar for pointer dereferencing and field access, combined into one operator:

  - `x ->y` $`\equiv`$ `(*x).y`

- It is almost always more efficient to pass structures *by reference* rather than *by value*

- You can allocate memory to a structure pointer the same way as everything else: using `malloc()` or `calloc()`.

  - Don’t forget to `free()`!

<details>
<summary>View original slide 11</summary>

[Open PDF at slide 11](original_slides/Topic%208%20-%20Data%20Structures/Topic%208%20-%20Data%20Structures.pdf#page=11)

![Original slide 11](assets/topic-08/011.jpg)

</details>

## Slide 12 — And Here’s Some Bitwise Apropos of Nothing

Bitwise operators will become very important when you start working with embedded systems, so let’s review them!

- `&` - bitwise and

- \- bitwise or

- `^` - bitwise xor

- `<<` - bitwise left shift

- `>>` - bitwise right shift

- `~` - bitwise complement

“Bitwise” means “by the bit,” where individual bits are the values under consideration, as we shall see...

<details>
<summary>View original slide 12</summary>

[Open PDF at slide 12](original_slides/Topic%208%20-%20Data%20Structures/Topic%208%20-%20Data%20Structures.pdf#page=12)

![Original slide 12](assets/topic-08/012.jpg)

</details>

## Slide 13 — And

Bitwise AND may be thought of as the application of a logical AND gate to each of the bits in the two operands sequentially. Common C applications include bitmasking.

|  x  |  y  | x & y |
|:---:|:---:|:-----:|
|  1  |  1  |   1   |
|  0  |  1  |   0   |
|  1  |  0  |   0   |
|  0  |  0  |   0   |

| Variable | Dec |    Binary    |
|:--------:|:---:|:------------:|
|   `x`    | 51  | `0b00110011` |
|   `y`    | 85  | `0b01010101` |
| `x & y`  | 17  | `0b00010001` |

![Slide 13 figure (andgate)](assets/topic-08/figures/andgate.png)

![Slide 13 figure (Transistor ANDgate)](assets/topic-08/figures/transistorandgate.png)

<details>
<summary>View original slide 13</summary>

[Open PDF at slide 13](original_slides/Topic%208%20-%20Data%20Structures/Topic%208%20-%20Data%20Structures.pdf#page=13)

![Original slide 13](assets/topic-08/013.jpg)

</details>

## Slide 14 — Or

Bitwise OR is applied in the same manner, but uses a logical OR operation.

|  x  |  y  | x y |
|:---:|:---:|:---:|
|  1  |  1  |  1  |
|  0  |  1  |  1  |
|  1  |  0  |  1  |
|  0  |  0  |  0  |

| Variable | Dec |    Binary    |
|:--------:|:---:|:------------:|
|   `x`    | 51  | `0b00110011` |
|   `y`    | 85  | `0b01010101` |
|  `x y`   | 119 | `0b01110111` |

![Slide 14 figure (orgate)](assets/topic-08/figures/orgate.png)

![Slide 14 figure (transistor Or Gate)](assets/topic-08/figures/transistororgate.png)

<details>
<summary>View original slide 14</summary>

[Open PDF at slide 14](original_slides/Topic%208%20-%20Data%20Structures/Topic%208%20-%20Data%20Structures.pdf#page=14)

![Original slide 14](assets/topic-08/014.jpg)

</details>

## Slide 15 — Xor

`^` means “exclusive or”, outputing 1 if the inputs are dissimilar. Common applications include bit toggling and arithmetic addition.

|  x  |  y  | x ^ y |
|:---:|:---:|:-----:|
|  1  |  1  |   0   |
|  0  |  1  |   1   |
|  1  |  0  |   1   |
|  0  |  0  |   0   |

| Variable | Dec |    Binary    |
|:--------:|:---:|:------------:|
|   `x`    | 51  | `0b00110011` |
|   `y`    | 85  | `0b01010101` |
| `x ^ y`  | 102 | `0b01100110` |

![Slide 15 figure (xorgate)](assets/topic-08/figures/xorgate.png)\
![Slide 15 figure (xor In Other Gates)](assets/topic-08/figures/xorinothergates.png)

<details>
<summary>View original slide 15</summary>

[Open PDF at slide 15](original_slides/Topic%208%20-%20Data%20Structures/Topic%208%20-%20Data%20Structures.pdf#page=15)

![Original slide 15](assets/topic-08/015.jpg)

</details>

## Slide 16 — Left Shift

The left shift operation `x <<y` moves the bit values of the number x by a number of bits y to the “left”.

- We consider “left” to be towards larger place values, in **big endian** systems (which are most of them).

- From a pragmatic standpoint, this is precisely the same as *multiplication* by $`2^{y}`$

![Slide 16 figure (ls)](assets/topic-08/figures/ls.png)

<details>
<summary>View original slide 16</summary>

[Open PDF at slide 16](original_slides/Topic%208%20-%20Data%20Structures/Topic%208%20-%20Data%20Structures.pdf#page=16)

![Original slide 16](assets/topic-08/016.jpg)

</details>

## Slide 17 — Right Shift

The right shift operation `x >>y` moves the bit values of the number x by a number of bits y to the “right”.

- Just like the last one, but in the reverse direction.

- From a pragmatic standpoint, this is precisely the same as *division* by $`2^{y}`$, with truncation.

![Slide 17 figure (rs)](assets/topic-08/figures/rs.png)

<details>
<summary>View original slide 17</summary>

[Open PDF at slide 17](original_slides/Topic%208%20-%20Data%20Structures/Topic%208%20-%20Data%20Structures.pdf#page=17)

![Original slide 17](assets/topic-08/017.jpg)

</details>

## Slide 18 — One’s Complement

The complement operator ~simply takes each bit and flips it.

| Variable | Dec |    Binary    |
|:--------:|:---:|:------------:|
|   `x`    | 51  | `0b00110011` |
|   `~x`   | 204 | `0b11001100` |

If you’re the type of nerd that likes to squeeze either speed or power efficiency out of your code, bitwise operations typically take far less circuitry (and in some cases time) than algebraic operations.

<details>
<summary>View original slide 18</summary>

[Open PDF at slide 18](original_slides/Topic%208%20-%20Data%20Structures/Topic%208%20-%20Data%20Structures.pdf#page=18)

![Original slide 18](assets/topic-08/018.jpg)

</details>

## Slide 19 — Some Common Operations using Bitwise

Subtraction using Bitwise

```c
int subtract(int x, int y)
{
  int borrow = 0;
    while (y != 0)
    {
        borrow = (~x) & y;
        x = x ^ y;
        y = borrow << 1;
    }
    return x;
}
```

Addition using Bitwise

```c
int Add(int x, int y)
{
  int carry = 0;
    while (y != 0)
    {
        carry = x & y;
        x = x ^ y;
        y = carry << 1;
    }
    return x;
}
```

<details>
<summary>View original slide 19</summary>

[Open PDF at slide 19](original_slides/Topic%208%20-%20Data%20Structures/Topic%208%20-%20Data%20Structures.pdf#page=19)

![Original slide 19](assets/topic-08/019.jpg)

</details>

## Slide 20 — Two’s Complement

Ever wondered how integers store negative numbers? The answer is in the title!

- Your computer interprets any integer with a leading 1 to be a negative number, so long as the integer doesn’t have the `unsigned` tag.

```c
printf("%d, %u\n", 0xFFFFFFFF, 0xFFFFFFFF);
printf("%d, %u\n", 0xFFFFFFFE, 0xFFFFFFFE);
printf("%d, %u\n", 0xFFFFFFFD, 0xFFFFFFFD);
printf("%d, %u\n", 0xFFFFFFFC, 0xFFFFFFFC);
```

```text
-1, 4294967295
-2, 4294967294
-3, 4294967293
-4, 4294967292
```

<details>
<summary>View original slide 20</summary>

[Open PDF at slide 20](original_slides/Topic%208%20-%20Data%20Structures/Topic%208%20-%20Data%20Structures.pdf#page=20)

![Original slide 20](assets/topic-08/020.jpg)

</details>

## Slide 21 — Two’s Complement (cont.)

- If you perform the two’s complement operation on a number, it flips the sign.

  - First: take the bitwise complement

  - Second: add 1 to the number

  - Third: Profit!

- The same procedure changes a negative number to positive.

<details>
<summary>View original slide 21</summary>

[Open PDF at slide 21](original_slides/Topic%208%20-%20Data%20Structures/Topic%208%20-%20Data%20Structures.pdf#page=21)

![Original slide 21](assets/topic-08/021.jpg)

</details>

## Slide 22 — Two’s Complement (cont.)

```c
printf("Hex\t\tUnsigned\tSigned\n");
int value = 0xAAAAAAAA;
printf("%x\t%u\t%d\n", value, value, value);
value = ~value;
printf("%x\t%u\t%d\n", value, value, value);
value += 1;
printf("%x\t%u\t%d\n", value, value, value);
```

```text
Hex     Unsigned    Signed
aaaaaaaa    2863311530  -1431655766
55555555    1431655765  1431655765
55555556    1431655766  1431655766
```

<details>
<summary>View original slide 22</summary>

[Open PDF at slide 22](original_slides/Topic%208%20-%20Data%20Structures/Topic%208%20-%20Data%20Structures.pdf#page=22)

![Original slide 22](assets/topic-08/022.jpg)

</details>

## Slide 23 — OK, but WHY does this work?

Let’s think about the addition operation.

- During decimal addition, we go through each pair of digits, starting with the least significant, and add the digits.

- If the result is greater than one digit, that result is added to the next place value.

- The procedure in binary is exactly the same.

![Slide 23 figure (binary Addition)](assets/topic-08/figures/binaryaddition.jpg)

<details>
<summary>View original slide 23</summary>

[Open PDF at slide 23](original_slides/Topic%208%20-%20Data%20Structures/Topic%208%20-%20Data%20Structures.pdf#page=23)

![Original slide 23](assets/topic-08/023.jpg)

</details>

## Slide 24 — OK, but WHY does this work? (cont.)

Consider the following:

|       |     |     |     |     |     |     |     |     |        |
|:-----:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:------:|
|   1   |  1  |  1  |  1  |     |     |     |     |     |        |
|       |  1  |  1  |  1  |  1  |  0  |  0  |  1  |  0  | (-14)  |
| $`+`$ |  0  |  0  |  0  |  1  |  1  |  0  |  0  |  1  | \(25\) |
|   1   |  0  |  0  |  0  |  0  |  1  |  0  |  1  |  1  | \(11\) |

Since the overflow digit is lost, this can be said to work!

<details>
<summary>View original slide 24</summary>

[Open PDF at slide 24](original_slides/Topic%208%20-%20Data%20Structures/Topic%208%20-%20Data%20Structures.pdf#page=24)

![Original slide 24](assets/topic-08/024.jpg)

</details>

## Slide 25 — A Brief Introduction to Graph Theory

In order to solve problems, we need mathematical models in which to express those problems. A very useful mathematical model used in algorithm design is the **graph**.

- A graph is a way of modelling the relationships between objects.

- A graph is defined (mathematically) as the ordered pair:
  ```math
  G = (V, E)
  ```

- Where $`V`$ is the set of **nodes** or **vertices**, and

- Is the set of edges, conforming to :
  ```math
  E \subseteq \{\{x,y\} | x,y \in V \wedge x \neq y\}
  ```

- The above means that an edge is defined as a pair of vertices, where the two vertices may not be the same.

<details>
<summary>View original slide 25</summary>

[Open PDF at slide 25](original_slides/Topic%208%20-%20Data%20Structures/Topic%208%20-%20Data%20Structures.pdf#page=25)

![Original slide 25](assets/topic-08/025.jpg)

</details>

## Slide 26 — Here’s an Example...

![Slide 26 figure (graph)](assets/topic-08/figures/graph.png)

In the above...

- $`V = \{1,2,3,4,5,6\}`$

- $`E = \{\{6,4\},\{4,5\},\{4,3\},\{5,1\},\{5,2\},\{3,2\},\{1,2\}\}`$

<details>
<summary>View original slide 26</summary>

[Open PDF at slide 26](original_slides/Topic%208%20-%20Data%20Structures/Topic%208%20-%20Data%20Structures.pdf#page=26)

![Original slide 26](assets/topic-08/026.jpg)

</details>

## Slide 27 — Directed Graphs

The previous two slide present graphs in their most general form. If we apply properties to graphs, we get some interesting structures.

- Directed Graphs:

  - If ordering of the numbers in an edge pair matters, the graph is **directed**.

  - Simply put, the graph has *arrows* instead of *straight lines*.

- Cyclic vs Acyclic Graphs:

  - A cyclic graph contains **cycles**.

  - If it is possible to return to any node by following the edges of a directed graph, then the graph is **cyclic**.

  - Otherwise it is **acyclic** (ay-sick-lick).

<details>
<summary>View original slide 27</summary>

[Open PDF at slide 27](original_slides/Topic%208%20-%20Data%20Structures/Topic%208%20-%20Data%20Structures.pdf#page=27)

![Original slide 27](assets/topic-08/027.jpg)

</details>

## Slide 28 — Directed Graphs

**Directed, Cyclic Graph**

![Slide 28 figure (directed)](assets/topic-08/figures/directed.png)

**Directed, Acyclic Graph**

![Slide 28 figure (directed Acyclic)](assets/topic-08/figures/directedacyclic.png)

Graphs have lots more properties than this, but this will do for now.

- In the context of C programming, we can make *nodes* with structures

- If our structure contains a pointer to another structure of the same type, this can be considered an *edge*.

<details>
<summary>View original slide 28</summary>

[Open PDF at slide 28](original_slides/Topic%208%20-%20Data%20Structures/Topic%208%20-%20Data%20Structures.pdf#page=28)

![Original slide 28](assets/topic-08/028.jpg)

</details>

## Slide 29 — Singly Linked Lists

A singly linked list is a graph where each node points to one other node, or no nodes, and no node is pointed to more than once.

- This effectively creates a linear data structure.

![Slide 29 figure (SLL simple)](assets/topic-08/figures/sll_simple.png)

- This is similar in many respects to our old friend the array, but with some key differences.

- This is how languages such as Lisp and Haskell store lists, their primary native aggregate data type.

<details>
<summary>View original slide 29</summary>

[Open PDF at slide 29](original_slides/Topic%208%20-%20Data%20Structures/Topic%208%20-%20Data%20Structures.pdf#page=29)

![Original slide 29](assets/topic-08/029.jpg)

</details>

## Slide 30 — Linked Lists with Structures

The nodes of the graph can be expressed as objects of a structure type in C. All we need to do is take an existing structure and add the self-referential pointer `*next`...

```c
struct SLLnode {
  char *name;
  char *email;
  int pinball;
  SLLnode *next;
};
```

- The last element in the list points to `NULL`.

- If we wish to refer to a singly linked list in `main()` or one of our functions, we need only a single node, from which we can access the rest.

  ```c
  struct SLLnode linkedList;
  ```

<details>
<summary>View original slide 30</summary>

[Open PDF at slide 30](original_slides/Topic%208%20-%20Data%20Structures/Topic%208%20-%20Data%20Structures.pdf#page=30)

![Original slide 30](assets/topic-08/030.jpg)

</details>

## Slide 31 — Linked Lists with Structures (cont.)

If we apply our data structure to the singly linked list structure, we get the following:

![Slide 31 figure (SLL)](assets/topic-08/figures/sll.png)

The more information that is contained in the structure, the more advantageous it is to organize it in this manner.

- If you want to pass the first node by reference to a function, keep in mind that within the function you will have to dereference the argument to get to the first node’s data.

<details>
<summary>View original slide 31</summary>

[Open PDF at slide 31](original_slides/Topic%208%20-%20Data%20Structures/Topic%208%20-%20Data%20Structures.pdf#page=31)

![Original slide 31](assets/topic-08/031.jpg)

</details>

## Slide 32 — Linked Lists vs Arrays

So why go to all the bother? Seems like a lot of work just to make something that functions roughly like an array.

- Because the list is not stored in contiguous memory, it can be dynamically grown or shrunk *without having to copy the whole array*.

- Because the next node is indicated with pointers, and those pointers may be modified, we can *insert an element* without having to move any of the other elements in memory.

However, there are some drawbacks.

- Because the nodes are not stored in contiguous memory, we can’t perform pointer arithmetic to find a particular index.

  - Instead, we have to *follow the node pointers.*

  - This means that finding the record at index `i` takes `i` operations, where an array can do it in 1.

<details>
<summary>View original slide 32</summary>

[Open PDF at slide 32](original_slides/Topic%208%20-%20Data%20Structures/Topic%208%20-%20Data%20Structures.pdf#page=32)

![Original slide 32](assets/topic-08/032.jpg)

</details>

## Slide 33 — Looking Back on Lists Past

Singly linked lists are awesome, but you can only traverse them in one direction.

- The **Doubly-Linked List** is a singly linked list, with the dded condition that each node has an edge that points to the node that points to it.

- No node may be pointed to more than twice.

![Slide 33 figure (DLL simple)](assets/topic-08/figures/dll_simple.png)

<details>
<summary>View original slide 33</summary>

[Open PDF at slide 33](original_slides/Topic%208%20-%20Data%20Structures/Topic%208%20-%20Data%20Structures.pdf#page=33)

![Original slide 33](assets/topic-08/033.jpg)

</details>

## Slide 34 — C Implementation

With the addition of one more pointer, `*prev`, we have made a singly linked list node into a doubly linked list node.

```c
struct DLLnode {
  char *name;
  char *email;
  int pinball;
  DLLnode *next;
  DLLnode *prev;
};
```

- The first element’s `prev` pointer will point to `NULL`

- The last element’s `next` pointer will also point to null.

- While a doubly linked list increases the amount of bookkeeping, it makes the list traversable in either direction.

<details>
<summary>View original slide 34</summary>

[Open PDF at slide 34](original_slides/Topic%208%20-%20Data%20Structures/Topic%208%20-%20Data%20Structures.pdf#page=34)

![Original slide 34](assets/topic-08/034.jpg)

</details>

## Slide 35 — C Implementation (cont.)

![Slide 35 figure (DLL)](assets/topic-08/figures/dll.png)

<details>
<summary>View original slide 35</summary>

[Open PDF at slide 35](original_slides/Topic%208%20-%20Data%20Structures/Topic%208%20-%20Data%20Structures.pdf#page=35)

![Original slide 35](assets/topic-08/035.jpg)

</details>

## Slide 36 — Binary Trees!

![Slide 36 figure (tree)](assets/topic-08/figures/tree.png)

<details>
<summary>View original slide 36</summary>

[Open PDF at slide 36](original_slides/Topic%208%20-%20Data%20Structures/Topic%208%20-%20Data%20Structures.pdf#page=36)

![Original slide 36](assets/topic-08/036.jpg)

</details>

## Slide 37 — Binary Trees!

A **binary tree** is an acyclic, directed graph, where each node may connect to at most two others.

- Trees have a **root node**, here $`R`$

  - The root of the tree is the node to which no other node points.

- For every vertex $`v`$, there is exactly one path to that vertex from the root node.

- Each node has exactly one **parent** (except for the root), and up to 2 **children**.

  - *binary* tree nodes have $`\leq 2`$ children.

  - *n-ary* tree nodes have $`\leq n`$ children.

![Root, parent and child relationships in a binary tree](assets/topic-08/figures/binary-tree.png)

<details>
<summary>View original slide 37</summary>

[Open PDF at slide 37](original_slides/Topic%208%20-%20Data%20Structures/Topic%208%20-%20Data%20Structures.pdf#page=37)

![Original slide 37](assets/topic-08/037.jpg)

</details>

## Slide 38 — Binary Trees!

- A **leaf node** is any node in the tree which does not point to any other nodes.

- A **stem node** is any node in the tree which does point to other nodes.

<!-- -->

- The **depth** of a tree is number of nodes in the longest branch. (i.e., the distance from the root to the furthest leaf in nodes)

- The nodes in a tree are organized into **levels**

  - All the nodes of the same distance to the root node are at the same level.

- The **width** of a level is the number of nodes in that level.

- A set of $`n \geq 0`$ disjoint trees is called a **forest**.

![Root, parent and child relationships in a binary tree](assets/topic-08/figures/binary-tree.png)

<details>
<summary>View original slide 38</summary>

[Open PDF at slide 38](original_slides/Topic%208%20-%20Data%20Structures/Topic%208%20-%20Data%20Structures.pdf#page=38)

![Original slide 38](assets/topic-08/038.jpg)

</details>

## Slide 39 — Implementation Considerations

Whereas the singly linked list had only one “next” pointer, The binary tree has two.

- By convention, we call these **left** and **right**

```c
struct  BinTree {
  int value;
  BinTree *left;
  BinTree *right;
};
```

- One interesting property of trees is that they are a *naturally inductive* data structure.

  - i.e., both the nodes pointed to by `left` and `right` can be rightly considered roots of their own trees.

  - Therefore, this is a natural application for *recursive algorithms*.

<details>
<summary>View original slide 39</summary>

[Open PDF at slide 39](original_slides/Topic%208%20-%20Data%20Structures/Topic%208%20-%20Data%20Structures.pdf#page=39)

![Original slide 39](assets/topic-08/039.jpg)

</details>

## Slide 40 — Tree Summing Algorithm

Let’s design an algorithm to recursively sum all the values in a tree!

The sum of a tree is the sum of the left tree, the right tree and the value of the root node.

1.  If the left tree doesn’t exist (i.e., is a null pointer), it’s sum is zero.

2.  If the left tree exists, we recursively call the summing function on the left tree, considering the node pointed to by the left pointer to be the new root node in this recursive call. We hold onto the return value for later.

3.  We repeat steps 2 and 3 with the right tree.

4.  We add the results of step 2 and 3 to the value of the root node, and return this value.

<details>
<summary>View original slide 40</summary>

[Open PDF at slide 40](original_slides/Topic%208%20-%20Data%20Structures/Topic%208%20-%20Data%20Structures.pdf#page=40)

![Original slide 40](assets/topic-08/040.jpg)

</details>

## Slide 41 — Example: Summing the Values in a Tree

![Slide 41 figure (summing tree 1)](assets/topic-08/figures/summing_tree_1.png)

![Slide 41 figure (summing tree 2)](assets/topic-08/figures/summing_tree_2.png)

![Slide 41 figure (summing tree 3)](assets/topic-08/figures/summing_tree_3.png)

![Slide 41 figure (summing tree 4)](assets/topic-08/figures/summing_tree_4.png)

![Slide 41 figure (summing tree 5)](assets/topic-08/figures/summing_tree_5.png)

![Slide 41 figure (summing tree 6)](assets/topic-08/figures/summing_tree_6.png)

<details>
<summary>View original slide 41</summary>

[Open PDF at slide 41](original_slides/Topic%208%20-%20Data%20Structures/Topic%208%20-%20Data%20Structures.pdf#page=41)

![Original slide 41](assets/topic-08/041.jpg)

</details>

## Slide 42 — Example: Summing the Values in a Tree (cont.)

![Slide 42 figure (summing tree 7)](assets/topic-08/figures/summing_tree_7.png) ![Slide 42 figure (summing tree 8)](assets/topic-08/figures/summing_tree_8.png) ![Slide 42 figure (summing tree 9)](assets/topic-08/figures/summing_tree_9.png) ![Slide 42 figure (summing tree 10)](assets/topic-08/figures/summing_tree_10.png)

This example overwrites node values with the results of summation. This is mostly for demonstration purposes, a real algorithm wouldn’t overwrite node contents like this!

<details>
<summary>View original slide 42</summary>

[Open PDF at slide 42](original_slides/Topic%208%20-%20Data%20Structures/Topic%208%20-%20Data%20Structures.pdf#page=42)

![Original slide 42](assets/topic-08/042.jpg)

</details>

## Slide 43 — Depth vs Breadth First Search

Searching a tree can go very differently depending on how you approach it.

- **Depth-First Search** (DFS)

  - Selects a branch and follows it until a leaf node is found.

  - If a leaf is reached without the searched-for item being found, DFS backtracks to the last node it made a branch decision on (with untried branches) and tries another branch.

  - Suitable for exploring decision branches in game AI

- **Breadth-First Search** (BFS)

  - Searches all of the nodes in one level of the tree before moving on to the next.

  - Requires more traversal / bookkeeping than DFS.

  - Finds minimum branch depth much faster than DFS.

DFS vs BFS is a popular topic among people who think computer algorithms have applications to human behaviour.

<details>
<summary>View original slide 43</summary>

[Open PDF at slide 43](original_slides/Topic%208%20-%20Data%20Structures/Topic%208%20-%20Data%20Structures.pdf#page=43)

![Original slide 43](assets/topic-08/043.jpg)

</details>

## Slide 44 — Binary Search Trees!

Both DFS and BFS assume nothing about the structure of the data contained in the tree (aside from the fact it is a tree). If we give trees certain mathematical properties, we can write algorithms that vastly improve general-case runtimes!

The **Binary Search Tree Property** is as follows:

- If a node has a left child node, the value of that node is less than or equal to the value of the parent node.

- If a node has a right child node, the value of that node is greater than the parent node.

![Slide 44 figure (BST simple)](assets/topic-08/figures/bst_simple.png)

Depending on who writes the definition, duplicate elements are sometimes disallowed.

<details>
<summary>View original slide 44</summary>

[Open PDF at slide 44](original_slides/Topic%208%20-%20Data%20Structures/Topic%208%20-%20Data%20Structures.pdf#page=44)

![Original slide 44](assets/topic-08/044.jpg)

</details>

## Slide 45 — Binary Search Trees: Pros and Cons

Pros:

- Best case scenario runtime for search, insertion and deletion operations is $`O(d)`$, Where $`d`$ is the depth of the tree.

  - In the best case scenario, the depth of the tree is $`log_2(n)`$, where $`n`$ is the number of nodes.

Cons:

- The worst case scenario for $`d`$ is $`n`$

  - This is a tree with only one branch, (basically a linked list).

- The search tree property is maintained, which requires some extra book-keeping.

To address the drawbacks of unbalanced trees, BSTs in practice often use *balancing algorithms*, such as **Red Black Trees** or **Adelson-Velsky and Landis (AVL) Trees**.

<details>
<summary>View original slide 45</summary>

[Open PDF at slide 45](original_slides/Topic%208%20-%20Data%20Structures/Topic%208%20-%20Data%20Structures.pdf#page=45)

![Original slide 45](assets/topic-08/045.jpg)

</details>

## Slide 46 — The Last Slide Comic...

![Slide 46 figure (fortran Cookie)](assets/topic-08/figures/fortrancookie.png)

<details>
<summary>View original slide 46</summary>

[Open PDF at slide 46](original_slides/Topic%208%20-%20Data%20Structures/Topic%208%20-%20Data%20Structures.pdf#page=46)

![Original slide 46](assets/topic-08/046.jpg)

</details>
