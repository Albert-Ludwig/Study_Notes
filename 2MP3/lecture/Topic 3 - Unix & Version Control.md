# Topic 3 - Unix & Version Control

[Original PDF](original_slides/Topic%203%20-%20Unix%20%26%20Version%20Control/Topic%203%20-%20Unix%20%26%20Version%20Control.pdf)

Slide numbers match the original PDF. Code and formulas follow the lecture source.

## Slide 1 — Title page

SFWRENG 2MP3 - Programming for Mechatronics

**Topic 3 - Unix and Version Control**\
NCC Moore\
McMaster University\
Fall 2021

<details>
<summary>View original slide 1</summary>

[Open PDF at slide 1](original_slides/Topic%203%20-%20Unix%20%26%20Version%20Control/Topic%203%20-%20Unix%20%26%20Version%20Control.pdf#page=1)

![Original slide 1](assets/topic-03/001.jpg)

</details>

## Slide 2 — Contents

- Operating Systems

- Using a Command Line

- Network Protocols

- Version Control

- The Basics of Git

- Networking Repositories

- Managing Branches

- Merging Branches

- Errata

<details>
<summary>View original slide 2</summary>

[Open PDF at slide 2](original_slides/Topic%203%20-%20Unix%20%26%20Version%20Control/Topic%203%20-%20Unix%20%26%20Version%20Control.pdf#page=2)

![Original slide 2](assets/topic-03/002.jpg)

</details>

## Slide 3 — Operating Systems

![Slide 3 figure (OSs)](assets/topic-03/figures/oss.png)

<details>
<summary>View original slide 3</summary>

[Open PDF at slide 3](original_slides/Topic%203%20-%20Unix%20%26%20Version%20Control/Topic%203%20-%20Unix%20%26%20Version%20Control.pdf#page=3)

![Original slide 3](assets/topic-03/003.jpg)

</details>

## Slide 4 — Unix - the Uniplexed Information and Computing Service

- Unix was originally written in assembly code, but after the development of C, the Bell Labs gang re-implemented the Unix kernel in C, and it has remained in C ever since.

- Due to it’s low cost and high portability (especially to low-cost hardware), Unix was widely adopted by academic institutions, and from there, *the world!*

- Unix featured some key innovations:

  - An hierarchical file system with arbitrarily nested sub-directories

  - The universalization of almost all file formats as new-line delimited plain text.

  - A pervasive philosophy of modularity and code re-use, and the establishment of a set of cultural norms for software development practice.

<details>
<summary>View original slide 4</summary>

[Open PDF at slide 4](original_slides/Topic%203%20-%20Unix%20%26%20Version%20Control/Topic%203%20-%20Unix%20%26%20Version%20Control.pdf#page=4)

![Original slide 4](assets/topic-03/004.jpg)

</details>

## Slide 5 — Operating Systems In General

An **Operating System** provides a collection of services to **User Applications**, allowing them to run on a computer system’s **hardware**.

- User Applications are anything from internet browsers to word processors to solitaire.

- The **API** provides system libraries and other utilities via *system calls*.

  - These are typically executed by the **Kernel**.

![Slide 5 figure (op sys block diagram)](assets/topic-03/figures/op_sys_block_diagram.png)

<details>
<summary>View original slide 5</summary>

[Open PDF at slide 5](original_slides/Topic%203%20-%20Unix%20%26%20Version%20Control/Topic%203%20-%20Unix%20%26%20Version%20Control.pdf#page=5)

![Original slide 5](assets/topic-03/005.jpg)

</details>

## Slide 6 — The Kernel

Operating systems include a **kernel**, which manages:

- Access to Memory (Random Access and Read Only)

- Access to the CPU

- Input / Output handling

- Access to hardware and software resources

Most operating systems use kernels written in C, because C is *fast*.

![Slide 6 figure (shells)](assets/topic-03/figures/shells.png)

<details>
<summary>View original slide 6</summary>

[Open PDF at slide 6](original_slides/Topic%203%20-%20Unix%20%26%20Version%20Control/Topic%203%20-%20Unix%20%26%20Version%20Control.pdf#page=6)

![Original slide 6](assets/topic-03/006.jpg)

</details>

## Slide 7 — Linux

Linux is a family of free operating systems.

![Slide 7 figure (Tux)](assets/topic-03/figures/tux.png)

- Unix was free until 1984 when AT&T divested itself of Bell Labs. Unix then became proprietary software.

- This led to the creation of The GNU Project, and the GNU General Public License in 1989, which kicked off the *open source* movement.

- The Linux Kernel was written in 1991 by Linus Torvalds at the University of Helsinki.

Today, Linux has the largest install base of any operating system, though only about 2% of personal computers run it.

<details>
<summary>View original slide 7</summary>

[Open PDF at slide 7](original_slides/Topic%203%20-%20Unix%20%26%20Version%20Control/Topic%203%20-%20Unix%20%26%20Version%20Control.pdf#page=7)

![Original slide 7](assets/topic-03/007.jpg)

</details>

## Slide 8 — Giving it a Bash!

In Linux distributions, command line interfaces are still commonly used.

- Command lines have a high skill cap than GUIs.

The **Bash** shell is a very common command line interface in Unix-like environments.

- In Windows:

  - The Windows Subsystem for Linux allows Windows 10 users to access a bash prompt.

- On Macintoshes:

  - Opening up a terminal and entering the command `bash`

- In Linux:

  - Do you have to ask?

*The best and most convenient way to do this course is with a bash prompt.*

<details>
<summary>View original slide 8</summary>

[Open PDF at slide 8](original_slides/Topic%203%20-%20Unix%20%26%20Version%20Control/Topic%203%20-%20Unix%20%26%20Version%20Control.pdf#page=8)

![Original slide 8](assets/topic-03/008.jpg)

</details>

## Slide 9 — Accessing Linux from Older Windows Computers

We have set up a server for you to login to if the options on the previous slide don’t work.

- Remote servers are accessed using a **Secure Shell Protocol (SSH)**.

- On Windows, it is common to use a secure shell client, such as **PuTTY**.

  - <https://www.chiark.greenend.org.uk/~sgtatham/putty/>

The department has set up a server for the class to use this semester. For more information on how to access it, check the *Resources* section of the course content on Avenue.

- Always remember to `logout` when you’re finished!

<details>
<summary>View original slide 9</summary>

[Open PDF at slide 9](original_slides/Topic%203%20-%20Unix%20%26%20Version%20Control/Topic%203%20-%20Unix%20%26%20Version%20Control.pdf#page=9)

![Original slide 9](assets/topic-03/009.jpg)

</details>

## Slide 10 — Bash Commands

Almost all Unix and Unix-like systems support a comprehensive set of Bash commands.

- <https://en.wikipedia.org/wiki/List_of_Unix_commands>

Bash commands are extremely versatile.

- The output of one command can be made the input of another command using **Pipes and Filters**

- Bash commands can be collected into **Scripts** and executed as units.

- Bash commands can be invoked from programs written in C or Python.

<details>
<summary>View original slide 10</summary>

[Open PDF at slide 10](original_slides/Topic%203%20-%20Unix%20%26%20Version%20Control/Topic%203%20-%20Unix%20%26%20Version%20Control.pdf#page=10)

![Original slide 10](assets/topic-03/010.jpg)

</details>

## Slide 11 — Directory Structure

The directory structure in Linux is **hierarchical**.

- Directories may contain files and sub-directories, forming a **tree**.

In Bash, commands are executed within the **working** or **active directory**.

- One directory in your file system is designated as *active*. This active directory may be changed using the `cd` command.

```text
%user@system:~/Documents/Example $ cd Topic1
%user@system:~/Documents/Example/Topic1 $ cd ..
%user@system:~/Documents/Example/ $ cd ..
%user@system:~/Documents/ $ cd Example/Topic2
%user@system:~/Documents/Example/Topic2 $ cd
```

<details>
<summary>View original slide 11</summary>

[Open PDF at slide 11](original_slides/Topic%203%20-%20Unix%20%26%20Version%20Control/Topic%203%20-%20Unix%20%26%20Version%20Control.pdf#page=11)

![Original slide 11](assets/topic-03/011.jpg)

</details>

## Slide 12 — Actual Bash Commands

| Command                    |            Description            |
|:---------------------------|:---------------------------------:|
| `cat <filename>`           | display the contents of the file  |
| `cd <directory>`           |   change the working directory    |
| `cp <filename> <filename>` |            copy a file            |
| `ls`                       |      List directory contents      |
| `man <command>`            |   show a command’s **man page**   |
| `mkdir <directory>`        |          make directory           |
| `ps`                       |        list all processes         |
| `pwd`                      | outputs current working directory |
| `rm <filename>`            |          removes a file           |
| `rmdir <directory>`        |  removes a directory (if empty)   |
| `grep ...`                 |       search file contents        |

<details>
<summary>View original slide 12</summary>

[Open PDF at slide 12](original_slides/Topic%203%20-%20Unix%20%26%20Version%20Control/Topic%203%20-%20Unix%20%26%20Version%20Control.pdf#page=12)

![Original slide 12](assets/topic-03/012.jpg)

</details>

## Slide 13 — Secure Shell Protocol

```text
 $ ssh username@serverURLaddress.com
```

The Secure Shell (SSH) protocol is a network protocol for secure remote login over insecure networks.

- A **network protocol** is an agreed-upon format for information transmission.

- Anything but military-grade intranet should be considered insecure...

  - And even then...

In short, you (the **client**) open a shell on a remote **server**.

- This is the way that PuTTY accesses $`<`$insert server name$`>`$, it just gives you a nice little GUI for entering the connection details.

<details>
<summary>View original slide 13</summary>

[Open PDF at slide 13](original_slides/Topic%203%20-%20Unix%20%26%20Version%20Control/Topic%203%20-%20Unix%20%26%20Version%20Control.pdf#page=13)

![Original slide 13](assets/topic-03/013.jpg)

</details>

## Slide 14 — Ooey Gooey GUI

![Slide 14 figure (putty)](assets/topic-03/figures/putty.png)

The point of this course is for you to gain computer skills.\
The most important computer skill is knowing when and how to look things up.\
When in doubt, consult the documentation!

<details>
<summary>View original slide 14</summary>

[Open PDF at slide 14](original_slides/Topic%203%20-%20Unix%20%26%20Version%20Control/Topic%203%20-%20Unix%20%26%20Version%20Control.pdf#page=14)

![Original slide 14](assets/topic-03/014.jpg)

</details>

## Slide 15

In real life, code changes a lot over the lifespan of a project.\
If managing your own code is a royal pain in the kiester...

![Slide 15 figure (gridlock)](assets/topic-03/figures/gridlock.png)

Imagine a project with hundreds of developers working on it.

<details>
<summary>View original slide 15</summary>

[Open PDF at slide 15](original_slides/Topic%203%20-%20Unix%20%26%20Version%20Control/Topic%203%20-%20Unix%20%26%20Version%20Control.pdf#page=15)

![Original slide 15](assets/topic-03/015.jpg)

</details>

## Slide 16 — Coding as a Team

One approach might be to have different developers work on separate areas of the code.

- AKA: Divide and Conquer!

In practice, this is pretty common.

- One developer works on one component (e.g., a library file in C), the next developer works on something else, etc.

- This is known as code “ownership”

- Pros:

  - Developers don’t make changes to overlapping areas of code.

  - Developers build expertise with an area of the code, and can make changes and updates faster.

<details>
<summary>View original slide 16</summary>

[Open PDF at slide 16](original_slides/Topic%203%20-%20Unix%20%26%20Version%20Control/Topic%203%20-%20Unix%20%26%20Version%20Control.pdf#page=16)

![Original slide 16](assets/topic-03/016.jpg)

</details>

## Slide 17 — Coding as a Team (cont.)

The problem of course is that:

1.  Coding projects don’t always break down that easily

2.  We’re trusting people to stay in their lane

3.  At a certain point the various components need to be integrated.

Thus, the problem of multiple developers working on the same code is unavoidable for large projects. In addition, there is the **bus factor** to consider.

- “The bus factor is a measurement of the risk resulting from information and capabilities not being shared among team members, derived from the phrase ’in case they get hit by a bus’.” - Wikipedia

<details>
<summary>View original slide 17</summary>

[Open PDF at slide 17](original_slides/Topic%203%20-%20Unix%20%26%20Version%20Control/Topic%203%20-%20Unix%20%26%20Version%20Control.pdf#page=17)

![Original slide 17](assets/topic-03/017.jpg)

</details>

## Slide 18

![Slide 18 figure (modernproblems)](assets/topic-03/figures/modernproblems.jpg)

<details>
<summary>View original slide 18</summary>

[Open PDF at slide 18](original_slides/Topic%203%20-%20Unix%20%26%20Version%20Control/Topic%203%20-%20Unix%20%26%20Version%20Control.pdf#page=18)

![Original slide 18](assets/topic-03/018.jpg)

</details>

## Slide 19 — Enter Version Control

**Version Control Systems** manage changes to source code and related file in **repositories** or colloquially **repos**.

- Repositories make it very straightforward to keep your files up-to-date with the latest changes.

- Whenever changes are committed to the repo, a new version of the files is created.

- Developers can access older or alternative versions of the files, so detrimental changes can be reversed!

- Repos are important in the open source community, as they can be used to manage crowd-sourced coding projects.

<details>
<summary>View original slide 19</summary>

[Open PDF at slide 19](original_slides/Topic%203%20-%20Unix%20%26%20Version%20Control/Topic%203%20-%20Unix%20%26%20Version%20Control.pdf#page=19)

![Original slide 19](assets/topic-03/019.jpg)

</details>

## Slide 20 — Version Control System Usage

![Slide 20 figure (repousage)](assets/topic-03/figures/repousage.png)

<details>
<summary>View original slide 20</summary>

[Open PDF at slide 20](original_slides/Topic%203%20-%20Unix%20%26%20Version%20Control/Topic%203%20-%20Unix%20%26%20Version%20Control.pdf#page=20)

![Original slide 20](assets/topic-03/020.jpg)

</details>

## Slide 21 — Git

Git was created in 2005 by Linus Torvalds.

- That’s right folks! The Linux Guy

- He named it “git” because it’s British slang for an “unpleasant person”

- Apparently, people found him to be a git during coding projects.

![Slide 21 figure (linus)](assets/topic-03/figures/linus.png)

Today, the most popular way to obtain a git repository is through the internet service **github**, but we’ll be using the department’s **gitlab** server for this class.

- Previously, you had to pay a subscription for private repositories, but since being bought out by Microsoft, private repos are free (with some probable limitations)!

<details>
<summary>View original slide 21</summary>

[Open PDF at slide 21](original_slides/Topic%203%20-%20Unix%20%26%20Version%20Control/Topic%203%20-%20Unix%20%26%20Version%20Control.pdf#page=21)

![Original slide 21](assets/topic-03/021.jpg)

</details>

## Slide 22 — Git (cont.)

Previous version control systems followed the traditional **client-server model**. Git uses a **distributed model**.\
![Slide 22 figure (traddist)](assets/topic-03/figures/traddist.png)

Though in practical terms, a server is still be necessary to coordinate the distributed clients.

<details>
<summary>View original slide 22</summary>

[Open PDF at slide 22](original_slides/Topic%203%20-%20Unix%20%26%20Version%20Control/Topic%203%20-%20Unix%20%26%20Version%20Control.pdf#page=22)

![Original slide 22](assets/topic-03/022.jpg)

</details>

## Slide 23 — GITting Started!

Even if gitlab is hosting your repository, you will need the software installed if you don’t want to do everything in a web browser.

- <https://git-scm.com/downloads>

- In general, GUIs are fine to use, but command line is usually faster, and can be integrated into scripts etc.

- A professional software developer is expected to understand how to use the command line version.

To create a new git repo...

```text
$ git init
Initialized empty Git repository in /[...]/code/.git/
```

Files and folders with the `.` prefix are *hidden files*. You can view hidden files with `ls -a`

<details>
<summary>View original slide 23</summary>

[Open PDF at slide 23](original_slides/Topic%203%20-%20Unix%20%26%20Version%20Control/Topic%203%20-%20Unix%20%26%20Version%20Control.pdf#page=23)

![Original slide 23](assets/topic-03/023.jpg)

</details>

## Slide 24 — Git Workflow

Here are some general procedures for working in a repository (these are applicable to other version control systems!)

- In a repo, files and directories are either *tracked* or *untracked*.

  - Only tracked files and folders are a part of the repository.

  - Files and folders must be **add**ed to the repository manually.

- As you work on files, periodically **commit** your changes to the repository.

  - Think of this as *SUPER* saving your work.

- If you’re working on a networked git repo (which is probable), you also have to **push** your commits to the network.

  - Doing this every time you commit is a good idea.

<details>
<summary>View original slide 24</summary>

[Open PDF at slide 24](original_slides/Topic%203%20-%20Unix%20%26%20Version%20Control/Topic%203%20-%20Unix%20%26%20Version%20Control.pdf#page=24)

![Original slide 24](assets/topic-03/024.jpg)

</details>

## Slide 25 — Basic Git Commands

We’re not talking about server uploads/downloads just yet, just commands operational on local repositories.

- `git add <filename>`

  - Tells git to track the specified files and/or folders

  - You can add multiple files as well:

    - `git add f1 f2 f3`

    - `git add *.c`

- `git commit -m "log message"`

  - Commits everything in the working directory and all subdirectories.

  - Commits expect a log message, which can be specified using the `-m` flag.

  - If you fail to provide one, git will open up a text editor (like nano) because you probably just forgot, right?

  - Descriptive log messages are important! Important like good commenting habits!

<details>
<summary>View original slide 25</summary>

[Open PDF at slide 25](original_slides/Topic%203%20-%20Unix%20%26%20Version%20Control/Topic%203%20-%20Unix%20%26%20Version%20Control.pdf#page=25)

![Original slide 25](assets/topic-03/025.jpg)

</details>

## Slide 26 — Don’t be this guy

![Slide 26 figure (xkcd)](assets/topic-03/figures/xkcd.png)

<details>
<summary>View original slide 26</summary>

[Open PDF at slide 26](original_slides/Topic%203%20-%20Unix%20%26%20Version%20Control/Topic%203%20-%20Unix%20%26%20Version%20Control.pdf#page=26)

![Original slide 26](assets/topic-03/026.jpg)

</details>

## Slide 27 — Basic Git Commands (cont.)

- `git status` displays...

  - Which files are and are not being tracked

  - Which files have changed since the last commit

  - The current working branch

![Slide 27 figure (gitlab)](assets/topic-03/figures/gitlab.png)

- `git log`

  - Displays the date, time and author of commits on the current branch.

  - Also displays commit ID numbers and lovely log messages!

- `git checkout <ID# or branch name>`

  - Changes your tracked files to the specified commit or branch.

  - You can use this to undo changes and navigate the repository.

<details>
<summary>View original slide 27</summary>

[Open PDF at slide 27](original_slides/Topic%203%20-%20Unix%20%26%20Version%20Control/Topic%203%20-%20Unix%20%26%20Version%20Control.pdf#page=27)

![Original slide 27](assets/topic-03/027.jpg)

</details>

## Slide 28 — Head Master... Snape!?!

![Slide 28 figure (commitchain)](assets/topic-03/figures/commitchain.png)

- The **master** is the default branch created with the repository.

- The **head** of a branch is just the most recent commit.

  - Checking out a branch automatically takes you to the head of that branch.

<details>
<summary>View original slide 28</summary>

[Open PDF at slide 28](original_slides/Topic%203%20-%20Unix%20%26%20Version%20Control/Topic%203%20-%20Unix%20%26%20Version%20Control.pdf#page=28)

![Original slide 28](assets/topic-03/028.jpg)

</details>

## Slide 29 — So What’s the Point of This Again?

All the foregoing repository management stuff is great and all, but likely overkill for many tasks.

- It’s more applicable than you think, any project of significant size would benefit from this approach.

Where things come alive is the ability to *network* your repositories!

- `git clone <repo>`

  - Creates a local instance of a remote repository

- `git push`

  - Transmits commits to the other networked repos

![Slide 29 figure (internet)](assets/topic-03/figures/internet.png)

- `git pull`

  - Receives commits from the other networked repos and checks out the current head.

<details>
<summary>View original slide 29</summary>

[Open PDF at slide 29](original_slides/Topic%203%20-%20Unix%20%26%20Version%20Control/Topic%203%20-%20Unix%20%26%20Version%20Control.pdf#page=29)

![Original slide 29](assets/topic-03/029.jpg)

</details>

## Slide 30 — A note on URLs...

If your repo is being hosted by Gitlab or Github, they have a handy button you can use to get the correct URL:

![Slide 30 figure (gitlab clone)](assets/topic-03/figures/gitlab-clone.png)

<details>
<summary>View original slide 30</summary>

[Open PDF at slide 30](original_slides/Topic%203%20-%20Unix%20%26%20Version%20Control/Topic%203%20-%20Unix%20%26%20Version%20Control.pdf#page=30)

![Original slide 30](assets/topic-03/030.jpg)

</details>

## Slide 31 — Collaborative Workflow

When working on a project with humans, it is curteous to:

- Always `pull` the latest changes *before* you start working.

- Always `push` your changes *promptly* when you’re done.

- Document! Your! Changes! Period! Exclamation Mark!

![Slide 31 figure (Fire)](assets/topic-03/figures/fire.png)

- Any major changes (such as new features) should be made in a separate **branch**, and then **merged** back into `master` when the new feature is (mostly) complete.

<details>
<summary>View original slide 31</summary>

[Open PDF at slide 31](original_slides/Topic%203%20-%20Unix%20%26%20Version%20Control/Topic%203%20-%20Unix%20%26%20Version%20Control.pdf#page=31)

![Original slide 31](assets/topic-03/031.jpg)

</details>

## Slide 32 — Let me go out on a limb here...

**It is your job to keep `master` stable at all times.**

- Adding a feature, or even general development will often break things for a while, and pushing broken code into `master` is the hieght of bad manners!

- Once your branch is finished, you can merge it back into `master`, often with minimal effort.

- This way, differen’t people’s changes remain isolated throughout development.

![Slide 32 figure (git branches merge)](assets/topic-03/figures/git-branches-merge.png)

<details>
<summary>View original slide 32</summary>

[Open PDF at slide 32](original_slides/Topic%203%20-%20Unix%20%26%20Version%20Control/Topic%203%20-%20Unix%20%26%20Version%20Control.pdf#page=32)

![Original slide 32](assets/topic-03/032.jpg)

</details>

## Slide 33 — Assistant Branch Manager

Branching is easy!

- `git branch <branch name>`

  - Creates a new branch with the given name.

  - You have to switch to the new branch manually if you want to use it.

- `git switch <branch name>`

  - Switches to the specified branch.

  - Similar effect to changing your working directory in the file system.

- `git log --all`

  - Displays commits from all branches, not just the active branch.

<details>
<summary>View original slide 33</summary>

[Open PDF at slide 33](original_slides/Topic%203%20-%20Unix%20%26%20Version%20Control/Topic%203%20-%20Unix%20%26%20Version%20Control.pdf#page=33)

![Original slide 33](assets/topic-03/033.jpg)

</details>

## Slide 34 — Assistant TO the Branch Manager

`git log --all --graph` even gives you a visualization:

![Slide 34 figure (gitlogallgraph)](assets/topic-03/figures/gitlogallgraph.png)

<details>
<summary>View original slide 34</summary>

[Open PDF at slide 34](original_slides/Topic%203%20-%20Unix%20%26%20Version%20Control/Topic%203%20-%20Unix%20%26%20Version%20Control.pdf#page=34)

![Original slide 34](assets/topic-03/034.jpg)

</details>

## Slide 35 — Why the Fork Not?

You may notice on GitHub, one of your popularity indicators is the number of **forks** your repository has.

- A **fork** is a branch operation over an entire repository.

- Forking is often used to start a new project from an existing one.

  - LibreOffice was forked from OpenOffice in 2010, because some OpenOffice community members didn’t like how Oracle did its licensing for previous open source projects.

- There’s no command for forking with git, but many git GUI tools have a button for it (including GitHub!)

<details>
<summary>View original slide 35</summary>

[Open PDF at slide 35](original_slides/Topic%203%20-%20Unix%20%26%20Version%20Control/Topic%203%20-%20Unix%20%26%20Version%20Control.pdf#page=35)

![Original slide 35](assets/topic-03/035.jpg)

</details>

## Slide 36 — Merge Dragons!

`git merge <branch name>`

- Merges the specified branch into the currently active branch.

- You can see which branch you’re in by using `git branch`.

- Merging requires a commit message, and git will prompt you with one for a text editor if it’s missing.

git is pretty clever at merging branches, but there is always a possibility of **conflicts**.

- If the changes are in different files in the different branches, merger is trivial!

- If the changes are in different parts of the same file, merger is trickier, but will probably work...

- If the changes are in the same part of the same file, git probably won’t be able to figure it out!

<details>
<summary>View original slide 36</summary>

[Open PDF at slide 36](original_slides/Topic%203%20-%20Unix%20%26%20Version%20Control/Topic%203%20-%20Unix%20%26%20Version%20Control.pdf#page=36)

![Original slide 36](assets/topic-03/036.jpg)

</details>

## Slide 37 — Conflicts in the Workplace

A **conflict** happens when a branch merger can’t be resolved automatically.

- **Fixing conflicts is your job as the programmer!**

- It’s tedious and no one likes it.

General workflow:

- When a conflict occurs, git puts something like this in the file with the conflict:

```text
<<<<<<< HEAD
This text conflicts with the other text.
=======
I am the very model of a modern major general.
>>>>>>> branch_being_merged
```

<details>
<summary>View original slide 37</summary>

[Open PDF at slide 37](original_slides/Topic%203%20-%20Unix%20%26%20Version%20Control/Topic%203%20-%20Unix%20%26%20Version%20Control.pdf#page=37)

![Original slide 37](assets/topic-03/037.jpg)

</details>

## Slide 38 — Conflicts of Interest

- When this occurs, the easiest way to fix this is to open up the file in your favourite text editor (emacs obviously), and manually make the changes.

- This requires you to read the conflicting lines and figure out what the solution should be!

  - If the computer could figure it out, it would have!

- Once you have resolved the conflicts (or as you are resolving the conflicts), commit and push your changes so that they’re fixed for everyone, and not just you!

Fixing conflicts is a *major* pain, and many team workflows have conflict avoidance as a top priority. That said, they are inevitable, so you’re going to need to figure out how to deal with them! Rolling back to a previous version, even if it’s just a fact-finding mission, can be of critical importance!

<details>
<summary>View original slide 38</summary>

[Open PDF at slide 38](original_slides/Topic%203%20-%20Unix%20%26%20Version%20Control/Topic%203%20-%20Unix%20%26%20Version%20Control.pdf#page=38)

![Original slide 38](assets/topic-03/038.jpg)

</details>

## Slide 39 — The Last Slide Comic

![Slide 39 figure (meme2)](assets/topic-03/figures/meme2.jpg)

<details>
<summary>View original slide 39</summary>

[Open PDF at slide 39](original_slides/Topic%203%20-%20Unix%20%26%20Version%20Control/Topic%203%20-%20Unix%20%26%20Version%20Control.pdf#page=39)

![Original slide 39](assets/topic-03/039.jpg)

</details>

## Slide 40 — Credits

The contents of these slides were liberally borrowed (with permission) from slides from the Winter 2020 offering of 1XA3 (by Curtis D’Alves), and the Winter 2021 offering of 1XC3 (by Dr. Kevin Browne).

<details>
<summary>View original slide 40</summary>

[Open PDF at slide 40](original_slides/Topic%203%20-%20Unix%20%26%20Version%20Control/Topic%203%20-%20Unix%20%26%20Version%20Control.pdf#page=40)

![Original slide 40](assets/topic-03/040.jpg)

</details>
