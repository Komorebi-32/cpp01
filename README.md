*This project has been created as part of the 42 curriculum by bkaras-g.*

# C++ Module 01

## Description

Second module of the C++ series at 42. Seven short exercises about where objects live in memory, and when to use a pointer or a reference.

**What it covers:** stack and heap allocation, references, pointers to members, file streams, `switch`.

| Exercise | Program | What it does |
|---|---|---|
| `ex00` | `brainZ` | Creates zombies on the stack and on the heap, to compare their lifetimes. |
| `ex01` | `zombieHorde` | Allocates a whole horde of zombies in a single allocation. |
| `ex02` | `hi_brain` | Shows that a pointer and a reference lead to the same address and the same value. |
| `ex03` | `peace_love` | Two classes hold a weapon, one by reference and one by pointer, because the second may be unarmed. |
| `ex04` | `copy_and_replace` | Copies a file to `<filename>.replace`, replacing every occurrence of a string. |
| `ex05` | `Harl` | Picks the right complaint level with pointers to member functions instead of a chain of `if`. |
| `ex06` | `harlFilter` | Prints the messages from a given level upwards, with a `switch`. |

## Instructions

You need a C++ compiler and `make`. Each exercise has its own folder and its own `Makefile`, and compiles with `-Wall -Wextra -Werror` in C++98.

```bash
git clone https://github.com/Komorebi-32/cpp01.git
cd cpp01/ex00
make
```

`make clean` removes the object files, `make fclean` also removes the program, and `make re` rebuilds everything.

### Examples

```console
$ ./copy_and_replace ShortCats32 cat dog    # writes ShortCats32.replace
$ ./harlFilter ERROR
[ ERROR ]
This is unacceptable! I want to speak to the manager now.
```

## Resources

- [ISO C++ FAQ: references](https://isocpp.org/wiki/faq/references)
- [ISO C++ FAQ: memory management](https://isocpp.org/wiki/faq/freestore-mgmt)
- [ISO C++ FAQ: pointers to member functions](https://isocpp.org/wiki/faq/pointers-to-members)
- [Subject of the module](en.subject.cpp01.pdf) (PDF)

### How AI was used

This README was drafted with Claude (Anthropic) from the source code and the subject.

<!-- TODO (bkaras-g): the 42 subject asks how AI was used, for which tasks and which parts. Complete this section before merging. -->
