# Topic 1 - Introduction

[Original PDF](original_slides/Topic%201%20-%20Introduction/Topic%201%20-%20Introduction.pdf)

Slide numbers match the original PDF. Code and formulas follow the lecture source.

## Slide 1 — Title page

SFWRENG 2MP3 - Programming for Mechatronics

**Topic 1 - Introduction**\
NCC Moore\
McMaster University\
Fall 2021

Adapted from C: How to Program 8th ed., Deitel & Deitel

<details>
<summary>View original slide 1</summary>

[Open PDF at slide 1](original_slides/Topic%201%20-%20Introduction/Topic%201%20-%20Introduction.pdf#page=1)

![Original slide 1](assets/topic-01/001.jpg)

</details>

## Slide 2 — Contents

- Hardware Vs Software

- Data Representations

- The C Programming Language

- The C Standard Library

- Other C-Based Languages

- C Development

<details>
<summary>View original slide 2</summary>

[Open PDF at slide 2](original_slides/Topic%201%20-%20Introduction/Topic%201%20-%20Introduction.pdf#page=2)

![Original slide 2](assets/topic-01/002.jpg)

</details>

## Slide 3 — Hardware Vs Software

- **Hardware** is a collection of physical, electronic components that comprise a computer’s physical form.

- **Software** is a series of instructions stored in a computer’s memory that may be executed by sometimes arbitrary software systems.

- A processor is a group of circuits that implement operations on memory.

- These operations are known as **instructions** or **hardware instructions**.

<details>
<summary>View original slide 3</summary>

[Open PDF at slide 3](original_slides/Topic%201%20-%20Introduction/Topic%201%20-%20Introduction.pdf#page=3)

![Original slide 3](assets/topic-01/003.jpg)

</details>

## Slide 4 — Hardware Vs Software (cont.)

Programming languages are more or less abstract, depending on how directly they access a system’s underlying hardware.

- In **High Level Languages** such as Python and Haskell, an operation may represent many hardware instructions.

- In **Low Level Lanugages** such as C, an operation represents comparatively few hardware instructions.

Different languages are good for different things, and a good developer knows which languages are suited to which applications!

<details>
<summary>View original slide 4</summary>

[Open PDF at slide 4](original_slides/Topic%201%20-%20Introduction/Topic%201%20-%20Introduction.pdf#page=4)

![Original slide 4](assets/topic-01/004.jpg)

</details>

## Slide 5 — So Why Learn a Low Level Language?

- **Applications!** Some non-traditional programming environments (such as microcontrollers) do not support high level languages!

- **Optimization!** Because they use a small number of hardware instructions per operation, programs written for low level languages can be very small, and run very quickly relative to high level languages. Some optimizations are not possible in high level languages!

- **Knowledge!** An appreciation for what our programs are doing “under the hood” will make us better programmers!

<details>
<summary>View original slide 5</summary>

[Open PDF at slide 5](original_slides/Topic%201%20-%20Introduction/Topic%201%20-%20Introduction.pdf#page=5)

![Original slide 5](assets/topic-01/005.jpg)

</details>

## Slide 6 — Von Neumann Architecture

![Slide 6 figure (Von Neumann)](assets/topic-01/figures/vonneumann.png)

<details>
<summary>View original slide 6</summary>

[Open PDF at slide 6](original_slides/Topic%201%20-%20Introduction/Topic%201%20-%20Introduction.pdf#page=6)

![Original slide 6](assets/topic-01/006.jpg)

</details>

## Slide 7 — So Memory Then

Computer memory can be stored in many ways

- **ROM** - “Read-Only Memory” is your system’s permanent data storage. The files in your file system are stored in ROM. Physically, this is normally a magnetic hard drive, solid-state drive (SSD) or Flash memory (USB drives).

- **RAM** - “Random Access Memory” is your system’s working memory. On execution, programs are loaded from ROM into RAM.

- **Registers** - Memory storage internal to the CPU. Data must be loaded into registers in order for the CPU to perform operations on it.

<details>
<summary>View original slide 7</summary>

[Open PDF at slide 7](original_slides/Topic%201%20-%20Introduction/Topic%201%20-%20Introduction.pdf#page=7)

![Original slide 7](assets/topic-01/007.jpg)

</details>

## Slide 8 — Data Collections

The data we access in system memory can be categorized heirarchically.

- **Bit** - Bits are the smallest. A bit is either 1 or zero, and is the atomic unit of memory.

- **Byte** - A byte is made of 8 bits.

- **Word** - The size of a word varies by CPU. It is the number of bits the CPU’s instruction set operates on in a single operation.

  - The NES was an 8 bit machine, so words and bytes were the same size.

  - The Nintendo 64 was a 64 bit machine, so a word was 8 bytes.

<details>
<summary>View original slide 8</summary>

[Open PDF at slide 8](original_slides/Topic%201%20-%20Introduction/Topic%201%20-%20Introduction.pdf#page=8)

![Original slide 8](assets/topic-01/008.jpg)

</details>

## Slide 9 — Data Collections cont.

![Slide 9 figure (Data Hierarchy)](assets/topic-01/figures/datahierarchy.png)

<details>
<summary>View original slide 9</summary>

[Open PDF at slide 9](original_slides/Topic%201%20-%20Introduction/Topic%201%20-%20Introduction.pdf#page=9)

![Original slide 9](assets/topic-01/009.jpg)

</details>

## Slide 10 — Data Collections cont.

- **Characters**

  - A computer’s **character set** is used to write programs and represent data.

  - C supports various character sets, including ASCII, UTF-8, and UTF-16

- **Fields** - Composed of characters, or other data types. Associates data with a context in order to establish meaning.

- **Records** - Several related fields may be composed into a record.

<details>
<summary>View original slide 10</summary>

[Open PDF at slide 10](original_slides/Topic%201%20-%20Introduction/Topic%201%20-%20Introduction.pdf#page=10)

![Original slide 10](assets/topic-01/010.jpg)

</details>

## Slide 11 — Data Collections cont.

- **File** - A file contains an arbitrary amount of data in an arbitrary format.

  - In some operating systems, a file is viewed simply as a sequence of bytes—any organization of the bytes in a file, such as organizing the data into records, is a view created by the application programmer.

- **Database** - a collection of data organized for easy access and manipulation.

  - The most popular model is the relational database, in which data is stored in simple **tables**.

  - A table contains a number of records, which contain a number of fields.

<details>
<summary>View original slide 11</summary>

[Open PDF at slide 11](original_slides/Topic%201%20-%20Introduction/Topic%201%20-%20Introduction.pdf#page=11)

![Original slide 11](assets/topic-01/011.jpg)

</details>

## Slide 12 — The C Programming Language

C evolved from two previous languages, BCPL and B.

- **BCPL** ("Basic Combined Programming Language") was developed in 1967 by Martin Richards as a language for writing operating-systems software and compilers.

- Ken Thompson modeled many features of his B language after their counterparts in BCPL, and in 1970 he used B to create early versions of the UNIX operating system at Bell Laboratories.

<details>
<summary>View original slide 12</summary>

[Open PDF at slide 12](original_slides/Topic%201%20-%20Introduction/Topic%201%20-%20Introduction.pdf#page=12)

![Original slide 12](assets/topic-01/012.jpg)

</details>

## Slide 13 — The C Programming Language cont.

- The C language was evolved from B by Dennis Ritchie at Bell Laboratories and was originally implemented in 1972.

- C initially became widely known as the development language of the UNIX operating system.

- Many of today’s leading operating systems are written in C and/or C$`++`$.

- C is (mostly) hardware independent.

- With careful design, it’s possible to write C programs that are portable to most computers.

<details>
<summary>View original slide 13</summary>

[Open PDF at slide 13](original_slides/Topic%201%20-%20Introduction/Topic%201%20-%20Introduction.pdf#page=13)

![Original slide 13](assets/topic-01/013.jpg)

</details>

## Slide 14 — Applications of C

Because of it’s high performance characteristics, C is still used a lot, despite being 50 years old!

- **Operating Systems** - Portability across many hardware implementations and overall performance lend C to operating system development.

  - Linux, portions of Windows and Android use C

  - Apple’s OS X uses Objective-C, which is derived from C.

- **Embedded Systems** - C is one of the most popular languages for embedded systems development, which are typically highly memory conservative.

<details>
<summary>View original slide 14</summary>

[Open PDF at slide 14](original_slides/Topic%201%20-%20Introduction/Topic%201%20-%20Introduction.pdf#page=14)

![Original slide 14](assets/topic-01/014.jpg)

</details>

## Slide 15 — Applications of C cont.

- **Real-Time Systems** These “mission critical” applications require very fast response times. A high performance language dramatically increases the feasibility of meeting timing constraints.

- **Communication Systems** Due to the massive quantities of data being routed, optimization becomes crucial.

<details>
<summary>View original slide 15</summary>

[Open PDF at slide 15](original_slides/Topic%201%20-%20Introduction/Topic%201%20-%20Introduction.pdf#page=15)

![Original slide 15](assets/topic-01/015.jpg)

</details>

## Slide 16 — Popularity of C

![Slide 16 figure (tiobe)](assets/topic-01/figures/tiobe.png)

<details>
<summary>View original slide 16</summary>

[Open PDF at slide 16](original_slides/Topic%201%20-%20Introduction/Topic%201%20-%20Introduction.pdf#page=16)

![Original slide 16](assets/topic-01/016.jpg)

</details>

## Slide 17 — Standards and Implementations

The semantics of the C language are set by the International Standards Organisation (ISO) and the International Electrotechnical Commission (IEC), in a series of standard documents

- **C18** - ISO/IEC 9899:2018 (https://www.iso.org/standard/74528.html) is the latest version (June 2018).

There are many C compilers, which are all implementations of the above standard. The following compilers are compliant with the latest version of the standard:

- GCC 8.1.0

- LLVM Clang 7.0.0

- IAR EWARM v8.40.1

<details>
<summary>View original slide 17</summary>

[Open PDF at slide 17](original_slides/Topic%201%20-%20Introduction/Topic%201%20-%20Introduction.pdf#page=17)

![Original slide 17](assets/topic-01/017.jpg)

</details>

## Slide 18 — The C Standard Library

Like many other languages, the unit of abstraction in C is the **function**.

- The most commonly used functions are collected into the **C Standard Library**.

- Documentation may be found here: <https://www.gnu.org/software/libc/manual/pdf/libc.pdf>

- Use of library functions is strongly encouraged!

- Library functions (especially from venerable libraries) have had *decades* of optimization and improvement!

- Rule 1: If a library function exists, use it.

- Rule 2: Learn Rule 1 quickly.

<details>
<summary>View original slide 18</summary>

[Open PDF at slide 18](original_slides/Topic%201%20-%20Introduction/Topic%201%20-%20Introduction.pdf#page=18)

![Original slide 18](assets/topic-01/018.jpg)

</details>

## Slide 19 — C$`++`$

- C$`++`$ was developed by Bjarne Stroustrup at Bell Laboratories.

- It is an iterative improvement on C, crucially adding support for **object-oriented programming** (which C doesn’t have!)

- Object Oriented design adds the **object**, a new unit of abstraction that allows the combination of data with functions.

- This increases modularization, and facilitates programming principals which allow very large programms to still be manageable.

<details>
<summary>View original slide 19</summary>

[Open PDF at slide 19](original_slides/Topic%201%20-%20Introduction/Topic%201%20-%20Introduction.pdf#page=19)

![Original slide 19](assets/topic-01/019.jpg)

</details>

## Slide 20 — Other C-Based Languages

- **Objective-C** - An object-oriented language developed in the early 80s and eventually acquired by Apple.

- **Java** - A C++ derived language developed by Sun Microsystems in 1991. Uses the “Java Virtual Machine” to extend portability to a massive number of highly diverse systems and architectures. Also, Minecraft.

- **C#** - Microsoft’s .net framework integrates internet connectivity into a framework of both Java and C$`++`$. Non-Microsoft implementations of C# also exist (such as game object scripting in the Unity game engine).

<details>
<summary>View original slide 20</summary>

[Open PDF at slide 20](original_slides/Topic%201%20-%20Introduction/Topic%201%20-%20Introduction.pdf#page=20)

![Original slide 20](assets/topic-01/020.jpg)

</details>

## Slide 21 — Other C-Based Languages cont.

- **PHP** - an object-oriented, open source scripting language used primarily in internet, database, and internet database applications.

- **Python** (!) - Released in 1991 and developed by Guido van Rossum, python emphasizes the elimination of superfluous syntactic detail, and has become a very popular language for introductory programming courses.

- **JavaScript** - The most widely used scripting language. Adds dynamic behaviour to web pages.

<details>
<summary>View original slide 21</summary>

[Open PDF at slide 21](original_slides/Topic%201%20-%20Introduction/Topic%201%20-%20Introduction.pdf#page=21)

![Original slide 21](assets/topic-01/021.jpg)

</details>

## Slide 22 — Java is to JavaScript as Car is to Carpet

![Slide 22 figure (javascript)](assets/topic-01/figures/javascript.png)

<details>
<summary>View original slide 22</summary>

[Open PDF at slide 22](original_slides/Topic%201%20-%20Introduction/Topic%201%20-%20Introduction.pdf#page=22)

![Original slide 22](assets/topic-01/022.jpg)

</details>

## Slide 23 — So compilers then...

In contrast to the Python we all know and love from 1D04, C is a **compiled**, rather than an **interpretted** language. The process is as follows:

1.  editing

2.  preprocessing

3.  parsing

4.  assembly

5.  linking

6.  loading

7.  executing

<details>
<summary>View original slide 23</summary>

[Open PDF at slide 23](original_slides/Topic%201%20-%20Introduction/Topic%201%20-%20Introduction.pdf#page=23)

![Original slide 23](assets/topic-01/023.jpg)

</details>

## Slide 24 — Editing a C file

- C files may be edited using any text editor. Common text editors include:

  - Notepad / Notepad++ (Windows)

  - Emacs / Gedit / Vim (Linux)

  - TextEdit (Macintosh)

- Fancier environments (such as Jupyter and VS Code) allow for compilation and execution of C programs within the editor itself.

- C files are given the \*.c file extension

- C header files (which we’ll get to) have the \*.h extension

<details>
<summary>View original slide 24</summary>

[Open PDF at slide 24](original_slides/Topic%201%20-%20Introduction/Topic%201%20-%20Introduction.pdf#page=24)

![Original slide 24](assets/topic-01/024.jpg)

</details>

## Slide 25 — Invoking the C Compiler

The following process describes compiling a C program from the command line in a Linux-like environment.

Let’s examine the following C file:

```text
#include<stdio.h>

int main () {
    printf("Hello, World!\n");
    return 0;
}
```

<details>
<summary>View original slide 25</summary>

[Open PDF at slide 25](original_slides/Topic%201%20-%20Introduction/Topic%201%20-%20Introduction.pdf#page=25)

![Original slide 25](assets/topic-01/025.jpg)

</details>

## Slide 26 — Invoking the C Compiler cont.

To compile this program, we use the following command in bash:

```text
[...]$ gcc simple.c -o simple
```

- First, we invoke gcc, the gnu compiler collection. gcc knows we want to interpret the file as a C program because of the file extension.

- Next, we specify the file to be compiled.

- the `-o` flag allows us to specify the name of the produced executable file.

- The produced file is the original program expressed in machine language (also known as **object code**). Note that this is different from assembly language!

<details>
<summary>View original slide 26</summary>

[Open PDF at slide 26](original_slides/Topic%201%20-%20Introduction/Topic%201%20-%20Introduction.pdf#page=26)

![Original slide 26](assets/topic-01/026.jpg)

</details>

## Slide 27 — The Compilation Process

Once the compiler is invoked, it goes through a couple stages:

- **Preprocessing** - The purpose here is to make the code ready for parsing and generation.

  - Removing comments

  - Expanding any Macros

  - Expanding any included code (“include” is C for Python’s “import”)

  - A few other things

- **Parsing** - The code is broken down into **tokens** (also known as tokenization). The tokens are arranged into a hierarchical **Abstract Syntax Tree** (AST).

- **Assembly** - The AST is used to create a series of machine code instructions, which are saved as an object file (\*.o)

- **Linking** - The object file is linked up with the relevant libraries, and an executable is produced.

<details>
<summary>View original slide 27</summary>

[Open PDF at slide 27](original_slides/Topic%201%20-%20Introduction/Topic%201%20-%20Introduction.pdf#page=27)

![Original slide 27](assets/topic-01/027.jpg)

</details>

## Slide 28 — The Compilation Process cont.

![Slide 28 figure (compile)](assets/topic-01/figures/compile.png)

<details>
<summary>View original slide 28</summary>

[Open PDF at slide 28](original_slides/Topic%201%20-%20Introduction/Topic%201%20-%20Introduction.pdf#page=28)

![Original slide 28](assets/topic-01/028.jpg)

</details>

## Slide 29 — Compiler Complaints!

Your invokation of gcc may not end successfully, if your code has bugs in it!

- **Syntax Errors** occur during parsing, if the code can not be parsed correctly

  - For example, forgetting a semicolon causes a Syntax Error

- **Compiler Warnings** do not halt execution of the compiler, but they can indicate problems with your code.

  - Some warnings are not shown by default, but the `-Wall` (Warnings: All) flag tells gcc you want to see them.

  - If you don’t want to see any warnings (not recommended...), use the `-w` flag.

  - You may be warned about:

    - Using data types and pointers incorrectly

    - Not using variables that have been declared

    - Using `=` instead of `==`

<details>
<summary>View original slide 29</summary>

[Open PDF at slide 29](original_slides/Topic%201%20-%20Introduction/Topic%201%20-%20Introduction.pdf#page=29)

![Original slide 29](assets/topic-01/029.jpg)

</details>

## Slide 30 — Executing the Executable

In a Linux-like environment, an executable is run using the following command:

```text
[...]$ ./simple
```

- **Loading** - The compiled C program is loaded into the system’s primary memory (usually the RAM)

- **Execution** - The CPU runs the program, starting with the first instruction, and proceeding until the program terminates.

<details>
<summary>View original slide 30</summary>

[Open PDF at slide 30](original_slides/Topic%201%20-%20Introduction/Topic%201%20-%20Introduction.pdf#page=30)

![Original slide 30](assets/topic-01/030.jpg)

</details>

## Slide 31 — Executing the Executable cont.

![Slide 31 figure (execute)](assets/topic-01/figures/execute.png)

<details>
<summary>View original slide 31</summary>

[Open PDF at slide 31](original_slides/Topic%201%20-%20Introduction/Topic%201%20-%20Introduction.pdf#page=31)

![Original slide 31](assets/topic-01/031.jpg)

</details>

## Slide 32 — When Runtime isn’t Funtime

Often, your code will contain bugs, despite being compiled and linked successfully. These are known as **semantic** errors.

- Some semantic errors will just straight up crash your program. These are known as **fatal errors**.

  - Dividing by Zero!

  - Trying to access memory that doesn’t belong to you! (The dreaded Segfault!)

- Others just cause a mismatch between the expected output of a program and it’s actual output.

  - It is important to know what the expected result of a program is for specific inputs.

  - Running a program with specific inputs and looking for a known “correct” output is known as **testing**.

<details>
<summary>View original slide 32</summary>

[Open PDF at slide 32](original_slides/Topic%201%20-%20Introduction/Topic%201%20-%20Introduction.pdf#page=32)

![Original slide 32](assets/topic-01/032.jpg)

</details>

## Slide 33 — Runtime Interactions

If we wish to interact with a C program using a monitor and keyboard, that C program needs to interact with the following:

- **`stdin`** - (standard input stream) a place in your computer where keystrokes are logged for retrieval by programs.

- **`stdout`** - (standard output stream) a place which collects things programs wish to print to the screen.

- **`stderr`** - (standard error stream) similar to stdout, but reserved specifically for error messages.

All three of these streams are either **emulated** or are connected in a more complex manner in environments such as Jupyter and VS Code.

<details>
<summary>View original slide 33</summary>

[Open PDF at slide 33](original_slides/Topic%201%20-%20Introduction/Topic%201%20-%20Introduction.pdf#page=33)

![Original slide 33](assets/topic-01/033.jpg)

</details>

## Slide 34 — The Last Slide Comic

![Slide 34 figure (Compiler Comic)](assets/topic-01/figures/compilercomic.png)

<details>
<summary>View original slide 34</summary>

[Open PDF at slide 34](original_slides/Topic%201%20-%20Introduction/Topic%201%20-%20Introduction.pdf#page=34)

![Original slide 34](assets/topic-01/034.jpg)

</details>
