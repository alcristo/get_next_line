*This project has been created as part of the 42 curriculum by [alcristo](https://github.com/alcristo)*

# get_next_line

## Description

In this project the function `get_next_line` reads a line from a file descriptor. Executing the function recursively yields the next lines in such file descriptor, so a file descriptor can be read by calling the function recursively.

Its main end is to understand static variables, which remain constant while the program is running.

### How does it work

The function `get_next_line`'s signature is:

```c
char *get_next_line(int fd);
```

It has just a single input value: an integer representing a file descriptor. It returns a string containing the read line, or `NULL` if memory allocation has failed or the end of the file has been reached.

The header `get_next_line.h` defines the macro `BUFFER_SIZE`, which defines the number of characters to be read in the buffer each time the function `read` is called. Its default value is 4096, which has the maximum throughput for small buffers in Linux systems.

The static variable used is a string declared as `stsh`, which will be the stash where the line will lie. If it doesn't exist, it will be created by duplicating an empty string using `ft_strdup`, allocating memory. On the first call the file is read until a newline is found. On the next calls the function checks there are no newlines in the stash before reading again, or the line is extracted without reading the file. Finally, the program returns the read line, if it exists.

The program may return `NULL` if:

- File descriptor is not valid (less than 0 or greater than 1024).
- Buffer size is less or equal to 0.
- Stash memory allocation fails.
- Line doesn't exists: the stash is freed before returning `NULL`.

In order to read the file, first memory is allocated for a buffer of `BUFFER_SIZE + 1` bytes. Then the file is read, setting the null character (`\0`) at the end of the last buffer byte or at the end of the file. Next, a temporal variable saves the stash and is freed after joining buffer with stash with `ft_strjoin` in order to prevent memory leaks. Finally, if `ft_strchr` detects a newline or the number of read bytes is lower than `BUFFER_SIZE`, the buffer is freed and the line is created.

The file reading may return `NULL` if:

- Memory allocation for the buffer fails.
- Number of read bytes is negative: the buffer is freed.
- The reading loop breaks for unknown reasons, freeing the buffer.

In order to create the line a temporal copy of the stash is created with `ft_strdup`, which is freed an iterator loop finds a newline or the end of the string. Then the line is created using `ft_substr` from the starting position to the newline/null character. Next, another temporal variable is created to store the part of the string not belonging to the line. If it's the last line, the stash will be empty. Finally, the line is returned, while the stash will remain for future `get_next_line` calls.

Line creation returns `NULL` only if the created line is empty.

For the line reading, the input variable is not the stash, but its memory address in order to save the stash between lines.

### Bonus

As bonus, the same files were created with the suffix `_bonus.c/h`. Such bonus goals require:

- The use of a single static variable.
- The capacity to read multiple file descriptors at the same time, no information losses between calls on different file descriptors.

No changes were made for the first requisite because it was already implemented in the base function: the stash is the only static variable.

For the second requisite, the static variable was declared as a 1024-size string array:

```c
static char	*stsh[1024];
```

Finally, in order to decide which file descriptor to read, `stsh` was replaced by `stsh[1024]` in the base function, without modifying the static functions. At the end of the program the array is not freed, but the strings corresponding to the concerning file descriptors.

## Instructions

To call `get_next_line`, the `.c` files need to be inside the directory along with the `.c` files where the function has to be called. n such `.c` files the header must be included:

```c
#include "get_next_line.h"
```

In order to call `get_next_line` correctly, being `fd` the file descriptor to read and `line` the next line in the file descriptor, such function should be called in a loop like this:

```c
while (line)
{
	//commands
	line = get_next_line(fd);
	//other commands, for example printf("%s", line)
}
```

To use `get_next_line` varying the buffer size, compile the program like this:

```bash
{CC} {CFLAGS} -D BUFFER_SIZE=<int> *.c
```

In this case, `CC` is the compiler, `CFLAGS` are the compilation flags and `<int>` may be any integer. If executed without the `-D` flag, the default buffer size will be 4096, defined in the header.

## Resources

42 subject for this project links to the [static variables Wikipedia page](https://es.wikipedia.org/wiki/Variable_est%C3%A1tica). Pages related to [static](https://es.wikipedia.org/wiki/Variable_local) and [global variables](https://es.wikipedia.org/wiki/Variable_global) helped distinguishing both.

[Francinette](https://github.com/WaRtr0/francinette-image) was used to check edge cases. Additionally, [Torturette](https://github.com/Univers42/Torturette) was used to check memory leaks.

[Evan Jones's website](https://www.evanjones.ca/read-write-buffer-size.html) justified the default buffer size choice.

### AI usage

No AI was used for this project, either for function code generation, learning assistant, README creation or edge cases code generation.

## Annex

### Static vs global variable

The subject specifies to use *static* variables, but not *global* variables. This may lead to confusion between both. In this section their similarities and differences will be discussed.

For starters, global variables are a subset of static variables, meaning all global variables are implicitly static. So, their lifetime lasts along the execution of the whole program. In this sections, all static variables which are not global will be called *local*.

The main difference between local and global variables are their scope. On the one hand, local variables, like the one used in this project, has their scope within the function where it is declared: one cannot call a local variable in other source files to refer to the same object.

On the other hand, global variables have a scope outside the function; in C they can be declared as `extern` at the beginning of the file. This can create dependencies and increase the complexity of the program, so its use is not recommended; especially if they are not mathematical or physical variables such as $\pi$, $e$, $c$ or $\hbar$. They should be declared with understandable names without any chance of overlapping with other variables.  Furthermore, 42 Norm says global variables must be declared as:

```c
const static	g_global;
```

### About file descriptors

When a file is open, an integer is assigned to such file, representing its file descriptor. The maximum number a POSIX system can support can be shown in terminal runnung:

```bash
ulimit -Sn
```

POSIX systems can normally support up to 1024 file descriptors, ordered from 0 to 1023, but this number may vary between systems. Furthermore, all UNIX systems have three default file descriptors:

| File descriptor | Name | Example |
| - | - | - |
| 0 | Standard input | Input data (keyboard, mouse, ...) |
| 1 | Standard output | Output data (terminal messages, screen, ...) |
| 2 | Standard error | Error messages and diagnostics |

Each time a file is open, the lowest file descriptor available is assigned to such file, starting from 3.
