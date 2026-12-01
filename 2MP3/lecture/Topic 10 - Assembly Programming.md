# Topic 10 - Assembly Programming

[Original PDF](original_slides/Topic%2010%20-%20Assembly%20Programming/Topic%2010%20-%20Assembly%20Programming.pdf) · [Source examples](../example/Topic%2010%20-%20Assembly%20Programming/)

Slide numbers match the original PDF. Code and formulas follow the lecture source.

## Slide 1 — Title page

MECHTRON 2MP3 - Programming for Mechatronics

**Topic 10 - Assembly Programming**\
NCC Moore\
McMaster University\
Fall 2020

<details>
<summary>View original slide 1</summary>

[Open PDF at slide 1](original_slides/Topic%2010%20-%20Assembly%20Programming/Topic%2010%20-%20Assembly%20Programming.pdf#page=1)

![Original slide 1](assets/topic-10/001.jpg)

</details>

## Slide 2 — Contents

- Introduction to Assembly Programming

- Assembly Programming Basics

- Control Flow

- Memory Interactions

<details>
<summary>View original slide 2</summary>

[Open PDF at slide 2](original_slides/Topic%2010%20-%20Assembly%20Programming/Topic%2010%20-%20Assembly%20Programming.pdf#page=2)

![Original slide 2](assets/topic-10/002.jpg)

</details>

## Slide 3 — Justice Friends, Assemble!

For the little while, we are going to be learning how to program assembly code.

- When programming in assembly, you are programming directly using the instructions provided by your CPU.

- Assembly is the lowest level language it is possible to program in while still using a CPU.

  - Technically speaking, FPGA programming is even lower level, since you are “programming” circuits, rather than instructions in pre-built circuits, but FPGAs are beyond the scope of this course.

  - You’ll see them in 3rd year though.

- Because it is such a low level language, there are very few mathematical abstractions available to you.

- Assembly programming in the real world requires an intimate knowledge of processor architecture.

*Assembly programming is a highly specialized skill!*

<details>
<summary>View original slide 3</summary>

[Open PDF at slide 3](original_slides/Topic%2010%20-%20Assembly%20Programming/Topic%2010%20-%20Assembly%20Programming.pdf#page=3)

![Original slide 3](assets/topic-10/003.jpg)

</details>

## Slide 4 — CPUs and Instruction Sets

In general, a CPU executes instructions over the data held in registers in the CPU itself.

- The set of instructions which a CPU is designed with is known as the CPU’s ISA (or **Instruction Set Architecture**).

- The instruction set is very important, because it determines what operations occur in hardware, and what operations occur in software.

- ISAs are documented in very long specification documents, maintained by companies (Like Intel) and organizations (like the Risc-V foundation).

- Some ISAs are proprietary, others are open-source.

- While most ISAs can be relied upon to implement common features (such as arithmetic and bitwise operators), *each ISA has its own assembly language!*

<details>
<summary>View original slide 4</summary>

[Open PDF at slide 4](original_slides/Topic%2010%20-%20Assembly%20Programming/Topic%2010%20-%20Assembly%20Programming.pdf#page=4)

![Original slide 4](assets/topic-10/004.jpg)

</details>

## Slide 5 — CISC vs RISC

Instruction Sets are generally placed in one of two categories:

- CISC - Complex Instruction Set Computer

  - These tend to be the older, well established, proprietary ISAs.

  - A large set of instructions means these CPUs are highly complex and expensive.

  - Typical for desktop, supercomputer, and other high-horsepower applications.

- RISC - Reduced Instruction Set Computer

  - The mass deployment of smart phones (many of which run on ARM) has established RISC processors as as well established as CISC processors.

  - A smaller set of instructions means more functionality is left to software, but with the benefit of a far less complex processor.

  - Typical in mobile and embedded systems, where an expensive processor would be overkill.

<details>
<summary>View original slide 5</summary>

[Open PDF at slide 5](original_slides/Topic%2010%20-%20Assembly%20Programming/Topic%2010%20-%20Assembly%20Programming.pdf#page=5)

![Original slide 5](assets/topic-10/005.jpg)

</details>

## Slide 6 — Some Instruction Sets

- `x86-64` - The instruction set for 64 bit AMD and Intel processors

  - Used in laptops, servers, and other high-powered computers.

- `ARM` - Advanced RISC Machine

  - Common among smartphone and tablet devices.

- `RISC-V` - An up-and-coming open source ISA.

  - So far, most RISC-V usecases seem to be in embedded systems and hardware peripherals.

  - RISC-V is still quite recent at time of writing, so it is probable it hasn’t found it’s niche yet.

Just as the C standard has a number of implementations, ISAs can have a number of assembler implementations which all implement the same ISA to varying degrees.

<details>
<summary>View original slide 6</summary>

[Open PDF at slide 6](original_slides/Topic%2010%20-%20Assembly%20Programming/Topic%2010%20-%20Assembly%20Programming.pdf#page=6)

![Original slide 6](assets/topic-10/006.jpg)

</details>

## Slide 7 — The Lifecycle of an ISA

To understand the differences between the ISAs on the previous slide, it is important to understand how they come about.

- In a lot of ways, the development of an ISA is similar to the development of a programming language.

- While an ISA may start small, over time things tend to get added to it, as the designers watch how the ISA is used.

  - This is the same as how `long` and `short` ints were added to C.

- Once an inclusion has been made, that inclusion tends to be permanent, as removing a feature or instruction always runs the risk of invalidating the existing code base.

- The end result is that, over time, an ISA grows more and more complex, making the CPU larger and more expensive over time (though the added features do represent some degree of improvement.)

<details>
<summary>View original slide 7</summary>

[Open PDF at slide 7](original_slides/Topic%2010%20-%20Assembly%20Programming/Topic%2010%20-%20Assembly%20Programming.pdf#page=7)

![Original slide 7](assets/topic-10/007.jpg)

</details>

## Slide 8 — The Lifecycle of an ISA (cont.)

- At a certain point, an ISA begins pricing itself out of the market with respect to certain applications.

  - i.e., the processor in your laptop wouldn’t even fit in a kitchen timer, let alone the power requirements and expense.

- This allows a competing ISA which meets the needs of the abandoned market to gain adoption.

- As this new ISA gains users, there is increasing pressure to include additional features and instructions, which drives up cost, and the cycle continues.

<details>
<summary>View original slide 8</summary>

[Open PDF at slide 8](original_slides/Topic%2010%20-%20Assembly%20Programming/Topic%2010%20-%20Assembly%20Programming.pdf#page=8)

![Original slide 8](assets/topic-10/008.jpg)

</details>

## Slide 9 — Assembly Programming Basics

In order to program in assembly, you have to unlearn pretty much everything you know from C and Python.

- We are used to statements being assignments, flow control, declarations, and other assorted things.

- In assembly, each statement is *a single CPU instruction*.

  - This means no assignment statements.

  - This means no if statements.

  - This means no while loops.

- Even things like functions and symbolic variables are very different in an assembly environment.

- About the only concept that isn’t radically different is pointers.

- Oh yeah, we are really out in the woods here.

<details>
<summary>View original slide 9</summary>

[Open PDF at slide 9](original_slides/Topic%2010%20-%20Assembly%20Programming/Topic%2010%20-%20Assembly%20Programming.pdf#page=9)

![Original slide 9](assets/topic-10/009.jpg)

</details>

## Slide 10 — Assembly Programming Survival Kit

- In this course we are going to learn the rudiments of the `ARM` assembly language.

- It is highly probable that you will be trying out ARM assembly on a system that does not have an ARM processor.

- As such, we’ll need an *emulator* to be able to write and execute ARM assembly instructions.

- **VisUAL** is such an emulator.

  - Please download and install the following: <https://salmanarif.bitbucket.io/visual/downloads.html>

- `VisUAL` doesn’t support enough features to be something you would use in a practical scenario.

  - It’s closer to a debugging IDE, but it’ll do for instructional purposes...

<details>
<summary>View original slide 10</summary>

[Open PDF at slide 10](original_slides/Topic%2010%20-%20Assembly%20Programming/Topic%2010%20-%20Assembly%20Programming.pdf#page=10)

![Original slide 10](assets/topic-10/010.jpg)

</details>

## Slide 11 — Hello, Assembly World!

Consider the following C code:

```c
    int total = 0;
    int i = 10;
    do {
        total += i;
        i--;
    } while (i != 0);
```

The equivalent assembly code is as follows:

```asm
    MOV   R0, #0  ; R0 accumulates total
    MOV   R1, #10 ; R1 is the counter
again ADD   R0, R0, R1
    SUBS  R1, R1, #1
    BNE   again
```

<details>
<summary>View original slide 11</summary>

[Open PDF at slide 11](original_slides/Topic%2010%20-%20Assembly%20Programming/Topic%2010%20-%20Assembly%20Programming.pdf#page=11)

![Original slide 11](assets/topic-10/011.jpg)

</details>

## Slide 12

![Slide 12 figure (Visual1)](assets/topic-10/figures/visual1.png)

<details>
<summary>View original slide 12</summary>

[Open PDF at slide 12](original_slides/Topic%2010%20-%20Assembly%20Programming/Topic%2010%20-%20Assembly%20Programming.pdf#page=12)

![Original slide 12](assets/topic-10/012.jpg)

</details>

## Slide 13

![Slide 13 figure (Visual2)](assets/topic-10/figures/visual2.png)

<details>
<summary>View original slide 13</summary>

[Open PDF at slide 13](original_slides/Topic%2010%20-%20Assembly%20Programming/Topic%2010%20-%20Assembly%20Programming.pdf#page=13)

![Original slide 13](assets/topic-10/013.jpg)

</details>

## Slide 14 — So let’s break it down...

Assembly programs are broken down by tab separated **columns**. You can think of an assembly program as being like a table:

| Labels | Instructions | Op1   | Op2  | Op3 |
|:-------|:-------------|:------|:-----|:----|
|        | MOV          | R0    | \#0  |     |
|        | MOV          | R1    | \#10 |     |
| again  | ADD          | R0    | R0   | R1  |
|        | SUBS         | R1    | R1   | \#1 |
|        | BNE          | again |      |     |

<details>
<summary>View original slide 14</summary>

[Open PDF at slide 14](original_slides/Topic%2010%20-%20Assembly%20Programming/Topic%2010%20-%20Assembly%20Programming.pdf#page=14)

![Original slide 14](assets/topic-10/014.jpg)

</details>

## Slide 15 — Instructions and Operands

The above example uses four different instructions:

- `MOV Op1, Op2`

  - Moves the contents of Op2 into Op1. C equivalent:

```c
Op1 = Op2;
```

- `ADD Op1, Op2, Op3`

  - Computes the arithmetic addition of Op2 and Op3, and stores in in Op1. C equivalent:

```c
Op1 = Op2 + Op3;
```

- `SUBS`

  - Computes the arithmetic subtraction of Op3 from Op2, and stores the result in Op1.

  - This instruction is actually `SUB + S`, where the `S` suffix indicates that the instruction also sets the status register.

  - This is necessary for control flow purposes.

<details>
<summary>View original slide 15</summary>

[Open PDF at slide 15](original_slides/Topic%2010%20-%20Assembly%20Programming/Topic%2010%20-%20Assembly%20Programming.pdf#page=15)

![Original slide 15](assets/topic-10/015.jpg)

</details>

## Slide 16 — Instructions and Operands (cont.)

- Equivalent C code for `SUB`

```c
Op1 = Op2 - Op3;
```

- `BNE`

  - Another compound instruction, standing for “Branch : Not Equals”

  - Branch statements conditionally jump execution to the specified label.

  - The `S` suffix on `SUBS` tells the CPU to also set flags in the status register for this instruction.

  - The branch statement reads the status register, and only executes the jump if the status register is in the correct state. If the condition is not met, control is not sent back to the label, terminating the loop.

<details>
<summary>View original slide 16</summary>

[Open PDF at slide 16](original_slides/Topic%2010%20-%20Assembly%20Programming/Topic%2010%20-%20Assembly%20Programming.pdf#page=16)

![Original slide 16](assets/topic-10/016.jpg)

</details>

## Slide 17 — Registers, Literals, and the Art of Motorcycle Maintenance

Registers?

- In ARM architecture, there are 13, general purpose 64-bit registers that can be interacted with.

- You can reference these as operands by name (`R0`, `R1`, etc.)

- There are also a number of reserved registers, such as the status register mentioned above.

And literals?

- In ARM assembly, literals are prepended with the octothorpe (`#`) character.

- They obviously can’t be written to, but otherwise function as you would expect.

<details>
<summary>View original slide 17</summary>

[Open PDF at slide 17](original_slides/Topic%2010%20-%20Assembly%20Programming/Topic%2010%20-%20Assembly%20Programming.pdf#page=17)

![Original slide 17](assets/topic-10/017.jpg)

</details>

## Slide 18 — Go with the (Control) Flow!

![Slide 18 figure (old days)](assets/topic-10/figures/old_days.png)

<details>
<summary>View original slide 18</summary>

[Open PDF at slide 18](original_slides/Topic%2010%20-%20Assembly%20Programming/Topic%2010%20-%20Assembly%20Programming.pdf#page=18)

![Original slide 18](assets/topic-10/018.jpg)

</details>

## Slide 19 — Rejecting Society’s Labels

Do you remember goto statements in C? In assembly that’s all you got!

- Like in C, you can add labels to your code by simply typing the name of the label in the first column.

- You can either include an instruction on the same line or not, the assembler doesn’t care.

  - Leaving a space can improve readability.

```asm
again ADD   R0, R0, R1 ; this is the same...
yetAgain           ; as this.
    ADD   R0, R0, R1
```

- We can move execution to any label using the `B` or “branch” instruction.

- This is also known as an *unconditional jump*.

<details>
<summary>View original slide 19</summary>

[Open PDF at slide 19](original_slides/Topic%2010%20-%20Assembly%20Programming/Topic%2010%20-%20Assembly%20Programming.pdf#page=19)

![Original slide 19](assets/topic-10/019.jpg)

</details>

## Slide 20 — Comparisons, and the Status Register

- In the previous example, we ask the subtraction operation to write to the status register if underflow occurs.

- We then use a *conditional jump* to continue executing a set of instructions until such underflow occurs.

- This creates a *loop*.

- We can send information to the status register manually using the `CMP` instruction.

- The 32-bit **Current Program Status Register** keeps track of various pieces of information related to the execution of the current program.

  - Much of this takes the form of `status bits`, or **flags**.

<details>
<summary>View original slide 20</summary>

[Open PDF at slide 20](original_slides/Topic%2010%20-%20Assembly%20Programming/Topic%2010%20-%20Assembly%20Programming.pdf#page=20)

![Original slide 20](assets/topic-10/020.jpg)

</details>

## Slide 21 — The Status Register

![Slide 21 figure (cpsr)](assets/topic-10/figures/cpsr.png)

Here are the important ones:

- `N` (Negative) - Indicates that a value is negative

- `Z` (Zero) - Indicates that an appropriate instruction produces zero as a result.

- `C` (Carry) - Indicates that an operation required borrowing (as in subtraction).

- `V` (Overflow) - Set if a result goes beyond the range of numbers that can be represented in signed, two’s complement format.

The rest are unimportant (in this class at least)...

<details>
<summary>View original slide 21</summary>

[Open PDF at slide 21](original_slides/Topic%2010%20-%20Assembly%20Programming/Topic%2010%20-%20Assembly%20Programming.pdf#page=21)

![Original slide 21](assets/topic-10/021.jpg)

</details>

## Slide 22 — B Conditional

In ARM assembly, the `B` instruction has a number of suffixes, which examine the state of the status register.

| Suffix | Description     |     Flag Status      |
|:------:|:----------------|:--------------------:|
|   EQ   | Equality        |        Z == 1        |
|   NE   | Inequality      |        Z == 0        |
|   GT   | Signed $`>`$    | (Z == 0) && (N == V) |
|   LT   | Signed $`<`$    |       (N != V)       |
|   GE   | Signed $`\geq`$ |       (N == V)       |
|   LE   | Signed $`\leq`$ |    (Z==1) (N!=V)     |
|   MI   | Negative        |         N==1         |
|   PL   | Positive        |         N==0         |

<details>
<summary>View original slide 22</summary>

[Open PDF at slide 22](original_slides/Topic%2010%20-%20Assembly%20Programming/Topic%2010%20-%20Assembly%20Programming.pdf#page=22)

![Original slide 22](assets/topic-10/022.jpg)

</details>

## Slide 23 — B Conditional

|    AL    | Always executed               |        –         |
|:--------:|:------------------------------|:----------------:|
|    NV    | Never executed                |        –         |
|    VS    | Signed Overflow               |       V==1       |
|    VC    | No signed Overflow            |       V==0       |
| CS or HS | Unsigned $`\geq`$ (Carry Set) |       C==1       |
| CC or LO | Unsigned $`<`$ (Carry Clear)  |       C==0       |
|    HI    | Unsigned $`>`$                | (C==1) && (Z==0) |
|    LS    | Unsigned $`\leq`$             |  (C==0) (Z==0)   |

We can deduce that `CMP R0, R1` sets status registers by *subtracting R1 from R0*.

<details>
<summary>View original slide 23</summary>

[Open PDF at slide 23](original_slides/Topic%2010%20-%20Assembly%20Programming/Topic%2010%20-%20Assembly%20Programming.pdf#page=23)

![Original slide 23](assets/topic-10/023.jpg)

</details>

## Slide 24 — Reconstructed If Statements

In this program, We take different branches based on whether R0 and R1 are equal.

- Note the `B+EQ` and `B+NE` branch instructions.

- Note also the unconditional jumps to the `endif` label.

- While this program labels an if-structure explicitly, labels may only occur once in an assembly file, so this style of labelling is not practical.

```asm
    mov   R0, #10
    mov   R1, #15
if
    cmp   R0, R1
    BEQ   true
    BNE   false
true
    mov   R2, #1
    B   endif
false
    mov   R2, #2
    B   endif
endif
    mov   R0, #0
```

<details>
<summary>View original slide 24</summary>

[Open PDF at slide 24](original_slides/Topic%2010%20-%20Assembly%20Programming/Topic%2010%20-%20Assembly%20Programming.pdf#page=24)

![Original slide 24](assets/topic-10/024.jpg)

</details>

## Slide 25 — Decreased Instructions: Increased Efficiency!

The following changes reduce the number of instructions needed.

- Line 5 is redundant: if line 6 doesn’t jump to line 10, execution would pass to line 7 anyways.

- The `if` and `true` labels are never used, and therefore redundant.

- The jump on line 12 to line 13 is similarly redundant.

```asm
    mov   R0, #10
    mov   R1, #15
if
    cmp   R0, R1
    BEQ   true
    BNE   false
true
    mov   R2, #1
    B   endif
false
    mov   R2, #2
    B   endif
endif
    mov   R0, #0
```

<details>
<summary>View original slide 25</summary>

[Open PDF at slide 25](original_slides/Topic%2010%20-%20Assembly%20Programming/Topic%2010%20-%20Assembly%20Programming.pdf#page=25)

![Original slide 25](assets/topic-10/025.jpg)

</details>

## Slide 26 — Decreased Instructions: Increased Efficiency!

While this code is more efficient than the code on the previous slide, we’ve taken a major hit in terms of readability, particularly as the scallywag who wrote this code didn’t leave any comments. Often the purpose of writing in assembly is to perform these sorts of optimizations, at the expense of readability. This is one of the reasons assembly has a reputation for being difficult, and used by a small number of people.

```asm
    mov   R0, #10
    mov   R1, #15
    cmp   R0, R1
    BNE   false
    mov   R2, #1
    B   endif
false
    mov   R2, #2
endif
    mov   R0, #0
```

<details>
<summary>View original slide 26</summary>

[Open PDF at slide 26](original_slides/Topic%2010%20-%20Assembly%20Programming/Topic%2010%20-%20Assembly%20Programming.pdf#page=26)

![Original slide 26](assets/topic-10/026.jpg)

</details>

## Slide 27 — Let’s Expand that Earlier Example...

Rather than relying on the subtraction instruction to set the comparison flags, we can use `CMP` explicitly.

```asm
    MOV   R0, #0  ; R0 accumulates total
    MOV   R1, #10 ; R1 is the counter
repeat  ADD   R0, R0, R1
    SUB   R1, R1, #1
    CMP   R1, #0 ; see if R1 has reached 0
    BNE   repeat ; if not, go back to label.
```

<details>
<summary>View original slide 27</summary>

[Open PDF at slide 27](original_slides/Topic%2010%20-%20Assembly%20Programming/Topic%2010%20-%20Assembly%20Programming.pdf#page=27)

![Original slide 27](assets/topic-10/027.jpg)

</details>

## Slide 28 — Straight Outta Registers

Up to this point, we have been working exclusively with register memory, but other types of memory exist too you know!

- Over the next few slides, we’ll see how to:

  - Declare and initialize regions of memory

  - Find the addresses of declared memory cells

  - Load data from memory into registers

  - Store data from registers back into memory.

- The key to understanding this process is that *only registers may execute data manipulations*.

- C handles these procedures in such a manner that it looks like you are manipulating main memory directly when that’s *technically impossible!*

<details>
<summary>View original slide 28</summary>

[Open PDF at slide 28](original_slides/Topic%2010%20-%20Assembly%20Programming/Topic%2010%20-%20Assembly%20Programming.pdf#page=28)

![Original slide 28](assets/topic-10/028.jpg)

</details>

## Slide 29 — Declaring Data

In order to declare memory, we have a special type of statement:

```asm
myVar DCD 77
array DCD 4, 8, 15, 16, 23, 42
```

- These are **assembler directives**, and not directly instructions for the CPU.

- You may declare either a single element or a sequence of elements.

  - `myVar` is declared as a variable.

  - `array` is declared as an array.

- The numbers you provide afterwards initialize the memory.

- These “variables” may *not* be used directly to access the data within. There’s no in-place dereferencing operator!

<details>
<summary>View original slide 29</summary>

[Open PDF at slide 29](original_slides/Topic%2010%20-%20Assembly%20Programming/Topic%2010%20-%20Assembly%20Programming.pdf#page=29)

![Original slide 29](assets/topic-10/029.jpg)

</details>

## Slide 30 — Loading Data

In order to load data from a declared memory region into a register, you need the following operations:

```asm
    ADR   R1, myVar
    LDR   R2, [R1]
```

- The `ADR` command is equivalent to C’s `&` address of operator, but of course storing the result in the first operand.

  - In this case, we are storing the address in R1.

- The `LDR` command loads the data at the address specified by the second argument, and stores it in the register specified by the first.

  - In this example, the data at `myVar` (77), will be loaded into R2.

  - The `[]` square braces around R1 are equivalent to C’s dereferencing operator `*`.

<details>
<summary>View original slide 30</summary>

[Open PDF at slide 30](original_slides/Topic%2010%20-%20Assembly%20Programming/Topic%2010%20-%20Assembly%20Programming.pdf#page=30)

![Original slide 30](assets/topic-10/030.jpg)

</details>

## Slide 31 — Storing Data

Storing memory from registers into memory requires but a single instruction:

```asm
    STR   R2, [R1]
```

- The only catch here is that the operands are in the reverse of their usual order.

  - We are storing the data in Operand 1 in the memory address indicated by Operand 2.

- This means that, in order to write data into memory, we either need to dedicate a register to holding onto that variable’s memory address, or we need to keep loading that address using `ADR`.

<details>
<summary>View original slide 31</summary>

[Open PDF at slide 31](original_slides/Topic%2010%20-%20Assembly%20Programming/Topic%2010%20-%20Assembly%20Programming.pdf#page=31)

![Original slide 31](assets/topic-10/031.jpg)

</details>

## Slide 32 — A Suitably Complicated Example

Let’s consider the problem of taking the sum of an array. We’ll make the following assumptions:

- We wish to sum an array that has been declared in the assembler directives (so no reading outside data)

- The size of the array we are working with is also stored in this declared memory

- We wish to output the result to a memory address.

The following declarations will be used:

```asm
array DCD   10,20,30,40,50
size  DCD   20 ; size of the array IN BYTES
result  DCD   0
```

<details>
<summary>View original slide 32</summary>

[Open PDF at slide 32](original_slides/Topic%2010%20-%20Assembly%20Programming/Topic%2010%20-%20Assembly%20Programming.pdf#page=32)

![Original slide 32](assets/topic-10/032.jpg)

</details>

## Slide 33 — A Suitably Complicated Example (cont.)

Next, we need to lay out our registers.

- R0 will be the memory address of the array, since we need it throughout to access different elements.

- R1 will be the size of the array. Since we only need this value to be set once (like a `const` parameter), we don’t need to maintain the memory address of `size`.

- To compute the sum, we will need an accumulator and a counter, so let’s make them R2 and R3 respectively.

- To store the result, we’ll need a register for the address of the memory cell we wish to store the result in. Make it R4.

<details>
<summary>View original slide 33</summary>

[Open PDF at slide 33](original_slides/Topic%2010%20-%20Assembly%20Programming/Topic%2010%20-%20Assembly%20Programming.pdf#page=33)

![Original slide 33](assets/topic-10/033.jpg)

</details>

## Slide 34 — A Suitably Complicated Example (cont.)

```asm
ADR   R0, array   ; store address of array in ADR
ADR   R1, size    ; stores the address of the size of the array in R1
LDR   R1, [R1]    ; moves the data stored at the location of size to R1
MOV   R2, #0    ; R2 is the sum
MOV   R3, #0    ; R3 keeps track of the address offset
ADR   R4, result  ; R4 stores the address we want to put the output in
```

<details>
<summary>View original slide 34</summary>

[Open PDF at slide 34](original_slides/Topic%2010%20-%20Assembly%20Programming/Topic%2010%20-%20Assembly%20Programming.pdf#page=34)

![Original slide 34](assets/topic-10/034.jpg)

</details>

## Slide 35 — A Suitably Complicated Example (cont.)

Once our registers and data are set up, we can proceed to the “meat” of the algorithm.

- Fundamentally, to compute the sum of the array, we need to loop over the array until the maximal element in the array is reached.

- In C code, it would look like this:

```c
for (int i = 0; i < size; i++) {
  sum += array[i]
}
```

- We know how to:

  - increment i (using `ADD`)

  - test the condition `i < size` (using `CMP`)

  - create the loop itself (using `B + COND`)

<details>
<summary>View original slide 35</summary>

[Open PDF at slide 35](original_slides/Topic%2010%20-%20Assembly%20Programming/Topic%2010%20-%20Assembly%20Programming.pdf#page=35)

![Original slide 35](assets/topic-10/035.jpg)

</details>

## Slide 36 — A Suitably Complicated Example

What we *don’t* know how to do is read the element of an array at a specified index i.

- Because the elements of the array must be loaded from memory, we must use the `LDR` instruction to do so.

- You can use `[Register, Offset]` to dereference a memory address with the given offset.

  - The offset may be a register or a literal, but in this case we’ll use a register.

Putting that together we get the following:

```asm
LDR   R5, [R0, R3] ; Load the element at the address of R0 plus the offset R3 into R5
ADD   R2, R2, R5 ; Add R2 and R5, storing in R2
```

This implements `sum += array[i]`

<details>
<summary>View original slide 36</summary>

[Open PDF at slide 36](original_slides/Topic%2010%20-%20Assembly%20Programming/Topic%2010%20-%20Assembly%20Programming.pdf#page=36)

![Original slide 36](assets/topic-10/036.jpg)

</details>

## Slide 37 — Putting it all together

```asm
;;;   Program to sum the elements of an array
array DCD   10,20,30,40,50
size  DCD   20        ; Size of the array IN BYTES
result  DCD   0
start
    ADR   R0, array   ; store address of array in ADR
    ADR   R1, size  ; stores the address of the size of the array in R1
    LDR   R1, [R1]  ; moves the data stored at the location of size to R1
    MOV   R2, #0    ; R2 is the sum
    MOV   R3, #0    ; R3 keeps track of the address offset
    ADR   R4, result  ; R4 stores the address we want to put the output in
```

<details>
<summary>View original slide 37</summary>

[Open PDF at slide 37](original_slides/Topic%2010%20-%20Assembly%20Programming/Topic%2010%20-%20Assembly%20Programming.pdf#page=37)

![Original slide 37](assets/topic-10/037.jpg)

</details>

## Slide 38 — Putting it all together

```asm
loop
    LDR   R5, [R0, R3] ; Load the element at the address of R0 plus the offset R3 into R5
    ADD   R2, R2, R5 ; R2 + R5, storing in R2
    ADD   R3, R3, #4 ; Increment R3 by the size of an integer
    CMP   R3, R1    ; Compare the index with the size
    BLT   loop      ; Repeat the loop if i < size
finish
    STR   R2, [R4]    ; Store the sum in result

    END
```

<details>
<summary>View original slide 38</summary>

[Open PDF at slide 38](original_slides/Topic%2010%20-%20Assembly%20Programming/Topic%2010%20-%20Assembly%20Programming.pdf#page=38)

![Original slide 38](assets/topic-10/038.jpg)

</details>

## Slide 39 — Analyzing our Execution

VisUAL will show us what our stored memory values are if we select `tools `$`>>`$` View memory contents`

![Slide 39 figure (mem1)](assets/topic-10/figures/mem1.png)

This is what it looks like after the `start` block.

<details>
<summary>View original slide 39</summary>

[Open PDF at slide 39](original_slides/Topic%2010%20-%20Assembly%20Programming/Topic%2010%20-%20Assembly%20Programming.pdf#page=39)

![Original slide 39](assets/topic-10/039.jpg)

</details>

## Slide 40 — Analyzing our Execution

![Slide 40 figure (mem2)](assets/topic-10/figures/mem2.png)

This is what it looks like on termination.

<details>
<summary>View original slide 40</summary>

[Open PDF at slide 40](original_slides/Topic%2010%20-%20Assembly%20Programming/Topic%2010%20-%20Assembly%20Programming.pdf#page=40)

![Original slide 40](assets/topic-10/040.jpg)

</details>

## Slide 41 — Analyzing our Execution

![Slide 41 figure (mem2)](assets/topic-10/figures/mem2.png)

This is what it looks like on termination.

<details>
<summary>View original slide 41</summary>

[Open PDF at slide 41](original_slides/Topic%2010%20-%20Assembly%20Programming/Topic%2010%20-%20Assembly%20Programming.pdf#page=41)

![Original slide 41](assets/topic-10/041.jpg)

</details>

## Slide 42 — A Note on Indexes

- Notice how we are incrementing R3 by 4 each iteration?

- In C, we don’t have to worry about the data width of the elements of our array. This is taken care of for us by the type system.

- You may have noticed that Assembly doesn’t have a type system!

- This means that we have to *manually align our pointers to words in memory*.

- Since integers are 4 bytes in size, we increment by +4, rather than +1.

- The memory map can verify for you what your words size is for a specified operation.

<details>
<summary>View original slide 42</summary>

[Open PDF at slide 42](original_slides/Topic%2010%20-%20Assembly%20Programming/Topic%2010%20-%20Assembly%20Programming.pdf#page=42)

![Original slide 42](assets/topic-10/042.jpg)

</details>

## Slide 43 — Last Slide Comic...

![Slide 43 figure (the life of an assembly programmer)](assets/topic-10/figures/the-life-of-an-assembly-programmer.png)

<details>
<summary>View original slide 43</summary>

[Open PDF at slide 43](original_slides/Topic%2010%20-%20Assembly%20Programming/Topic%2010%20-%20Assembly%20Programming.pdf#page=43)

![Original slide 43](assets/topic-10/043.jpg)

</details>
