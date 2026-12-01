# Topic 11 - Makefiles

[Original PDF](original_slides/Topic%2011%20-%20Makefiles/Topic%2011%20-%20Makefiles.pdf) · [Source examples](../example/Topic%2011%20-%20Makefiles/)

Slide numbers match the original PDF. Code and formulas follow the lecture source.

## Slide 1 — Title page

SFWRENG 2MP3 - Programming for Mechatronics

**Topic 11 - Makefiles, Testing and Static Analysis**\
NCC Moore\
McMaster University\
Fall 2021

<details>
<summary>View original slide 1</summary>

[Open PDF at slide 1](original_slides/Topic%2011%20-%20Makefiles/Topic%2011%20-%20Makefiles.pdf#page=1)

![Original slide 1](assets/topic-11/001.jpg)

</details>

## Slide 2 — Contents

- Reviewing Compilation

- Makefiles: An Introduction

- Using Variables in Makefiles

- Automated Testing using `diff`

- Static Analysis

- Errata

<details>
<summary>View original slide 2</summary>

[Open PDF at slide 2](original_slides/Topic%2011%20-%20Makefiles/Topic%2011%20-%20Makefiles.pdf#page=2)

![Original slide 2](assets/topic-11/002.jpg)

</details>

## Slide 3 — Stages of Compilation

Recall the stages of compilation:

- Preprocessor directives (`include` and `define` etc) are resolved.

- Parsing & AST generation

- Assembly of object (machine) code

- Linking with other object files (if applicable).

![Slide 3 figure (stages)](assets/topic-11/figures/stages.png)

<details>
<summary>View original slide 3</summary>

[Open PDF at slide 3](original_slides/Topic%2011%20-%20Makefiles/Topic%2011%20-%20Makefiles.pdf#page=3)

![Original slide 3](assets/topic-11/003.jpg)

</details>

## Slide 4 — Object Files

So what’s the point of object files?

- An object file is machine code that was compiled from it’s source code file, but *without* the code for any called functions in other source code files.

- Instead, object files contain *links to* the needed functions in the needed files and libraries.

- Object files are binary encoded, not character encoded, so there’s no point trying to look at them with `cat` or `less`.

By compiling an object file for each source code file *separately*, the object files only need to be updated *if the source code is updated!* This can produce a massive speed boost in compilation time!

<details>
<summary>View original slide 4</summary>

[Open PDF at slide 4](original_slides/Topic%2011%20-%20Makefiles/Topic%2011%20-%20Makefiles.pdf#page=4)

![Original slide 4](assets/topic-11/004.jpg)

</details>

## Slide 5 — OBJECTion!!!

Using object files correctly requires effort. We can compile a batches of source code files to object files using glob patterns and the `-c` flag:

```text
$ gcc -c *.c
```

But then when we go to compile our program from object code:

```text
$ gcc -o main main.c lib1.o lib2.o lib3.o etc.o
```

We have to manually include our object files, which is tedious and time consuming. So we’re saving compilation time, but losing time to longer commands.\
**There has to be a better way!**

<details>
<summary>View original slide 5</summary>

[Open PDF at slide 5](original_slides/Topic%2011%20-%20Makefiles/Topic%2011%20-%20Makefiles.pdf#page=5)

![Original slide 5](assets/topic-11/005.jpg)

</details>

## Slide 6 — `make` me a sandwich!

`make` is a program which automates the compilation process.

- `make` compiles only those source code files that **need** to be recompiled to produce the executable.

- It does this by checking the time at which your source code files were last saved, and the time when the program was last compiled.

- `make` requires a special configuration file, called a `makefile`, which tells it which files to compile, which compiler to use, etc.

Makefiles are *not* Bash Scripts.

<details>
<summary>View original slide 6</summary>

[Open PDF at slide 6](original_slides/Topic%2011%20-%20Makefiles/Topic%2011%20-%20Makefiles.pdf#page=6)

![Original slide 6](assets/topic-11/006.jpg)

</details>

## Slide 7 — sudo `make` me a sandwich!

Makefiles are composed of **rules**.

```makefile
<target> : <prerequisites>
	<recipe>
```

- A `target` can be one of three things:

  - An executable file

  - An object file

  - A “Phony Target”, which functions as a special command (i.e, `clean`).

- A `prerequisites` are the files that are used as input to create the target.

- A `recipe` is a Bash command that `make` performs to create the target.

Each recipe line must be started with a **tab** (`\ t`) character. Spaces are invalid syntax!

<details>
<summary>View original slide 7</summary>

[Open PDF at slide 7](original_slides/Topic%2011%20-%20Makefiles/Topic%2011%20-%20Makefiles.pdf#page=7)

![Original slide 7](assets/topic-11/007.jpg)

</details>

## Slide 8 — A Simple Example

Recall the files we used in Lab 6 to create static and dynamic libraries.

![Slide 8 figure (filegraph)](assets/topic-11/figures/filegraph.png)\
We used lots of fancy compilation methods to create static and dynamic libraries, but you can also compile these using more simple invokations of gcc, such as

```text
$ gcc -Wall -o top top.c sums.o products.o C_Shanties.o
```

<details>
<summary>View original slide 8</summary>

[Open PDF at slide 8](original_slides/Topic%2011%20-%20Makefiles/Topic%2011%20-%20Makefiles.pdf#page=8)

![Original slide 8](assets/topic-11/008.jpg)

</details>

## Slide 9 — Makefile-ification

If we write rules to produce all the object files and the final executable into a makefile, we would get the following:

```makefile
top : top.c sums.o products.o C_Shanties.o
	gcc -Wall -o top top.c sums.o products.o C_Shanties.o

C_Shanties.o : C_Shanties.c
	gcc -Wall -c -o C_Shanties.o C_Shanties.c

products.o : products.c
	gcc -Wall -c -o products.o products.c

sums.o : sums.c
	gcc -Wall -c -o sums.o sums.c
```

<details>
<summary>View original slide 9</summary>

[Open PDF at slide 9](original_slides/Topic%2011%20-%20Makefiles/Topic%2011%20-%20Makefiles.pdf#page=9)

![Original slide 9](assets/topic-11/009.jpg)

</details>

## Slide 10 — How to use `make`

Now that we have our makefile in place, we can start compiling! To compile the “default goal”, simply type:

```text
$ make
```

To compile any of the targets in the file, just specify the target:

```text
$ make sums.o
$ make top
```

To invoke a phony target, again, just type the name:

```text
$ make cleanup
```

*Nothing could be more simple!*

<details>
<summary>View original slide 10</summary>

[Open PDF at slide 10](original_slides/Topic%2011%20-%20Makefiles/Topic%2011%20-%20Makefiles.pdf#page=10)

![Original slide 10](assets/topic-11/010.jpg)

</details>

## Slide 11 — So how does this Work?

- On a default invokation (i.e., just calling `make` with no arguments), `make` will use the first rule as its compilation target.

  - Therefore, your top file should be at the top!

- Whether the target is default or specified, `make` recursively (!) processes the rules for all prerequisites of the target rule.

- If the source file is newer than its corresponding object file, or if the object file doesn’t exist, `make` will produce it.

  - For testing purposes, `touch` updates the timestamp on a file without modifying the contents.

- Any object file which needs to be linked to other object files will be regenerated as well, if any of the object files it needs are newer than itself.

<details>
<summary>View original slide 11</summary>

[Open PDF at slide 11](original_slides/Topic%2011%20-%20Makefiles/Topic%2011%20-%20Makefiles.pdf#page=11)

![Original slide 11](assets/topic-11/011.jpg)

</details>

## Slide 12 — Variables!

![Slide 12 figure (scripting)](assets/topic-11/figures/scripting.jpg)

<details>
<summary>View original slide 12</summary>

[Open PDF at slide 12](original_slides/Topic%2011%20-%20Makefiles/Topic%2011%20-%20Makefiles.pdf#page=12)

![Original slide 12](assets/topic-11/012.jpg)

</details>

## Slide 13 — Variables $`<`$<!-- -->3

As with so many things in life, we can make things once again simpler in the long term by complicating things in the short term.

- Makefiles support variables which are similar in many ways to the variables in shell scripting.

- Variables once again need the variable substitution operator `$()` to work.

  - This time, enclosing the variable name in round braces is considered good etiquette.

- You also don’t have to worry about not leaving some whitespace this time around. (But don’t go overboard).

When set up correctly, variables let control many things about our compilation processes from a few lines at the top of the file.

<details>
<summary>View original slide 13</summary>

[Open PDF at slide 13](original_slides/Topic%2011%20-%20Makefiles/Topic%2011%20-%20Makefiles.pdf#page=13)

![Original slide 13](assets/topic-11/013.jpg)

</details>

## Slide 14 — Abstract Out the Compiler!

```makefile
CC = gcc

top : top.c sums.o products.o C_Shanties.o
	$(CC) -Wall -o top top.c sums.o products.o C_Shanties.o

C_Shanties.o : C_Shanties.c
	$(CC) -Wall -c -o C_Shanties.o C_Shanties.c

products.o : products.c
	$(CC) -Wall -c -o products.o products.c

sums.o : sums.c
	$(CC) -Wall -c -o sums.o sums.c
```

<details>
<summary>View original slide 14</summary>

[Open PDF at slide 14](original_slides/Topic%2011%20-%20Makefiles/Topic%2011%20-%20Makefiles.pdf#page=14)

![Original slide 14](assets/topic-11/014.jpg)

</details>

## Slide 15 — Abstract Out the Compiler Flags!

```makefile
CC = gcc
Cflags = -Wall -o

top : top.c sums.o products.o C_Shanties.o
	$(CC) $(Cflags) top top.c sums.o products.o C_Shanties.o

C_Shanties.o : C_Shanties.c
	$(CC) -c $(Cflags) C_Shanties.o C_Shanties.c

products.o : products.c
	$(CC) -c $(Cflags) products.o products.c

sums.o : sums.c
	$(CC) -c $(Cflags) sums.o sums.c
```

<details>
<summary>View original slide 15</summary>

[Open PDF at slide 15](original_slides/Topic%2011%20-%20Makefiles/Topic%2011%20-%20Makefiles.pdf#page=15)

![Original slide 15](assets/topic-11/015.jpg)

</details>

## Slide 16 — Abstract Out the List of Objects!

```makefile
CC = gcc
Cflags = -Wall -o
objects = sums.o products.o C_Shanties.o

top : top.c $(objects)
	$(CC) $(Cflags) top top.c $(objects)

C_Shanties.o : C_Shanties.c
	$(CC) -c $(Cflags) C_Shanties.o C_Shanties.c

products.o : products.c
	$(CC) -c $(Cflags) products.o products.c

sums.o : sums.c
	$(CC) -c $(Cflags) sums.o sums.c

# Makefile Comments Use Octothorpe BTW!
```

<details>
<summary>View original slide 16</summary>

[Open PDF at slide 16](original_slides/Topic%2011%20-%20Makefiles/Topic%2011%20-%20Makefiles.pdf#page=16)

![Original slide 16](assets/topic-11/016.jpg)

</details>

## Slide 17 — `clean` up your Act!

Although it isn’t required, it is conventional to include a “cleanup” phony target, which deletes files used during executable generation, but which are not needed afterwards.

```makefile
clean :
	rm -f $(objects)
```

- Specifying no prerequisites makes this a “stand alone” rule.

- The `-f` flag on `rm` means “force”. It stops `rm` complaining about requests to delete non-existent files.

<details>
<summary>View original slide 17</summary>

[Open PDF at slide 17](original_slides/Topic%2011%20-%20Makefiles/Topic%2011%20-%20Makefiles.pdf#page=17)

![Original slide 17](assets/topic-11/017.jpg)

</details>

## Slide 18 — `all` in the Family

Another phony target typically included is “all”. This isn’t necessary unless a makefile has more than one final target (i.e., if there was more than one top file that could have gone in the top slot).

```makefile
all_targets = executable1 executable2 executable3

all : $(all_targets)
# No recipe!
```

The “all” rule typically doesn’t do anything by itself, it just queues up all valid final targets for regeneration by making them prerequisites.

<details>
<summary>View original slide 18</summary>

[Open PDF at slide 18](original_slides/Topic%2011%20-%20Makefiles/Topic%2011%20-%20Makefiles.pdf#page=18)

![Original slide 18](assets/topic-11/018.jpg)

</details>

## Slide 19 — This is Why We Test Things!

Automating things is both efficient and satisfying, so let’s automate one of the more tedious programming tasks: **testing**!

- When testing a program, we compare the **expected output** of our program to the **actual output**.

- Of course, this only works if both outputs were produced from the same **input**.

- The expected output can be generated by a number of processes:

  - Human design

  - A different, perhaps less efficient algorithm

  - Customer Requirements

<details>
<summary>View original slide 19</summary>

[Open PDF at slide 19](original_slides/Topic%2011%20-%20Makefiles/Topic%2011%20-%20Makefiles.pdf#page=19)

![Original slide 19](assets/topic-11/019.jpg)

</details>

## Slide 20 — Different Strokes for Different Folks!

`file1.txt`

```text
NUMBER_NODES=100
MAX=1024
MIN=1
SPECIAL_NODE=4
KEY_FILE=keys.txt
MAX_TIME=45s
SEARCH=INSERT
DELETE=RECURSION
```

`file2.txt`

```text
NUMBER_NODES=100
MAX=1024
MIN=1
SPECIAL_NODE=5
KEY_FILE=keys.txt
MAX_TIME=45s
SEARCH=INSERT
DELETE=RECURSION
```

```text
$ diff file1.txt file2.txt
4c4
< SPECIAL_NODE=4
---
> SPECIAL_NODE=5
```

<details>
<summary>View original slide 20</summary>

[Open PDF at slide 20](original_slides/Topic%2011%20-%20Makefiles/Topic%2011%20-%20Makefiles.pdf#page=20)

![Original slide 20](assets/topic-11/020.jpg)

</details>

## Slide 21 — Introducing `diff`

Up to now, we’ve been comparing our expected and actual outputs manually. This, however, is slow, tedious, and a bad use of human resources.

- The `diff` command automatically reports the differences between two files.

- Combined with output capture in Bash ($`>`$), we can run a program, collect it’s output, and compare it to a pre-existing file that gives us our expected output:

  ```text
  $ ./foo > foo_actual.txt
  diff foo_expected.txt foo_actual.txt
  ```

- And naturally, we can integrate this sequence of commands into both bash scripts and makefiles!

<details>
<summary>View original slide 21</summary>

[Open PDF at slide 21](original_slides/Topic%2011%20-%20Makefiles/Topic%2011%20-%20Makefiles.pdf#page=21)

![Original slide 21](assets/topic-11/021.jpg)

</details>

## Slide 22 — Using Exit Codes

**Exit codes** are used by commands and programs to indicate success or failure.

- In C, the return value of `main` is the exit status of the program.

- In Bash scripting, the exit status of the last command to run is stored in the special variable `$?`.

```bash
# cp_check.sh
cp $1 $2
if [ $? -eq 0 ]
then
  echo "Copy Succeeded."
else
  echo "Copy Failed."
fi
```

```text
$ ./cp_check.sh none.c x/
cp: cannot stat 'none.c':
  No such file or directory
Copy Failed.
```

<details>
<summary>View original slide 22</summary>

[Open PDF at slide 22](original_slides/Topic%2011%20-%20Makefiles/Topic%2011%20-%20Makefiles.pdf#page=22)

![Original slide 22](assets/topic-11/022.jpg)

</details>

## Slide 23 — The `assert` Library

Output comparison using `diff` is great for automated black-box testing. However, many (even most) of the properties we may wish to test are *internal to the program*!

- The `assert` function, contained in the `assert.h` standard library, allows us to perform testing within a C program.

- If the condition fails, assert invokes `abort()`, which immediately terminates the program and returns a non-zero exit code.

- In addition assert reports to `stderr`:

  - the expression which failed the test

  - the line number of the failed assertion

  - which file the assertion is in

<details>
<summary>View original slide 23</summary>

[Open PDF at slide 23](original_slides/Topic%2011%20-%20Makefiles/Topic%2011%20-%20Makefiles.pdf#page=23)

![Original slide 23](assets/topic-11/023.jpg)

</details>

## Slide 24 — Assertion Example

```c
#include<stdio.h>
#include<assert.h>

int main () {
  char buff[50];
  printf("Enter the letter x... or else! ");
  scanf("%s", buff);
  assert(buff[0] == 'x');
  printf("Good job!\n");
}
```

```text
nick:code$ ./a.out
Enter the letter x... or else! Make me!
a.out: an_assertion.c:8: main: Assertion `buff[0] == 'x'' failed.
Aborted (core dumped)
```

<details>
<summary>View original slide 24</summary>

[Open PDF at slide 24](original_slides/Topic%2011%20-%20Makefiles/Topic%2011%20-%20Makefiles.pdf#page=24)

![Original slide 24](assets/topic-11/024.jpg)

</details>

## Slide 25 — Application: Autograding

This is how the autograder for the assignments works:

- First, a program replaces your main function with one of our design, that calls your function for certain inputs, and makes assertions about the outputs it receives.

- Then, we compile your program.

  - Any code that fails to compile is reported as a failed test case.

- Your code is then executed.

  - If our inserted assertions fail, that test case is considered failed, and a zero is recorded.

  <!-- -->

  - If no assertions fail, the test case is passed, and you get however many points that test case was worth.

- We run several test cases per question.

- In this manner, we can process each assignment in about 1.5 seconds!

<details>
<summary>View original slide 25</summary>

[Open PDF at slide 25](original_slides/Topic%2011%20-%20Makefiles/Topic%2011%20-%20Makefiles.pdf#page=25)

![Original slide 25](assets/topic-11/025.jpg)

</details>

## Slide 26 — Looking for Common Problems

You may have noticed that C’s compiler errors aren’t as *explicit* as Python’s. This functionality exists, just not in `gcc`.\
**Static Analysis Engines** are pieces of software which *analyze* code without *executing* it.

- If you have to run the code to analyze, that’s called **Dynamic Analysis**.

During Static Analysis, source code is preprocessed and parsed, but no executable code is generated.

- Instead, the abstract syntax tree itself is analyzed.

- Common patterns which normally indicate bugs or problems can then be identified and are reported to the user.

<details>
<summary>View original slide 26</summary>

[Open PDF at slide 26](original_slides/Topic%2011%20-%20Makefiles/Topic%2011%20-%20Makefiles.pdf#page=26)

![Original slide 26](assets/topic-11/026.jpg)

</details>

## Slide 27 — Introducing `cppcheck`

To quote the cppcheck manual:

- “Cppcheck is an analysis tool for C/C++ code. It provides unique code analysis to detect bugs and focuses on detecting undefined behaviour and dangerous coding constructs. The goal is to detect only real errors in the code, and generate as few false positives (wrongly reported warnings) as possible. Cppcheck is designed to analyze your C/C++ code even if it has non-standard syntax, as is common in for example embedded projects.”

(source: <http://cppcheck.sourceforge.net/manual.pdf>)

<details>
<summary>View original slide 27</summary>

[Open PDF at slide 27](original_slides/Topic%2011%20-%20Makefiles/Topic%2011%20-%20Makefiles.pdf#page=27)

![Original slide 27](assets/topic-11/027.jpg)

</details>

## Slide 28 — Installing Cppcheck

To install cppcheck...

- Debian-family (Ubuntu, Mint, MX, etc)

  ```text
  $ sudo apt-get install cppcheck
  ```

- Fedora-family (Red hat, etc)

  ```text
  $ sudo yum install cppcheck
  ```

- To install on Macintosh:

  ```text
  $ brew install cppcheck
  ```

- If you’re using the Pascal server, it’s already installed!

- If you’re on Windows, you can find an installer here: <http://cppcheck.sourceforge.net>

- Those wishing to have cppcheck installed directly into their brains will have to wait for driver support.

<details>
<summary>View original slide 28</summary>

[Open PDF at slide 28](original_slides/Topic%2011%20-%20Makefiles/Topic%2011%20-%20Makefiles.pdf#page=28)

![Original slide 28](assets/topic-11/028.jpg)

</details>

## Slide 29 — Limitations!

What it does

- Detects common error patterns

- Points out stylistic issues

- Detects when code is dangerous

- Tells you things like:

  - Out-of-bounds Array

  - Division by Zero

  - Useless conditionals

  - Unreachable Code

  - A full listing is available [here (link)](https://sourceforge.net/p/cppcheck/wiki/ListOfChecks/).

What it doesn’t

- Detect all bugs

- Compile your code

- Detect anything outside the specified patterns

- Detect semantic errors that are unrelated to “getting the math wrong.”

- **Replace testing or careful design.**

<details>
<summary>View original slide 29</summary>

[Open PDF at slide 29](original_slides/Topic%2011%20-%20Makefiles/Topic%2011%20-%20Makefiles.pdf#page=29)

![Original slide 29](assets/topic-11/029.jpg)

</details>

## Slide 30 — For Example...

```c
#include <stdio.h>

int main () {
  int a[5] = {1,2,3,4,5};
  printf("a[10] = %d", a[10]);
  int x = 5 / 0;
  printf("5 / 0 = %d", 5.0/ 0);
}
```

```text
$ cppcheck badcode.c
Checking badcode.c ...
[badcode.c:6]: (error) Array 'a[5]' accessed at index 10, which is out of bounds.
[badcode.c:7]: (error) Division by zero.
```

There are lots of options for refining and customizing the analysis, for more information read [the manual (link)!](https://cppcheck.sourceforge.net/manual.html)

<details>
<summary>View original slide 30</summary>

[Open PDF at slide 30](original_slides/Topic%2011%20-%20Makefiles/Topic%2011%20-%20Makefiles.pdf#page=30)

![Original slide 30](assets/topic-11/030.jpg)

</details>

## Slide 31 — Last Slide Comic

![Slide 31 figure (makefiles)](assets/topic-11/figures/makefiles.png)\
But Ant requires Java, so... not in this course baby!

<details>
<summary>View original slide 31</summary>

[Open PDF at slide 31](original_slides/Topic%2011%20-%20Makefiles/Topic%2011%20-%20Makefiles.pdf#page=31)

![Original slide 31](assets/topic-11/031.jpg)

</details>

## Slide 32 — Credits

Some of the contents of these slides were liberally borrowed (with permission) from slides from the Winter 2020 offering of 1XA3 (by Curtis D’Alves), and the Winter 2021 offering of 1XC3 (by Dr. Kevin Browne), as well as the Gnu Make Manual <https://www.gnu.org/software/make/manual/make.html>

<details>
<summary>View original slide 32</summary>

[Open PDF at slide 32](original_slides/Topic%2011%20-%20Makefiles/Topic%2011%20-%20Makefiles.pdf#page=32)

![Original slide 32](assets/topic-11/032.jpg)

</details>
