# Topic 12 - Profiling

[Original PDF](original_slides/Topic%2012%20-%20Profiling/Topic%2012%20-%20Profiling.pdf)

Slide numbers match the original PDF. Code and formulas follow the lecture source.

## Slide 1 — Title page

SFWRENG 2MP3 - Programming for Mechatronics

**Topic 12 - Benchmarking, Profiling and Advanced Bash Commands**\
NCC Moore\
McMaster University\
Fall 2021

<details>
<summary>View original slide 1</summary>

[Open PDF at slide 1](original_slides/Topic%2012%20-%20Profiling/Topic%2012%20-%20Profiling.pdf#page=1)

![Original slide 1](assets/topic-12/001.jpg)

</details>

## Slide 2 — Contents

- Viewing Processes Using `htop`

- Benchmarking using `time`

- Profiling using `gprof`

- Source Code Annotation using `gcov`

- Random Topic: File Permissions in Unix

<details>
<summary>View original slide 2</summary>

[Open PDF at slide 2](original_slides/Topic%2012%20-%20Profiling/Topic%2012%20-%20Profiling.pdf#page=2)

![Original slide 2](assets/topic-12/002.jpg)

</details>

## Slide 3 — Viewing Processes Using `htop`

![Slide 3 figure (htop)](assets/topic-12/figures/htop.jpg)\
“It’s like crtl+alt+del for Linux!”\
“It’s crtl+shift+esc now.”\
“... of course it is.”

<details>
<summary>View original slide 3</summary>

[Open PDF at slide 3](original_slides/Topic%2012%20-%20Profiling/Topic%2012%20-%20Profiling.pdf#page=3)

![Original slide 3](assets/topic-12/003.jpg)

</details>

## Slide 4 — `htop` O’ the Morning to Ya!

Modern operating systems manage hundreds, even thousands of concurrently executing programs.

- These are known as **processes**. Each has a unique **process identification number**, or *PID*.

- One program may spawn many separate processes, known as **threads**.

- Process management and scheduling is the subject of such courses as:

  - COMPSCI 3SD3 - Concurrent Systems

  - COMPSCI 4DC3 - Distributed Computing

We can view information about our computers’ currently open processes by calling `htop`.

<details>
<summary>View original slide 4</summary>

[Open PDF at slide 4](original_slides/Topic%2012%20-%20Profiling/Topic%2012%20-%20Profiling.pdf#page=4)

![Original slide 4](assets/topic-12/004.jpg)

</details>

## Slide 5 — `htop` in Action

![Slide 5 figure (htop2)](assets/topic-12/figures/htop2.png)

<details>
<summary>View original slide 5</summary>

[Open PDF at slide 5](original_slides/Topic%2012%20-%20Profiling/Topic%2012%20-%20Profiling.pdf#page=5)

![Original slide 5](assets/topic-12/005.jpg)

</details>

## Slide 6 — Useful Things to Know!

Among the information displayed is:

- Percent utilization of each CPU core in your computer.

- Memory usage out of total available memory.

- Swap space usage.

- The number of processes and threads currently running.

- How long it’s been since you turned off your computer.

For each individual processes, you can easily see...

- Memory and CPU usage.

- Origin within the file system

- Which user is running it

You can use `htop` to *terminate* processes! Hasta la vista, baby!

<details>
<summary>View original slide 6</summary>

[Open PDF at slide 6](original_slides/Topic%2012%20-%20Profiling/Topic%2012%20-%20Profiling.pdf#page=6)

![Original slide 6](assets/topic-12/006.jpg)

</details>

## Slide 7 — Benchmarking!

**Benchmarking** is the practice of measuring a product’s features or performance, and comparing the results to other products of a similar nature.

- The term derives from the $`19^{th}`$ century. A benchmark was a channel cut into stone to mount measuring equipment.

- In Hardware, benchmarking involves executing batch operations that push the hardware to its limits.

- In Software, we are typically interested in *time* and *memory* performance.

With `htop`, we can see these parameters for active processes, but what about processes that take a fraction of a second? We need a stopwatch program!

<details>
<summary>View original slide 7</summary>

[Open PDF at slide 7](original_slides/Topic%2012%20-%20Profiling/Topic%2012%20-%20Profiling.pdf#page=7)

![Original slide 7](assets/topic-12/007.jpg)

</details>

## Slide 8 — The Nick of `time`

```text
$ time <the command you wish to time>
```

After executing this command, and once your program terminates, you’ll get a report such as the following:

```text
real  2m4.352s
user  0m58.341s
sys 1m49.005s
```

- **real** - the difference between the time the process started and the time it stopped. This includes time the process was waiting for input or other processes.

- **user** - time spent in user-mode code (your code plus libraries). The amount of time the CPU used executing the process.

- **sys** - time spent in system-mode code (system calls and kernel stuff).

<details>
<summary>View original slide 8</summary>

[Open PDF at slide 8](original_slides/Topic%2012%20-%20Profiling/Topic%2012%20-%20Profiling.pdf#page=8)

![Original slide 8](assets/topic-12/008.jpg)

</details>

## Slide 9 — Aaaaand... That’s `time`!

You can also use the GNU version of `time` to track memory usage!

```text
$ /usr/bin/time -v <the command you wish to time>
```

Bash has its own version of `time` which it defaults to, so we have to specify the full path of the GNU version.

- The `-v` flag specifies “verbose” mode. This produces a lot of statistics on our command’s execution:

  - Maximum resident set size - The maximum amount of physical memory your process was allocated by the operating system.

  - Exit status - the integer that your command returned. Non-zero statuses indicate “abnormal exit”

- It also tracks things like filesystem interactions and network usage.

*While `time` gives you a quick, rough idea of how many resources your program is using, you’ll often need more detail than this.*

<details>
<summary>View original slide 9</summary>

[Open PDF at slide 9](original_slides/Topic%2012%20-%20Profiling/Topic%2012%20-%20Profiling.pdf#page=9)

![Original slide 9](assets/topic-12/009.jpg)

</details>

## Slide 10 — Optimization!

![Slide 10 figure (optimizing)](assets/topic-12/figures/optimizing.png)

<details>
<summary>View original slide 10</summary>

[Open PDF at slide 10](original_slides/Topic%2012%20-%20Profiling/Topic%2012%20-%20Profiling.pdf#page=10)

![Original slide 10](assets/topic-12/010.jpg)

</details>

## Slide 11 — Introducing... `gprof`, the GNU profiling utility!

`htop` gives us a good idea of our system load, and `time` is good for fast estimations of runtime and memory usage, but these programs do not tell us anything about our program’s *structure*!

- **Profiling** lets us break down our program’s structure, and view statistics about the use of individual functions.

- This information can be used to help us optimize our programs.

  - Profiling doesn’t tell you *how* to optimize.

  - Profiling does tell you *where* to optimize.

<details>
<summary>View original slide 11</summary>

[Open PDF at slide 11](original_slides/Topic%2012%20-%20Profiling/Topic%2012%20-%20Profiling.pdf#page=11)

![Original slide 11](assets/topic-12/011.jpg)

</details>

## Slide 12 — Autobots, Optimize!

Before we profile our code, let’s learn how to use `gcc`’s automatic optimization flags!

- `-O` $`\rightarrow`$ Standard Optimization.

- `-O2` $`\rightarrow`$ Level 2 Optimization.

- `-O3` $`\rightarrow`$ Level 3 Optimization.

- `-Os` $`\rightarrow`$ Size Optimization.

- `-Ofast` $`\rightarrow`$ Speed Optimization.

- `-Og` $`\rightarrow`$ Debuggability Optimization.

Notes about Optimization:

- These options will actually re-arrange your source code.

- You should be done debugging before using these.

- Optimization takes time! Especially for larger programs.

<details>
<summary>View original slide 12</summary>

[Open PDF at slide 12](original_slides/Topic%2012%20-%20Profiling/Topic%2012%20-%20Profiling.pdf#page=12)

![Original slide 12](assets/topic-12/012.jpg)

</details>

## Slide 13 — Compiling for `gprof`

`gprof` requires code to be inserted into your source files by `gcc`, so it can keep track of things.

1.  Compile your program using the -pg option

    ```text
    $ gcc -pg example.c -o example
    ```

2.  Execute your program as normal to collect the statistics in the file `gmon.out`

    ```text
    $ ./example
    ```

3.  Run `gprof` in the following manner:

    ```text
    $ gprof example > profilerResults.out
    ```

4.  View the generated file, which has lots of tasty information!

<details>
<summary>View original slide 13</summary>

[Open PDF at slide 13](original_slides/Topic%2012%20-%20Profiling/Topic%2012%20-%20Profiling.pdf#page=13)

![Original slide 13](assets/topic-12/013.jpg)

</details>

## Slide 14 — A Flat Profile

```text
Each sample counts as 0.01 seconds.
  %   cumulative   self              self     total
 time   seconds   seconds    calls  ms/call  ms/call  name
 33.34      0.02     0.02     7208     0.00     0.00  open
 16.67      0.03     0.01      244     0.04     0.12  offtime
 16.67      0.04     0.01        8     1.25     1.25  memccpy
 16.67      0.05     0.01        7     1.43     1.43  write
 16.67      0.06     0.01                             mcount
  0.00      0.06     0.00      236     0.00     0.00  tzset
  0.00      0.06     0.00      192     0.00     0.00  tolower
  0.00      0.06     0.00       47     0.00     0.00  strlen
  0.00      0.06     0.00       45     0.00     0.00  strchr
  0.00      0.06     0.00        1     0.00    50.00  main
  0.00      0.06     0.00        1     0.00     0.00  memcpy
[...]
```

<details>
<summary>View original slide 14</summary>

[Open PDF at slide 14](original_slides/Topic%2012%20-%20Profiling/Topic%2012%20-%20Profiling.pdf#page=14)

![Original slide 14](assets/topic-12/014.jpg)

</details>

## Slide 15 — Interpretting the Flat Profile

The flat profile provides the following information for every function your program uses (yes, even libraries).

- **% time** $`\rightarrow`$ The percentage of total runtime the programe spent on each function.

- **cumulative seconds** $`\rightarrow`$ The number of seconds spent in this function plus all entries above it in the table

- **self seconds** $`\rightarrow`$ Number of seconds spent in this function alone.

- **calls** $`\rightarrow`$ Total number of times this function was called.

- **self ms/call** $`\rightarrow`$ Average time spent in this function per call.

- **total ms/call** $`\rightarrow`$ Averge time spent in this function *and descendents* per call.

- **name** $`\rightarrow`$ The name of the function

<details>
<summary>View original slide 15</summary>

[Open PDF at slide 15](original_slides/Topic%2012%20-%20Profiling/Topic%2012%20-%20Profiling.pdf#page=15)

![Original slide 15](assets/topic-12/015.jpg)

</details>

## Slide 16 — A Call Graph

![Slide 16 figure (Call Graph1)](assets/topic-12/figures/callgraph1.png)

The call graph gives you an idea of how many times each function is called by every other function in your program.

<details>
<summary>View original slide 16</summary>

[Open PDF at slide 16](original_slides/Topic%2012%20-%20Profiling/Topic%2012%20-%20Profiling.pdf#page=16)

![Original slide 16](assets/topic-12/016.jpg)

</details>

## Slide 17 — Interpretting the Call Graph

![Slide 17 figure (Call Graph2)](assets/topic-12/figures/callgraph2.png)

<details>
<summary>View original slide 17</summary>

[Open PDF at slide 17](original_slides/Topic%2012%20-%20Profiling/Topic%2012%20-%20Profiling.pdf#page=17)

![Original slide 17](assets/topic-12/017.jpg)

</details>

## Slide 18 — Call Graph Diagram

Taking the above information and arranging it into a call graph diagram yields the following:

![Slide 18 figure (callgraph)](assets/topic-12/figures/callgraph.png)

<details>
<summary>View original slide 18</summary>

[Open PDF at slide 18](original_slides/Topic%2012%20-%20Profiling/Topic%2012%20-%20Profiling.pdf#page=18)

![Original slide 18](assets/topic-12/018.jpg)

</details>

## Slide 19 — Source Code Annotation using `gcov`

So, now we know how to profile code at the level of *functions*, but *we can go deeper!*

- `gcov` will annotate your source code itself with:

  - How often each line of code is executed

  - What lines of code are actually executed

  - How much computer time each section of code requires.

- `gcov` is fantastic to use in combination with a testing, because it will tell you whether your tests have full coverage of the source code!

In order for the results to be meaningful, however, we can’t use compiler optimizations, since they change the source code!

<details>
<summary>View original slide 19</summary>

[Open PDF at slide 19](original_slides/Topic%2012%20-%20Profiling/Topic%2012%20-%20Profiling.pdf#page=19)

![Original slide 19](assets/topic-12/019.jpg)

</details>

## Slide 20 — Using `gcov`

To use `gcov`, we need once again to perform a special compilation:

```text
$ gcc -fprofile-arcs -ftest-coverage example.c
```

Take the resulting executable file and execute it. This will produce a `*.gcda` file, which contains the profiling data. Then invoke:

```text
$ gcov example.c
```

The profiling results will be stored in `example.c.gcov`.

<details>
<summary>View original slide 20</summary>

[Open PDF at slide 20](original_slides/Topic%2012%20-%20Profiling/Topic%2012%20-%20Profiling.pdf#page=20)

![Original slide 20](assets/topic-12/020.jpg)

</details>

## Slide 21 — Interpretting the Output

```c
[...]
// <Execution count> : <Line number> : <Source Code>
        5:  123:  int xcheck = x1;
        5:  124:  int ycheck = y1;
        5:  125:  int piecesInWay = 0;
        5:  126:  if (x1 > 7 || x1 < 0) {
        1:  127:    return false;
        4:  128:  } else if (y1 > 7 || y1 < 0) {
    #####:  129:    return false;
        4:  130:  } else if (x2 > 7 || x2 < 0) {
    #####:  131:    return false;
        4:  132:  } else if (y2 > 7 || y2 < 0) {
    #####:  133:    return false;
        -:  134:  }
// "#####" indicates the line was not executed, i.e., not "covered"
[...]
```

<details>
<summary>View original slide 21</summary>

[Open PDF at slide 21](original_slides/Topic%2012%20-%20Profiling/Topic%2012%20-%20Profiling.pdf#page=21)

![Original slide 21](assets/topic-12/021.jpg)

</details>

## Slide 22 — Unix File Permissions

![Slide 22 figure (sandwich)](assets/topic-12/figures/sandwich.png)\
“UNIX is basically a simple operating system, but you have to be a genius to understand the simplicity.”\
– Dennis Ritchie

<details>
<summary>View original slide 22</summary>

[Open PDF at slide 22](original_slides/Topic%2012%20-%20Profiling/Topic%2012%20-%20Profiling.pdf#page=22)

![Original slide 22](assets/topic-12/022.jpg)

</details>

## Slide 23 — Unix File Permissions

Within the Unix file system, 10 bits are allocated per file to record file permissions, and are visible when using `ls -l`

![Slide 23 figure (permissions)](assets/topic-12/figures/permissions.png)

Unix-like systems specify user permissions by:

- **User**

- **Group**

- **Others**

Specifying if a file is :

- **Readable**

- **Writeable**

- **Executable**

<details>
<summary>View original slide 23</summary>

[Open PDF at slide 23](original_slides/Topic%2012%20-%20Profiling/Topic%2012%20-%20Profiling.pdf#page=23)

![Original slide 23](assets/topic-12/023.jpg)

</details>

## Slide 24 — Filetype, User, Group and Others

- **File Type** only specifies whether an item is a file or a directory.

- **User** $`\rightarrow`$ Each file has an owner, these bit specify the permissions for the owner (this will be you most of the time).

- **Group** $`\rightarrow`$ Users may be collected into groups for ease of management.

  - Group permissions apply to the group you are a member of (if any).

  - Think of the difference between *student* and *faculty* access to something like Avenue or Mosaic.

  item **Others** $`\rightarrow`$ Permissions for everyone not in the first two categories.

<details>
<summary>View original slide 24</summary>

[Open PDF at slide 24](original_slides/Topic%2012%20-%20Profiling/Topic%2012%20-%20Profiling.pdf#page=24)

![Original slide 24](assets/topic-12/024.jpg)

</details>

## Slide 25 — It’s a bird! It’s a Plane! It’s Superuser!

If you’re trying to do something in Unix/Linux, and you get ` Permission denied`, that means you don’t have the correct level of privilege for the operation you are trying to perform.

- There is only one way around this: invoking SUPERUSER!

```text
$ sudo <command you weren't able to execute>
```

- In Linux, the superuser account (called “root”) is omnipotent, with unrestricted access to:

  - commands, files, directories, and resources.

  - This also means the ability to install programs for all users, change system settings, and *compile that kernel!*

- granting and revoking permissions for other users.

The main difference between having a linux system or virtual machine and logging into the pascal server is that you don’t have sudo priveleges on pascal for obvious reasons!

<details>
<summary>View original slide 25</summary>

[Open PDF at slide 25](original_slides/Topic%2012%20-%20Profiling/Topic%2012%20-%20Profiling.pdf#page=25)

![Original slide 25](assets/topic-12/025.jpg)

</details>

## Slide 26 — The Group Scoop

By default, each user is already in a group containing just itself.

- This group’s name is the user’s name.

- You can create a group (assuming you have the authority to do so) as follows:

```text
$ groupadd <group name>
```

You can add a user to a group with...

```text
$ useradd -g <user name> <group name>
```

<details>
<summary>View original slide 26</summary>

[Open PDF at slide 26](original_slides/Topic%2012%20-%20Profiling/Topic%2012%20-%20Profiling.pdf#page=26)

![Original slide 26](assets/topic-12/026.jpg)

</details>

## Slide 27 — Modifying File Permissions via `chmod`

```text
$ chmod u+x <file name>
    # add executable permissions to user
$ chmod o+rw <file name>
    # add read and write permission to others
$ chmod -w <file name>
    # remove write permissions from everyone
```

In general, it’s

```text
$ chmod <person(s)><grant / revoke><permissions> <filename>
```

- `u` $`\rightarrow`$ user

- `g` $`\rightarrow`$ group

- `o` $`\rightarrow`$ other

<!-- -->

- `+` $`\rightarrow`$ grant

- `-` $`\rightarrow`$ revoke

<!-- -->

- `r` $`\rightarrow`$ readable

- `w` $`\rightarrow`$ writeable

- `x` $`\rightarrow`$ executable

<details>
<summary>View original slide 27</summary>

[Open PDF at slide 27](original_slides/Topic%2012%20-%20Profiling/Topic%2012%20-%20Profiling.pdf#page=27)

![Original slide 27](assets/topic-12/027.jpg)

</details>

## Slide 28 — Changing Ownership with `chown`

Every file belongs to *both* an owner *and* a group.

- The `chown` command changes file ownership.

  ```text
  $ chown 'owner:group' <filename>
  ```

- Change just the owner by not specifying a group:

  ```text
  $ chown 'owner' <filename>
  ```

- Change just the group by not not specifying an owner and leaving in the colon:

  ```text
  $ chown ':group' <filename>
  ```

<details>
<summary>View original slide 28</summary>

[Open PDF at slide 28](original_slides/Topic%2012%20-%20Profiling/Topic%2012%20-%20Profiling.pdf#page=28)

![Original slide 28](assets/topic-12/028.jpg)

</details>

## Slide 29 — Last Slide Comic

![Slide 29 figure (incident)](assets/topic-12/figures/incident.png)\
IMPORTANT INSTRUCTIONS:\
<https://files.fosswire.com/2007/08/fwunixref.pdf> $`\rightarrow`$ print this off and tape it up somewhere in your workspace.\
Better yet, make your own from the slides in this course!

<details>
<summary>View original slide 29</summary>

[Open PDF at slide 29](original_slides/Topic%2012%20-%20Profiling/Topic%2012%20-%20Profiling.pdf#page=29)

![Original slide 29](assets/topic-12/029.jpg)

</details>

## Slide 30 — Credits

Some of the contents of these slides were liberally borrowed (with permission) from slides from the Winter 2020 offering of 1XA3 (by Curtis D’Alves), and the Winter 2021 offering of 1XC3 (by Dr. Kevin Browne).

<details>
<summary>View original slide 30</summary>

[Open PDF at slide 30](original_slides/Topic%2012%20-%20Profiling/Topic%2012%20-%20Profiling.pdf#page=30)

![Original slide 30](assets/topic-12/030.jpg)

</details>
