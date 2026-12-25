# Why Learn C?

C drives the modern computing world and serves as the foundation for much of today's software ecosystem. Below are some prominent examples of technologies built with or powered by C:

| Compilers & Languages | Interpreters & Runtimes | Operating Systems | Databases | Tools & Engines | Embedded Systems |
| :---: | :---: | :---: | :---: | :---: | :---: |
| [C++](https://isocpp.org/) | [AWK](https://www.gnu.org/software/gawk/manual/gawk.html) | [Android](https://developer.android.com/) | [DB2](https://www.ibm.com/products/db2-database) | [3D & Animation](https://www.blender.org/) | [Drivers](http://www.qnx.com/developers/docs/6.5.0/index.jsp?topic=%2Fcom.qnx.doc.ddk_en%2Fbookset.html) |
| [D](https://dlang.org/) | [Brainfuck](https://esolangs.org/wiki/Brainfuck) | [BSD](https://www.bsd.org/) | [MS SQL Server](https://microsoft.com) | [Graphics & Design](https://www.adobe.com/) | [Firmware](https://en.wikipedia.org/wiki/Firmware) |
| [Go](https://go.dev) | [.NET](https://dotnet.microsoft.com/) | [iOS](https://apple.com) | [MySQL](https://www.mysql.com/) | [Game Engines (GoldSrc)](https://developer.valvesoftware.com/wiki/Goldsource) | [Imaging](http://www.imagesystems.se/) |
| [Jai](https://valueinbrief.blogspot.com/2021/02/jai-language.html) | [Java](https://www.java.com/) | [Linux](https://www.linux.org/) | [Oracle](https://oracle.com) | [Game Engines (Handmade Hero)](https://handmadehero.org/) | [Internet of Things](https://github.com/aws/aws-iot-device-sdk-embedded-C) |
| [Lua](https://www.lua.org/) | [JavaScript](https://mozilla.org) | [macOS](https://apple.com) | [PostgreSQL](https://www.postgresql.org/) | [Graphics Pipelines](https://www.khronos.org/opengl/wiki/Rendering_Pipeline_Overview) | [Machinery (GRBL)](https://github.com/grbl/grbl) |
| [Odin](https://odin-lang.org/) | [Perl](https://www.perl.org/) | [Solaris](https://oracle.com) | | [Robotics](https://www.firstinspires.org/robotics/frc) | [Microcontrollers](https://en.wikipedia.org/wiki/Intel_8051) |
| [PHP](https://www.php.net/) | [Python](https://www.python.org/) | [Unix](https://unix.org/) | | [Shells (Bash)](https://www.gnu.org/software/bash/) | |
| [Rust](https://www.rust-lang.org/) | [R](https://www.r-project.org/) | [Windows](https://microsoft.com) | | | |
| [Swift](https://apple.com) | | | | | |

C is also extremely portable, which is why it drives so many things.  The [GCC Compiler](https://gcc.gnu.org/) supports 70+ platforms and several architectures.  All of the code examples and C source code in this document will largely focus on Linux and Windows development.  You can find the base manual for GCC [here](https://gcc.gnu.org/onlinedocs/). MinGW has been used for the validation of sources on Windows, you can get it [here](https://sourceforge.net/projects/mingw/files/latest/download).  A general how to install MinGW and configure the path can be found [here](https://youtu.be/guM4XS43m4I). Unlike Unix-like environments, GCC does not come installed by default on Windows platforms. You can also turn on the [Windows Subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/) and use the Microsoft App Store to install a Unix-Like operating system and use GCC natively.  If you're on a Linux or non-windows platform, this document assumes you have a decent command of that environment.

## Toolchain & Portability

C is inherently portable, which is why it powers such a wide range of systems. For example, [GCC](https://gnu.org) supports over 70 platforms and multiple processor architectures. 

While the code examples in this manual are written to be platform-agnostic, compilation and testing primarily focus on **Linux** and **Windows** environments.

### Setting Up a Compiler

* **Linux & Unix-like Systems:** Most distributions include GCC pre-installed or available through their native package manager. If you are developing on a Unix-like platform, this guide assumes you are already comfortable navigating your terminal and build tools.
* **Windows (Standalone MinGW):** Unlike Unix-like systems, Windows does not include a C compiler by default. For a lightweight, standalone setup, this manual validates Windows source code using the [MinGW installer on SourceForge](https://sourceforge.net). You can follow this [MinGW installation video guide](https://youtu.be) for a general walkthrough on installing it and configuring your system `PATH`.
* **Windows Subsystem for Linux (WSL):** Alternatively, you can enable the [Windows Subsystem for Linux](https://microsoft.com) and install a Linux distribution from the Microsoft Store to run native Linux GCC directly on Windows.

> [!TIP]
> Keep the official [GCC Online Documentation](https://gnu.org) bookmarked as a reference for compiler flags and architecture-specific behavior.


# index
> [!NOTE]
> The index has been temporarily removed until things are more finalized in a section.  This is under heavy heavy edits.

# Pre-Basics of GCC

## Stages of the Compiler

```text
             Source File (.c)
                          │
                          ▼
              Preprocessor
                          │
                          ▼
     Generation of Assembly Code (.s)
                          │
                          ▼
      Generation of Object File (.o)
                          │
                          ▼
             Fetch Libraries
                          │
                          ▼
                 Linker
                          │
                          ▼
         Generation of Executable
```

1. **Source File (`.c`):** This is the main file that contains your C program's source code.

2. **Preprocessor:** This stage strips out comments, includes header files (`.h`), and expands macros.
   > **Flag:** Passing `-E` halts compilation after preprocessing and outputs the expanded source code.

3. **Generation of Assembly (`.s`):** This stage translates the preprocessed C code into target-specific assembly language. By default, GCC outputs assembly in **AT&T syntax** (which places the source operand before the destination), though you can pass `-masm=intel` on x86 platforms if you prefer **Intel syntax**. The GNU Assembler (`as`), which ships with the GNU Binutils toolchain alongside GCC, assembles this `.s` file directly into machine code.
   > **Flag:** Passing `-S` halts compilation after generating the assembly file.

4. **Generation of Object File (`.o`):** The assembler converts the assembly instructions into raw machine code (binary), producing an unlinked object file (`.o`). Reusable libraries and modules are often compiled into object files so they can be linked into other projects later without recompiling from scratch.
   > **Flag:** Passing `-c` halts compilation after assembling and outputs the `.o` object file. Because this file contains raw binary machine code, it is not human-readable.

5. **Fetch Libraries:** The toolchain locates external library code referenced by the functions and headers in your program. This includes the C Standard Library (such as `libc`) and any third-party libraries.

6. **Linker:** This stage combines your `.o` object files with the fetched libraries. It resolves symbol references (matching function calls to their actual definitions) and writes the final memory layout and executable headers.

7. **Generation of Executable:** Assuming no errors occurred and compilation was not halted at an earlier stage, the linker outputs a standalone executable tailored to your target platform (such as an ELF binary on Linux or a `.exe` PE binary on Windows).

> [!NOTE]
> When appropriate for examples later in the book, these stages will be explored in greater detail.

[Return to Index](#index)

# Chapter 1: A Tutorial Introduction

## Part 1: Data Types

Data types refer to specific ways that C stores data in memory. Every piece of data has a specific storage size, also known as a memory footprint, that it consumes. The data type determines how those bytes are stored and interpreted by the CPU. 

C data types are divided into four main categories. However, we will not cover **Enumerated Types** (`enum`) in this manual, except to advise that you **avoid using them** for portable code.

### Basic Types

Basic types are general arithmetic types, which are broken down into integer and floating-point formats.

#### Integer Types

| Keyword | Bit Width | Byte Width | Low Value | High Value | Literal Suffix |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `char` | 8 | 1 | Single Character | Single Character | None |
| `signed char` | 8 | 1 | -128 | 127 | None |
| `unsigned char` | 8 | 1 | 0 | 255 | None |
| `short` | 16 | 2 | -32,768 | 32,767 | None |
| `unsigned short` | 16 | 2 | 0 | 65,535 | None |
| `int` | 32 | 4 | -2,147,483,648 | 2,147,483,647 | None |
| `unsigned int` | 32 | 4 | 0 | 4,294,967,295 | `U` |
| `long long` | 64 | 8 | -9,223,372,036,854,775,808 | 9,223,372,036,854,775,807 | `LL` |
| `unsigned long long` | 64 | 8 | 0 | 18,446,744,073,709,551,615 | `ULL` |

> [!NOTE]
> **Portability Across 32-Bit and 64-Bit Systems:**
> On 64-bit Linux, GCC treats `long` as a 64-bit integer. On Windows (both 32-bit and 64-bit MinGW), `long` is always a 32-bit integer. To keep your code portable across both 32-bit and 64-bit environments, skip `long` and use `long long` whenever you need a guaranteed 64-bit integer.

#### Floating-Point Types

| Keyword | Bit Width | Byte Width | Low Range (Positive) | High Range (Positive) | Precision | Literal Suffix |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `float` | 32 | 4 | 1.2E-38 | 3.4E+38 | 6 decimal digits | `F` |
| `double` | 64 | 8 | 2.3E-308 | 1.7E+308 | 15 decimal digits | None |
| `long double` | 80 | 10 (or 16 padded) | 3.4E-4932 | 1.1E+4932 | 19 decimal digits | `L` |

> [!NOTE]
> **Using Literal Suffixes:**
> Literal suffixes tell the compiler the exact data type of a constant value when you assign it to a variable. By default, decimal numbers without a suffix are treated as `double`. Without a suffix, GCC may issue compiler warnings or truncate large numbers. You should always apply the `LL` or `ULL` suffix to 64-bit integer literals, and the `F` suffix to `float` literals. Chapter 2 will expand on literal suffixes with practical code examples.

[Return to Index](#index)

#### Enumerated Types

Enumerated types (`enum`) are an arithmetic type used to define named constants that are assigned discrete integer values. Programmers traditionally use them in place of magic numbers, which are hard-coded values with arbitrary meanings. However, the general best practice in this manual is to avoid using enumerated types.

> [!NOTE]
> **What Are Magic Numbers?**
> Magic numbers are raw, unexplained numeric values written directly into code instead of descriptive names. You should avoid using raw magic numbers as initial values, in loop termination checks (`while`, `do-while`, or `for`), inside `malloc` calls, or in expressions where they obscure the meaning of your code. Instead, use a `#define` macro or a scoped variable with a clear, descriptive name.

While enumerated types were designed to eliminate magic numbers, they introduce several portability and maintenance issues in C:

1. **Compiler-Dependent Underlying Types:** Although GCC treats enumeration constants as `int` values, the C standard leaves the exact integer storage size up to the compiler. Different compilers may choose different sizes (`char`, `short`, or `int`), which hurts cross-platform portability.
2. **Inconsistent Compiler Behavior:** Code that relies on enumerated types is not guaranteed to behave identically across different C compilers.
3. **No Type Safety:** C does not enforce strict type checking on `enum` variables. You can assign out-of-range or invalid integer values to an `enum` variable without triggering a compiler error.
4. **Global Scope Collisions:** Enumeration identifiers share the surrounding namespace (they are not scoped to the `enum` name itself), which can easily cause accidental naming collisions.
5. **No Preprocessor Substitution:** Unlike `#define` macros, enumeration constants are processed by the compiler rather than the preprocessor, meaning they cannot be used in `#if` preprocessor directives.
6. **Not Part of Original K&R C:** Enumerated types were added later in the evolution of C and were not part of the original K&R C language specification.
7. **Encourages Stateful Enumeration:** Relying on enumerated states promotes stateful enumeration and step-locked branching logic (`switch` or `if-else` chains). As outlined in Richard Fabian's [Data-Oriented Design](https://dataorienteddesign.com), grouping data by state rather than organizing homogeneous arrays hurts CPU cache efficiency and complicates maintenance.
8. **Limited to Integer Values:** Enumerations cannot represent strings, floating-point numbers, or other non-integer constants.
9. **Code Duplication:** Managing separate `enum` definitions alongside string lookup tables or branching logic often violates the **Don't Repeat Yourself (DRY)** principle.
10. **Prefer Preprocessor Macros:** In C, `#define` macros are the primary tool for metaprogramming and zero-overhead constant substitution. Using macros avoids C++-style compiler-specific sizing quirks while keeping your code purely within C idioms.

[Return to Index](#index)

### Derived Types

Derived types are built from C's basic types. These include **Arrays**, **Pointers**, **Structures**, **Unions**, **Functions**, and **Type Definitions** (`typedef`).

#### Arrays

An array is a collection created from a single data type to store multiple elements of data. Arrays are zero-indexed, which means the first element is located at index `0`. You declare an array by specifying the total number of elements needed. To access the last element in an array, use the total number of elements minus one. 

Once an array is declared, its size cannot change. Elements are accessed by unique integer indices. Unless the array stores pointers to separate memory locations, all elements inside an array are stored together in a single, contiguous block of memory. 

Most off-by-one errors in C programs happen when accessing array boundaries. When passing an array to a function as an argument, you do not need to manually take its address with `&`. In most expressions, an array automatically decays into a pointer to its first element.

#### Pointers

Pointers are widely regarded as one of the hardest concepts to learn in programming, and they are often the main reason people avoid coding in C. A pointer is a variable that stores the memory address of another variable rather than a direct value. 

You must declare pointers like any other variable, using an asterisk (`*`) to indicate a pointer type. Confusingly, C also uses the asterisk as the **dereference operator** to read or modify the value stored at the memory address the pointer holds, as well as the multiplication operator in math expressions. While pointers introduce risks such as invalid memory access, they are an essential staple of C programming. To modify a variable inside a function (simulating pass-by-reference), you must pass a pointer to that variable.

C also provides a special kind of pointer called a **Function Pointer**, which stores the memory address of a compiled function rather than data. Function pointers must match the exact return type and parameter types of the target function. They are especially useful when writing generic algorithms, such as sorting routines, where you want to pass in a custom comparison function instead of writing separate sorting functions for ascending and descending order. They are also used in graphics engines and operating systems to swap out platform-specific implementations at runtime or bridge calls into external libraries.

> [!NOTE]
> **CPU Branch Prediction and Function Pointers:**
> Function pointers should be used sparingly in performance-critical code. When you compile C code, the compiler generates **bytecode** (packed binary machine instructions), which consists of compact **opcodes** (operation codes) that instruct the CPU what to do. 
> 
> Modern CPUs execute these packed opcodes through a deep **instruction pipeline** that performs steps such as fetching, unpacking, decoding, and executing instructions in advance. Because branch prediction relies heavily on interpreting upcoming instruction patterns ahead of time, it effectively acts as a mini-decoder on the CPU. It uses dedicated hardware and a **Branch Target Buffer (BTB)** cache to predict where the code will jump next before the main pipeline finishes unpacking the stream.
> 
> Whenever an indirect jump occurs, such as calling a function through a function pointer, the CPU has a much harder time predicting the destination address compared to a direct function call or simple loop. If the CPU predicts the wrong path, it must flush the instruction pipeline and start over, causing a significant performance penalty. Keeping your control flow simple and predictable helps the hardware execute your code efficiently, which is also a strong argument for a single-entrance, single-exit coding style.

[Return to Index](#index)

#### Structures and Unions

Structures (`struct`) and unions (`union`) are user-defined record types. They allow you to group multiple variables, also called fields or members, of different data types under a single named type. Unlike C++, C does not have classes or built-in support for object-oriented programming. All members inside a `struct` or `union` are publicly accessible by default.

Defining a `struct` or `union` blueprint does not allocate any memory until you declare an actual variable of that type. Once allocated, the structure or union is stored in a single, contiguous block of memory. The primary difference between a `struct` and a `union` is how their members share that memory:

* **Structures (`struct`):** Each member is allocated its own distinct region of memory sequentially, so the total size is at least the sum of all its members.
* **Unions (`union`):** All members share the exact same starting memory address, so the total size is only as large as its single largest member. Only one member can hold a valid value at any given time.

##### Memory Layout: Alignment, Padding, and Packing

Memory alignment, padding, and packing are compiler-specific behaviors. By default, GCC automatically manages these layout rules to match the hardware requirements of your target platform. When you need to override GCC's defaults for hardware registers, network packets, or binary file formats, you can apply GCC variable and type attributes. Because Clang is designed to be compatible with GCC, these exact same attribute extensions also work natively in Clang.

* **Alignment:** Alignment instructs the compiler to place a variable or member at a memory address that is a multiple of a specific byte boundary. Alignment attributes can only increase the minimum boundary size, never decrease it. Your target platform and linker determine the maximum alignment supported. For example, specifying a 16-byte alignment on a platform or linker that only supports 8-byte alignment provides no benefit.
  ```c
  __attribute__((aligned(16))) /* Aligns to a 16-byte boundary */
  __attribute__((aligned))     /* Aligns to the largest default boundary for the target */
  ```
* **Padding:** Padding consists of unused bytes automatically inserted by the compiler between members, or at the end of a `struct`, to satisfy hardware alignment rules. The C standard forbids GCC from reordering `struct` members to save space. Because of this rule, programmers should order `struct` members from largest data type to smallest data type to minimize wasted padding bytes naturally without hurting CPU performance.

* **Packing:** Packing forces the compiler to use the minimum possible memory footprint by removing all padding bytes between members. Applying the `packed` attribute to a `struct` or `union` packs every member tightly together. While packing saves memory on constrained devices or matches exact binary protocols, it almost always reduces performance because the CPU must perform extra instructions to read unaligned memory addresses (and on some strict architectures, unaligned access can cause a hardware fault).
  ```c
  __attribute__((packed))
  ```

* **Transparent Unions:** This attribute applies only to `union` types. Because C does not support function overloading, accepting multiple distinct parameter types in a single function is normally difficult without resorting to untyped `void` pointers. Marking a union with `__transparent_union__` allows a function to accept arguments of any member type defined inside that union while preserving strict compile-time type checking. For example, POSIX networking libraries use transparent unions so socket functions can safely accept different socket address structures without requiring explicit type casts.
  ```c
  __attribute__((__transparent_union__))
  ```

[Return to Index](#index)

#### Functions

Code reuse is one of the most important concepts for programmers to master, and functions make it possible. A function is a named block of statements grouped together to perform a specific task. Learning when and how to break code into functions takes practice. 

When you declare a function, you specify its return type, its name, and the parameter types it accepts. Functions can declare their own local variables and call other functions.

```c
/* General structure: [return type] [name]([parameter list]) */
int foo(int a, float b);
```

The C Standard Library provides numerous built-in functions that you can call in your programs. Using them requires including the appropriate header file with an `#include` directive. We will examine headers, the preprocessor, and their side effects in detail in a later chapter.

##### The `main` Function

Every standalone C program must contain one special function named `main`. This function serves as the entry point where program execution begins. Your `main` function should always have a return type of `int`, and it can either take no parameters or accept two parameters (`int argc, char *argv[]`) to read command-line arguments.

The integer returned by `main` tells the operating system how the program terminated. Returning `0` signals normal, successful execution, while returning a non-zero value reports an error or abnormal exit. While modern C standards automatically return `0` if you omit the `return` statement at the end of `main`, explicitly writing `return 0;` makes your intent unmistakable across all operating systems and compilers.

Many older C tutorials declare `main` with a `void` return type. A function declared as `void` cannot return a value to the operating system when it finishes executing. Avoid `void main()` in portable C code, as it violates the C standard and is rejected or flagged by strict compilers.

##### Key Function Concepts

* **Function Overloading:** Function overloading is the ability to define multiple functions with the same name as long as their parameter lists differ. C does not support function overloading, which means every function name in the same scope must be unique. While this limitation leads some developers to switch to C++, C remains fully capable of clean, generic design. In C11 and later, the `_Generic` keyword combined with preprocessor macros allows you to emulate function overloading at compile time, which we will cover in the preprocessor chapter.

* **Parameter Lists (`()` vs. `(void)`):** Parameter lists define the inputs a function accepts, separated by commas. Although older C style guides often recommended writing `int foo(void)` for functions that take no arguments, this manual uses empty parentheses `()` instead. Visually, `()` is much easier to scan and avoids confusion with `void *` pointer parameters or complex function pointer signatures.

> [!IMPORTANT]
> **How C Standards Handle Empty Parentheses `()`:**
> * **In C23 and Later (Modern GCC Default):** Empty parentheses `()` officially declare a function that takes zero arguments. If you accidentally pass arguments to `int foo()`, the compiler will reject the code with an error. You no longer need to write `(void)` to get strict type checking.
> * **In C89 through C17 (Older Standards):** Empty parentheses `()` technically tell the compiler that the function accepts an unspecified number of arguments rather than zero arguments. If you are targeting an older standard (such as `-std=c11` or `-std=c17`), always compile with `-Wall -Wextra -Wstrict-prototypes` so GCC warns you about unprototyped functions and accidental argument mismatches.

* **Passing Arguments (By Value vs. By Reference):** C technically passes all arguments by value, meaning the function receives a local copy of the data. However, programmers organize argument passing into two practical patterns:
  1. **Pass by Value:** The function receives a copy of the argument's value. Modifying the parameter inside the function does not affect the original variable in the caller. Most basic data types are passed this way.
  2. **Simulated Pass by Reference:** To allow a function to modify the caller's original variable, you pass a pointer containing that variable's memory address. Arrays automatically decay into pointers to their first element when passed to a function. Even when a function does not need to modify data, passing large structures by pointer avoids the performance cost of copying large blocks of memory.

* **Function Prototypes and Source Ordering:** Because C compilers read source files from top to bottom in a single pass, a function must be declared before another function calls it. A **function prototype** announces a function's name, return type, and parameter types before its actual definition appears. While prototypes are mandatory when linking external libraries or header files, scattering unnecessary prototypes throughout a single source file creates visual clutter. In single-file programs, a clean practice is to define helper functions in order from lowest-level to highest-level and place `main` at the very bottom of the file so every function is already known before it is called.

* **Single-Entrance, Single-Exit Control Flow:** As noted in the section on pointers, unpredictable jumps disrupt CPU branch prediction and make code harder to analyze. To keep control flow simple and help the compiler generate clean, predictable **bytecode**, structure your functions with a single entry point and a single `return` statement at the very end. While other languages such as Go encourage multiple early returns, C compilers optimize simple, linear control flow much more reliably. Complex branching paths can defeat compiler optimization heuristics and complicate debugging. Follow the [KISS Principle](https://en.wikipedia.org/wiki/KISS_principle), and inspect your generated assembly output using [Compiler Explorer (Godbolt)](https://godbolt.org) whenever you want to verify how GCC optimizes your functions.

> [!NOTE]
> **Understanding Over Compiler Warnings:**
> No combination of style guides, language standards, or compiler flags can save you from logic mistakes in your code. C is a permissive language that trusts the programmer and will compile dangerous constructs if the syntax is valid. Building a deep mental model of what your code actually does in memory and on the CPU is far more valuable than relying on compiler warnings alone.

[Return to Index](#index)

#### Type Definitions

To create a type definition in C, you use the `typedef` keyword. A type definition creates an alias for an existing data type, allowing you to assign clearer, shorter names to complex syntax and perform clean forward declarations. Many libraries use custom type definitions to organize their APIs and keep types consistent across platforms, such as OpenGL (`GLuint`) or systems code that shortens `unsigned long long` to `u64`. When used intentionally, `typedef` keeps your code clean, readable, and easier to maintain.

Some C purists discourage using `typedef`, arguing that it can hide underlying implementation details. For example, Linus Torvalds has written extensively about [his views on `typedef` usage](https://yarchive.net/comp/linux/typedefs.html) in the Linux kernel, noting that hiding whether a variable is a large `struct` or a pointer can lead to careless stack allocation or confusion. Like the `goto` keyword, `typedef` can be abused if applied blindly. However, avoiding a useful language feature entirely prevents developers from learning how to apply it in the right context.

Most engineering teams and organizations enforce formal style guides that specify when and how `typedef` should be used. As a general rule, if a type definition makes your code self-documenting, easier to read, and simpler to maintain, you should use it. If you are contributing to an established codebase with a strict style guide, always follow that project's conventions over your personal preferences.

> [!NOTE]
> **Type Naming Conventions Used in This Manual:**
> You will see `typedef` aliases used in almost every code example throughout this manual. Rather than relying on the verbose `<stdint.h>` names (such as `uint32_t` or `int64_t`), this book defines compact, explicit fixed-width type aliases:
>
> * **Unsigned Integers (`u` prefix):** Prefixed with `u` followed by the bit width, such as `u8` (`unsigned char`), `u16`, `u32` (`unsigned int`), and `u64` (`unsigned long long`).
> * **Signed Integers (`s` prefix):** Prefixed with `s` followed by the bit width, such as `s8` (`signed char`), `s16`, `s32` (`int`), and `s64` (`long long`).
> * **Floating-Point Types (`f` prefix):** Prefixed with `f` followed by the bit width, such as `f32` (`float`) and `f64` (`double`).
> * **Plain Characters (`char`):** Left unmodified without a `typedef`. Remember that `char` is unique in C because the standard treats plain `char`, `signed char`, and `unsigned char` as three distinct types, where plain `char` is reserved specifically for character data.
> * **User-Defined Types (`T_` prefix):** Custom structures, unions, and composite types are prefixed with `T_` followed by a capitalized name (for example, `T_Player` or `T_Vector3`). The POSIX standard reserves the `_t` suffix (such as `size_t` or `time_t`) for standard library and operating system types. Using the `T_` prefix keeps your own types visually distinct from system library types while preventing double-letter crowding when scanning code.

[Return to Index](#index)

#### Void

Although `void` is classified as a data type in C, it behaves differently from standard arithmetic or derived types and carries strict rules. Depending on where it appears in your code, `void` serves very different purposes. Because `void` removes type information, careless pointer conversions can easily lead to data loss, alignment errors, and **Undefined Behavior**.

Unlike standard types, you cannot declare a plain variable of type `void` because it represents the absence of a value and has no defined storage size. Instead, `void` is used in three primary ways:

* **Function Return Types:** Using `void` as a function's return type (for example, `void print_banner()`) declares that the function does not return any value to its caller.
* **Generic Pointers (`void *`):** A pointer declared as `void *` is an untyped memory address. Because a `void *` holds no type information, it can point to any data object, raw memory buffer, custom structure, or dynamically loaded function symbol in memory. Many C Standard Library functions use `void *` to handle generic memory blocks. For example, `malloc` returns a `void *` to newly allocated memory, and `free` accepts a `void *` to release that memory:
  ```c
  void *malloc(size_t size);
  void free(void *ptr);
  ```
* **Empty Parameter Lists (`(void)` vs. `()`):** In older C standards (C89 through C17), writing `(void)` inside a function's parameter list explicitly declared that the function accepted zero arguments, whereas empty parentheses `()` meant an unspecified number of arguments. As established in the **Functions** section, this manual uses empty parentheses `()` for better visual clarity, which is now officially standardized as zero arguments in C23 and modern GCC.

> [!WARNING]
> **Restrictions on `void *` Pointers:**
> * **Dereferencing and Pointer Arithmetic:** Because a `void *` does not know the byte size of the data it points to, you cannot directly dereference it (`*ptr`) or perform standard pointer arithmetic (`ptr++`) on it without first casting it to a concrete data pointer type. (Note that GCC allows `void *` arithmetic as a non-standard compiler extension by treating `void` as 1 byte wide, which breaks strict portability.)
> * **Dynamic Loading and Function Addresses:** Storing a function's memory address inside a `void *` is essential for runtime metaprogramming and hot-reloading shared libraries (such as `.dll` files on Windows or `.so` files on Linux) when the exact function signature is resolved dynamically. While older ISO C standards technically separate data pointers from function pointers on obscure segmented architectures, flat-memory platforms (including x86, x64, and ARM under GCC and MinGW) handle `void *` function symbols reliably. You must always cast the `void *` back to a properly typed function pointer before invoking it, and ensure the signature matches the target function to avoid stack corruption.

[Return to Index](#index)

### Basic Code Examples

#### Example 1: Variable Declarations

This basic program demonstrates how to set up the program entry point and declare variables with initial values, without producing any console output.

1. Set up the `main` function as the entry point of the program.
2. Declare basic integer variables and assign initial values to them.

```c
int main() {                                   // Define the main program entry point.
  unsigned char foo = 1;                       // Declare an unsigned 8-bit variable named foo and initialize it to 1.
  signed   char bar = -10;                     // Declare a signed 8-bit variable named bar and initialize it to -10.
  return 0;                                    // Return 0 to signal successful program termination.
}
```

[Return to Index](#index)

#### Example 2: Type Definitions

This basic program demonstrates how to create custom type aliases using `typedef` and apply them to `main` and local variables, without producing any console output.

1. Use `typedef` to define custom fixed-width type names (`u8` and `s32`).
2. Set up the `main` function using the custom `s32` return type.
3. Declare variables using the custom `u8` type and assign initial values to them.

```c
typedef unsigned char u8;                      // Create an alias named u8 for unsigned char (8-bit unsigned integer).
typedef int           s32;                     // Create an alias named s32 for signed int (32-bit signed integer).

s32 main() {                                   // Define the main program entry point returning a 32-bit signed integer.
  u8 foo = 0;                                  // Declare an unsigned 8-bit variable named foo and initialize it to 0.
  u8 bar = 212;                                // Declare an unsigned 8-bit variable named bar and initialize it to 212.
  return 0;                                    // Return 0 to signal successful program termination.
}
```

[Return to Index](#index)

#### Example 3: Structures

This basic program demonstrates how to define a custom `struct` type with `typedef` and initialize its members using designated initializers, without producing any console output.

1. Use `typedef` to define custom fixed-width type names (`u8` and `s32`).
2. Define a `struct` with two `u8` members and assign it the user-defined type name `T_Foobar`.
3. Set up the `main` function using the `s32` return type.
4. Declare a `T_Foobar` structure variable named `record` and assign initial values to its members.

```c
typedef unsigned char u8;                      // Create an alias named u8 for unsigned char (8-bit unsigned integer).
typedef int           s32;                     // Create an alias named s32 for signed int (32-bit signed integer).

typedef struct {                               // Begin defining a custom structure type.
  u8 foo;                                      // Declare an unsigned 8-bit member named foo.
  u8 bar;                                      // Declare an unsigned 8-bit member named bar.
} T_Foobar;                                    // Assign the user-defined type name T_Foobar to the structure.

s32 main() {                                   // Define the main program entry point returning a 32-bit signed integer.
  T_Foobar record = {                          // Declare a T_Foobar variable named record and initialize its members.
    .foo = 16,                                 // Initialize the foo member to 16.
    .bar = 255                                 // Initialize the bar member to 255.
  };

  return 0;                                    // Return 0 to signal successful program termination.
}
```

[Return to Index](#index)

#### Example 4: Structures (Bad Form)

This alternate program demonstrates positional structure initialization, which is discouraged because it relies on member order rather than explicit field names and produces no console output.

1. Use `typedef` to define custom fixed-width type names (`u8` and `s32`).
2. Define a `struct` with two `u8` members and assign it the user-defined type name `T_Foobar`.
3. Set up the `main` function using the `s32` return type.
4. Declare a `T_Foobar` variable named `record` and assign initial values by position rather than by member name.

```c
typedef unsigned char u8;                      // Create an alias named u8 for unsigned char (8-bit unsigned integer).
typedef int           s32;                     // Create an alias named s32 for signed int (32-bit signed integer).

typedef struct {                               // Begin defining a custom structure type.
  u8 foo;                                      // Declare an unsigned 8-bit member named foo.
  u8 bar;                                      // Declare an unsigned 8-bit member named bar.
} T_Foobar;                                    // Assign the user-defined type name T_Foobar to the structure.

s32 main() {                                   // Define the main program entry point returning a 32-bit signed integer.
  T_Foobar record = {2, 1};                    // Declare record and assign values strictly by member layout order.
                                               // This assigns 2 to foo and 1 to bar without naming the fields.
                                               // Although this syntax is shorter, it is not self-documenting.
                                               // Reordering struct members later will silently corrupt these values.

  return 0;                                    // Return 0 to signal successful program termination.
}
```

[Return to Index](#index)

#### Example 5: Structures (Zero-Initialization)

This alternate program demonstrates how to zero-initialize all members of a `struct` at once upon declaration, without producing any console output.

1. Use `typedef` to define custom fixed-width type names (`u8` and `s32`).
2. Define a `struct` with two `u8` members and assign it the user-defined type name `T_Foobar`.
3. Set up the `main` function using the `s32` return type.
4. Declare a `T_Foobar` variable named `record` and initialize all of its members to `0`.

```c
typedef unsigned char u8;                      // Create an alias named u8 for unsigned char (8-bit unsigned integer).
typedef int           s32;                     // Create an alias named s32 for signed int (32-bit signed integer).

typedef struct {                               // Begin defining a custom structure type.
  u8 foo;                                      // Declare an unsigned 8-bit member named foo.
  u8 bar;                                      // Declare an unsigned 8-bit member named bar.
} T_Foobar;                                    // Assign the user-defined type name T_Foobar to the structure.

s32 main() {                                   // Define the main program entry point returning a 32-bit signed integer.
  T_Foobar record = {};                        // Declare record and zero-initialize all members (foo = 0, bar = 0).

  return 0;                                    // Return 0 to signal successful program termination.
}
```

> [!NOTE]
> **Why Explicit `{}` Initializers Matter for Scanning, Auditing, and Portability:**
> * **Unambiguous Visual Demarcation:** Always writing `= {}` (even when you want default zero values) creates a standard visual marker for both human readers and AI code auditors. Eliminating ambiguity is essential for developers with learning disabilities and builds safer coding habits overall. An explicit brace initializer confirms that you intentionally zeroed the variable rather than leaving random stack memory behind, while immediately distinguishing an aggregate type (such as a `struct` or array) from a plain scalar variable.
> * **Standard Compatibility (`{}` vs. `{0}`):** Empty braces `{}` for zero-initialization were originally a GCC compiler extension before being officially standardized in **C23**. If you are compiling under an older standard (such as `-std=c11` or `-std=c17`) with `-Wpedantic` enabled, GCC will issue a warning on `{}`. Writing `{0}` instead achieves the exact same zero-initialization across all C standards from C89 through C23.

[Return to Index](#index)

#### Example 6: Structures (Bad Form)

This alternate program demonstrates partial positional structure initialization, which is discouraged because it relies on implicit zero-filling for omitted members and produces no console output.

1. Use `typedef` to define custom fixed-width type names (`u8` and `s32`).
2. Define a `struct` with two `u8` members and assign it the user-defined type name `T_Foobar`.
3. Set up the `main` function using the `s32` return type.
4. Declare a `T_Foobar` variable named `record` and supply only a single positional value, leaving the remaining member to be implicitly zero-filled.

```c
typedef unsigned char u8;                      // Create an alias named u8 for unsigned char (8-bit unsigned integer).
typedef int           s32;                     // Create an alias named s32 for signed int (32-bit signed integer).

typedef struct {                               // Begin defining a custom structure type.
  u8 foo;                                      // Declare an unsigned 8-bit member named foo.
  u8 bar;                                      // Declare an unsigned 8-bit member named bar.
} T_Foobar;                                    // Assign the user-defined type name T_Foobar to the structure.

s32 main() {                                   // Define the main program entry point returning a 32-bit signed integer.
  T_Foobar record = {4};                       // Declare record and assign 4 to foo while implicitly zeroing bar.
                                               // C automatically sets any omitted trailing members to 0.
                                               // However, this syntax obscures which fields were intentionally set.
                                               // Always use explicit designated initializers or empty braces instead.

  return 0;                                    // Return 0 to signal successful program termination.
}
```

[Return to Index](#index)

#### Example 7: Structures (Partial Designated Initialization)

This alternate program demonstrates how to initialize only specific structure members by name while safely letting C zero-initialize all remaining members, without producing any console output.

1. Use `typedef` to define custom fixed-width type names (`u8` and `s32`).
2. Define a `struct` with two `u8` members and assign it the user-defined type name `T_Foobar`.
3. Set up the `main` function using the `s32` return type.
4. Declare a `T_Foobar` variable named `record`, explicitly initialize `.foo` to `12`, and let C automatically zero-initialize `.bar`.

```c
typedef unsigned char u8;                      // Create an alias named u8 for unsigned char (8-bit unsigned integer).
typedef int           s32;                     // Create an alias named s32 for signed int (32-bit signed integer).

typedef struct {                               // Begin defining a custom structure type.
  u8 foo;                                      // Declare an unsigned 8-bit member named foo.
  u8 bar;                                      // Declare an unsigned 8-bit member named bar.
} T_Foobar;                                    // Assign the user-defined type name T_Foobar to the structure.

s32 main() {                                   // Define the main program entry point returning a 32-bit signed integer.
  T_Foobar record = {                          // Declare record and initialize only the named members.
    .foo = 12                                  // Explicitly set foo to 12 while C automatically sets bar to 0.
  };                                           // Any omitted members in a designated initializer are guaranteed to be zeroed.

  return 0;                                    // Return 0 to signal successful program termination.
}
```

[Return to Index](#index)

#### Example 8: Structures (Out-of-Order Designated Initialization)

This alternate program demonstrates that designated initializers can target any structure member regardless of its declaration order while safely zero-initializing earlier omitted members, without producing any console output.

1. Use `typedef` to define custom fixed-width type names (`u8` and `s32`).
2. Define a `struct` with two `u8` members and assign it the user-defined type name `T_Foobar`.
3. Set up the `main` function using the `s32` return type.
4. Declare a `T_Foobar` variable named `record`, explicitly initialize `.bar` to `34`, and let C automatically zero-initialize `.foo`.

```c
typedef unsigned char u8;                      // Create an alias named u8 for unsigned char (8-bit unsigned integer).
typedef int           s32;                     // Create an alias named s32 for signed int (32-bit signed integer).

typedef struct {                               // Begin defining a custom structure type.
  u8 foo;                                      // Declare an unsigned 8-bit member named foo.
  u8 bar;                                      // Declare an unsigned 8-bit member named bar.
} T_Foobar;                                    // Assign the user-defined type name T_Foobar to the structure.

s32 main() {                                   // Define the main program entry point returning a 32-bit signed integer.
  T_Foobar record = {                          // Declare record and initialize only the bar member by name.
    .bar = 34                                  // Explicitly set bar to 34 while C automatically sets foo to 0.
  };                                           // Designated initializers work in any order and zero all omitted fields.

  return 0;                                    // Return 0 to signal successful program termination.
}
```

[Return to Index](#index)

#### Example 9: Arrays

This basic program demonstrates how to declare an array and let the compiler automatically calculate its element count from an initializer list, without producing any console output.

1. Use `typedef` to define custom fixed-width type names (`s32` and `u32`).
2. Set up the `main` function using the `s32` return type.
3. Declare an array named `foo` of type `u32` and assign initial values to its elements.

```c
typedef int          s32;                      // Create an alias named s32 for signed int (32-bit signed integer).
typedef unsigned int u32;                      // Create an alias named u32 for unsigned int (32-bit unsigned integer).

s32 main() {                                   // Define the main program entry point returning a 32-bit signed integer.
  u32 foo[] = {0, 1, 2, 3, 4, 5, 6};           // Declare an array named foo of type u32 with 7 initial values.
                                               // The square brackets [] denote an array in C.
                                               // Leaving the brackets empty tells the compiler to count the elements
                                               // in the initializer list and allocate the exact size automatically.
                                               // This automatic sizing is part of the ISO C standard across all compilers.

  return 0;                                    // Return 0 to signal successful program termination.
}
```

[Return to Index](#index)

#### Example 10: Arrays (Explicit Size and Zero-Initialization)

This alternate program demonstrates how to declare a fixed-size array of seven elements and zero-initialize all of its elements at once, without producing any console output.

1. Use `typedef` to define custom fixed-width type names (`s32` and `u32`).
2. Set up the `main` function using the `s32` return type.
3. Declare a seven-element array named `foo` of type `u32` and initialize every element to `0`.

```c
typedef int          s32;                      // Create an alias named s32 for signed int (32-bit signed integer).
typedef unsigned int u32;                      // Create an alias named u32 for unsigned int (32-bit unsigned integer).

s32 main() {                                   // Define the main program entry point returning a 32-bit signed integer.
  u32 foo[7] = {};                             // Declare an array named foo of type u32 with 7 elements.
                                               // Because C uses zero-based indexing, valid indices range from 0 to 6.
                                               // Assigning empty braces {} initializes all 7 elements to 0.
                                               // Remember that {} became standard in C23, while {0} works in older standards.

  return 0;                                    // Return 0 to signal successful program termination.
}
```

[Return to Index](#index)

#### Example 11: Arrays (Arrays of Self-Referential Structures)

This basic program demonstrates how to forward-declare a self-referential `struct` and declare a zero-initialized array of those structures, without producing any console output.

1. Use `typedef` to define custom fixed-width type names (`s32` and `u32`).
2. Create a forward `typedef` declaration so the `struct` can reference a pointer to its own type inside its body.
3. Define `struct T_Foobar` with two `u32` members and one self-referential `T_Foobar *` pointer member.
4. Set up the `main` function using the `s32` return type.
5. Declare a fifteen-element array of `T_Foobar` structures named `data` and zero-initialize all elements and fields.

```c
typedef int          s32;                      // Create an alias named s32 for signed int (32-bit signed integer).
typedef unsigned int u32;                      // Create an alias named u32 for unsigned int (32-bit unsigned integer).

typedef struct T_Foobar T_Foobar;              // Forward-declare struct T_Foobar as the type alias T_Foobar.
                                               // This forward declaration is required because the struct
                                               // contains a pointer member that references its own type.

struct T_Foobar {                              // Define the structure body using the forward-declared tag.
  u32 foo;                                     // Declare an unsigned 32-bit member named foo.
  u32 bar;                                     // Declare an unsigned 32-bit member named bar.
  T_Foobar *foobar;                            // Self-referential members must be pointers, not direct values,
};                                             // because a struct cannot contain a full copy of itself.

s32 main() {                                   // Define the main program entry point returning a 32-bit signed integer.
  T_Foobar data[15] = {};                      // Declare an array of 15 T_Foobar structures named data.
                                               // Valid array indices range from 0 to 14.
                                               // Empty braces {} initialize all numeric fields to 0 and pointers to NULL.

  return 0;                                    // Return 0 to signal successful program termination.
}
```

[Return to Index](#index)

#### Example 12: Arrays (Element Initialization and Compound Literals)

This program demonstrates how to initialize specific elements inside an array of structures upon declaration and how to assign a full structure value to an existing array element later using a compound literal, without producing any console output.

1. Use `typedef` to define custom fixed-width type names (`s32` and `u32`).
2. Create a forward `typedef` declaration so the `struct` can reference a pointer to its own type inside its body.
3. Define `struct T_Foobar` with two `u32` members and one self-referential `T_Foobar *` pointer member.
4. Set up the `main` function using the `s32` return type.
5. Declare a fifteen-element array of `T_Foobar` structures, initialize the first three elements explicitly, and assign a new value to element index `12` using a compound literal.

```c
typedef int          s32;                      // Create an alias named s32 for signed int (32-bit signed integer).
typedef unsigned int u32;                      // Create an alias named u32 for unsigned int (32-bit unsigned integer).

typedef struct T_Foobar T_Foobar;              // Forward-declare struct T_Foobar as the type alias T_Foobar.
                                               // This forward declaration is required because the struct
                                               // contains a pointer member that references its own type.

struct T_Foobar {                              // Define the structure body using the forward-declared tag.
  u32 foo;                                     // Declare an unsigned 32-bit member named foo.
  u32 bar;                                     // Declare an unsigned 32-bit member named bar.
  T_Foobar *foobar;                            // Self-referential members must be pointers, not direct values,
};                                             // because a struct cannot contain a full copy of itself.

s32 main() {                                   // Define the main program entry point returning a 32-bit signed integer.
  T_Foobar data = {                            // Declare an array of 15 T_Foobar structures and initialize early elements.
    { .foo = 12, .bar = 8 },                   // Initialize index 0 with foo = 12 and bar = 8 (foobar defaults to NULL).
    {},                                        // Zero-initialize all fields of index 1 explicitly using empty braces.
    { .foo = 1 }                               // Initialize index 2 with foo = 1 (bar defaults to 0, foobar to NULL).
  };                                           // Separate consecutive element initializers with commas.
                                               // All remaining elements (indices 3 through 14) are automatically zeroed.

  data = (T_Foobar){                           // Access index 12 (the 13th element) and assign a compound literal.
    .foo = 5, .bar = 6                         // Prefixing { ... } with (T_Foobar) constructs an inline temporary struct,
  };                                           // allowing full struct assignment after declaration (foobar defaults to NULL).

  return 0;                                    // Return 0 to signal successful program termination.
}
```

[Return to Index](#index)

#### Example 13: Arrays (Designated Array Index and Member Initialization)

This alternate program demonstrates how to combine array index designators (`[index]`) with member designators (`.member`) to initialize specific, non-consecutive elements in a single declaration block, without producing any console output.

1. Use `typedef` to define custom fixed-width type names (`s32` and `u32`).
2. Create a forward `typedef` declaration so the `struct` can reference a pointer to its own type inside its body.
3. Define `struct T_Foobar` with two `u32` members and one self-referential `T_Foobar *` pointer member.
4. Set up the `main` function using the `s32` return type.
5. Declare a fifteen-element array of `T_Foobar` structures and initialize specific fields at indices `0`, `2`, and `12` directly inside the initializer list.

```c
typedef int          s32;                      // Create an alias named s32 for signed int (32-bit signed integer).
typedef unsigned int u32;                      // Create an alias named u32 for unsigned int (32-bit unsigned integer).

typedef struct T_Foobar T_Foobar;              // Forward-declare struct T_Foobar as the type alias T_Foobar.
                                               // This forward declaration is required because the struct
                                               // contains a pointer member that references its own type.

struct T_Foobar {                              // Define the structure body using the forward-declared tag.
  u32 foo;                                     // Declare an unsigned 32-bit member named foo.
  u32 bar;                                     // Declare an unsigned 32-bit member named bar.
  T_Foobar *foobar;                            // Self-referential members must be pointers, not direct values,
};                                             // because a struct cannot contain a full copy of itself.

s32 main() {                                   // Define the main program entry point returning a 32-bit signed integer.
  T_Foobar data[15] = {                        // Declare an array of 15 T_Foobar structures using index designators.
    [ 0].foo = 12, [ 0].bar = 8,               // Target index 0 directly and initialize both foo and bar.
                   [ 2].bar = 3,               // Skip index 1, target index 2, and initialize only bar (foo is 0).
    [12].foo = 5,  [12].bar = 5                // Jump directly to index 12 and initialize both foo and bar.
  };                                           // Separate consecutive designated entries with commas.
                                               // All unmentioned elements and fields are automatically zeroed.
                                               // This syntax is ideal for building sparse lookup tables cleanly.

  return 0;                                    // Return 0 to signal successful program termination.
}
```

[Return to Index](#index)

#### Example 14: Arrays (GCC Designated Initializer Ranges)

This program demonstrates a powerful GCC extension (also supported by Clang) that lets you initialize contiguous ranges of array elements at once using the `[start ... end]` range syntax, without producing any console output.

1. Use `typedef` to define custom fixed-width type names (`s32` and `u32`).
2. Set up the `main` function using the `s32` return type.
3. Declare an array named `data` of type `u32` and initialize ranges of elements from index `0` through `100`.

```c
typedef int          s32;                      // Create an alias named s32 for signed int (32-bit signed integer).
typedef unsigned int u32;                      // Create an alias named u32 for unsigned int (32-bit unsigned integer).

s32 main() {                                   // Define the main program entry point returning a 32-bit signed integer.
  u32 data[] = {                               // Declare an array named data using GCC range initializers.
    [  0 ... 10] = 1,                          // Initialize indices 0 through 10 (11 elements) to the value 1.
    [ 11 ... 20] = 3,                          // Initialize indices 11 through 20 (10 elements) to the value 3.
    [ 21 ... 99] = 5,                          // Initialize indices 21 through 99 (79 elements) to the value 5.
    [100       ] = 0                           // Initialize index 100 to 0, setting total array size to 101 elements.
  };                                           // Range initializers also work on fixed-size arrays within bounds.

  return 0;                                    // Return 0 to signal successful program termination.
}
```

> [!IMPORTANT]
> **Mandatory Spaces Around the `...` Ellipsis:**
> Always put spaces on both sides of the `...` operator when writing range initializers (for example, `[0 ... 10]`). If you omit the spaces and write `[0...10]`, GCC's lexer will treat the dots as decimal points attached to the numbers (`0.` and `.10`), causing a syntax error.

[Return to Index](#index)

#### Example 15: Alternate Way to Typedef Structs

This program demonstrates an inline syntax for defining a self-referential `struct` and linking two instances together using the address-of operator (`&`), without producing any console output.

1. Use `typedef` to define a custom fixed-width type name (`s32`).
2. Define a self-referential `struct` by naming the structure tag inline (`struct T_Foo`) and assigning the `T_Foo` alias at the closing brace.
3. Set up the `main` function using the `s32` return type.
4. Declare two `T_Foo` variables (`foo` and `bar`) and link `foo.next` to the memory address of `bar` using `&`.

```c
typedef int s32;                               // Create an alias named s32 for signed int (32-bit signed integer).

typedef struct T_Foo {                         // Name the struct tag inline as T_Foo so it can self-reference.
  struct T_Foo *next;                          // Inside the body, you must include the struct keyword before T_Foo.
  s32           data;                          // Declare a signed 32-bit integer member named data.
} T_Foo;                                       // Assign the final typedef alias T_Foo at the closing brace.
                                               // Regardless of which typedef style you choose, stay consistent.

s32 main() {                                   // Define the main program entry point returning a 32-bit signed integer.
  T_Foo foo = {};                              // Declare a local T_Foo variable named foo and zero-initialize it.
  T_Foo bar = {};                              // Declare a second local T_Foo variable named bar and zero-initialize it.
  foo.next = &bar;                             // Store the memory address of bar inside foo's next pointer.

  return 0;                                    // Return 0 to signal successful program termination.
}
```

> [!WARNING]
> **Avoid Individually Heap-Allocated Linked Lists:**
> Although `T_Foo` demonstrates how to build a basic linked list node, you should avoid allocating individual linked-list nodes one by one on the heap (such as calling `malloc` separately for every new node). Scattering small allocations across memory causes **heap fragmentation**, destroys CPU cache locality, and creates severe performance bottlenecks.
>
> Instead, store your structures inside a contiguous array, or allocate a single large block of memory upfront and treat that contiguous block as an array of structures. Remember that any pointer referencing a contiguous block of memory can be indexed and traversed like an array, and raw `void *` memory buffers can be cast to traverse regions of memory under different data types.

#### Example 16: Unions (Shared Memory Overlays)

This basic program demonstrates how to define a `union` where multiple fixed-width types overlay the exact same 8-byte memory footprint, without producing any console output.

1. Use `typedef` to define custom fixed-width type names (`u8`, `u16`, `s32`, `u32`, and `u64`).
2. Define a `union` named `T_MagiCaster` whose members (`chars`, `shorts`, `ints`, and `base`) all occupy the same 8 bytes of memory.
3. Set up the `main` function using the `s32` return type.
4. Declare a `T_MagiCaster` variable named `foo` and zero-initialize its shared memory.

```c
typedef unsigned char      u8;                 // Create an alias named u8 for unsigned char (8-bit unsigned integer).
typedef unsigned short     u16;                // Create an alias named u16 for unsigned short (16-bit unsigned integer).
typedef int                s32;                // Create an alias named s32 for signed int (32-bit signed integer).
typedef unsigned int       u32;                // Create an alias named u32 for unsigned int (32-bit unsigned integer).
typedef unsigned long long u64;                // Create an alias named u64 for unsigned long long (64-bit unsigned integer).

typedef union {                                // Begin defining a custom union type.
  u8  chars;                               // Overlays eight 1-byte unsigned integers across the 8-byte block.
  u16 shorts[4];                               // Overlays four 2-byte unsigned integers across the 8-byte block.
  u32 ints;                               // Overlays two 4-byte unsigned integers across the 8-byte block.
  u64 base;                                    // Occupies the full 8-byte block as a single 64-bit integer.
} T_MagiCaster;                                // Assign the user-defined type name T_MagiCaster to the union.

s32 main() {                                   // Define the main program entry point returning a 32-bit signed integer.
  T_MagiCaster foo = {};                       // Declare foo and zero-initialize all 8 bytes of shared memory.
                                               // Every member inside a union starts at the exact same memory address.
                                               // Writing to one member immediately updates the underlying bytes
                                               // seen by all other members, letting you inspect or slice raw bytes
                                               // without manual bit-shifting or pointer casts.

  return 0;                                    // Return 0 to signal successful program termination.
}
```

> [!NOTE]
> **Portability Note on Union Type Punning and Endianness:**
> * **Compiler Support:** Writing to one union member (such as `foo.base`) and reading from another (such as `foo.chars`) is called **type punning**. Both the ISO C99/C11/C23 standards and GCC explicitly permit union type punning, making it much safer than casting incompatible pointers (which violates strict aliasing rules).
> * **CPU Byte Order (Endianness):** While the size of `T_MagiCaster` is always 8 bytes, the order of individual bytes inside `chars` depends on your CPU architecture. On **little-endian** systems (such as x86, x64, and standard ARM), `chars` holds the least significant byte of `base`. On **big-endian** systems, `chars` holds the most significant byte.

[Return to Index](#index)

#### Example 17: Problems with Unions (Incompatible Memory Representations)

This program demonstrates the hazards of mixing fundamentally incompatible types, such as pointers, integers, and floating-point numbers, inside a single `union`, without producing any console output.

1. Use `typedef` to define custom fixed-width integer and floating-point type names (`u8`, `u16`, `s32`, `u32`, `u64`, `f32`, `f64`, and `f80`).
2. Define a `union` named `T_MagiCaster` that mixes pointers, integers, and floating-point arrays of mismatched sizes.
3. Set up the `main` function using the `s32` return type.

```c
typedef unsigned char      u8;                 // Create an alias named u8 for unsigned char (8-bit unsigned integer).
typedef unsigned short     u16;                // Create an alias named u16 for unsigned short (16-bit unsigned integer).
typedef int                s32;                // Create an alias named s32 for signed int (32-bit signed integer).
typedef unsigned int       u32;                // Create an alias named u32 for unsigned int (32-bit unsigned integer).
typedef unsigned long long u64;                // Create an alias named u64 for unsigned long long (64-bit unsigned integer).
typedef float              f32;                // Create an alias named f32 for float (32-bit floating-point).
typedef double             f64;                // Create an alias named f64 for double (64-bit floating-point).
typedef long double        f80;                // Create an alias named f80 for long double (80-bit extended precision).

typedef union {                                // Begin defining a custom union with mismatched member layouts.
  char *pchars;                                // Stores a raw memory address (4 bytes on 32-bit, 8 bytes on 64-bit).
  u8    chars;                                 // Overlays 8 bytes as eight 1-byte unsigned integers.
  u16   shorts;                                // Overlays 8 bytes as four 2-byte unsigned integers.
  u32   ints;                                  // Overlays 8 bytes as two 4-byte unsigned integers.
  u64   intBase;                               // Overlays 8 bytes as a single 64-bit unsigned integer.
  f32   floats;                                // Overlays 8 bytes as two 32-bit IEEE 754 floating-point values.
  f64   doubles;                               // Requires 16 bytes (two 8-byte doubles), expanding the union size.
  f80   floatBase;                             // Requires 10 bytes of precision (padded to 12 or 16 bytes by GCC).
} T_MagiCaster;                                // Assign the user-defined type name T_MagiCaster to the union.

s32 main() {                                   // Define the main program entry point returning a 32-bit signed integer.
  return 0;                                    // Return 0 to signal successful program termination.
}
```

> [!WARNING]
> **Why Mixing Pointers, Integers, and Floats in a Union Causes Bugs:**
> * **Mismatched Bit Formats:** Integers store raw binary place values, whereas floating-point types (`f32`, `f64`, `f80`) divide their bits into separate **sign**, **exponent**, and **mantissa** fields (IEEE 754 format). Reading a floating-point number as an integer, or vice versa, does not convert the numeric value. Instead, it reinterprets raw exponent and mantissa bits as garbage integers.
> * **Pointers Store Addresses, Not Values:** Placing a pointer (`char *pchars`) inside a data union overlays a memory address onto your numeric bytes. Furthermore, a pointer is 4 bytes wide on 32-bit platforms and 8 bytes wide on 64-bit platforms, breaking 32-bit and 64-bit portability if you assume a fixed byte layout.
> * **Silent Size Expansion:** Because `f64 doubles[2]` is 16 bytes wide (and `f80` pads up to 12 or 16 bytes depending on architecture), the union grows larger than the 8-byte `u64` and `chars[8]` members, leaving trailing bytes uninspected by the smaller arrays.

[Return to Index](#index)

#### Example 18: Solving Union Troubles with Anonymous Unions

This program demonstrates how to safely separate incompatible types by embedding an anonymous `union` (standardized in C11) inside a parent `struct`, without producing any console output.

1. Use `typedef` to define custom fixed-width integer and floating-point type names (`u8`, `u16`, `s32`, `u32`, `u64`, `f32`, `f64`, and `f80`).
2. Define a `struct` named `T_MagiCaster` that isolates compatible integer overlays inside an anonymous `union` while keeping pointers and floating-point fields in separate memory regions.
3. Set up the `main` function using the `s32` return type.
4. Declare a `T_MagiCaster` variable named `foo` and zero-initialize all of its members.

```c
typedef unsigned char      u8;                 // Create an alias named u8 for unsigned char (8-bit unsigned integer).
typedef unsigned short     u16;                // Create an alias named u16 for unsigned short (16-bit unsigned integer).
typedef int                s32;                // Create an alias named s32 for signed int (32-bit signed integer).
typedef unsigned int       u32;                // Create an alias named u32 for unsigned int (32-bit unsigned integer).
typedef unsigned long long u64;                // Create an alias named u64 for unsigned long long (64-bit unsigned integer).
typedef float              f32;                // Create an alias named f32 for float (32-bit floating-point).
typedef double             f64;                // Create an alias named f64 for double (64-bit floating-point).
typedef long double        f80;                // Create an alias named f80 for long double (80-bit extended precision).

typedef struct {                               // Begin defining a custom structure to isolate incompatible types.
  union {                                      // Embed an anonymous union (no tag or member name) for integer overlays.
    u8  chars;                                 // Overlays 8 bytes as eight 1-byte unsigned integers.
    u16 shorts;                                // Overlays 8 bytes as four 2-byte unsigned integers.
    u32 ints;                                  // Overlays 8 bytes as two 4-byte unsigned integers.
    u64 intBase;                               // Overlays 8 bytes as a single 64-bit unsigned integer.
  };                                           // All members inside this anonymous union share the first 8 bytes.
  char *pchars;                                // Stored in its own separate memory region after the union.
  f32   floats;                                // Stored in its own separate memory region (8 bytes).
  f64   doubles;                               // Stored in its own separate memory region (16 bytes).
  f80   longFloat;                             // Stored in its own separate memory region (10 bytes, padded).
} T_MagiCaster;                                // Assign the user-defined type name T_MagiCaster to the structure.

s32 main() {                                   // Define the main program entry point returning a 32-bit signed integer.
  T_MagiCaster foo = {};                       // Declare foo and zero-initialize both the anonymous union and all struct fields.

  // Because the union is anonymous, you can access its members directly from foo:
  // foo.chars[0] accesses the first byte inside the anonymous union.
  // foo.shorts[0] accesses the first 16-bit integer inside the anonymous union.
  // foo.longFloat accesses the separate long double member of the outer struct.

  return 0;                                    // Return 0 to signal successful program termination.
}
```

> [!NOTE]
> **Why Anonymous Unions Improve Readability and Layout:**
> When you embed a named union inside a `struct`, you must type an extra layer of dot notation every time you access a field (such as `foo.bytes.chars[0]`). By omitting the union's name, C11 promotes the union's members directly into the outer structure's namespace (`foo.chars[0]`). This keeps your access syntax clean while ensuring that pointers and floating-point fields never corrupt your integer overlay bytes.

[Return to Index](#index)

#### Example 19: Unions (2D Vector Overlays with Anonymous Structures)

This program demonstrates a classic game-development and graphics-math technique: embedding multiple anonymous `struct` definitions inside a `union` so the same two floating-point values can be accessed using domain-specific names (`x/y`, `u/v`, `left/right`, or `width/height`) or as a contiguous array (`members[2]`), without producing any console output.

1. Use `typedef` to define custom fixed-width type names (`s32` and `f32`).
2. Define a `union` named `T_2DVectorF32` containing four anonymous `struct` layouts and one two-element `f32` array that all share the same 8 bytes of memory.
3. Set up the `main` function using the `s32` return type.
4. Declare a `T_2DVectorF32` variable named `foo`, zero-initialize it, and assign values through two different anonymous struct views.

```c
typedef int   s32;                             // Create an alias named s32 for signed int (32-bit signed integer).
typedef float f32;                             // Create an alias named f32 for float (32-bit floating-point).

typedef union {                                // Begin defining a custom union for 2D floating-point pairs.
  struct {                                     // First anonymous struct view for 2D spatial coordinates.
    f32 x;                                     // Occupies slot 0 (bytes 0 through 3).
    f32 y;                                     // Occupies slot 1 (bytes 4 through 7).
  };                                           // Standardized in C11, anonymous structs promote fields directly.
  struct {                                     // Second anonymous struct view for texture (UV) coordinates.
    f32 u;                                     // Overlays slot 0 (shares exact memory with x, left, width).
    f32 v;                                     // Overlays slot 1 (shares exact memory with y, right, height).
  };                                           // All four anonymous structs share the exact same 8-byte footprint.
  struct {                                     // Third anonymous struct view for horizontal bounds.
    f32 left;                                  // Overlays slot 0 (also accessible as foo.members[0]).
    f32 right;                                 // Overlays slot 1 (also accessible as foo.members[1]).
  };                                           // Use whichever member name best documents your math operation.
  struct {                                     // Fourth anonymous struct view for 2D dimensions.
    f32 width;                                 // Overlays slot 0 (slot 0 group: x, u, left, width).
    f32 height;                                // Overlays slot 1 (slot 1 group: y, v, right, height).
  };                                           // Avoids repetitive type casts or duplicate math structures.
  f32 members[2];                              // Overlays both slots as an array for passing to graphics APIs.
} T_2DVectorF32;                               // Assign the user-defined type name T_2DVectorF32 to the union.

s32 main() {                                   // Define the main program entry point returning a 32-bit signed integer.
  T_2DVectorF32 foo = {};                      // Declare foo and zero-initialize all 8 bytes of shared memory.

  foo.x = 0.6f;                                // Write 0.6f into slot 0 (updates x, u, left, width, and members[0]).
  foo.right = 8.5f;                            // Write 8.5f into slot 1 (updates y, v, right, height, and members[1]).

  return 0;                                    // Return 0 to signal successful program termination.
}
```

> [!NOTE]
> **Why This Manual Covers Data Types Before Console Output:**
> It might seem unusual to explore the details of `struct`, `union`, `array`, and `typedef` before covering basic variable operations and console output. However, nearly every practical C program relies on these foundational building blocks. Introducing them upfront ensures that when they appear in upcoming examples, you already recognize how they work in memory. We will set aside functions, pointers, and advanced derived types for now and revisit them right after covering console output.

[Return to Index](#index)

# Part 2: Console Output & Using `#include`

Console or terminal output has existed since the earliest computer displays, and it remains the most common way for a program to present information to the user. C provides built-in functions inside the **C Standard Library** that you can access by including specific header files. To gain access to these functions, you place an `#include` preprocessor directive at the top of your source file. In this section, we will use the Standard Input and Output header file (`stdio.h`).

```c
#include <stdio.h>
```

Including `<stdio.h>` gives your program access to several standard console output functions.

### `puts`

The `puts` (put string) function writes a sequence of characters to the console and automatically appends a newline character (`'\n'`) at the end. Here is the function prototype for `puts`:

```c
int puts(const char *str);
```

In this prototype, `puts` returns an `int` status value and accepts a constant `char` pointer named `str`. Like all standard string functions in C, `puts` expects the character array or buffer to be **null-terminated**, meaning it must end with the null character literal `'\0'`. If you pass a character array that is missing its terminating `'\0'`, `puts` will continue reading past the end of your buffer in memory, causing **Undefined Behavior**. We will cover character strings in greater detail later in this manual.

When `puts` succeeds, it returns a non-negative integer value (on GCC and MinGW, this is typically the total number of characters written, including the appended `'\n'`, though the ISO C standard only guarantees a non-negative value). If an output error occurs, `puts` returns the macro constant `EOF` and sets the global error indicator (`errno`) so you can inspect the failure.

### `putchar`

When you only need to write a single character to the console, you can use `putchar` (put character). Here is the function prototype for `putchar`:

```c
int putchar(int character);
```

It might seem unusual that `putchar` accepts an `int` parameter rather than a `char`. In C, character literals (such as `'A'`) actually have type `int`, and small integer types automatically promote to `int` when passed to functions. Internally, `putchar` converts the incoming `int` argument down to an `unsigned char`, meaning any value outside the 8-bit range (`0` through `255`) automatically wraps around to its lowest 8 bits. Accepting an `int` also allows `putchar` to return all valid byte values (`0` through `255`) alongside negative error codes such as `EOF` without colliding with a valid character byte. This makes `putchar` very flexible because you can pass either a character literal (like `'A'`) or a numeric ASCII code (like `65`).

When `putchar` succeeds, it returns the character that was written, converted to an `unsigned char` and cast back to an `int`. If an error occurs, it returns the macro constant `EOF` and sets the stream error indicator. Under GCC and MinGW, `EOF` is defined as `-1`, though other C libraries or platforms may define it as a different negative integer. Always compare against the `EOF` macro rather than hard-coding `-1` so your code avoids magic numbers and stays completely portable.

#### Inspecting OS Error Strings on POSIX Systems (`strerror_r`)

On Linux, BSD, and other POSIX-compliant systems, you can inspect what error numbers your operating system defines and view their human-readable descriptions using `strerror_r` (declared in `<string.h>`):

```c
int strerror_r(int errnum, char *buf, size_t buflen);
```

This prototype shows the XSI-compliant POSIX standard version of `strerror_r`. By default on Linux, GCC enables GNU extensions where `strerror_r` returns a `char *` pointer and may leave your buffer untouched for known error numbers. Defining `_POSIX_C_SOURCE 200809L` before including any headers forces GCC to provide the standard XSI version, which always writes the message into `buf`.

Relying on a massive pool of raw integer error codes rather than structured error types is a legacy design kept for backwards compatibility. Arbitrary magic numbers create ambiguity across operating systems, and modern systems programming should strive to avoid raw numeric error codes whenever possible.

#### Example 20: Sample Dump of POSIX Error Numbers

This program iterates through operating system error codes `0` through `132` and prints each code alongside its system description string.

> [!NOTE]
> This example introduces `#include` directives, `for` loops, and `printf` formatting, which will be explained in full detail immediately following this section.

1. Define `_POSIX_C_SOURCE` to select the portable XSI version of `strerror_r`.
2. Include `<stdio.h>` for console output and `<string.h>` for string error lookup.
3. Use `typedef` to define the custom fixed-width type name `s32`.
4. Set up the `main` function using the `s32` return type.
5. Use a `for` loop to iterate from `0` to `132`, look up each error message with `strerror_r`, and print it using `printf`.

```c
#define _POSIX_C_SOURCE 200809L                // Request the XSI-compliant POSIX version of strerror_r.
#include <stdio.h>                             // Provides access to standard console output functions (printf).
#include <string.h>                            // Provides access to standard string and error functions (strerror_r).

typedef int s32;                               // Create an alias named s32 for signed int (32-bit signed integer).

s32 main() {                                   // Define the main program entry point returning a 32-bit signed integer.
  s32 buffLen = 1000;                          // Set the maximum number of character bytes available for the message.

  for (s32 err = 0; err < 133; ++err) {        // Loop from error code 0 through 132, incrementing by 1 each pass.
                                               // Error code ranges vary by OS, and unknown codes safely return
                                               // an "Unknown error" string rather than crashing.

    char buff[1001] = {};                      // Allocate 1,001 bytes (indices 0 through 1000) and zero all elements.
                                               // Passing buffLen (1000) leaves index 1000 untouched as a guaranteed
                                               // '\0' null terminator, preventing buffer overruns in C string functions.

    strerror_r(err, buff, buffLen);            // Look up the message for err and copy it into buff (up to 1000 bytes).
                                               // err supplies the integer error number from the loop.
                                               // buff is the destination character array that receives the text.
                                               // buffLen specifies the maximum byte capacity to write into buff.

    printf("[errno = %03d][%s]\n", err, buff); // Print the zero-padded 3-digit error number and its text description.
                                               // We will dissect printf format specifiers right after this example.
  }

  return 0;                                    // Return 0 to signal successful program termination.
}
```

#### Comparing Error Conventions Across Platforms and Libraries

Windows uses a separate, extensive set of Win32 error codes that do not match POSIX `errno` numbers. You can explore those codes in the [Microsoft Win32 System Error Codes Documentation](https://learn.microsoft.com/en-us/windows/win32/debug/system-error-codes). Aside from `0` representing success (`STATUS_OK` or `ERROR_SUCCESS`), Linux and Windows error numbers do not align.

While many C functions return `0` to indicate success, there are critical exceptions across the C Standard Library:
* **Memory Allocation Functions:** Functions such as `malloc` and `calloc` return a valid memory address pointer on success and `NULL` (`0`) on failure.
* **System and Library Documentation:** Always verify return values and error behavior in the official reference documentation for your target platform. On Linux, UNIX, and BSD systems, consult the POSIX manual pages such as the [Linux `malloc(3)` man page](https://man7.org/linux/man-pages/man3/malloc.3.html).
* **POSIX vs. Windows MinGW:** GCC on Linux closely follows POSIX standards, meaning POSIX manual pages apply directly. On Windows, MinGW does not emulate full POSIX compliance because Windows is not a POSIX operating system (for example, Windows Winsock differs significantly from POSIX sockets).

Finally, error-reporting conventions vary widely between operating system APIs and third-party libraries. To keep code predictable and consistent, all examples in this manual follow a systems-style convention: functions return a status code to report success or failure, and output data is written back through pointer arguments passed into the function.

[Return to Index](#index)

### `printf`

The `printf` (print formatted) function is the primary workhorse for formatted console output in C. While `printf` is one of the most useful tools in the C Standard Library, memorizing all of its formatting rules takes practice. Here is the function prototype for `printf`:

```c
int printf(const char *format, ...);
```

This prototype introduces the ellipsis (`...`), which indicates a **variadic function** that accepts an arbitrary number of comma-separated arguments after the initial `format` string. 

The `format` string contains plain text mixed with **format specifiers** (placeholders starting with `%`) and **escape sequences** (special characters starting with `\`). Each format specifier tells `printf` how to interpret and display the corresponding argument passed after the format string.

### Format Specifiers and Escape Sequences

#### Integer Specifiers

| Data Type | Signed / Decimal | Unsigned Decimal | Hexadecimal (Lower / Upper) | Octal | Character |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `char` [1] | `%hhd` or `%hhi` | `%hhu` | `%hhx` / `%hhX` | `%hho` | `%c` |
| `signed char` | `%hhd` or `%hhi` | None | `%hhx` / `%hhX` | `%hho` | `%c` |
| `unsigned char` | None | `%hhu` | `%hhx` / `%hhX` | `%hho` | `%c` |
| `short` | `%hd` or `%hi` | None | `%hx` / `%hX` | `%ho` | `%c` |
| `unsigned short` | None | `%hu` | `%hx` / `%hX` | `%ho` | `%c` |
| `int` | `%d` or `%i` | None | `%x` / `%X` | `%o` | `%c` |
| `unsigned int` | None | `%u` | `%x` / `%X` | `%o` | `%c` |
| `long long` | `%lld` or `%lli` | None | `%llx` / `%llX` | `%llo` | `%c` |
| `unsigned long long` | None | `%llu` | `%llx` / `%llX` | `%llo` | `%c` |

#### Floating-Point, String, and Pointer Specifiers

| Category | Data Type | Standard Value | Scientific Notation (Lower / Upper) |
| :--- | :--- | :---: | :---: |
| **Floating-Point** | `float` [2] | `%f` | `%e` / `%E` |
| **Floating-Point** | `double` [2] | `%f` | `%e` / `%E` |
| **Floating-Point** | `long double` | `%Lf` | `%Le` / `%LE` |
| **String** | `char *` (null-terminated) | `%s` | None |
| **Pointer Address** | `void *` (any pointer type) | `%p` | None |

#### Special Escape Sequences

| Escape Sequence | Meaning | Description |
| :---: | :--- | :--- |
| `\n` | Newline | Moves the cursor to the start of the next line. |
| `\r` | Carriage Return | Moves the cursor back to the beginning of the current line. |
| `\t` | Horizontal Tab | Advances the cursor to the next tab stop. |
| `\b` | Backspace | Moves the cursor back one character position. |
| `\f` | Form Feed | Advances to the next page or clears the screen on legacy terminals. |
| `\\` | Backslash | Prints a literal `\` character inside a string. |
| `\"` | Double Quote | Prints a literal `"` character inside a double-quoted string. |
| `\'` | Single Quote | Prints a literal `'` character inside a character or string literal. |
| `%%` | Percent Sign | Prints a literal `%` character inside a `printf` format string. |
| `\0` | Null Character | Marks the end of a standard C string (byte value `0`). |

> [!NOTE]
> **Important Clarifications on Format Specifiers:**
> 1. **Plain `char` Signedness:** The C standard treats plain `char`, `signed char`, and `unsigned char` as three distinct types. Whether plain `char` is signed or unsigned by default depends on your compiler and CPU architecture (it is signed by default on x86 GCC/MinGW, and often unsigned on ARM). When printing a character glyph, always use `%c`. When printing its raw numeric byte value, cast it explicitly to `(unsigned char)` with `%hhu` or `(signed char)` with `%hhd` so it behaves identically on every platform.
> 2. **Why `float` and `double` Both Use `%f`:** Because `printf` is a variadic function (`...`), C's **default argument promotions** automatically promote every `float` argument to a `double` before `printf` receives it. Therefore, `%f` and `%e` are used for both `float` and `double` in `printf` (unlike `scanf`, where `%f` is for `float *` and `%lf` is strictly required for `double *`). Although C99 permits `%lf` inside `printf`, `%f` is the standard specifier.
> 3. **Hexadecimal and Octal Truncation Rules:** The `%x`, `%X`, and `%o` specifiers expect an `unsigned int` (or an unsigned type matching the length prefix, such as `%hhx` for `unsigned char` or `%llx` for `unsigned long long`). Using `%hhx` masks the output down to a single byte (`00` through `ff`), whereas `%x` prints up to 32 bits (`4` bytes) and `%llx` prints all 64 bits (`8` bytes). Never pass a floating-point number to `%x` or `%o`, as variadic functions do not convert types and will read raw IEEE 754 exponent and mantissa bits as garbage integers.
> 4. **Windows MinGW 64-Bit Format Specifiers (`%lld` / `%llu`):** Legacy Windows C runtimes (`msvcrt.dll`) historically used non-standard Microsoft specifiers (`%I64d`, `%I64u`, `%I64x`) instead of ISO C `%lld`, `%llu`, and `%llx`. Modern GCC/MinGW automatically maps standard `%lld` and `%llu` specifiers to the ANSI-compliant formatter, or you can define `#define __USE_MINGW_ANSI_STDIO 1` before `#include <stdio.h>` to guarantee standard C99+ format specifiers on older MinGW installations.

Now that you have a complete reference for format specifiers and escape sequences, we are ready to write practical programs with console output. The following examples will reinforce everything covered so far and demonstrate formatted output in action.

[Return to Index](#index)

### C Output & Expansion on Type Examples

#### Example 21: Using `puts`

This basic program demonstrates how to include `<stdio.h>` and output a line of text to the console using `puts`.

1. Include `<stdio.h>` to gain access to standard console output functions.
2. Use `typedef` to define the custom fixed-width type name `s32`.
3. Set up the `main` function using the `s32` return type.
4. Call `puts` to print `"Hello World!"` followed by an automatic newline character.

```c
#include <stdio.h>                             // Provides access to standard console output functions (puts).

typedef int s32;                               // Create an alias named s32 for signed int (32-bit signed integer).

s32 main() {                                   // Define the main program entry point returning a 32-bit signed integer.
  puts("Hello World!");                        // Output "Hello World!" to the console with an automatic newline.

  return 0;                                    // Return 0 to signal successful program termination.
}
```

[Return to Index](#index)

#### Example 22: Using Format Specifiers with `printf`

This comprehensive program demonstrates how to declare variables across all standard integer and floating-point types and display them using their matching `printf` format specifiers.

1. Define `__USE_MINGW_ANSI_STDIO` and include `<stdio.h>` for portable formatted output across Linux GCC and Windows MinGW.
2. Use `typedef` to define custom fixed-width type names (`c8`, `s8`, `u8`, `s16`, `u16`, `s32`, `u32`, `s64`, `u64`, `f32`, `f64`, and `f80`).
3. Set up the `main` function using the `s32` return type.
4. Declare and initialize variables for every data type using proper literal suffixes (`LL`, `ULL`, `F`, and `L`).
5. Call `printf` with `%%` to display literal percent signs alongside each variable's formatted output.

```c
#define __USE_MINGW_ANSI_STDIO 1               // Enable standard C99+ format specifiers (%lld, %Lf) on Windows MinGW.
#include <stdio.h>                             // Provides access to standard console output functions (printf).

// Create fixed-width typedef aliases for all primitive types used in this manual.
typedef char               c8;                 // 8-bit character type (distinct from s8 and u8 in C).
typedef signed char        s8;                 // 8-bit signed integer.
typedef unsigned char      u8;                 // 8-bit unsigned integer.
typedef short              s16;                // 16-bit signed integer.
typedef unsigned short     u16;                // 16-bit unsigned integer.
typedef int                s32;                // 32-bit signed integer.
typedef unsigned int       u32;                // 32-bit unsigned integer.
typedef long long          s64;                // 64-bit signed integer.
typedef unsigned long long u64;                // 64-bit unsigned integer.
typedef float              f32;                // 32-bit floating-point number.
typedef double             f64;                // 64-bit floating-point number.
typedef long double        f80;                // 80-bit extended-precision floating-point number.

s32 main() {                                   // Define the main program entry point returning a 32-bit signed integer.
  // Variable declarations follow the pattern: [data type] [name] = [initial value];
  c8   cFoo  = 'A';                            // 8-bit character initialized to character literal 'A' (ASCII 65).
  s8   sFoo  = -120;                           // Signed 8-bit integer initialized to -120.
  u8   uFoo  = 128;                            // Unsigned 8-bit integer initialized to 128.
  s16  sBar  = -27543;                         // Signed 16-bit integer initialized to -27,543.
  u16  uBar  = 98;                             // Unsigned 16-bit integer initialized to 98 (ASCII 'b').
  s32  sBaz  = -1676352;                       // Signed 32-bit integer initialized to -1,676,352.
  u32  uBaz  = 'C';                            // Unsigned 32-bit integer initialized to 'C' (ASCII 67).
  s64  sThud = -38131823283338LL;              // Signed 64-bit integer with mandatory LL suffix.
  u64  uThud = 14710131619ULL;                 // Unsigned 64-bit integer with mandatory ULL suffix.
  f32  flob  = 0.125F;                         // 32-bit float with F suffix (exact binary fraction 1/8).
  f64  corge = 3.141592653589793;              // 64-bit double (default floating-point literal type).
  f80  plugh = 9.6169031625e+35L;              // 80-bit long double with mandatory L suffix.

  // Print character representations using %c.
  // Note: %c converts any integer argument down to an unsigned char (using only the lowest 8 bits).
  // Values outside printable ASCII (32 through 126) may display symbols or blank control characters.
  printf("cFoo  [%%c]   = %c\n", cFoo);        // Prints 'A' (ASCII 65).
  printf("sFoo  [%%c]   = %c\n", sFoo);        // Truncates -120 to unsigned byte 136 (extended character).
  printf("uFoo  [%%c]   = %c\n", uFoo);        // Prints unsigned byte 128 (extended character).
  printf("sBar  [%%c]   = %c\n", sBar);        // Truncates -27,543 to its lowest 8 bits (unsigned byte 105, 'i').
  printf("uBar  [%%c]   = %c\n", uBar);        // Prints 'b' (ASCII 98).
  printf("sBaz  [%%c]   = %c\n", sBaz);        // Truncates -1,676,352 to its lowest 8 bits (unsigned byte 192).
  printf("uBaz  [%%c]   = %c\n", uBaz);        // Prints 'C' (ASCII 67).

  // Print decimal integer representations using exact width specifiers.
  printf("sFoo  [%%hhd] = %hhd\n", sFoo);      // Prints -120 as an 8-bit signed integer.
  printf("uFoo  [%%hhu] = %hhu\n", uFoo);      // Prints 128 as an 8-bit unsigned integer.
  printf("sBar  [%%hi]  = %hi\n", sBar);       // Prints -27543 as a 16-bit signed integer.
  printf("uBar  [%%hu]  = %hu\n", uBar);       // Prints 98 as a 16-bit unsigned integer.
  printf("sBaz  [%%i]   = %i\n", sBaz);        // Prints -1676352 as a 32-bit signed integer.
  printf("uBaz  [%%u]   = %u\n", uBaz);        // Prints 67 as a 32-bit unsigned integer.
  printf("sThud [%%lld] = %lld\n", sThud);     // Prints -38131823283338 as a 64-bit signed integer.
  printf("uThud [%%llu] = %llu\n", uThud);     // Prints 14710131619 as a 64-bit unsigned integer.

  // Print floating-point representations in standard decimal (%f) and scientific (%e / %E) notation.
  printf("flob  [%%f]   = %f\n", flob);        // Prints 0.125000 (float promotes to double in printf).
  printf("flob  [%%e]   = %e\n", flob);        // Prints 1.250000e-01 (lowercase exponent).
  printf("flob  [%%E]   = %E\n", flob);        // Prints 1.250000E-01 (uppercase exponent).
  printf("corge [%%f]   = %f\n", corge);       // Prints 3.141593 (default 6 decimal places).
  printf("corge [%%e]   = %e\n", corge);       // Prints 3.141593e+00 (lowercase exponent).
  printf("corge [%%E]   = %E\n", corge);       // Prints 3.141593E+00 (uppercase exponent).
  printf("plugh [%%Lf]  = %Lf\n", plugh);      // Prints 80-bit long double in standard decimal notation.
  printf("plugh [%%Le]  = %Le\n", plugh);      // Prints 80-bit long double with lowercase exponent.
  printf("plugh [%%LE]  = %LE\n", plugh);      // Prints 80-bit long double with uppercase exponent.

  return 0;                                    // Return 0 to signal successful program termination.
}
```

**Generated Output:**
```text
cFoo  [%c]   = A
sFoo  [%c]   = 
uFoo  [%c]   = 
sBar  [%c]   = i
uBar  [%c]   = b
sBaz  [%c]   = 
uBaz  [%c]   = C
sFoo  [%hhd] = -120
uFoo  [%hhu] = 128
sBar  [%hi]  = -27543
uBar  [%hu]  = 98
sBaz  [%i]   = -1676352
uBaz  [%u]   = 67
sThud [%lld] = -38131823283338
uThud [%llu] = 14710131619
flob  [%f]   = 0.125000
flob  [%e]   = 1.250000e-01
flob  [%E]   = 1.250000E-01
corge [%f]   = 3.141593
corge [%e]   = 1.250000e+00
corge [%E]   = 3.141593E+00
plugh [%Lf]  = 961690316249999956021666669771358208.000000
plugh [%Le]  = 9.616903e+35
plugh [%LE]  = 9.616903E+35
```

#### Analyzing the Output: Mojibake and Floating-Point Precision Limits

The generated output reveals two critical behaviors that every C programmer must understand: **character encoding mismatches (mojibake)** and **floating-point approximation limits**.

##### 1. Mojibake (``) on Out-of-Range Character Values
When `sFoo` (`-120`), `uFoo` (`128`), and `sBaz` (`-1676352`) are printed using `%c`, the console displays replacement symbols (``), known as **mojibake**. Standard ASCII only defines printable characters for byte values `32` through `126`. Any byte value above `127` falls outside standard ASCII, causing modern UTF-8 terminals to render invalid byte sequences as replacement glyphs.

##### 2. Floating-Point Approximation and Precision Loss
A more subtle issue appears in the `%Lf` output for `plugh`. In the source code, we initialized `plugh` with an exact 11-digit decimal value:

```c
f80 plugh = 9.6169031625e+35L;
```

However, when `printf` expands all 36 integer digits with `%Lf`, the output reveals where binary approximation begins:

```text
961690316249999956021666669771358208.000000
          ^
```

The caret (`^`) marks the exact digit where the 80-bit binary floating-point approximation diverges from the decimal input. That `4` should be a `5` (`...3162500000...`). Because binary floating-point formats store numbers as powers of two rather than powers of ten, `9.6169031625e+35L` cannot be represented with 100 percent decimal exactness. Instead, the CPU stores the closest representable binary fraction (`...316249999956...`), which only rounds back up to `...31625` when formatted to fewer significant digits (such as `%Le`).

A similar loss of precision occurs with `corge` (`3.141592653589793`). By default, `%f` truncates and rounds floating-point output to six decimal places (`3.141593`), hiding the remaining digits stored in memory.

> [!IMPORTANT]
> **Key Takeaway on Numeric Accuracy:**
> Floating-point types (`f32`, `f64`, and `f80`) are approximations, not exact decimal numbers. Because of binary rounding drift, you should never compare two floating-point values for exact equality using `==` (instead, check whether their difference falls within a small tolerance margin, often called an epsilon). Only integer types preserve exact mathematical accuracy across every value within their bit width.

> [!WARNING]
> **Portability Warning on `long double` (`f80`):**
> Do not rely on `long double` (`f80`) for portable, cross-platform code. While GCC and MinGW on x86 and x86-64 hardware implement `long double` using the legacy 80-bit x87 floating-point format, the C standard does not guarantee an 80-bit width across platforms.
>
> * **Inconsistent Bit Widths:** Other compilers and architectures map `long double` differently. For example, Microsoft Visual C++ treats `long double` as a standard 64-bit `double`, while 64-bit ARM Linux systems map it to a 128-bit quadruple-precision float.
> * **Hardware Performance Penalty:** Modern 64-bit CPUs execute 32-bit (`f32`) and 64-bit (`f64`) math natively in fast vector registers (SSE, AVX, or NEON). Using 80-bit `long double` forces the CPU to fall back to slower, legacy x87 instructions.
>
> For predictable behavior and consistent performance across all platforms, stick to `f32` (`float`) and `f64` (`double`).

### ASCII, Code Pages, and UTF Standards

Before moving on to more console output examples, let us take a brief detour to explain what happens behind the scenes when characters are rendered on a terminal, and why invalid byte values produce mojibake glyphs.

**ASCII** (American Standard Code for Information Interchange) is a 7-bit character encoding standard originally designed for teleprinter and telegraph communication in 1963. It assigns unique numeric values from `0` through `127` to represent 128 characters, primarily English letters, digits, punctuation marks, and device control signals. The initial release, known as ASCII-63, was published by the American Standards Association (ASA), which later became the American National Standards Institute (ANSI). A major revision followed in 1967, known as ASCII-67, which became the universal baseline for modern computing and communication systems.

**Code Pages** are 8-bit extensions of the 7-bit ASCII standard tailored to specific languages or geographic regions. Because an 8-bit byte can hold 256 values (`0` through `255`), code pages keep standard 7-bit ASCII in the lower half (`0` through `127`) and use the upper half (`128` through `255`) for regional characters, accents, and box-drawing symbols. For example, the **ISO-8859** series extends ASCII for Western European and other regional scripts, while IBM and Microsoft created their own DOS and Windows code pages (such as Code Page 437 and Windows-1252). Conflicts occur whenever text saved under one code page is displayed using a different code page.

**Unicode** has largely replaced legacy regional code pages by providing a single, unified character set covering virtually every writing system in the world. **UTF-8**, a variable-width encoding under Unicode, has become the dominant text standard on Linux, the web, and modern terminals because it represents global characters using one to four bytes while remaining 100 percent backwards-compatible with 7-bit ASCII (`0` through `127`).

> [!NOTE]
> **Non-Displayable ASCII Control Characters (`0x00` through `0x1F`):**
> The table below lists the first 32 ASCII codes, which represent non-printable control characters rather than visible text glyphs. (Note that ASCII code `127`, `0x7F`, `DEL`, is also a non-printable control character at the very end of the 7-bit range.)

| Control Code | Hex | Decimal | Description | Control Code | Hex | Decimal | Description |
| :---: | :---: | :---: | :--- | :---: | :---: | :---: | :--- |
| `NUL` | `0x00` | 0 | Null | `DLE` | `0x10` | 16 | Data Link Escape |
| `SOH` | `0x01` | 1 | Start of Heading | `DC1` | `0x11` | 17 | Device Control 1 (XON) |
| `STX` | `0x02` | 2 | Start of Text | `DC2` | `0x12` | 18 | Device Control 2 |
| `ETX` | `0x03` | 3 | End of Text | `DC3` | `0x13` | 19 | Device Control 3 (XOFF) |
| `EOT` | `0x04` | 4 | End of Transmission | `DC4` | `0x14` | 20 | Device Control 4 |
| `ENQ` | `0x05` | 5 | Enquiry | `NAK` | `0x15` | 21 | Negative Acknowledge |
| `ACK` | `0x06` | 6 | Acknowledge | `SYN` | `0x16` | 22 | Synchronous Idle |
| `BEL` | `0x07` | 7 | Bell (Audible Alert) | `ETB` | `0x17` | 23 | End of Transmission Block |
| `BS` | `0x08` | 8 | Backspace | `CAN` | `0x18` | 24 | Cancel |
| `HT` | `0x09` | 9 | Horizontal Tab | `EM` | `0x19` | 25 | End of Medium |
| `LF` | `0x0A` | 10 | Line Feed (Newline) | `SUB` | `0x1A` | 26 | Substitute |
| `VT` | `0x0B` | 11 | Vertical Tab | `ESC` | `0x1B` | 27 | Escape |
| `FF` | `0x0C` | 12 | Form Feed (New Page) | `FS` | `0x1C` | 28 | File Separator |
| `CR` | `0x0D` | 13 | Carriage Return | `GS` | `0x1D` | 29 | Group Separator |
| `SO` | `0x0E` | 14 | Shift Out | `RS` | `0x1E` | 30 | Record Separator |
| `SI` | `0x0F` | 15 | Shift In | `US` | `0x1F` | 31 | Unit Separator |

#### From Hardware Terminals to ANSI Color Codes

These 32 control characters (along with unmapped bytes above `127`) are the primary cause of unexpected terminal behavior and mojibake when raw binary data is printed as text. In the next section, we will examine how these control characters work in practice.

When this portion of the ASCII table was designed, programmers interacted with mainframe computers through physical video terminals connected over serial lines. Hardware standards such as the DEC **VT100** and **VT220** terminals defined how control sequences moved the cursor, cleared lines, and formatted text. Every modern terminal emulator (including the Linux console, GNOME Terminal, and Windows Terminal) still emulates VT100-compatible behavior at its core.

Building on the `ESC` (`0x1B`, decimal `27`) control character, engineers combined escape sequences with printable ASCII characters to establish the **ANSI Escape Code Standard**, formalized internationally as **ISO/IEC 6429**. As computer displays evolved from monochrome green and amber screens to **CGA**, **EGA**, and **VGA** color graphics, these escape sequences expanded to support rich text colors, cursor positioning, and screen formatting. After reviewing the control characters below, we will walk through practical C examples showing how to use ANSI escape sequences in your own programs.

#### Temporary Side-Quest

While conducting research for this section, I tried [loading](https://www.vt100.net/), a VT owners page and archive. It errored out on line 14 at token 95. The problem with the 95th character it is the new line (NL) non-displayable character.  The error is actually on the 87th character.

The specific error reads:

```
This page contains the following errors:
error on line 14 at column 95: Opening and ending tag mismatch: link line 14 and head
Below is a rendering of the page up to the first error.
```

Pulling line 14 from the sources.

```
<link rel="stylesheet" href="/nordsec-crmsa_d1Tj34djkJ/stylesheet?id=4QS2oGR4puwSP9VX"></head>(NL)
                                                                                              ^
```

I would hope the site is fixed when you get around to reading this. It seems fitting to explain several issues with this.  Teaching HTML back in the early 1990s as an early adopter of the internet the problem could be fixed by adding a \</link\> tag or modifying to include a terminating /\> (...SP9VX"/>) would fix it also.  I spend more time as a programmer looking at other programmers' code and knowing full well it is one of the most demanding and difficult skills to learn, but it is a skill anyone with time, patience, and persistence can adapt to and learn well. 

Two possible ways of correcting the error:

```
<link rel="stylesheet" href="/nordsec-crmsa_d1Tj34djkJ/stylesheet?id=4QS2oGR4puwSP9VX"></link></head>
```
or

```
<link rel="stylesheet" href="/nordsec-crmsa_d1Tj34djkJ/stylesheet?id=4QS2oGR4puwSP9VX"/></head>
```

Regardless, a few things we can glean from the error presented on this page at the time of writing this section...

1. The parser for the HTML incorrectly reported the error location.
2. This was likely .PHP or some other script assembling the page with common elements.
3. There are two HTML tags present \<link\> and \<head\>.
4. The display pipeline/render engine for Google Chrome is ignoring several non-displayable characters.

This is a widespread problem with script parsers and compilers.  They still have trouble outputting useful byte locations to assist the programmer in finding errors. More so, it points to a byte location that is not even visible to the programmer. Web browsers tend to render all non-displayable characters as nothing, not even a placeholder.  Looking at the sources for the web page, there are several problems with it. When developing software, and tools for programmers, please take into consideration non-displayable characters and optional or forced methods to display them as aids.  Also, multi-pass and not failing on the first problem unless catastrophic.  The malformed \<link\> element is not a catastrophic failure. The rest of the page source looks fine.  I am astonished that we are still unable as programmers to get this stuff fixed.  Regardless, C is not the only language with compilers that fail the programmer.

> [!TIP]
> **Always Enable Whitespace and Control Character Rendering:**
> Invisible characters cause daily headaches in IDEs, browser code views, and error logs because they occupy real byte offsets without appearing on screen. In C development, stray carriage returns (`\r`), non-breaking spaces copied from web pages, or invisible UTF-8 Byte Order Marks (`BOM`) can cause GCC to report confusing syntax errors on lines that look completely clean. Configure your code editor to display whitespace and control characters explicitly, and use a hex dump tool whenever a compiler points to a column that looks empty.

#### Back on Main Quest: Breakdown of the Non-Displayable Characters

Understanding the original hardware and protocol purpose of these 32 control characters makes debugging raw serial streams, binary file formats, and terminal glitches much easier.

##### `NUL` (`0x00` | Decimal `0`): Null
The `NUL` character (`'\0'`) terminates strings in C, starts or pads control sequences, and acts as an empty sentinel marker. Standard C strings require a terminating `'\0'` byte so functions know where the string ends in memory. In C pointer contexts, the `NULL` macro also represents a zero-valued memory address indicating that a pointer does not point to any valid object.

##### `SOH` (`0x01` | Decimal `1`): Start of Heading
In networking and serial communication protocols (such as RS-232, telecommunications, and XMODEM file transfers), `SOH` marks the beginning of a message header frame. It tells the receiving system that metadata such as routing addresses or packet numbers is about to arrive before the main payload.

##### `STX` (`0x02` | Decimal `2`): Start of Text
The `STX` control character marks the end of the message header and the start of the actual text or data payload within a transmission stream.

##### `ETX` (`0x03` | Decimal `3`): End of Text
The `ETX` control character marks the conclusion of a text payload within a communication stream, often immediately followed by error-checking bytes such as a checksum. In modern interactive terminals, pressing `Ctrl+C` sends `ETX` to interrupt a running program.

##### `EOT` (`0x04` | Decimal `4`): End of Transmission
The `EOT` control character marks the end of a complete transmission or communication session, signaling to the receiver that no further packets will be sent. On Linux and UNIX terminals, pressing `Ctrl+D` sends `EOT` to signal End-of-File (`EOF`) on standard input.

##### `ENQ` (`0x05` | Decimal `5`): Enquiry
The `ENQ` control character requests an immediate status response from a remote device, effectively asking whether the receiver is online and ready. The receiving terminal is expected to reply with an `ACK` character before data transfer begins.

##### `ACK` (`0x06` | Decimal `6`): Acknowledge
The `ACK` control character confirms successful receipt of a message, status enquiry, or data packet. When a sender receives `ACK`, it knows the previous transmission arrived intact and proceeds to send the next block of data.

##### `BEL` (`0x07` | Decimal `7`): Bell
The `BEL` character (`'\a'`) triggers an audible beep or visual flash on the terminal to alert the user to an error, warning, or prompt requiring attention.

##### `BS` (`0x08` | Decimal `8`): Backspace
The `BS` character (`'\b'`) moves the terminal cursor one position backward to the left. Depending on the terminal or printer, subsequent characters either overwrite the previous character or erase it from the display. If the cursor is already at the beginning of a line, it remains in place.

##### `HT` (`0x09` | Decimal `9`): Horizontal Tab
The `HT` character (`'\t'`) advances the cursor to the next predefined horizontal tab stop on the current line. While tab widths can be configured in terminal or editor settings, tab stops are traditionally placed every eight character columns.

##### `LF` (`0x0A` | Decimal `10`): Line Feed (Newline)
The `LF` character (`'\n'`) moves the cursor down one line. On Linux, macOS, and other UNIX-like systems, `LF` serves as the standard single-character line ending for text files and terminal output.

##### `VT` (`0x0B` | Decimal `11`): Vertical Tab
The `VT` character (`'\v'`) advances the cursor or printer carriage down to the next predefined vertical tab stop. While rarely used in modern terminal layouts, `VT` remains an active record separator in specialized industry standards, such as the HL7 medical messaging protocol.

##### `FF` (`0x0C` | Decimal `12`): Form Feed (New Page)
The `FF` character (`'\f'`) instructs a printer to eject the current page and advance to the top of a new sheet. In many terminal emulators, outputting `FF` clears the visible screen or scrolls the viewport.

##### `CR` (`0x0D` | Decimal `13`): Carriage Return
The `CR` character (`'\r'`) returns the cursor to column zero at the very beginning of the current line without advancing downward to the next line. This allows new output to overwrite existing text on the same line (commonly used to animate single-line progress bars in console applications). On Windows and DOS systems, a standard line ending combines both characters in sequence (`CR` followed by `LF`, written as `"\r\n"`).

##### `SO` (`0x0E` | Decimal `14`): Shift Out
The `SO` character instructs a terminal or printer to switch away from its default character set to an alternate graphical or regional character set for all subsequent bytes.

##### `SI` (`0x0F` | Decimal `15`): Shift In
The `SI` character cancels an active `SO` shift and returns the terminal or printer back to its standard default character set.

##### `DLE` (`0x10` | Decimal `16`): Data Link Escape
The `DLE` character signals that the immediately following byte or sequence should be interpreted as a raw control command rather than standard text data. Protocols use `DLE` for byte-stuffing so binary payloads containing control bytes do not accidentally trigger frame boundaries.

##### `DC1` (`0x11` | Decimal `17`): Device Control 1 (`XON`)
Device Control 1 (`DC1`) turns on or resumes peripheral device operations. In serial communication, it serves as the `XON` (Transmit On) signal in software flow control, telling a paused sender to resume transmitting data.

##### `DC2` (`0x12` | Decimal `18`): Device Control 2
Device Control 2 (`DC2`) is a device-specific command code reserved for custom peripheral actions defined by the hardware manufacturer or communication protocol.

##### `DC3` (`0x13` | Decimal `19`): Device Control 3 (`XOFF`)
Device Control 3 (`DC3`) pauses peripheral device operations. Paired with `DC1` (`XON`), it serves as the `XOFF` (Transmit Off) signal in software flow control, telling a sender to pause transmission temporarily when the receiver's input buffer is nearly full.

##### `DC4` (`0x14` | Decimal `20`): Device Control 4
Device Control 4 (`DC4`) is a second device-specific command code reserved for custom hardware operations defined by the peripheral or protocol.

##### `NAK` (`0x15` | Decimal `21`): Negative Acknowledge
The `NAK` character is the opposite of `ACK`. A receiver sends `NAK` when a packet fails a checksum or arrives corrupted, instructing the sender to retransmit the damaged data block.

##### `SYN` (`0x16` | Decimal `22`): Synchronous Idle
The `SYN` character is transmitted across synchronous serial lines during idle periods when no data is being sent. It allows the sender and receiver clocks to stay locked in step and aligned before actual message frames begin.

##### `ETB` (`0x17` | Decimal `23`): End of Transmission Block
The `ETB` character marks the boundary of an intermediate block of data when a large message is split into multiple transmission chunks, distinguishing partial blocks from the final `ETX` end of text.

##### `CAN` (`0x18` | Decimal `24`): Cancel
The `CAN` character instructs the receiver to abort the current operation or discard the incomplete data frame currently being transmitted, resetting the communication state cleanly after an error.

##### `EM` (`0x19` | Decimal `25`): End of Medium
The `EM` character indicates that a physical storage medium (such as magnetic tape or paper tape) has reached its physical end and that writing or reading must stop.

##### `SUB` (`0x1A` | Decimal `26`): Substitute
The `SUB` character acts as a replacement placeholder when a transmission error or encoding mismatch produces an invalid or unrepresentable character. On legacy DOS and Windows consoles, `SUB` (`Ctrl+Z`) also marks the End-of-File (`EOF`) boundary in text streams.

##### `ESC` (`0x1B` | Decimal `27`): Escape
The `ESC` character (`'\e'` in GCC, or `'\x1b'` in standard C) introduces multi-byte **ANSI escape sequences**. Terminal emulators interpret characters immediately following `ESC` as formatting commands to change text colors, move the cursor, or clear sections of the screen.

##### `FS` (`0x1C` | Decimal `28`): File Separator
The `FS` character is the highest-level structural delimiter in ASCII, designed to separate distinct logical files or major datasets within a single continuous stream without relying on printable punctuation like commas or quotes.

##### `GS` (`0x1D` | Decimal `29`): Group Separator
The `GS` character divides a file section into distinct groups or tables of related records.

##### `RS` (`0x1E` | Decimal `30`): Record Separator
The `RS` character separates individual records (rows) within a group, serving as a non-printable alternative to newline-delimited rows.

##### `US` (`0x1F` | Decimal `31`): Unit Separator
The `US` character is the lowest-level structural delimiter in ASCII, separating individual fields (columns) inside a single record. Together, `FS`, `GS`, `RS`, and `US` form a four-tier hierarchy for structured binary-safe data without delimiter collisions.

> [!NOTE]
> **Printable 7-Bit ASCII Characters (`0x20` through `0x7E`):**
> This table lists the 95 printable ASCII characters (`0x20` through `0x7E`, decimal `32` through `126`). Note that `Delete` (`DEL`, `0x7F`, decimal `127`) at the very bottom of the right column is a non-printable control character included here to complete the 7-bit table.

| Character | Hex | Decimal | Character | Hex | Decimal | Character | Hex | Decimal |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `Space` | `0x20` | 32 | `@` | `0x40` | 64 | `` ` `` | `0x60` | 96 |
| `!` | `0x21` | 33 | `A` | `0x41` | 65 | `a` | `0x61` | 97 |
| `"` | `0x22` | 34 | `B` | `0x42` | 66 | `b` | `0x62` | 98 |
| `#` | `0x23` | 35 | `C` | `0x43` | 67 | `c` | `0x63` | 99 |
| `$` | `0x24` | 36 | `D` | `0x44` | 68 | `d` | `0x64` | 100 |
| `%` | `0x25` | 37 | `E` | `0x45` | 69 | `e` | `0x65` | 101 |
| `&` | `0x26` | 38 | `F` | `0x46` | 70 | `f` | `0x66` | 102 |
| `'` | `0x27` | 39 | `G` | `0x47` | 71 | `g` | `0x67` | 103 |
| `(` | `0x28` | 40 | `H` | `0x48` | 72 | `h` | `0x68` | 104 |
| `)` | `0x29` | 41 | `I` | `0x49` | 73 | `i` | `0x69` | 105 |
| `*` | `0x2A` | 42 | `J` | `0x4A` | 74 | `j` | `0x6A` | 106 |
| `+` | `0x2B` | 43 | `K` | `0x4B` | 75 | `k` | `0x6B` | 107 |
| `,` | `0x2C` | 44 | `L` | `0x4C` | 76 | `l` | `0x6C` | 108 |
| `-` | `0x2D` | 45 | `M` | `0x4D` | 77 | `m` | `0x6D` | 109 |
| `.` | `0x2E` | 46 | `N` | `0x4E` | 78 | `n` | `0x6E` | 110 |
| `/` | `0x2F` | 47 | `O` | `0x4F` | 79 | `o` | `0x6F` | 111 |
| `0` | `0x30` | 48 | `P` | `0x50` | 80 | `p` | `0x70` | 112 |
| `1` | `0x31` | 49 | `Q` | `0x51` | 81 | `q` | `0x71` | 113 |
| `2` | `0x32` | 50 | `R` | `0x52` | 82 | `r` | `0x72` | 114 |
| `3` | `0x33` | 51 | `S` | `0x53` | 83 | `s` | `0x73` | 115 |
| `4` | `0x34` | 52 | `T` | `0x54` | 84 | `t` | `0x74` | 116 |
| `5` | `0x35` | 53 | `U` | `0x55` | 85 | `u` | `0x75` | 117 |
| `6` | `0x36` | 54 | `V` | `0x56` | 86 | `v` | `0x76` | 118 |
| `7` | `0x37` | 55 | `W` | `0x57` | 87 | `w` | `0x77` | 119 |
| `8` | `0x38` | 56 | `X` | `0x58` | 88 | `x` | `0x78` | 120 |
| `9` | `0x39` | 57 | `Y` | `0x59` | 89 | `y` | `0x79` | 121 |
| `:` | `0x3A` | 58 | `Z` | `0x5A` | 90 | `z` | `0x7A` | 122 |
| `;` | `0x3B` | 59 | `[` | `0x5B` | 91 | `{` | `0x7B` | 123 |
| `<` | `0x3C` | 60 | `\` | `0x5C` | 92 | `\|` | `0x7C` | 124 |
| `=` | `0x3D` | 61 | `]` | `0x5D` | 93 | `}` | `0x7D` | 125 |
| `>` | `0x3E` | 62 | `^` | `0x5E` | 94 | `~` | `0x7E` | 126 |
| `?` | `0x3F` | 63 | `_` | `0x5F` | 95 | `Delete` | `0x7F` | 127 |

#### Why Extended Code Pages and UTF Encodings Cause Terminal Glitches

Code page standards can quickly become inconsistent in real-world development. Because standard ASCII-67 is only a 7-bit encoding (`0` through `127`), different regional and vendor standards repurpose the upper 8-bit values (`128` through `255`) to add extra symbols and accented letters. Today, there are [hundreds of incompatible code pages](https://en.wikipedia.org/wiki/Code_page) tied to specific vendors, languages, regions, and operating systems.

The introduction of Unicode encodings across 8-bit (**UTF-8**), 16-bit (**UTF-16**), and 32-bit (**UTF-32**) formats adds another layer of complexity when terminals attempt to decode raw byte streams. Legacy Microsoft Windows console hosts (such as older `cmd.exe` sessions) are notorious for mangling non-ASCII text because they default to legacy OEM or ANSI code pages (such as Code Page 437 or Windows-1252) unless explicitly switched to UTF-8 (`chcp 65001` or `SetConsoleOutputCP(CP_UTF8)`). While Linux, UNIX, and macOS terminals are not completely immune to locale mismatches, they generally default to UTF-8 and provide much cleaner out-of-the-box support for displaying and formatting Unicode text.

#### Windows Code Page Pitfalls (ISCII, Chinese, and Right-to-Left Scripts)

Converting between legacy regional code pages and modern Unicode displays is frequently unreliable in Windows terminal environments. For example, Microsoft's ISCII (Indian Script Code for Information Interchange) code pages often fail to render properly when mixed with standard console output:

* `57002`: Devanagari (Hindi, Marathi, Sanskrit, Konkani)
* `57003`: Bengali
* `57004`: Tamil
* `57005`: Telugu
* `57006`: Assamese
* `57007`: Odia
* `57008`: Kannada
* `57009`: Malayalam
* `57010`: Gujarati
* `57011`: Punjabi (Gurmukhi)

Font and glyph conversion becomes even more complex when working with Indic scripts and legacy transliteration tools, such as those documented on the [IIIT Hyderabad Font Conversion Resource](https://ltrc.iiit.ac.in/showfile.php?filename=downloads/FC-1.0/fc.html). Similar encoding limitations occur across Chinese and Arabic scripts. For example, Windows Code Page `936` (GBK) covers Simplified Chinese, while right-to-left (RTL) scripts like Arabic require bidirectional text shaping that basic terminal renderers struggle to display.

Compiling and running the following UTF-8 example in a modern terminal (such as Windows Terminal, PowerShell, or a Linux terminal) should display most of these multi-language strings properly, provided a Unicode-capable font is active. Note that some web-based text editors (including certain versions of GitHub's online editor) may struggle to render right-to-left Arabic glyphs inline alongside left-to-right C syntax.

#### Example 23: Outputting UTF-8 Glyphs for Different Languages

This program demonstrates how to store UTF-8 encoded strings for multiple languages inside `c8` character arrays and output them to the console.

1. Include `<stdio.h>` for console output functions (`puts` and `printf`).
2. Use `typedef` to define custom fixed-width type names (`c8` and `s32`).
3. Set up the `main` function using the `s32` return type.
4. Declare `c8` character arrays containing UTF-8 text in English, Punjabi, Arabic, Kannada, and Japanese.
5. Call `puts` and `printf` to display each UTF-8 string on its own line.

```c
#include <stdio.h>                             // Provides access to standard console output functions (puts, printf).

typedef char c8;                               // Create an alias named c8 for char (8-bit character byte).
typedef int  s32;                              // Create an alias named s32 for signed int (32-bit signed integer).

s32 main() {                                   // Define the main program entry point returning a 32-bit signed integer.
  c8 utf8English [] = "Hello World!";          // Store standard ASCII text (1 byte per character).
  c8 utf8Punjabi [] = "ਸਤਿ ਸ੍ਰੀ ਅਕਾਲ ਦੁਨਿਆ!";    // Store UTF-8 Punjabi (Gurmukhi script, multi-byte characters).
  c8 utf8Arabic  [] = "هيلو، دنيا!";           // Store UTF-8 Arabic (right-to-left script, multi-byte characters).
  c8 utf8Kannada [] = "ಹಲೋ, ವರ್ಲ್ಡ್!";          // Store UTF-8 Kannada (Indic script, multi-byte characters).
  c8 utf8Japanese[] = "こんにちは世界!";         // Store UTF-8 Japanese (Hiragana and Kanji, multi-byte characters).

  puts("UTF-8 Strings:");                      // Print header text followed by an automatic newline.
  printf("%s\n", utf8English);                 // Output the English string.
  printf("%s\n", utf8Punjabi);                 // Output the Punjabi string.
  printf("%s\n", utf8Arabic);                  // Output the Arabic string.
  printf("%s\n", utf8Kannada);                 // Output the Kannada string.
  printf("%s\n", utf8Japanese);                // Output the Japanese string.

  return 0;                                    // Return 0 to signal successful program termination.
}
```

**Generated Output:**

```text
UTF-8 Strings:
Hello World!
ਸਤਿ ਸ੍ਰੀ ਅਕਾਲ ਦੁਨਿਆ!
هيلو، دنيا!
ಹಲೋ, ವರ್ಲ್ಡ್!
こんにちは世界!
```

#### Beyond Encoding: Glyph Shaping, Bidirectional Text, and Font Rendering Limits

Even when you switch Windows Terminal (from the Microsoft Store) to Code Page `65001`, spacing and complex glyph rendering can still break down. Basic text editors such as classic Windows Notepad cannot reliably render right-to-left (RTL) scripts like Arabic in the proper reading direction, and they provide minimal layout support for complex non-Latin writing systems.

If your terminal displays mojibake or garbled sequences such as `Σ╜áσÑ╜` (which happens when UTF-8 bytes are misinterpreted under legacy Code Page `437`), run the following command in your terminal to switch the active console output code page to UTF-8, and then execute your program again:

```text
chcp 65001
```

This chaos exists because engineers have been trying to standardize character encodings, font metrics, and text shaping since the dawn of computing, and the problem remains far from solved. While modern web browsers contain massive text-shaping engines (such as HarfBuzz) capable of rendering complex Unicode scripts properly, console terminals and lightweight applications rarely include that level of layout support. In systems programming, it is generally the programmer's responsibility to configure the terminal or execution environment at startup and restore its original state when the program exits.

It is possible to set the console code page programmatically from inside your C code on Windows. However, doing so requires calling operating system APIs or dynamically loading system libraries (`DLL` files) and resolving function addresses at runtime. Since we have only briefly introduced function pointers so far, we will save operating system API calls and dynamic library loading for a later chapter.

Even high-end game engines struggle with complex script shaping and glyph spacing. While developing *The Witness*, programmer Jonathan Blow documented how difficult it is to visually balance spacing for non-Latin scripts, as seen in [The Witness Arabic glyph spacing screenshot](http://the-witness.net/news/wp-content/uploads/2015/12/Arabic.png). Individual glyphs can appear too close together or too far apart, creating awkward visual gaps and broken ligatures that require complex bidirectional shaping algorithms to correct. Modern console terminals cannot handle this level of typography either. Despite nearly six decades of work since ASCII-67 was standardized, software engineering still lacks a simple, universal solution for rendering every human writing system cleanly.

Any programmer who has spent time trying to display, shape, and manage Unicode text across platforms usually ends up with four things:

1. A very large savings fund in their swear jar.
2. Noticeably more grey hair.
3. Years taken off their life from debugging stress.
4. Unanswered questions about how to build a clean solution that works across all written languages.

Game engines face similar bottlenecks. Unreal Engine 4 lacked a native bidirectional shaping pipeline capable of rendering Arabic properly without third-party plugins, and even the latest releases of Unreal Engine 5 have still not resolved these underlying text-rendering pipeline limitations. Importing custom fonts for 3D Text Render actors continues to produce distance-field artifacts, clipping on italicized glyphs, and broken script shaping, as shown in this [Unreal Engine 5 Custom Font Text Render Tutorial](https://youtube.com).

Working around these limitations usually requires bypassing console terminals altogether and building custom rendering pipelines on top of raster, vector, TrueType (`TTF`), or OpenType (`OTF`) font engines. With that real-world context established, let us return to the basics of C console output. We will revisit glyph rendering techniques later when we explore graphics programming.

[Return to Index](#index)

#### Example 24: Using `printf` with Hexadecimal Specifiers (`%x` and `%llx`)

This program demonstrates how to display integer variables in hexadecimal (base-16) format using `%x` and `%llx`, and explains how sign extension and leading-zero suppression affect the output.

1. Define `__USE_MINGW_ANSI_STDIO` and include `<stdio.h>` for portable formatted output across Linux GCC and Windows MinGW.
2. Use `typedef` to define custom fixed-width integer type names (`c8`, `s8`, `u8`, `s16`, `u16`, `s32`, `u32`, `s64`, and `u64`).
3. Set up the `main` function using the `s32` return type.
4. Declare and initialize signed and unsigned integer variables across 8-bit, 16-bit, 32-bit, and 64-bit widths using proper literal suffixes (`LL` and `ULL`).
5. Call `printf` with `%x` (for up to 32-bit integers) and `%llx` (for 64-bit integers) to inspect their underlying hexadecimal representations.

```c
#define __USE_MINGW_ANSI_STDIO 1               // Enable standard C99+ format specifiers (%llx, %llX) on Windows MinGW.
#include <stdio.h>                             // Provides access to standard console output functions (printf).

// Create fixed-width typedef aliases for character and integer types.
typedef char               c8;                 // 8-bit character type.
typedef signed char        s8;                 // 8-bit signed integer.
typedef unsigned char      u8;                 // 8-bit unsigned integer.
typedef short              s16;                // 16-bit signed integer.
typedef unsigned short     u16;                // 16-bit unsigned integer.
typedef int                s32;                // 32-bit signed integer.
typedef unsigned int       u32;                // 32-bit unsigned integer.
typedef long long          s64;                // 64-bit signed integer.
typedef unsigned long long u64;                // 64-bit unsigned integer.

s32 main() {                                   // Define the main program entry point returning a 32-bit signed integer.
  // Variable declarations follow the pattern: [data type] [name] = [initial value];
  c8  cFoo  = 'A';                             // 8-bit character initialized to 'A' (decimal 65, hex 0x41).
  s8  sFoo  = -120;                            // Signed 8-bit integer initialized to -120 (two's complement 0x88).
  u8  uFoo  = 128;                             // Unsigned 8-bit integer initialized to 128 (hex 0x80).
  s16 sBar  = -27543;                          // Signed 16-bit integer initialized to -27,543 (two's complement 0x9469).
  u16 uBar  = 98;                              // Unsigned 16-bit integer initialized to 98 (hex 0x62).
  s32 sBaz  = -1676352;                        // Signed 32-bit integer initialized to -1,676,352 (hex 0xffe66bc0).
  u32 uBaz  = 'C';                             // Unsigned 32-bit integer initialized to 'C' (decimal 67, hex 0x43).
  s64 sThud = -38131823283338LL;               // Signed 64-bit integer with mandatory LL suffix.
  u64 uThud = 14710131619ULL;                  // Unsigned 64-bit integer with mandatory ULL suffix.

  // Hexadecimal specifiers work only with integer types (never floating-point numbers).
  // Use %x and %llx for lowercase hex digits (a-f), or %X and %llX for uppercase hex digits (A-F).
  // Note: %x reads a 32-bit unsigned int and suppresses leading zeros by default.
  // Negative signed values are sign-extended to 32 bits during variadic argument promotion.
  printf("cFoo  [%%x]   = %x\n", cFoo);        // Promotes to 32-bit int 0x00000041; suppresses leading zeros -> 41.
  printf("sFoo  [%%x]   = %x\n", sFoo);        // Sign-extends negative 8-bit -120 to 32-bit 0xffffff88 -> ffffff88.
  printf("uFoo  [%%x]   = %x\n", uFoo);        // Zero-extends 128 to 0x00000080; suppresses leading zeros -> 80.
  printf("sBar  [%%x]   = %x\n", sBar);        // Sign-extends negative 16-bit -27,543 to 32-bit 0xffff9469 -> ffff9469.
  printf("uBar  [%%x]   = %x\n", uBar);        // Zero-extends 98 to 0x00000062; suppresses leading zeros -> 62.
  printf("sBaz  [%%x]   = %x\n", sBaz);        // Prints full 32-bit two's complement representation -> ffe66bc0.
  printf("uBaz  [%%x]   = %x\n", uBaz);        // Zero-extends 67 to 0x00000043; suppresses leading zeros -> 43.
  printf("sThud [%%llx] = %llx\n", sThud);     // Prints full 64-bit two's complement hex -> ffffdd51be37f376.
  printf("uThud [%%llx] = %llx\n", uThud);     // Prints 64-bit unsigned hex without leading zeros -> 36ccacba3.

  return 0;                                    // Return 0 to signal successful program termination.
}
```

**Generated Output:**

```text
cFoo  [%x]   = 41
sFoo  [%x]   = ffffff88
uFoo  [%x]   = 80
sBar  [%x]   = ffff9469
uBar  [%x]   = 62
sBaz  [%x]   = ffe66bc0
uBaz  [%x]   = 43
sThud [%llx] = ffffdd51be37f376
uThud [%llx] = 36ccacba3
```

> [!NOTE]
> **Why Negative Numbers Print Leading `ff` Bytes in Hex (`ffffff88`):**
> In C, computers store negative signed integers using **two's complement** binary representation, where the highest bit (the sign bit) is set to `1`. When you pass a negative `s8` (`-120`, or `0x88`) or `s16` (`-27,543`, or `0x9469`) to `printf`, C automatically promotes it to a 32-bit `int` by filling all upper bits with `1`s (`0xffffff88` and `0xffff9469`) so its negative value is preserved. When `%x` displays those 32 bits as unsigned hexadecimal, those filled upper `1` bits appear as leading `ff` bytes. If you only want to view the raw 8-bit or 16-bit hex value without sign extension, use `%hhx` (for 8-bit) or `%hx` (for 16-bit).

[Return to Index](#index)

#### Example 25: Displaying Union Members

This program demonstrates how to overlay an anonymous `struct` with a contiguous array inside a `union`, initialize its fields safely by name, and display the shared data using both array indices and member names.

1. Include `<stdio.h>` for console output functions (`printf`).
2. Use `typedef` to define the custom fixed-width type name `s32`.
3. Define a `union` named `T_UnionTest` containing an anonymous `struct` with four `s32` members overlaid by a four-element `s32` array.
4. Set up the `main` function using the `s32` return type.
5. Declare a `T_UnionTest` variable named `foo`, initialize its named members explicitly, and print the values using both `foo.array` and direct member names.

```c
#include <stdio.h>                             // Provides access to standard console output functions (printf).

typedef int s32;                               // Create an alias named s32 for signed int (32-bit signed integer).

typedef union {                                // Begin defining a custom union to overlay struct fields with an array.
  // Embedding an anonymous struct inside this union maps each field sequentially onto array[0..3].
  struct {                                     // Anonymous struct defining named views for the 16-byte memory block.
    s32 state;                                 // Maps directly to array[0] (bytes 0 through 3).
    s32 active;                                // Maps directly to array[1] (bytes 4 through 7).
    s32 amount;                                // Maps directly to array[2] (bytes 8 through 11).
    s32 frameNo;                               // Maps directly to array[3] (bytes 12 through 15).
  };                                           // All four fields occupy contiguous 32-bit slots in memory.

  s32 array[4];                                // Overlays the exact same four 32-bit slots for loop iteration.
} T_UnionTest;                                 // Assign the user-defined type name T_UnionTest to the union.

s32 main() {                                   // Define the main program entry point returning a 32-bit signed integer.
  // Avoid initializing via .array = { 1, 2, 3, 4 }, which hides field meanings behind positional indices.
  // Initializing by explicit member names keeps your code self-documenting and safe during refactoring.
  T_UnionTest foo = {                          // Declare foo and initialize each anonymous struct field by name.
    .state   = 1,                              // Sets state (and array[0]) to 1.
    .active  = 2,                              // Sets active (and array[1]) to 2.
    .amount  = 3,                              // Sets amount (and array[2]) to 3.
    .frameNo = 4                               // Sets frameNo (and array[3]) to 4.
  };

  printf("%d %d %d %d\n", foo.array[0], foo.array[1], foo.array[2], foo.array[3]);
  printf("%d %d %d %d\n", foo.state, foo.active, foo.amount, foo.frameNo);

  return 0;                                    // Return 0 to signal successful program termination.
}
```

**Generated Output:**

```text
1 2 3 4
1 2 3 4
```

> [!NOTE]
> **Why Struct-and-Array Unions Eliminate Enum Index Overhead:**
> Overlaying an anonymous `struct` with a matching array lets you access fields by clear, readable names (`foo.state`, `foo.active`) during normal logic while still iterating over `foo.array[i]` in loops, serialization routines, or math operations. This avoids the need for separate `enum` index constants. However, always be mindful that reordering fields inside the anonymous `struct` changes their corresponding `array[index]` positions. Always initialize the union using explicit designated field names (`.state = 1`) rather than positional array values so field refactoring never silently scrambles your data.

[Return to Index](#index)

### Format Modifiers

Now that you understand the core `printf` format specifiers, we can examine **format modifiers**. Modifiers are optional flags and numbers placed between the `%` symbol and the type specifier character. They control text alignment (left or right justification), minimum column width, padding characters, and the number of decimal places displayed for floating-point values.

The complete structure of a modified `printf` format specifier follows this pattern:

```text
%[A][B][C][D]
```

* **`[A]` Alignment Flag (Optional):** Use `-` to left-justify the output within its field width. By default, `printf` right-justifies all output.
* **`[B]` Zero-Padding Flag (Optional) [1]:** Use `0` to pad numeric output with leading zeros instead of spaces when a minimum field width is specified.
* **`[C]` Field Width and Precision (Optional) [2]:** Use `width.precision` (where both values are positive integers). The first number sets the minimum total character width of the output column. The second number after the decimal point (`.`) sets the precision (number of digits after the decimal point for floating-point values).
* **`[D]` Base Format Specifier (Required):** Place your standard type specifier here (such as `d`, `u`, `x`, `f`, `c`, or `s`).

> [!NOTE]
> **Important Rules for Format Modifiers:**
> 1. **Padding Limitations (`[B]`):** Standard C `printf` always pads fields with spaces by default when a minimum width is given, and `0` is the only alternate padding flag supported natively. Zero-padding (`0`) is valid only for numeric specifiers (never `%c` or `%s`), and it is ignored if you also specify the `-` left-justification flag.
> 2. **Precision Behavior (`[C]`):** While `.precision` is used primarily to control decimal places on floating-point types (`f32`, `f64`, `f80`), it can also set the minimum number of digits for integers or the maximum number of characters printed for strings (`%s`).

Modifiers are much easier to understand when seen in action. In the examples below, we will isolate each modifier step by step to explore every remaining feature of `printf`.

[Return to Index](#index)

### C Output & Format Modification Examples

#### Example 26: Left Justification with `printf`

This basic program demonstrates how to apply the `-` left-justification flag to `printf` specifiers (`%-d` and `%-c`) across signed and unsigned 8-bit values.

1. Include `<stdio.h>` for console output functions (`printf`).
2. Use `typedef` to define custom fixed-width integer type names (`s8`, `u8`, and `s32`).
3. Set up the `main` function using the `s32` return type.
4. Declare and initialize signed (`s8`) and unsigned (`u8`) 8-bit variables with numeric and character values.
5. Call `printf` with `%-d` and `%-c` to observe how left-justification behaves when no minimum field width is specified.

```c
#include <stdio.h>                             // Provides access to standard console output functions (printf).

typedef signed char   s8;                      // Create an alias named s8 for signed char (8-bit signed integer).
typedef unsigned char u8;                      // Create an alias named u8 for unsigned char (8-bit unsigned integer).
typedef int           s32;                     // Create an alias named s32 for signed int (32-bit signed integer).

s32 main() {                                   // Define the main program entry point returning a 32-bit signed integer.
  s8 sFoo  = -120;                             // Signed 8-bit integer initialized to -120.
  s8 sBar  = 7;                                // Signed 8-bit integer initialized to 7 (ASCII BEL control character).
  s8 sBaz  = 115;                              // Signed 8-bit integer initialized to 115 (ASCII 's').
  s8 sThud = 'A';                              // Signed 8-bit integer initialized to 'A' (ASCII 65).

  u8 uFoo  = 0;                                // Unsigned 8-bit integer initialized to 0 (ASCII NUL control character).
  u8 uBar  = 17;                               // Unsigned 8-bit integer initialized to 17 (ASCII DC1 control character).
  u8 uBaz  = 247;                              // Unsigned 8-bit integer initialized to 247 (outside 7-bit ASCII).
  u8 uThud = 'A';                              // Unsigned 8-bit integer initialized to 'A' (ASCII 65).

  // Apply the '-' flag for left justification.
  // Without a minimum field width (such as %-6d), left justification produces no extra spaces.
  printf("sFoo  [%%-d] %-d\n", sFoo);          // Prints -120 as a signed decimal integer.
  printf("sBar  [%%-d] %-d\n", sBar);          // Prints 7 as a signed decimal integer.
  printf("sBaz  [%%-d] %-d\n", sBaz);          // Prints 115 as a signed decimal integer.
  printf("sThud [%%-d] %-d\n\n", sThud);       // Prints 65 (ASCII code for 'A') followed by a blank line.

  printf("uFoo  [%%-d] %-d\n", uFoo);          // Prints 0 (u8 promotes safely to signed int in printf).
  printf("uBar  [%%-d] %-d\n", uBar);          // Prints 17 as a decimal integer.
  printf("uBaz  [%%-d] %-d\n", uBaz);          // Prints 247 as a decimal integer.
  printf("uThud [%%-d] %-d\n\n", uThud);       // Prints 65 followed by a blank line.

  printf("sFoo  [%%-c] %-c\n", sFoo);          // Out-of-range negative byte (-120) renders as mojibake.
  printf("sBar  [%%-c] %-c\n", sBar);          // Outputs ASCII 7 (BEL), triggering a terminal beep or silent control code.
  printf("sBaz  [%%-c] %-c\n", sBaz);          // Outputs ASCII 115, displaying lowercase 's'.
  printf("sThud [%%-c] %-c\n\n", sThud);       // Outputs ASCII 65, displaying uppercase 'A'.

  printf("uFoo  [%%-c] %-c\n", uFoo);          // Outputs ASCII 0 (NUL), which displays nothing on screen.
  printf("uBar  [%%-c] %-c\n", uBar);          // Outputs ASCII 17 (DC1), a non-displayable control character.
  printf("uBaz  [%%-c] %-c\n", uBaz);          // Out-of-range byte (247) renders as mojibake in UTF-8 terminals.
  printf("uThud [%%-c] %-c\n\n", uThud);       // Outputs ASCII 65, displaying uppercase 'A'.

  return 0;                                    // Return 0 to signal successful program termination.
}
```

**Generated Output:**
```
sFoo  [%-d] -120
sBar  [%-d] 7
sBaz  [%-d] 115
sThud [%-d] 65

uFoo  [%-d] 0
uBar  [%-d] 17
uBaz  [%-d] 247
uThud [%-d] 65

sFoo  [%-c] �
sBar  [%-c] 
sBaz  [%-c] s
sThud [%-c] A

uFoo  [%-c] 
uBar  [%-c] 
uBaz  [%-c] �
uThud [%-c] A
```

> [!TIP]
> **Why `%-d` Looks Identical to `%d` Here:**
> The `-` flag tells `printf` to align text to the left edge of its allocated column. Because we have not specified a minimum column width yet (such as `%-6d`), `printf` shrinks the column to fit the exact width of the number, leaving no extra spaces on the right. In the upcoming examples, combining `-` with a field width will make left-justified column alignment clearly visible.


[Return to Index](#index)

#### Example 27: Zero Padding and Field Widths with `printf`

This program demonstrates how to combine the `0` zero-padding flag with a minimum field width (`%05d`) for numbers, and how space-padded field width (`%5c`) aligns character output.

1. Include `<stdio.h>` for console output functions (`printf`).
2. Use `typedef` to define custom fixed-width integer type names (`s8`, `u8`, and `s32`).
3. Set up the `main` function using the `s32` return type.
4. Declare and initialize signed (`s8`) and unsigned (`u8`) 8-bit variables with numeric and character values.
5. Call `printf` with `%05d` to pad numbers with leading zeros to a 5-character width, and `%5c` to right-align characters within a 5-character space-padded column.

```c
#include <stdio.h>                             // Provides access to standard console output functions (printf).

typedef signed char   s8;                      // Create an alias named s8 for signed char (8-bit signed integer).
typedef unsigned char u8;                      // Create an alias named u8 for unsigned char (8-bit unsigned integer).
typedef int           s32;                     // Create an alias named s32 for signed int (32-bit signed integer).

s32 main() {                                   // Define the main program entry point returning a 32-bit signed integer.
  s8 sFoo  = -120;                             // Signed 8-bit integer initialized to -120.
  s8 sBar  = 7;                                // Signed 8-bit integer initialized to 7 (ASCII BEL control character).
  s8 sBaz  = 115;                              // Signed 8-bit integer initialized to 115 (ASCII 's').
  s8 sThud = 'A';                              // Signed 8-bit integer initialized to 'A' (ASCII 65).

  u8 uFoo  = 0;                                // Unsigned 8-bit integer initialized to 0 (ASCII NUL control character).
  u8 uBar  = 17;                               // Unsigned 8-bit integer initialized to 17 (ASCII DC1 control character).
  u8 uBaz  = 247;                              // Unsigned 8-bit integer initialized to 247 (outside 7-bit ASCII).
  u8 uThud = 'A';                              // Unsigned 8-bit integer initialized to 'A' (ASCII 65).

  // Pad integer values with leading zeros up to a minimum width of 5 characters (%05d).
  // Note: For negative numbers, the minus sign '-' counts toward the 5-character total width.
  printf("sFoo  [%%05d] %05d\n", sFoo);        // Prints -0120 (minus sign + 1 leading zero + 3 digits = 5 chars).
  printf("sBar  [%%05d] %05d\n", sBar);        // Prints 00007 (4 leading zeros + 1 digit = 5 chars).
  printf("sBaz  [%%05d] %05d\n", sBaz);        // Prints 00115 (2 leading zeros + 3 digits = 5 chars).
  printf("sThud [%%05d] %05d\n\n", sThud);     // Prints 00065 followed by a blank line.

  printf("uFoo  [%%05d] %05d\n", uFoo);        // Prints 00000 (5 zeros total).
  printf("uBar  [%%05d] %05d\n", uBar);        // Prints 00017 (3 leading zeros + 2 digits = 5 chars).
  printf("uBaz  [%%05d] %05d\n", uBaz);        // Prints 00247 (2 leading zeros + 3 digits = 5 chars).
  printf("uThud [%%05d] %05d\n\n", uThud);     // Prints 00065 followed by a blank line.

  // Zero-padding (%05c) is not valid for %c; only space-based field width padding (%5c) is allowed.
  // By default, %5c right-justifies the character by placing 4 spaces before it.
  printf("sFoo  [%%5c] %5c\n", sFoo);          // Pads 4 spaces, then outputs -120 as mojibake.
  printf("sBar  [%%5c] %5c\n", sBar);          // Pads 4 spaces, then outputs ASCII 7 (BEL control character).
  printf("sBaz  [%%5c] %5c\n", sBaz);          // Pads 4 spaces, then displays 's' in column 5.
  printf("sThud [%%5c] %5c\n\n", sThud);       // Pads 4 spaces, then displays 'A' in column 5.

  printf("uFoo  [%%5c] %5c\n", uFoo);          // Pads 4 spaces, then outputs ASCII 0 (NUL control character).
  printf("uBar  [%%5c] %5c\n", uBar);          // Pads 4 spaces, then outputs ASCII 17 (DC1 control character).
  printf("uBaz  [%%5c] %5c\n", uBaz);          // Pads 4 spaces, then outputs 247 as mojibake.
  printf("uThud [%%5c] %5c\n\n", uThud);       // Pads 4 spaces, then displays 'A' in column 5.

  return 0;                                    // Return 0 to signal successful program termination.
}
```

**Generated Output:**

```text
sFoo  [%05d] -0120
sBar  [%05d] 00007
sBaz  [%05d] 00115
sThud [%05d] 00065

uFoo  [%05d] 00000
uBar  [%05d] 00017
uBaz  [%05d] 00247
uThud [%05d] 00065

sFoo  [%5c]     
sBar  [%5c]     
sBaz  [%5c]     s
sThud [%5c]     A

uFoo  [%5c]     
uBar  [%5c]     
uBaz  [%5c]     
uThud [%5c]     A
```

[Return to Index](#index)

#### Example 28: Side Effects Using `printf` `%x` with Signed Numbers

This program demonstrates how combining zero-padding with hexadecimal specifiers (`%05x` and `%05X`) behaves across signed and unsigned 8-bit values, and highlights the sign-extension side effect on negative numbers.

1. Include `<stdio.h>` for console output functions (`printf`).
2. Use `typedef` to define custom fixed-width integer type names (`c8`, `s8`, `u8`, and `s32`).
3. Set up the `main` function using the `s32` return type.
4. Declare and initialize character (`c8`), signed (`s8`), and unsigned (`u8`) 8-bit variables.
5. Call `printf` with `%05x` (lowercase hex) and `%05X` (uppercase hex) to observe how positive values zero-pad to 5 characters while negative values expand to 8 characters (`ffffff88`).

```c
#include <stdio.h>                             // Provides access to standard console output functions (printf).

typedef char          c8;                      // Create an alias named c8 for char (8-bit character type).
typedef signed char   s8;                      // Create an alias named s8 for signed char (8-bit signed integer).
typedef unsigned char u8;                      // Create an alias named u8 for unsigned char (8-bit unsigned integer).
typedef int           s32;                     // Create an alias named s32 for signed int (32-bit signed integer).

s32 main() {                                   // Define the main program entry point returning a 32-bit signed integer.
  c8 thud = 'A';                               // 8-bit character initialized to 'A' (decimal 65, hex 0x41).

  s8 sFoo = -120;                              // Signed 8-bit integer initialized to -120 (two's complement 0x88).
  s8 sBar = 7;                                 // Signed 8-bit integer initialized to 7 (hex 0x07).
  s8 sBaz = 115;                               // Signed 8-bit integer initialized to 115 (hex 0x73).

  u8 uFoo = 0;                                 // Unsigned 8-bit integer initialized to 0 (hex 0x00).
  u8 uBar = 17;                                // Unsigned 8-bit integer initialized to 17 (hex 0x11).
  u8 uBaz = 247;                               // Unsigned 8-bit integer initialized to 247 (hex 0xf7).

  // Pad hexadecimal output with leading zeros to a minimum width of 5 characters (%05x).
  // Caution: Passing negative signed integers to %x causes C to sign-extend s8 to a 32-bit int.
  // As a result, -120 (0x88) expands to 0xffffff88 (8 characters wide), overflowing the 5-character width.
  printf("thud  [%%05x] %05x\n\n", thud);      // Prints 00041 (3 leading zeros + 41 = 5 chars) plus a blank line.

  printf("sFoo  [%%05x] %05x\n", sFoo);        // Prints ffffff88 (sign-extended to 32 bits; exceeds 5-char width).
  printf("sBar  [%%05x] %05x\n", sBar);        // Prints 00007 (4 leading zeros + 7 = 5 chars).
  printf("sBaz  [%%05x] %05x\n\n", sBaz);      // Prints 00073 (3 leading zeros + 73 = 5 chars) plus a blank line.

  printf("uFoo  [%%05x] %05x\n", uFoo);        // Prints 00000 (5 zeros total).
  printf("uBar  [%%05x] %05x\n", uBar);        // Prints 00011 (3 leading zeros + 11 = 5 chars).
  printf("uBaz  [%%05x] %05x\n\n", uBaz);      // Prints 000f7 (3 leading zeros + f7 = 5 chars) plus a blank line.

  // Switching from %05x to %05X outputs uppercase hex digits (A through F) with identical padding rules.
  printf("thud  [%%05X] %05X\n\n", thud);      // Prints 00041 followed by a blank line.

  printf("sFoo  [%%05X] %05X\n", sFoo);        // Prints FFFFFF88 in uppercase hex.
  printf("sBar  [%%05X] %05X\n", sBar);        // Prints 00007.
  printf("sBaz  [%%05X] %05X\n\n", sBaz);      // Prints 00073 followed by a blank line.

  printf("uFoo  [%%05X] %05X\n", uFoo);        // Prints 00000.
  printf("uBar  [%%05X] %05X\n", uBar);        // Prints 00011.
  printf("uBaz  [%%05X] %05X\n\n", uBaz);      // Prints 000F7 followed by a blank line.

  return 0;                                    // Return 0 to signal successful program termination.
}
```

**Generated Output:**

```text
thud  [%05x] 00041

sFoo  [%05x] ffffff88
sBar  [%05x] 00007
sBaz  [%05x] 00073

uFoo  [%05x] 00000
uBar  [%05x] 00011
uBaz  [%05x] 000f7

thud  [%05X] 00041

sFoo  [%05X] FFFFFF88
sBar  [%05X] 00007
sBaz  [%05X] 00073

uFoo  [%05X] 00000
uBar  [%05X] 00011
uBaz  [%05X] 000F7
```

> [!TIP]
> **How to Inspect Only a Single Byte (`%02hhx`) Without Sign Extension:**
> Notice that minimum field widths in `printf` (such as `%05x`) never truncate a number that is wider than 5 characters. Because `sFoo` (`-120`) sign-extends to 8 hex digits (`ffffff88`), `printf` expands the field to show all 8 digits. If you are inspecting raw memory bytes and want to display strictly the lower 8 bits of an `s8` or `u8` variable without `ffffff` sign extension, use the `hh` length modifier (`%02hhx` or `%02hhX`), which prints `-120` cleanly as `88`.

[Return to Index](#index)

#### Example 29: Formatting Floating-Point Types with `printf`

This program demonstrates how to control field width, decimal precision, and left-versus-right alignment for 32-bit floating-point values (`f32`), while illustrating binary approximation errors in IEEE 754 single-precision floats.

1. Include `<stdio.h>` for console output functions (`printf`).
2. Use `typedef` to define custom fixed-width type names (`s32` and `f32`).
3. Set up the `main` function using the `s32` return type.
4. Declare and initialize `f32` variables using the mandatory `F` literal suffix so constants are stored as 32-bit `float` values rather than 64-bit `double` values.
5. Call `printf` with `%-f`, `%-.10f`, `%-9.2f`, and `%9.2f` to compare precision rounding and column alignment.

```c
#include <stdio.h>                                 // Provides access to standard console output functions (printf).

typedef int   s32;                                 // Create an alias named s32 for signed int (32-bit signed integer).
typedef float f32;                                 // Create an alias named f32 for float (32-bit floating-point number).

s32 main() {                                       // Define the main program entry point returning a 32-bit signed integer.
  // Decimal floating-point literals without a suffix default to 64-bit double in C.
  // Append the 'F' suffix to store constants directly as 32-bit floats.
  // Because 32-bit floats only hold about 6 to 7 significant decimal digits of precision,
  // values beyond that limit experience binary rounding drift.
  f32 f32Foo  = 10.2F;                             // Cannot be represented exactly in binary; stores ~10.1999998093.
  f32 f32Bar  = 0.123456F;                         // Stores ~0.1234560013 in 32-bit IEEE 754 format.
  f32 f32Baz  = 123456.0123456F;                   // Large integer part consumes precision bits; rounds to 123456.015625.
  f32 f32Thud = 3.14159265358979323846F;           // Truncates PI after ~7 significant digits; stores ~3.1415927410.

  // Default precision (%-f) rounds output to 6 decimal places.
  printf("f32Foo  [%%-f] %-f\n", f32Foo);          // Prints 10.200000 (6-digit rounding hides the binary drift).
  printf("f32Bar  [%%-f] %-f\n", f32Bar);          // Prints 0.123456.
  printf("f32Baz  [%%-f] %-f\n", f32Baz);          // Prints 123456.015625 (precision loss is already visible).
  printf("f32Thud [%%-f] %-f\n\n", f32Thud);       // Prints 3.141593 followed by a blank line.

  // Increasing precision to 10 decimal places (%-.10f) exposes the underlying binary approximation errors.
  printf("f32Foo  [%%-.10f] %-.10f\n", f32Foo);    // Prints 10.1999998093.
  printf("f32Bar  [%%-.10f] %-.10f\n", f32Bar);    // Prints 0.1234560013.
  printf("f32Baz  [%%-.10f] %-.10f\n", f32Baz);    // Prints 123456.0156250000.
  printf("f32Thud [%%-.10f] %-.10f\n\n", f32Thud); // Prints 3.1415927410 followed by a blank line.

  // Combine '-' left justification with a 9-character column width and 2 decimal places (%-9.2f).
  // Trailing spaces pad the right side up to 9 characters; left justification disables leading-zero padding.
  printf("f32Foo  [%%-9.2f] %-9.2f\n", f32Foo);    // Prints "10.20    " (5 chars + 4 trailing spaces = 9 chars).
  printf("f32Bar  [%%-9.2f] %-9.2f\n", f32Bar);    // Prints "0.12     " (4 chars + 5 trailing spaces = 9 chars).
  printf("f32Baz  [%%-9.2f] %-9.2f\n", f32Baz);    // Prints "123456.02" (fills all 9 characters with no extra spaces).
  printf("f32Thud [%%-9.2f] %-9.2f\n\n", f32Thud); // Prints "3.14     " followed by a blank line.

  // Omit '-' to use standard right justification within a 9-character column (%9.2f).
  // Notice how all decimal points align vertically in the same column.
  printf("f32Foo  [%%9.2f] %9.2f\n", f32Foo);      // Prints "    10.20" (4 leading spaces + 5 chars = 9 chars).
  printf("f32Bar  [%%9.2f] %9.2f\n", f32Bar);      // Prints "     0.12" (5 leading spaces + 4 chars = 9 chars).
  printf("f32Baz  [%%9.2f] %9.2f\n", f32Baz);      // Prints "123456.02" (9 chars total).
  printf("f32Thud [%%9.2f] %9.2f\n", f32Thud);     // Prints "     3.14" (5 leading spaces + 4 chars = 9 chars).

  return 0;                                        // Return 0 to signal successful program termination.
}
```

**Generated Output:**

```text
f32Foo  [%-f] 10.200000
f32Bar  [%-f] 0.123456
f32Baz  [%-f] 123456.015625
f32Thud [%-f] 3.141593

f32Foo  [%-.10f] 10.1999998093
f32Bar  [%-.10f] 0.1234560013
f32Baz  [%-.10f] 123456.0156250000
f32Thud [%-.10f] 3.1415927410

f32Foo  [%-9.2f] 10.20    
f32Bar  [%-9.2f] 0.12     
f32Baz  [%-9.2f] 123456.02
f32Thud [%-9.2f] 3.14     

f32Foo  [%9.2f]     10.20
f32Bar  [%9.2f]      0.12
f32Baz  [%9.2f] 123456.02
f32Thud [%9.2f]      3.14
```

> [!NOTE]
> **Why `f32Baz` (`123456.0123456F`) Loses Fractional Accuracy:**
> A 32-bit `float` (`f32`) has a fixed 24-bit significand (mantissa), which gives it roughly **6 to 7 total significant digits** across the entire number, rather than 6 digits after the decimal point. Because the integer portion (`123456`) already uses up 6 significant digits, almost no precision bits remain for the fractional portion, causing `.0123456` to round to `.015625`. Whenever you need higher precision or larger numbers without rounding drift, use `f64` (`double`), which provides 53 significand bits (roughly 15 to 17 significant decimal digits).

[Return to Index](#index)

#### Example 30: Formatting `double` Floating-Point Types with `printf`

This program demonstrates how to format 64-bit double-precision floating-point values (`f64`) using field width, precision, and alignment modifiers, and shows where binary approximation drift appears at 25 decimal places.

1. Include `<stdio.h>` for console output functions (`printf`).
2. Use `typedef` to define custom fixed-width type names (`s32` and `f64`).
3. Set up the `main` function using the `s32` return type.
4. Declare and initialize `f64` variables without a literal suffix, since unsuffixed decimal constants default to `double` in C.
5. Call `printf` with `%-lf`, `%-.25lf`, `%-9.2lf`, and `%9.2lf` to compare precision and column alignment against 32-bit `f32` values.

```c
#include <stdio.h>                                   // Provides access to standard console output functions (printf).

typedef int    s32;                                  // Create an alias named s32 for signed int (32-bit signed integer).
typedef double f64;                                  // Create an alias named f64 for double (64-bit floating-point number).

s32 main() {                                         // Define the main program entry point returning a 32-bit signed integer.
  // Decimal literals without a suffix default to 64-bit double in C.
  // Because f64 provides 53 significand bits (~15 to 17 significant decimal digits),
  // it preserves far more precision than f32, though binary approximation still occurs.
  f64 f64Foo  = 10.2;                                // Stores ~10.1999999999999992894572642 in 64-bit IEEE 754 format.
  f64 f64Bar  = 0.123456;                            // Stores ~0.1234559999999999962971842.
  f64 f64Baz  = 123456.0123456;                      // Preserves all 13 input digits accurately (unlike f32 in Example 29).
  f64 f64Thud = 3.14159265358979323846;              // Preserves PI accurately to 16 significant digits (3.141592653589793).

  // Default precision (%-lf) rounds output to 6 decimal places.
  printf("f64Foo  [%%-lf] %-lf\n", f64Foo);          // Prints 10.200000.
  printf("f64Bar  [%%-lf] %-lf\n", f64Bar);          // Prints 0.123456.
  printf("f64Baz  [%%-lf] %-lf\n", f64Baz);          // Prints 123456.012346 (notice .012346 vs. f32's .015625).
  printf("f64Thud [%%-lf] %-lf\n\n", f64Thud);       // Prints 3.141593 followed by a blank line.

  // Expanding precision to 25 decimal places (%-.25lf) reveals where 64-bit binary approximation begins.
  printf("f64Foo  [%%-.25lf] %-.25lf\n", f64Foo);    // Prints 10.1999999999999992894572642.
  printf("f64Bar  [%%-.25lf] %-.25lf\n", f64Bar);    // Prints 0.1234559999999999962971842.
  printf("f64Baz  [%%-.25lf] %-.25lf\n", f64Baz);    // Prints 123456.0123456000001169741153717.
  printf("f64Thud [%%-.25lf] %-.25lf\n\n", f64Thud); // Prints 3.1415926535897931159979635 plus a blank line.

  // Combine '-' left justification with a 9-character column width and 2 decimal places (%-9.2lf).
  // Trailing spaces pad the right side up to 9 characters.
  printf("f64Foo  [%%-9.2lf] %-9.2lf\n", f64Foo);    // Prints "10.20    " (5 chars + 4 trailing spaces = 9 chars).
  printf("f64Bar  [%%-9.2lf] %-9.2lf\n", f64Bar);    // Prints "0.12     " (4 chars + 5 trailing spaces = 9 chars).
  printf("f64Baz  [%%-9.2lf] %-9.2lf\n", f64Baz);    // Prints "123456.01" (9 chars total; rounds .0123456 down).
  printf("f64Thud [%%-9.2lf] %-9.2lf\n\n", f64Thud); // Prints "3.14     " followed by a blank line.

  // Omit '-' to use standard right justification within a 9-character column (%9.2lf).
  printf("f64Foo  [%%9.2lf] %9.2lf\n", f64Foo);      // Prints "    10.20" (4 leading spaces + 5 chars = 9 chars).
  printf("f64Bar  [%%9.2lf] %9.2lf\n", f64Bar);      // Prints "     0.12" (5 leading spaces + 4 chars = 9 chars).
  printf("f64Baz  [%%9.2lf] %9.2lf\n", f64Baz);      // Prints "123456.01" (9 chars total).
  printf("f64Thud [%%9.2lf] %9.2lf\n", f64Thud);     // Prints "     3.14" (5 leading spaces + 4 chars = 9 chars).

  return 0;                                          // Return 0 to signal successful program termination.
}
```

**Generated Output:**

```text
f64Foo  [%-lf] 10.200000
f64Bar  [%-lf] 0.123456
f64Baz  [%-lf] 123456.012346
f64Thud [%-lf] 3.141593

f64Foo  [%-.25lf] 10.1999999999999992894572642
f64Bar  [%-.25lf] 0.1234559999999999962971842
f64Baz  [%-.25lf] 123456.0123456000001169741153717
f64Thud [%-.25lf] 3.1415926535897931159979635

f64Foo  [%-9.2lf] 10.20    
f64Bar  [%-9.2lf] 0.12     
f64Baz  [%-9.2lf] 123456.01
f64Thud [%-9.2lf] 3.14     

f64Foo  [%9.2lf]     10.20
f64Bar  [%9.2lf]      0.12
f64Baz  [%9.2lf] 123456.01
f64Thud [%9.2lf]      3.14
```

> [!NOTE]
> **Comparing `f64` Precision and `%lf` vs. `%f` in `printf`:**
> * **More Significant Digits (`f64` vs. `f32`):** Notice how `f64Baz` (`123456.0123456`) preserves all 13 digits accurately (`123456.012345600000116...`), whereas `f32Baz` in Example 29 lost accuracy after 7 digits (`123456.015625`). Similarly, `f64Baz` rounds `.0123456` to `123456.01` under `%9.2lf`, whereas `f32Baz` rounded `.015625` up to `123456.02`.
> * **`%lf` vs. `%f` in `printf`:** Starting in C99, `printf` accepts both `%f` and `%lf` interchangeably for `double` values (the `l` length modifier is ignored by `printf` because `float` automatically promotes to `double`). Using `%lf` in your code can serve as a helpful visual reminder for human readers that the variable is a 64-bit `f64` (`double`), while keeping in mind that `%lf` is strictly mandatory when reading a `double` with `scanf`.

[Return to Index](#index)

#### Example 31: Formatting `long double` Floating-Point Types with `printf`

This final console output example demonstrates how to format extended-precision floating-point values (`f80`) using standard decimal (`%Lf`) and scientific notation (`%Le`) specifiers, while showing where 80-bit binary approximation drift appears at 40 decimal places.

1. Define `__USE_MINGW_ANSI_STDIO` and include `<stdio.h>` for portable `%Lf` and `%Le` formatting across Linux GCC and Windows MinGW.
2. Use `typedef` to define custom fixed-width type names (`s32` and `f80`).
3. Set up the `main` function using the `s32` return type.
4. Declare and initialize `f80` variables using the mandatory `L` literal suffix so constants are stored as `long double` values rather than `double` values.
5. Call `printf` with `%-Lf`, `%-.40Lf`, `%-9.2Lf`, `%9.2Lf`, and `%.6Le` to inspect precision, alignment, and scientific notation.

```c
#define __USE_MINGW_ANSI_STDIO 1                    // Enable standard C99+ format specifiers (%Lf, %Le) on Windows MinGW.
#include <stdio.h>                                  // Provides access to standard console output functions (printf).

typedef int         s32;                            // Create an alias named s32 for signed int (32-bit signed integer).
typedef long double f80;                            // Create an alias named f80 for long double (80-bit x86 extended float).

s32 main() {                                        // Define the main program entry point returning a 32-bit signed integer.
  // Even with 80-bit extended precision (~18 to 19 significant decimal digits),
  // binary floating-point types still store approximations rather than exact decimal fractions.
  // Always append the 'L' suffix to floating-point literals assigned to long double variables.
  f80 f80Foo  = 10.2L;                               // Stores ~10.1999999999999999998265... in 80-bit x87 format.
  f80 f80Bar  = 0.123456L;                           // Stores ~0.1234559999999999999970...
  f80 f80Baz  = 123456.0123456L;                     // Preserves all 13 digits cleanly (~123456.0123456000000032...).
  f80 f80Thud = 3.14159265358979323846L;             // Preserves PI accurately to 19 significant digits (~3.1415926535897932385...).

  // Default precision (%-Lf) rounds output to 6 decimal places.
  printf("f80Foo  [%%-Lf] %-Lf\n", f80Foo);          // Prints 10.200000.
  printf("f80Bar  [%%-Lf] %-Lf\n", f80Bar);          // Prints 0.123456.
  printf("f80Baz  [%%-Lf] %-Lf\n", f80Baz);          // Prints 123456.012346.
  printf("f80Thud [%%-Lf] %-Lf\n\n", f80Thud);       // Prints 3.141593 followed by a blank line.

  // Expanding precision to 40 decimal places (%-.40Lf) reveals where 80-bit binary approximation begins.
  printf("f80Foo  [%%-.40Lf] %-.40Lf\n", f80Foo);    // Approximation starts at the 19th significant digit.
  printf("f80Bar  [%%-.40Lf] %-.40Lf\n", f80Bar);    // Approximation starts after 19 significant zeros/digits.
  printf("f80Baz  [%%-.40Lf] %-.40Lf\n", f80Baz);    // Approximation starts at the 19th significant digit.
  printf("f80Thud [%%-.40Lf] %-.40Lf\n\n", f80Thud); // Approximation starts at the 20th significant digit.

  // Combine '-' left justification with a 9-character column width and 2 decimal places (%-9.2Lf).
  printf("f80Foo  [%%-9.2Lf] %-9.2Lf\n", f80Foo);    // Prints "10.20    " (5 chars + 4 trailing spaces = 9 chars).
  printf("f80Bar  [%%-9.2Lf] %-9.2Lf\n", f80Bar);    // Prints "0.12     " (4 chars + 5 trailing spaces = 9 chars).
  printf("f80Baz  [%%-9.2Lf] %-9.2Lf\n", f80Baz);    // Prints "123456.01" (9 chars total).
  printf("f80Thud [%%-9.2Lf] %-9.2Lf\n\n", f80Thud); // Prints "3.14     " followed by a blank line.

  // Omit '-' to use standard right justification within a 9-character column (%9.2Lf).
  printf("f80Foo  [%%9.2Lf] %9.2Lf\n", f80Foo);      // Prints "    10.20" (4 leading spaces + 5 chars = 9 chars).
  printf("f80Bar  [%%9.2Lf] %9.2Lf\n", f80Bar);      // Prints "     0.12" (5 leading spaces + 4 chars = 9 chars).
  printf("f80Baz  [%%9.2Lf] %9.2Lf\n", f80Baz);      // Prints "123456.01" (9 chars total).
  printf("f80Thud [%%9.2Lf] %9.2Lf\n\n", f80Thud);   // Prints "     3.14" followed by a blank line.

  // Scientific notation (%.6Le) always displays one digit to the left of the decimal point
  // and 6 digits to the right, followed by the base-10 exponent (e+01, e-01, e+05, e+00).
  printf("f80Foo  [%%.6Le] %.6Le\n", f80Foo);        // Prints 1.020000e+01 (1.02 x 10^1).
  printf("f80Bar  [%%.6Le] %.6Le\n", f80Bar);        // Prints 1.234560e-01 (1.23456 x 10^-1).
  printf("f80Baz  [%%.6Le] %.6Le\n", f80Baz);        // Prints 1.234560e+05 (1.23456 x 10^5).
  printf("f80Thud [%%.6Le] %.6Le\n", f80Thud);       // Prints 3.141593e+00 (3.141593 x 10^0).

  return 0;                                          // Return 0 to signal successful program termination.
}
```

**Generated Output:**

```text
f80Foo  [%-Lf] 10.200000
f80Bar  [%-Lf] 0.123456
f80Baz  [%-Lf] 123456.012346
f80Thud [%-Lf] 3.141593

f80Foo  [%-.40Lf] 10.1999999999999999998265276524023192905588
f80Bar  [%-.40Lf] 0.1234559999999999999970240818769617874295
f80Baz  [%-.40Lf] 123456.0123456000000032872776500880718231201172
f80Thud [%-.40Lf] 3.1415926535897932385128089594061862044327         
f80Foo  [%-9.2Lf] 10.20    
f80Bar  [%-9.2Lf] 0.12     
f80Baz  [%-9.2Lf] 123456.01
f80Thud [%-9.2Lf] 3.14     

f80Foo  [%9.2Lf]     10.20
f80Bar  [%9.2Lf]      0.12
f80Baz  [%9.2Lf] 123456.01
f80Thud [%9.2Lf]      3.14

f80Foo  [%.6Le] 1.020000e+01
f80Bar  [%.6Le] 1.234560e-01
f80Baz  [%.6Le] 1.234560e+05
f80Thud [%.6Le] 3.141593e+00
```

> [!WARNING]
> **Portability Reminder on `long double` (`f80`):**
> As noted earlier in this chapter, `long double` is not guaranteed to be 80 bits wide across all compilers and CPU architectures. On x86 and x86-64 Linux and Windows MinGW, GCC uses the legacy 80-bit x87 extended-precision format (giving roughly 18 to 19 significant digits, as shown in the output above). However, Microsoft Visual C++ maps `long double` to a 64-bit `double`, and 64-bit ARM Linux maps it to a 128-bit quadruple-precision float. In addition, Windows MinGW requires `#define __USE_MINGW_ANSI_STDIO 1` before `#include <stdio.h>` so `printf` uses GCC's ANSI formatter instead of legacy `msvcrt.dll` routines. For portable, high-speed production code, prefer `f32` (`float`) and `f64` (`double`).

> [!TIP]
> **Summary of Floating-Point Precision Across Types:**
> Comparing Examples 29, 30, and 31 on the exact same value (`3.14159265358979323846`) highlights how each type trades memory for significant decimal digits:
> * **`f32` (`float`, 32-bit):** Accurate to roughly **6 to 7 significant digits** (`3.1415927...`).
> * **`f64` (`double`, 64-bit):** Accurate to roughly **15 to 17 significant digits** (`3.1415926535897931...`).
> * **`f80` (`long double`, 80-bit x87):** Accurate to roughly **18 to 19 significant digits** (`3.1415926535897932385...`).

[Return to Index](#index)

## Part 3: Pointer Basics

As mentioned in Part 1, pointer types often intimidate C programmers regardless of their experience level. Most confusion comes from treating pointers as mysterious abstractions rather than concrete memory locations. By inspecting actual memory addresses on screen first, you can see exactly how variables, structures, unions, and functions are laid out in RAM.

#### Example 32: Introduction to Pointers and Memory Addressing

This program demonstrates how every variable, structure member, union overlay, and function occupies an addressable location in memory, and shows how pointers store those addresses for lookup.

1. Include `<stdio.h>` for console output functions (`printf`).
2. Use `typedef` to define custom fixed-width type names (`s32`), a structure (`T_FCP`), and a union (`T_EHS`).
3. Set up the `main` function using the `s32` return type.
4. Declare standard variables alongside pointer variables using `*` (pointer declaration) and `&` (address-of operator).
5. Establish a function pointer (`fp`) pointing to `main`.
6. Use `%p` with `(void *)` casts to print and compare the memory addresses of variables, members, and pointers.

```c
#include <stdio.h>                             // Provides access to standard console output functions (printf).

typedef int s32;                               // Create an alias named s32 for signed int (32-bit signed integer).

typedef struct {                               // Define a custom structure with three contiguous 32-bit members.
  s32 flob;                                    // First 32-bit member (offset +0 bytes from struct base).
  s32 corge;                                   // Second 32-bit member (offset +4 bytes from struct base).
  s32 plugh;                                   // Third 32-bit member (offset +8 bytes from struct base).
} T_FCP;                                       // Assign the user-defined type name T_FCP to the structure.

typedef union {                                // Define a custom union overlaying named fields with an array.
  struct {                                     // Anonymous struct view sharing the 8-byte union block.
    s32 eggs;                                  // Overlays bytes 0 through 3 (same address as spam[0]).
    s32 ham;                                   // Overlays bytes 4 through 7 (same address as spam[1]).
  };
  s32 spam[2];                                 // Overlays both 32-bit slots as a 2-element array.
} T_EHS;                                       // Assign the user-defined type name T_EHS to the union.

s32 main() {                                   // Define the main program entry point returning a 32-bit signed integer.
  // Every variable, pointer, structure, union, member, and function occupies a unique memory address.
  s32 s32Foo = 12;                             // Declare a normal 32-bit signed integer variable initialized to 12.

  // Pointers are variables that store memory addresses instead of regular values.
  // Use '*' in a declaration to create a pointer, and '&' to retrieve the memory address of an object.
  s32 *s32Bar = &s32Foo;                       // Declare pointer s32Bar and store the memory address of s32Foo inside it.

  T_FCP thud = {};                             // Declare a T_FCP structure named thud and zero-initialize all members.
  T_FCP *qux = &thud;                          // Declare pointer qux and store the starting memory address of thud.

  T_EHS garply = {};                           // Declare a T_EHS union named garply and zero-initialize its memory.
  T_EHS *grault = &garply;                     // Declare pointer grault and store the starting memory address of garply.

  // To declare a function pointer matching main, match its return type (s32), wrap the pointer
  // name in parentheses (*fp), and match its parameter list (). Then assign &main to it.
  s32 (*fp)() = &main;                         // Declare function pointer fp and store the entry address of main.

  // Standard %p expects a (void *) pointer argument to print hexadecimal memory addresses.
  printf("Address of  s32Foo = %p\n", (void *)&s32Foo);
  printf("Address at *s32Bar = %p\n", (void *)s32Bar);
  printf("Address of *s32Bar = %p\n\n", (void *)&s32Bar);

  printf("Address of    thud = %p\n", (void *)&thud);
  printf("        thud.flob  = %p\n", (void *)&(thud.flob));
  printf("        thud.corge = %p\n", (void *)&(thud.corge));
  printf("        thud.plugh = %p\n", (void *)&(thud.plugh));
  printf("Address at    *qux = %p\n", (void *)qux);
  printf("Address of    *qux = %p\n\n", (void *)&qux);

  printf("Address of  garply = %p\n", (void *)&garply);
  printf("    garply.eggs    = %p\n", (void *)&(garply.eggs));
  printf("    garply.ham     = %p\n", (void *)&(garply.ham));
  printf("    garply.spam[0] = %p\n", (void *)&(garply.spam[0]));
  printf("    garply.spam[1] = %p\n", (void *)&(garply.spam[1]));
  printf("Address at *grault = %p\n", (void *)grault);
  printf("Address of *grault = %p\n\n", (void *)&grault);

  printf("Address of  main() = %p\n", (void *)&main);
  printf("Address at     *fp = %p\n", (void *)fp);
  printf("Address of     *fp = %p\n\n", (void *)&fp);

  return 0;                                    // Return 0 to signal successful program termination.
}
```

> [!NOTE]
> **What to Look For When You Run This Program:**
> * **Pointer Value (`ptr`) vs. Pointer Address (`&ptr`):** Notice that `Address at *s32Bar` prints the exact same address as `Address of s32Foo` because `s32Bar` holds `s32Foo`'s address. Meanwhile, `Address of *s32Bar` (`&s32Bar`) prints a completely different address because the pointer variable itself also occupies its own storage slot on the stack.
> * **Structure Contiguity (`T_FCP`):** Notice that `thud` and `thud.flob` share the exact same starting address, while `thud.corge` is `4` bytes higher (`+0x4`) and `thud.plugh` is `8` bytes higher (`+0x8`), proving contiguous 32-bit storage.
> * **Union Address Sharing (`T_EHS`):** Notice that `garply`, `garply.eggs`, and `garply.spam[0]` all print the exact same memory address, while `garply.ham` and `garply.spam[1]` share the exact same address `4` bytes higher (`+0x4`).
> * **Function Pointers with `%p`:** Casting a function pointer (`&main` or `fp`) to `(void *)` for diagnostic printing works reliably under GCC and POSIX on flat-memory architectures (x86, x64, ARM), though strict `-Wpedantic` flags may note that ISO C separates data and function pointer spaces.

```

**Generated Output:**

```text
Address of  s32Foo = 0x7fffdaf7d2ac
Address at *s32Bar = 0x7fffdaf7d2ac
Address of *s32Bar = 0x7fffdaf7d2a0

Address of    thud = 0x7fffdaf7d294
        thud.flob  = 0x7fffdaf7d294
        thud.corge = 0x7fffdaf7d298
        thud.plugh = 0x7fffdaf7d29c
Address at    *qux = 0x7fffdaf7d294
Address of    *qux = 0x7fffdaf7d288

Address of  garply = 0x7fffdaf7d280
    garply.eggs    = 0x7fffdaf7d280
    garply.ham     = 0x7fffdaf7d284
    garply.spam[0] = 0x7fffdaf7d280
    garply.spam[1] = 0x7fffdaf7d284
Address at *grault = 0x7fffdaf7d280
Address of *grault = 0x7fffdaf7d278

Address of  main() = 0x5ce69be1e139
Address at     *fp = 0x5ce69be1e139
Address of     *fp = 0x7fffdaf7d270
```

> [!NOTE]
> **Why Memory Addresses Change on Every Run (ASLR):**
> Every time you run this program, the exact hexadecimal addresses printed to your console will be different. The output above is simply a snapshot of the memory layout on the machine at the exact moment this example was executed. Modern operating systems intentionally randomize where programs and stack variables load in virtual memory on every execution, a security feature known as **Address Space Layout Randomization (ASLR)**.
>
> Even though the base addresses shift on every run, the relative offsets in this snapshot illustrate why covering `struct` and `union` layouts first is so valuable:
> * **Contiguous Struct Offsets:** Notice how `thud.flob` (`...d294`), `thud.corge` (`...d298`), and `thud.plugh` (`...d29c`) step forward by exactly `4` bytes each (`sizeof(s32)`).
> * **Overlaid Union Addresses:** Notice how `garply.eggs` and `garply.spam[0]` share the exact same address (`...d280`), while `garply.ham` and `garply.spam[1]` share the exact same address `4` bytes higher (`...d284`).
> * **Stack Memory vs. Code Memory:** Notice that all local variables and pointer storage slots (`s32Foo`, `s32Bar`, `thud`, `qux`, `garply`, `grault`, and `&fp`) reside in high **stack memory** (`0x7fffdaf7d2xx`), whereas `main()` and `*fp` point to a completely different region (`0x5ce69be1e139`) in the executable **code segment** where compiled machine bytecode resides. All walkthrough explanations that follow reference the specific addresses from this snapshot.


[Return to Index](#index)

#### Deeper Dissection of Example 32

If we recall the bit widths and byte requirements of individual data types from Part 1, we can uncover a great deal about how the computer organized memory during this run. Let us dissect the snapshot addresses step by step to see what the compiler and CPU actually did under the hood.

##### 1. Dissecting `s32Foo` and `s32Bar` (Pointer Size, Alignment, and Stack Direction)

Consider the first two variable declarations and their printed addresses:

```c
s32 s32Foo = 12;
s32 *s32Bar = &s32Foo;
```

```text
Address of  s32Foo = 0x7fffdaf7d2ac
Address at *s32Bar = 0x7fffdaf7d2ac
Address of *s32Bar = 0x7fffdaf7d2a0
```

Even though we declared `s32Foo` before `s32Bar` in our source code, `s32Bar` sits at a lower memory address (`...d2a0`) than `s32Foo` (`...d2ac`). Just like standard base-10 numbers, hexadecimal memory addresses increase from right to left, with the rightmost digits representing the lowest byte offsets. We can split these 48-bit virtual addresses into six byte pairs to inspect the exact offset between them:

```text
Byte Pair:   01 02 03 04 05 06
s32Foo:      7f|fd|af|f7|d2|ac   (Starts at offset 0xac)
&s32Bar:     7f|fd|af|f7|d2|a0   (Starts at offset 0xa0, 12 bytes earlier)
```

*(Note: In the snapshot printout `0x7fffdaf7d2ac`, the six byte pairs from left to right are `7f`, `ff`, `da`, `f7`, `d2`, and `ac`.)*

Looking at byte pair 06 (`0xac` minus `0xa0` equals `0x0c`, or **12 bytes**), we can deduce two critical architectural facts:
* **Why `s32Bar` Appears Before `s32Foo`:** On x86 and x86-64 processors, the local call stack grows downward from high memory addresses toward low memory addresses, and GCC arranges local variables to satisfy hardware alignment rules. Never assume that source code declaration order guarantees ascending memory order for standalone local variables.
* **64-Bit Pointer Width and Alignment Padding:** On a 64-bit system, every pointer variable consumes **8 bytes** of memory. Here, `s32Bar` occupies bytes `0xa0` through `0xa7` (8 bytes). The compiler then inserts **4 bytes** of alignment padding (`0xa8` through `0xab`) so that `s32Foo` (`0xac` through `0xaf`, 4 bytes) aligns cleanly at the top of the 16-byte stack frame (`0xb0`).

Next, compare the first two lines of output:

```text
Address of  s32Foo = 0x7fffdaf7d2ac
Address at *s32Bar = 0x7fffdaf7d2ac
```

This confirms how pointers work in memory. The address stored inside `s32Bar` (`0x7fffdaf7d2ac`) is identical to the address of `s32Foo` because we used the address-of operator (`&`) to fetch `s32Foo`'s location and store it inside `s32Bar`. Meanwhile, `&s32Bar` (`0x7fffdaf7d2a0`) proves that the pointer variable itself occupies its own distinct storage slot in RAM.

##### 2. Dissecting `struct T_FCP` and Pointer `qux`

Next, examine how the structure `thud` (of type `T_FCP`) and its pointer `qux` are arranged in memory:

```text
Address of    thud = 0x7fffdaf7d294
        thud.flob  = 0x7fffdaf7d294
        thud.corge = 0x7fffdaf7d298
        thud.plugh = 0x7fffdaf7d29c
Address at    *qux = 0x7fffdaf7d294
Address of    *qux = 0x7fffdaf7d288
```

Moving from `s32Bar` (`0xa0`) down to `thud` (`0x94`) places us in an earlier (lower) region of stack memory. Because computer memory is byte-addressable, smaller hexadecimal addresses always reside earlier in the address space than larger addresses.

Inspecting byte pair 06 (`0x94`, `0x98`, `0x9c`) reveals the internal layout of `T_FCP`:
* **Contiguous 4-Byte Member Spacing:** The members `thud.flob` (`0x94`), `thud.corge` (`0x98`), and `thud.plugh` (`0x9c`) step forward by exact increments of **4 bytes** (`0x94 + 4 = 0x98`, `0x98 + 4 = 0x9c`). This matches their `s32` (`int`) type width of 4 bytes each, consuming 12 bytes total (`0x94` through `0x9f`), right up against `&s32Bar` at `0xa0`.
* **Structure Base Address:** Notice that `&thud` and `&(thud.flob)` share the exact same address (`0x7fffdaf7d294`), proving that a structure's address is always the address of its very first member.
* **Pointer `qux` Storage:** Just like `s32Bar`, `qux` holds `thud`'s starting address (`0x7fffdaf7d294`) while living at its own 8-byte stack location (`0x7fffdaf7d288`, followed by 4 bytes of alignment padding at `0x90` through `0x93`).

> [!NOTE]
> **Guaranteed Struct Member Order:**
> The ISO C standard guarantees that members inside a `struct` are always laid out in memory in the exact order they are declared, unless you apply special compiler attributes or packing directives.

##### 3. Dissecting `union T_EHS` and Pointer `grault`

If unions are still difficult to visualize, examining the addresses of `garply` (of type `T_EHS`) makes their shared memory behavior unmistakable:

```text
Address of  garply = 0x7fffdaf7d280
    garply.eggs    = 0x7fffdaf7d280
    garply.ham     = 0x7fffdaf7d284
    garply.spam[0] = 0x7fffdaf7d280
    garply.spam[1] = 0x7fffdaf7d284
Address at *grault = 0x7fffdaf7d280
Address of *grault = 0x7fffdaf7d278
```

Recall how `T_EHS` was defined:

```c
typedef union {
  struct {
    s32 eggs;
    s32 ham;
  };
  s32 spam[2];
} T_EHS;
```

The union overlays an anonymous `struct` containing two 4-byte integers (`eggs` and `ham`) onto a two-element `s32` array (`spam[2]`). Looking at byte pair 06 confirms that `garply`, `garply.eggs`, and `garply.spam[0]` all sit at the exact same address (`0x7fffdaf7d280`), while `garply.ham` and `garply.spam[1]` both sit 4 bytes higher (`0x7fffdaf7d284`). The entire 8-byte union occupies `0x80` through `0x87`, sitting immediately adjacent to `&qux` at `0x88`.

Meanwhile, the pointer `grault` sits at `0x7fffdaf7d278` (exactly `8` bytes below `0x80`, with zero padding needed because `0x78` is already 8-byte aligned). Because `eggs` and `spam[0]` share the exact same memory address, modifying one immediately updates the other. Pointers operate on this exact same principle: any modification made through a dereferenced pointer updates the data stored at the target memory address.

##### 4. Dissecting `main()` and Function Pointer `fp`

Finally, look at the addresses printed for `main()` and the function pointer `fp`:

```text
Address of  main() = 0x5ce69be1e139
Address at     *fp = 0x5ce69be1e139
Address of     *fp = 0x7fffdaf7d270
```

Every entity in a running program has a memory address, including the compiled machine **bytecode** instructions that make up your functions. Notice that `main()` resides at `0x5ce69be1e139` in the executable **code segment** (which modern Linux systems randomize using Position Independent Executable, or PIE, support), far away from the `0x7fffdaf7d2xx` stack segment where local variables live.

Just like any data pointer, the function pointer variable `fp` occupies its own 8-byte slot on the stack (`0x7fffdaf7d270`, sitting immediately `8` bytes below `&grault` at `0x7fffdaf7d278`), while its stored value (`0x5ce69be1e139`) points directly to the first instruction of `main()`. Unlike data pointers, however, a function pointer can be invoked to execute the machine instructions located at that address, which we will explore in detail when we return to functions.

## Part 4: Endianness

In Part 3, we saw that every variable occupies a contiguous block of bytes in memory. **Endianness** determines the exact order in which a CPU stores the individual bytes of a multi-byte number (such as a 16-bit, 32-bit, or 64-bit integer) inside RAM.

* **Little-Endian:** The **least significant byte** (the rightmost byte of the number) is stored first at the lowest memory address.
* **Big-Endian:** The **most significant byte** (the leftmost byte of the number) is stored first at the lowest memory address, matching how humans write numbers from left to right.

#### Example 33: Exploring Endianness and Byte-Level Pointer Mapping

This program demonstrates how to cast a `u64` pointer into a `u8` byte pointer to inspect individual bytes in memory, verify that modifying a pointer updates the underlying array it points to, and detect whether your hardware is Little-Endian or Big-Endian.

1. Define `__USE_MINGW_ANSI_STDIO` and include `<stdio.h>` for portable `%llx` formatting across Linux GCC and Windows MinGW.
2. Use `typedef` to define custom fixed-width type names (`u8`, `s32`, and `u64`).
3. Set up the `main` function using the `s32` return type.
4. Declare an 8-byte `u8` array (`u64Map`) and a 64-bit integer (`foo`) filled with distinct byte patterns (`0xffeeddccbbaa9988ULL`).
5. Create a `u8 *` pointer (`bar`) pointing to `u64Map` and cast `&foo` to a `u8 *` pointer (`fuzz`) to inspect and copy each byte sequentially.

```c
#define __USE_MINGW_ANSI_STDIO 1               // Enable standard C99+ format specifiers (%llx) on Windows MinGW.
#include <stdio.h>                             // Provides access to standard console output functions (printf).

typedef unsigned char      u8;                 // Create an alias named u8 for unsigned char (1-byte unsigned integer).
typedef int                s32;                // Create an alias named s32 for signed int (32-bit signed integer).
typedef unsigned long long u64;                // Create an alias named u64 for unsigned long long (64-bit unsigned integer).

s32 main() {                                   // Define the main program entry point returning a 32-bit signed integer.
  // Create an 8-byte array to mirror each individual byte of our 64-bit integer.
  u8 u64Map = {};                           // Allocate 8 bytes (indices 0 through 7) and initialize all to 0.

  // Initialize a 64-bit unsigned integer where every byte has a distinct, recognizable hex value.
  // Always append the ULL suffix to guarantee a 64-bit unsigned literal.
  u64 foo = 0xffeeddccbbaa9988ULL;             // Most significant byte is 0xff; least significant byte is 0x88.

  // In C expressions, an array name decays into a pointer to its first element (&u64Map).
  // Assigning u64Map to bar demonstrates that bar and u64Map now reference the exact same memory.
  u8 *bar = u64Map;                            // Pointer bar points to the start of u64Map.

  // Cast the address of our 64-bit integer (&foo) into an 8-bit byte pointer (u8 *).
  // Note: Casting any object pointer to (u8 *) or (unsigned char *) is explicitly permitted by ISO C
  // for inspecting raw memory bytes without violating strict aliasing rules.
  u8 *fuzz = (u8 *)&foo;                       // Pointer fuzz views foo's 8 bytes one byte at a time.

  printf("foo = %llx\n\n", foo);               // Print the full 64-bit hexadecimal value of foo.

  // Copying bytes through bar updates u64Map directly because both point to the same address.
  // On Little-Endian CPUs, fuzz starts at the lowest memory address and reads 0x88 first.
  bar = fuzz;
  printf("bar u64Map = %x %x\n", bar, u64Map);
  bar = fuzz;
  printf("bar u64Map = %x %x\n", bar, u64Map);
  bar = fuzz;
  printf("bar u64Map = %x %x\n", bar, u64Map);
  bar = fuzz;
  printf("bar u64Map = %x %x\n", bar, u64Map);
  bar = fuzz;
  printf("bar u64Map = %x %x\n", bar, u64Map);
  bar = fuzz;
  printf("bar u64Map = %x %x\n", bar, u64Map);
  bar = fuzz;
  printf("bar u64Map = %x %x\n", bar, u64Map);
  bar = fuzz;
  printf("bar u64Map = %x %x\n", bar, u64Map);

  return 0;                                    // Return 0 to signal successful program termination.
}
```

**Generated Output (on Little-Endian Hardware):**

```text
foo = ffeeddccbbaa9988

bar u64Map = 88 88
bar u64Map = 99 99
bar u64Map = aa aa
bar u64Map = bb bb
bar u64Map = cc cc
bar u64Map = dd dd
bar u64Map = ee ee
bar u64Map = ff ff
```

Looking at how `fuzz` mapped `foo` byte by byte into `u64Map`, notice that the bytes appear in reverse order (`88`, `99`, `aa`, `bb`, `cc`, `dd`, `ee`, `ff`) starting from lowest memory address `0` up to `7`. This reversed byte order proves that the CPU executing this program is **Little-Endian**. If you ran this exact same code on a **Big-Endian** architecture, `bar` would hold `ff` and `bar` would hold `88`, matching the human left-to-right reading order.

### Endianness by Hardware Architecture

| Little-Endian Architecture | Max Bits | Big-Endian Architecture | Max Bits | Bi-Endian / Mixed Architecture | Max Bits |
| :--- | :---: | :--- | :---: | :--- | :---: |
| DEC PDP-11 | 16 | CDC 3000 Series | 48 | CDC 6000 Series | 12 to 60 |
| Intel 8080 / Zilog Z80 | 8 | IBM System/360 and 370 | 32 | DEC PDP-8 | 12 |
| MOS 6502 (NES, Atari) | 8 | IBM z/Architecture (zESAME) | 64 | MIPS | 32 to 64 |
| DEC VAX | 32 | Motorola 6809 | 8 | ARM / A32 / Thumb | 32 |
| Intel 8051 | 8 to 32 | Motorola 680x0 | 32 | ARM64 / AArch64 | 64 |
| Intel/AMD x86 and x86-64 | 16 to 64 | DLX | 32 | SPARC | 32 to 64 |
| NS32000 Series | 32 | MMIX | 64 | HP PA-RISC | 32 to 64 |
| INMOS Transputer | 4 to 64 | Atmel AVR32 | 32 | PowerPC / Power ISA | 32 to 64 |
| Atmel AVR | 8 | Sega Genesis (68000) | 16 | DEC Alpha | 64 |
| Analog Devices Blackfin | 32 | Sony PlayStation 3 (Cell) | 32 / 64 | SuperH Series | 32 to 64 |
| Transmeta Crusoe | 32 | Microsoft Xbox 360 | 64 | ARC | 16 to 32 |
| Renesas RA / RZ / Cortex | 32 to 64 | Nintendo 64 | 64 | Renesas M32R | 32 |
| RISC-V | 32 to 128 | Nintendo GameCube / Wii / Wii U | 32 / 64 | Intel Itanium | 64 |
| MCST Elbrus | 64 | | | | |
| Nintendo Game Boy / GBA / DS / 3DS | 8 to 32 | | | | |
| Nintendo SNES / Virtual Boy / Switch | 16 to 64 | | | | |
| Sony PlayStation 1 / PS2 / PS4 / PS5 | 32 to 64 | | | | |
| Microsoft Xbox / Xbox One / Series | 32 to 64 | | | | |

### Endianness by Operating System

| Little-Endian OS | Big-Endian OS | Hardware / Kernel Dependent |
| :--- | :--- | :--- |
| Microsoft Windows | Classic Mac OS (68k / PowerPC) | Linux (Little on x86/ARM64; Big on s390x/ppc64) |
| macOS (Intel and Apple Silicon) | HP-UX (PA-RISC / Itanium) | Solaris (Little on x86; Big on SPARC) |
| Android | AmigaOS (68k / PowerPC) | IBM AIX / z/OS (Big-Endian) |
| iOS | | FreeBSD / NetBSD / OpenBSD |
| OS/2 and HP OpenVMS | | |

### Why Endianness Matters in Real-World Software

You might not notice endianness when writing simple single-machine console tools, because the CPU consistently reads and writes its own native byte order. However, endianness becomes critical whenever raw binary data crosses system boundaries:

* **Binary File Formats:** Saving a raw `struct` or `u64` directly to disk on a Little-Endian PC and loading that binary file on a Big-Endian console or mainframe will scramble every multi-byte integer unless you standardize the file's byte order.
* * **Network Protocols (Network Byte Order):** Standard internet protocols, including **TCP/IP**, **UDP**, **IPv4**, and **IPv6**, transmit multi-byte header fields (such as IP addresses and port numbers) in **Big-Endian** format, commonly called **Network Byte Order**.
* **Cross-Platform Multiplayer Games:** Mobile devices running ARM64 (Android and iOS) and desktop PCs running x86-64 both operate in Little-Endian mode today, while legacy consoles (such as Xbox 360 and PlayStation 3) or mainframe servers operate in Big-Endian mode.

While modern hardware and operating systems have converged heavily toward Little-Endianness, knowing how to inspect and convert byte order protects you when working with binary files, hardware registers, network packets, and legacy systems. Aside from dedicated networking and binary-parsing sections, the remaining examples in this manual will assume native host byte order.

## Part 5: Using `sizeof`

Unlike higher-level languages such as C#, Java, or Python, C has no built-in runtime reflection system to inspect data types while a program is running. Instead, C provides the compile-time **`sizeof` operator**.

Because `sizeof` is evaluated by the compiler during compilation (with the sole exception of C99 variable-length arrays), it adds zero runtime CPU overhead. The compiler replaces every `sizeof` expression with a constant integer of type `size_t` representing the exact memory footprint in bytes of the requested type or variable.

#### Example 34: Inspecting Memory Sizes, Struct Padding, and `malloc` with `sizeof`

This program demonstrates how to use `sizeof` to inspect the byte width of primitive types and structures, measure internal struct alignment padding, and allocate dynamic heap memory using `malloc` and `free`.

1. Define `__USE_MINGW_ANSI_STDIO` and include `<stdio.h>` for console output and `<stdlib.h>` for dynamic memory functions (`malloc` and `free`).
2. Use `typedef` to define custom fixed-width type names (`s8`, `u8`, `s16`, `u16`, `s32`, `u32`, `s64`, `u64`, `f32`, `f64`, and `f80`) and a structure named `T_FooBar`.
3. Set up the `main` function using the `s32` return type.
4. Call `printf` with `%zu` to display the `size_t` byte counts of every primitive type and inspect the internal alignment padding of `T_FooBar`.
5. Allocate a block of heap memory sized with `sizeof(T_FooBar)` using `malloc`, and release it cleanly using `free`.

```c
#define __USE_MINGW_ANSI_STDIO 1               // Enable standard C99+ format specifiers (%zu) on Windows MinGW.
#include <stdio.h>                             // Provides access to standard console output functions (printf).
#include <stdlib.h>                            // Provides access to dynamic memory allocation (malloc, free).

// Create fixed-width typedef aliases for integer and floating-point types.
typedef signed char        s8;                 // 8-bit signed integer.
typedef unsigned char      u8;                 // 8-bit unsigned integer.
typedef short              s16;                // 16-bit signed integer.
typedef unsigned short     u16;                // 16-bit unsigned integer.
typedef int                s32;                // 32-bit signed integer.
typedef unsigned int       u32;                // 32-bit unsigned integer.
typedef long long          s64;                // 64-bit signed integer.
typedef unsigned long long u64;                // 64-bit unsigned integer.
typedef float              f32;                // 32-bit floating-point number.
typedef double             f64;                // 64-bit floating-point number.
typedef long double        f80;                // 80-bit x86 extended-precision floating-point number.

typedef struct {                               // Define a custom struct with mixed-width members to show padding.
  s8  foo[100];                                // 100 bytes (100 elements x 1 byte each).
  u64 bar;                                     // 8 bytes (requires 8-byte natural memory alignment on 64-bit CPUs).
} T_FooBar;                                    // Assign the user-defined type name T_FooBar to the structure.

s32 main() {                                   // Define the main program entry point returning a 32-bit signed integer.
  T_FooBar thud = {};                          // Declare a T_FooBar variable named thud and zero-initialize all bytes.

  // sizeof is a compile-time unary operator that returns the size of a type or object in bytes.
  // It evaluates to an unsigned integer of type size_t (defined in <stddef.h> and <stdlib.h>).
  // Depending on your target architecture, size_t is typically 32 bits (4 bytes) or 64 bits (8 bytes).
  // Always use the %zu format specifier when printing size_t values with printf.
  printf("size of s8  = %zu\n", sizeof(s8));
  printf("size of u8  = %zu\n", sizeof(u8));
  printf("size of s16 = %zu\n", sizeof(s16));
  printf("size of u16 = %zu\n", sizeof(u16));
  printf("size of s32 = %zu\n", sizeof(s32));
  printf("size of u32 = %zu\n", sizeof(u32));
  printf("size of s64 = %zu\n", sizeof(s64));
  printf("size of u64 = %zu\n", sizeof(u64));
  printf("size of f32 = %zu\n", sizeof(f32));
  printf("size of f64 = %zu\n", sizeof(f64));
  printf("size of f80 = %zu\n\n", sizeof(f80));

  // Inspect total struct size, member sizes, memory addresses, and compiler-inserted alignment padding.
  printf("size of T_FooBar       = %zu\n", sizeof(thud));
  printf("size of T_FooBar.foo   = %zu\n", sizeof(thud.foo));
  printf("size of T_FooBar.bar   = %zu\n", sizeof(thud.bar));
  printf("address of T_FooBar.foo = %p\n", (void *)&thud.foo);
  printf("address of T_FooBar.bar = %p\n", (void *)&thud.bar);
  printf("gap between addresses   = %zu\n", (size_t)&thud.bar - (size_t)&thud.foo);
  printf("padding in T_FooBar     = %zu\n",
         sizeof(thud) - (sizeof(thud.foo) + sizeof(thud.bar)));

  // In C, malloc returns an untyped (void *) pointer that implicitly converts to any object pointer type.
  // Avoid casting malloc like C++ code: T_FooBar *foobar = (T_FooBar *)malloc(sizeof(T_FooBar));
  // Omitting the unnecessary cast keeps your C code clean and idiomatic.
  // Note: In production code, prefer allocating contiguous arrays of structs rather than single instances
  // to maintain CPU cache locality and avoid heap fragmentation.
  T_FooBar *foobar = malloc(sizeof(T_FooBar)); // Request 112 bytes of heap memory from the operating system.

  // Always release dynamically allocated heap memory with free() when you are finished using it.
  free(foobar);                                // Return the 112-byte heap block back to the memory allocator.

  return 0;                                    // Return 0 to signal successful program termination.
}
```

**Generated Output:**

```text
size of s8  = 1
size of u8  = 1
size of s16 = 2
size of u16 = 2
size of s32 = 4
size of u32 = 4
size of s64 = 8
size of u64 = 8
size of f32 = 4
size of f64 = 8
size of f80 = 16

size of T_FooBar       = 112
size of T_FooBar.foo   = 100
size of T_FooBar.bar   = 8
address of T_FooBar.foo = 0x7ffdd45a3bc8
address of T_FooBar.bar = 0x7ffdd45a3c30
gap between addresses   = 104
padding in T_FooBar     = 4
```

#### Analyzing `sizeof`, Struct Alignment Padding, and Dynamic Allocation

Every numeric output in the example above (aside from the two memory addresses) is measured in **bytes**. Comparing the primitive sizes against our type tables from Part 1 confirms that every integer and standard floating-point type matches its expected byte width (`1`, `2`, `4`, and `8` bytes).

The one notable exception is `f80` (`long double`), which reports **16 bytes** (`128` bits) via `sizeof(f80)`. Although the underlying x87 hardware floating-point format uses only 10 bytes (`80` bits) for precision, the 64-bit x86-64 ABI pads each `long double` to 16 bytes so that arrays and structures containing `f80` remain aligned on 16-byte boundaries in RAM. Using `sizeof` is the most reliable way to verify exact type sizes on any target CPU or operating system.

The second half of the output demonstrates **struct alignment padding**:
* **Why `100 + 8` Becomes `112` Bytes:** Inside `T_FooBar`, the array `foo` consumes `100` bytes (`0x7ffdd45a3bc8` through `0x7ffdd45a3c2b`). Because `bar` is a 64-bit `u64` (`8` bytes), the CPU requires its starting address to be a multiple of `8`. Since `100` is not divisible by `8` (`100 / 8 = 12.5`), the compiler automatically inserts **4 bytes of unused padding** (`0x7ffdd45a3c2c` through `0x7ffdd45a3c2f`) so `bar` starts cleanly at `0x7ffdd45a3c30` (`104` bytes past `foo`).
* **Total Struct Footprint:** Adding `100` bytes (`foo`) + `4` bytes (padding) + `8` bytes (`bar`) equals **112 bytes** total (`108` bytes of actual data plus `4` bytes of alignment padding).

> [!TIP]
> **How to Eliminate Struct Padding by Reordering Members:**
> You can often eliminate wasted alignment padding simply by declaring struct members from **largest to smallest** (`u64 bar;` first, followed by `s8 foo;`). Placing the 8-byte `u64` at offset `0` aligns it immediately without padding, reducing `sizeof(T_FooBar)` from `112` bytes down to `108` bytes (or `112` only if trailing struct padding is needed, depending on alignment).

Finally, this example introduces `malloc` and `free` solely to show why `sizeof` is essential when requesting raw memory from the operating system. Although the operating system reclaims a process's memory when it terminates, disciplined C programmers always pair every `malloc` with a matching `free`. We will explore proper heap allocation strategies, cache-friendly memory pools, and pointer mechanics in depth later, right after we examine **Functions**.

## Part 6: Introduction to Functions

It has taken a bit longer than normal to get to this part, but one of the purposes of the order of this text is to make sure we are not covering anything without first knowing or having exposure to the base concepts prior.  Functions are a very useful feature of programming.  They allow splitting up code, creating reusable sections, or just in general grouping code by purpose for what it does.  Let's dive into some examples and cover some basics.

#### Example 34: Hello World!
Basic program with output.

1. showing how to create and call a function
2. declaring function main

```
#include <stdio.h>

typedef int s32;

// Functions follow a given form known as a prototype:
//    [return type] [name]([argument list])

// In this case our return type is void telling us our
// function does not return anything. For void returns
// we do not need a return statement.

// Our function has a name of foo and it has no arguments.
// We need to remember that C is a declare before use. So
// our function is created before main. Otherwise, we would
// need create a function prototype.  There are cases where
// this is required, this is not one of them.

void foo() {
  puts("Hello World!");
}

s32 main() {
  // This calls function foo with no arguments. When the
  // call to foo is complete it will return to the line
  // after the foo() call and carry on executing the
  // program.

  foo();  

  return 0;
}
```

**General Output:**
```
Hello World!
```

#### Example 36: Functions with Arguments

Let us continue with another basic program with output, showing how to define a function that accepts a parameter and call it multiple times from `main` with different values.

1. Include `<stdio.h>` for console output functions (`printf`).
2. Use `typedef` to define the custom fixed-width type name `s32`.
3. Define a `void` function named `foo` that accepts one `s32` parameter named `bar` and prints both its integer value and its truncated character representation.
4. Set up the `main` function using the `s32` return type.
5. Call `foo` three times with a positive integer (`65`), a negative integer (`-132`), and a character literal (`'Z'`).

```c
#include <stdio.h>                             // Provides access to standard console output functions (printf).

typedef int s32;                               // Create an alias named s32 for signed int (32-bit signed integer).

// Like the prior example, the void return type means foo returns nothing to its caller.
// Inside the parentheses, we declare a parameter named bar of type s32.
// Function parameters follow the exact same syntax as variable declarations: [type] [name].
void foo(s32 bar) {                            // Define function foo accepting a 32-bit signed integer copy named bar.
  // Passing a 32-bit integer to %c tells printf to read only the lowest 8 bits (unsigned char).
  printf("value of bar = %i\n", bar);          // Print the full 32-bit signed integer value stored in bar.
  printf("char stored in bar = %c\n\n", bar);  // Print the lowest 8 bits of bar as an ASCII character glyph.
}

s32 main() {                                   // Define the main program entry point returning a 32-bit signed integer.
  // Calling foo(65) passes the value 65 into foo by value, assigning 65 to parameter bar.
  foo(65);                                     // Passes 65 (ASCII code for uppercase 'A').

  // Once defined, a function can be called as many times as needed with different arguments.
  // In 32-bit two's complement hex, -132 is 0xffffff7c; its lowest byte is 0x7c (decimal 124, '|').
  foo(-132);                                   // Passes -132, which truncates to ASCII 124 ('|') under %c.

  // Character literals in C have type int, so passing 'Z' passes its integer ASCII code (90).
  foo('Z');                                    // Passes 'Z' (decimal 90).

  return 0;                                    // Return 0 to signal successful program termination.
}
```

**Generated Output:**
```text
value of bar = 65
char stored in bar = A

value of bar = -132
char stored in bar = |

value of bar = 90
char stored in bar = Z
```

#### Example 37: Functions with Multiple Arguments

Building on what we covered in Example 36, defining and calling functions that accept multiple parameters follows the same clean pattern. This basic program demonstrates how to declare a function with two different parameter types (`s32` and `f32`) and invoke it multiple times from `main` using comma-separated arguments.

1. Include `<stdio.h>` for console output functions (`printf`).
2. Use `typedef` to define custom fixed-width type names (`s32` and `f32`).
3. Define a `void` function named `foo` that accepts an `s32` parameter (`bar`) and an `f32` parameter (`thud`), separated by a comma.
4. Set up the `main` function using the `s32` return type.
5. Call `foo` three times from `main` by passing comma-separated argument pairs that match the parameter types in order.

```c
#include <stdio.h>                             // Provides access to standard console output functions (printf).

typedef int   s32;                             // Create an alias named s32 for signed int (32-bit signed integer).
typedef float f32;                             // Create an alias named f32 for float (32-bit floating-point number).

// Multiple parameters are declared inside the parentheses as a comma-separated list.
// Each parameter must explicitly state its own data type and variable name.
void foo(s32 bar, f32 thud) {                  // Define function foo accepting a 32-bit integer and a 32-bit float.
  printf("value of bar  = %i\n", bar);         // Print the 32-bit signed integer passed into bar.
  printf("value of thud = %f\n\n", thud);      // Print the 32-bit float passed into thud (promoted to double).
}

s32 main() {                                   // Define the main program entry point returning a 32-bit signed integer.
  // When calling a multi-parameter function, pass arguments in the exact order declared.
  // Separate each argument with a comma, and use the 'F' suffix for 32-bit float literals.
  foo(1, 0.03F);                               // Pass bar = 1 and thud = 0.03F.
  foo(-2344, 1.24567F);                        // Pass bar = -2344 and thud = 1.24567F.
  foo('Z', -7.41F);                            // Pass bar = 'Z' (ASCII 90) and thud = -7.41F.

  return 0;                                    // Return 0 to signal successful program termination.
}
```

**Generated Output:**

```text
value of bar  = 1
value of thud = 0.030000

value of bar  = -2344
value of thud = 1.245670

value of bar  = 90
value of thud = -7.410000
```

> [!NOTE]
> **Parameter Declarations Must Never Share a Type Keyword:**
> Unlike local variable declarations (where C lets you write `s32 a, b;`), function parameter lists require you to write the data type before **every single parameter** (`void foo(s32 a, s32 b)`). Writing `void foo(s32 a, b)` is a syntax error in standard C.

#### Example 38: Passing by Pointer vs. Passing by Value

What happens if we want a function to modify a variable that lives outside of that function? Normally, C copies every argument into a temporary local variable inside the function (known as **passing by value**), and discards those copies when the function exits. To create persistent changes, we can pass a variable's memory address into a pointer parameter (commonly referred to as **passing by reference** or **passing by pointer**).

This basic program demonstrates the difference between passing a variable's address via a pointer (`*bar`) so changes persist in `main`, and passing a variable directly by value (`thud`) where changes remain strictly local.

1. Include `<stdio.h>` for console output functions (`printf`).
2. Use `typedef` to define custom fixed-width type names (`s32` and `f32`).
3. Define a `void` function named `foo` that accepts a pointer parameter (`s32 *bar`) and a value parameter (`f32 thud`).
4. Dereference `bar` (`*bar = thud;`) inside `foo` to overwrite the original variable in `main`, while modifying the local copy of `thud`.
5. Set up `main`, pass `&bar` and `thud` into `foo`, and print both variables afterward to verify which change persisted.

```c
#include <stdio.h>                             // Provides access to standard console output functions (printf).

typedef int   s32;                             // Create an alias named s32 for signed int (32-bit signed integer).
typedef float f32;                             // Create an alias named f32 for float (32-bit floating-point number).

// Declaring bar as a pointer (s32 *bar) allows foo to write directly to a memory address
// outside of its own local scope, so changes persist after foo exits.
// Leaving thud as a plain f32 passes it by value, creating a temporary local copy inside foo.
void foo(s32 *bar, f32 thud) {                 // Define foo with one pointer parameter and one value parameter.
  // Writing bar = thud would overwrite the pointer's memory address instead of the data.
  // Placing '*' in front of bar (*bar) dereferences the pointer to access the s32 value at that address.
  // Note: Assigning an f32 to an s32 implicitly truncates any fractional decimal part (2.0F -> 2).
  *bar = thud;                                 // Store thud's integer value (2) directly into main's bar variable.

  // Because thud was passed by value, modifying it only changes foo's temporary local copy.
  thud = 5.0F;                                 // Changes local thud to 5.0F, which is discarded when foo returns.
}

s32 main() {                                   // Define the main program entry point returning a 32-bit signed integer.
  s32 bar  = 1;                                // Declare a local 32-bit signed integer initialized to 1.
  f32 thud = 2.0F;                             // Declare a local 32-bit float initialized to 2.0F.

  // Because foo expects an (s32 *) pointer for its first parameter, use the address-of operator (&)
  // to pass the memory address of bar (&bar), while passing thud directly by value.
  foo(&bar, thud);                             // Pass bar's address by pointer and thud's value by copy.

  printf("value of bar  = %i\n", bar);         // Prints 2 (updated persistently via pointer dereference in foo).
  printf("value of thud = %f\n", thud);        // Prints 2.000000 (unchanged because foo only modified a local copy).

  return 0;                                    // Return 0 to signal successful program termination.
}
```

**Generated Output:**

```text
value of bar  = 2
value of thud = 2.000000
```

> [!NOTE]
> **Terminology Note on "Pass by Reference" vs. "Pass by Pointer" in C:**
> In everyday conversation, C programmers often call passing `&bar` into a pointer parameter "passing by reference" because it achieves the same persistent result. Strictly speaking, C passes **everything by value**: when you call `foo(&bar, thud)`, C copies the **memory address** of `bar` into the local pointer variable `bar` inside `foo`. Dereferencing `*bar` follows that copied address back to the original memory location in `main`.

#### Handling Many Arguments (Parameter Structs and `<stdint.h>`)

What happens when a function needs a large number of parameters? When working with operating system APIs, such as the Linux X11 API or the Windows Win32 API, you will frequently encounter functions with sprawling parameter lists. While we cannot rewrite legacy operating system libraries from decades ago, we can design our own modern C code to avoid these pitfalls.

For example, consider the classic X11 window creation function `XCreateWindow` on Linux, which requires twelve separate positional arguments:

```c
Window XCreateWindow(
  Display *display,
  Window parent,
  int x,
  int y,
  unsigned int width,
  unsigned int height,
  unsigned int border_width,
  int depth,
  unsigned int class,
  Visual *visual,
  unsigned long valuemask,
  XSetWindowAttributes *attributes
);
```

This design aimed to maximize low-level control, yet it imposes heavy cognitive overhead on the programmer. Every single call requires remembering the exact order of twelve arguments, populating auxiliary structures (`Display`, `Visual`, `XSetWindowAttributes`), and passing placeholder values for options you may not even need. Furthermore, positional argument lists make code difficult to audit because a long list of numbers (`0, 0, 800, 600, 1, 0, 1`) gives no visual clue about which value belongs to which parameter.

A second challenge when reading legacy C APIs is understanding **when** the code was written. Standard C integer types (`int`, `long`) have changed bit widths across hardware generations. When `XCreateWindow` was originally designed on 16-bit and early 32-bit architectures, `int` was **16 bits** (`2` bytes) and `long` was **32 bits** (`4` bytes). Today on 64-bit Linux, `int` is 32 bits and `long` is 64 bits, while on 64-bit Windows, both `int` and `long` are 32 bits. As future architectures expand toward 128-bit addressing, relying on raw `int` or `long` keywords continues to invite portability bugs.

Including `<stdint.h>` solves this width ambiguity permanently by providing guaranteed fixed-width types (`int16_t`, `uint16_t`, `int32_t`, `uint32_t`, `int64_t`, `uint64_t`). Moving forward in this manual, our examples will define our `s8`, `u8`, `s16`, `u16`, `s32`, `u32`, `s64`, and `u64` aliases directly on top of `<stdint.h>` to guarantee exact bit widths across every compiler and CPU architecture.

To tame massive parameter lists, modern C programmers group parameters into a **configuration `struct`**. Below is a conceptual blueprint showing how `XCreateWindow` could be redesigned using `<stdint.h>` and a parameter struct.

> [!NOTE]
> **Reference Blueprint Only (Will Not Compile Standalone):**
> This code snippet is a conceptual design pattern showing how parameter structs replace long argument lists. It references external X11 types (`Display`, `Window`, `Visual`, `XSetWindowAttributes`) that are not defined in this snippet.

```c
// In legacy pre-64-bit code, 'long' was 32 bits (modern s32) and 'int' was 16 bits (modern s16).
// Including <stdint.h> gives us guaranteed fixed-width integer types across all platforms.
#include <stdint.h>                            // Provides exact-width integer types (int16_t, uint32_t, etc.).

// Map our manual's short aliases onto <stdint.h> for strict cross-platform portability.
typedef int16_t  s16;                          // Guaranteed 16-bit signed integer.
typedef uint16_t u16;                          // Guaranteed 16-bit unsigned integer.
typedef int32_t  s32;                          // Guaranteed 32-bit signed integer.
typedef uint32_t u32;                          // Guaranteed 32-bit unsigned integer.

// Group all 12 window configuration parameters into a single self-documenting struct.
typedef struct {                               // Define a parameter struct for window creation options.
  Display              *display;               // Pointer to the X11 display connection.
  Window                parent;                // Parent window handle.
  s16                   x;                     // Horizontal X position in pixels.
  s16                   y;                     // Vertical Y position in pixels.
  u16                   width;                 // Window width in pixels.
  u16                   height;                // Window height in pixels.
  u16                   border_width;          // Border thickness in pixels.
  s16                   depth;                 // Color bit depth.
  u16                   class;                 // Window class (InputOutput or InputOnly).
  Visual               *visual;                // Pointer to visual color structure.
  u32                   valuemask;             // Bitmask indicating which attributes are active.
  XSetWindowAttributes *attributes;            // Pointer to extended window attributes.
} T_XCreateWindowArgs;                         // Assign the user-defined type name T_XCreateWindowArgs.

Window XCreateWindow(T_XCreateWindowArgs args) {
  Window r = {};                               // Zero-initialize the return handle.
  // Perform window creation logic using args.width, args.height, etc.
  return r;                                    // Return the newly created window handle.
}

s32 main() {                                   // Define the main program entry point returning a 32-bit signed integer.
  // Initialize the parameter struct using designated initializers in any order.
  // All omitted fields automatically default to 0 or NULL, and your IDE provides autocomplete
  // for every member name inside T_XCreateWindowArgs.
  T_XCreateWindowArgs args = {                 // Declare and configure only the fields you care about.
    .width  = 800,                             // Explicitly set window width to 800 pixels.
    .height = 600                              // Explicitly set window height to 600 pixels.
  };

  Window window = {};                          // Declare window handle and zero-initialize it.
  window = XCreateWindow(args);                // Pass the entire configuration cleanly as a single argument.

  return 0;                                    // Return 0 to signal successful program termination.
}
```

> [!TIP]
> **Why Parameter Structs Improve Code Safety and Ergonomics:**
> * **Self-Documenting Calls:** Designated initializers (`.width = 800, .height = 600`) make every call readable without checking documentation to verify argument order.
> * **Safe Defaults:** Zero-initializing the struct ensures omitted fields default cleanly to `0` or `NULL`.
> * **Easy Future Expansion:** Adding a new configuration field to `T_XCreateWindowArgs` later will not break existing call sites across your codebase. (For very large structs, pass `const T_XCreateWindowArgs *args` by pointer to avoid copying bytes on the stack.)

Over the next few examples, we will examine how to initialize data inside functions and return values back to the caller safely.

> [!NOTE]
> **Caveats When Switching to `<stdint.h>` Fixed-Width Types:**
> As we transition to `<stdint.h>` for strict cross-platform portability, keep in mind that `<stdint.h>` only provides aliases for numeric integer types. It does not define fixed-width equivalents for character types (`char` or `wchar_t`):
> * **Plain `char` (`c8`) Is Unique:** Because C treats plain `char`, `signed char` (`int8_t` / `s8`), and `unsigned char` (`uint8_t` / `u8`) as three distinct types, `int8_t` and `uint8_t` do not overlap with plain `char`. Always keep `typedef char c8;` for standard character data.
> * **`wchar_t` Varies by Operating System:** Wide characters (`wchar_t`) are 16 bits wide on Windows (UTF-16) and 32 bits wide on Linux and macOS (UTF-32), and they remain distinct from `int16_t`, `uint16_t`, `int32_t`, and `uint32_t`. (When portable Unicode code units are needed later, C11 provides `char16_t` and `char32_t` in `<uchar.h>`.)

#### Example 39: Structure Initialization Inside Functions

This basic program demonstrates two standard ways to initialize a `struct` from a helper function: returning a **compound literal** by value (`initT_FBT`) and populating an existing structure through a pointer argument (`initT_FBTAlt`).

1. Include `<stdio.h>` for console output and `<stdint.h>` for guaranteed fixed-width integer types.
2. Use `typedef` to map `s32` (`int32_t`) and `u32` (`uint32_t`), and define a structure named `T_FBT`.
3. Define `initT_FBT` to construct and return a `T_FBT` structure by value using a C99 compound literal.
4. Define `initT_FBTAlt` to accept a `T_FBT *` pointer and initialize the caller's structure directly in memory.
5. Set up `main`, initialize standalone structures and an array of `T_FBT` elements using both helper functions, and print their member values.

```c
#include <stdio.h>                             // Provides access to standard console output functions (printf).
#include <stdint.h>                            // Provides exact-width integer types (int32_t, uint32_t).

// Map our manual's short aliases onto <stdint.h> for guaranteed 32-bit widths across all platforms.
typedef int32_t  s32;                          // Guaranteed 32-bit signed integer.
typedef uint32_t u32;                          // Guaranteed 32-bit unsigned integer.

typedef struct {                               // Define a custom structure with one signed and one unsigned member.
  s32 foo;                                     // 32-bit signed integer member.
  u32 bar;                                     // 32-bit unsigned integer member.
} T_FBT;                                       // Assign the user-defined type name T_FBT to the structure.

// Pattern 1: Construct and return a struct by value using a compound literal.
// Search term for deeper study: "C99 compound literal".
T_FBT initT_FBT(s32 foo, u32 bar) {            // Accept initial field values and return an initialized T_FBT.
  return (T_FBT){                              // Construct an inline T_FBT compound literal and return it by value.
    .foo = foo,                                // Set member foo to parameter foo.
    .bar = bar                                 // Set member bar to parameter bar.
  };
}

// Pattern 2: Populate an existing struct in place through an output pointer parameter.
void initT_FBTAlt(T_FBT *r) {                  // Accept a pointer to an existing T_FBT structure in caller memory.
  *r = initT_FBT(-26, 12);                     // Dereference r and assign the initialized struct returned by initT_FBT.
}

s32 main() {                                   // Define the main program entry point returning a 32-bit signed integer.
  // For simple, one-off structs, direct designated initialization at declaration is cleanest:
  //   T_FBT bazz = { .foo = -26, .bar = 12 };
  //
  // Helper initializer functions become especially valuable when initializing structures repeatedly,
  // computing dynamic default values, or resetting existing structs and array elements after declaration.

  T_FBT bazz = initT_FBT(-26, 12);             // Initialize bazz using Pattern 1 (return by value).

  T_FBT buzz = {};                             // Zero-initialize buzz first, then populate it via pointer.
  initT_FBTAlt(&buzz);                         // Initialize buzz using Pattern 2 (pass address &buzz).

  T_FBT arr = {};                              // Declare a 4-element array of T_FBT and zero-initialize all slots.
  arr = initT_FBT(-20, 60);                    // Assign index 0 by value using a compound literal return.
  initT_FBTAlt(&arr);                          // Populate index 1 in place by passing its address (&arr).
  arr = initT_FBT(-30, 80);                    // Assign index 2 by value using a compound literal return.
  initT_FBTAlt(&arr);                          // Populate index 3 in place by passing its address (&arr).

  printf("bazz.foo   = %i\n", bazz.foo);       // Prints -26.
  printf("bazz.bar   = %u\n", bazz.bar);       // Prints 12 (use %u for unsigned u32).
  printf("buzz.foo   = %i\n", buzz.foo);       // Prints -26.
  printf("buzz.bar   = %u\n", buzz.bar);       // Prints 12.
  printf("arr.foo = %i\n", arr.foo);           // Prints -20.
  printf("arr.bar = %u\n", arr.bar);           // Prints 60.
  printf("arr.foo = %i\n", arr.foo);           // Prints -26.
  printf("arr.bar = %u\n", arr.bar);           // Prints 12.
  printf("arr.foo = %i\n", arr.foo);           // Prints -30.
  printf("arr.bar = %u\n", arr.bar);           // Prints 80.
  printf("arr.foo = %i\n", arr.foo);           // Prints -26.
  printf("arr.bar = %u\n", arr.bar);           // Prints 12.

  return 0;                                    // Return 0 to signal successful program termination.
}
```

**Generated Output:**

```text
bazz.foo   = -26
bazz.bar   = 12
buzz.foo   = -26
buzz.bar   = 12
arr.foo = -20
arr.bar = 60
arr.foo = -26
arr.bar = 12
arr.foo = -30
arr.bar = 80
arr.foo = -26
arr.bar = 12
```

> [!TIP]
> **When to Return a Struct by Value vs. Passing an Output Pointer:**
> * **Return by Value (`initT_FBT`):** Best for small structures (typically `16` bytes or smaller, like 2D/3D vectors or `T_FBT` at `8` bytes), because modern 64-bit compilers return small structs directly inside CPU registers with zero memory overhead.
> * **Output Pointer (`initT_FBTAlt`):** Best for large structures or when initializing data inside an existing buffer or array without copying large blocks of memory across the stack.




















One last group of examples will cover passing arrays and their special treatment within C.  Arrays are treated as pointers when referred to by their name and always passed by reference.

Basic program with output showing how to pass an array, setup a function call, use sizeof for basic length calculations, and general setup of function main. (edited)

```
#include <stdio.h>
#include <stdint.h>

typedef char c8;
typedef int32_t s32;
typedef size_t length;

//arrays are pointers that are automatically passed
//by reference which means you can modify them
//without any special syntax    
void foo(c8 bar[], length len) {
  printf("len = %lu\n", len);
  printf("[%s]\n", bar);
  bar[0] = 'h';
  bar[6] = 'w';
}

s32 main() {
  //keep in mind there is a NULL automatically
  //added to end of char/string data declared
  //this way  
  c8 thud[] = "Hello World!";
  
  //there is no length or size of things in C
  //so you need to create little expressions like
  //this to determine those values
  //len will be calculated as 13, 12 + NULL
  length len = sizeof(thud) / sizeof(c8);

  foo(thud, len);
  
  //shows that the array was able to be updated
  //without having to declare the arguments
  //as pointers
  printf("post foo [%s]\n", thud);

  return 0;
}
```

**General Output:**
```
len = 13
[Hello World!]
post foo [hello world!]
```

Passing multi-dimensional arrays is little more complicated, you just need to remember that the last dimension needs to match element bounds of the array you will be passing.  Other than that, no fancy pointer stuffs required.  Here's another basic program with output showing how to use strlen, pass a multi-dimensional array to a function, modify a some things in it verifying the by reference state of arrays, and the general setup of function main.

```
#include <stdio.h>
#include <stdint.h>
#include <string.h> //just for strlen()

typedef char c8;
typedef int32_t s32;
typedef size_t length;

//this shows passing a multi-dimensional array
//as as an argument
//you must declare the number of elements in the last
//dimension of the arrays if it is multi-dimensional
//it will also be treated just like single-dimension
//arrays as a pointer by name and by reference
void foo(c8 bar[][20], length len) {
  printf("len = %lu\n", len);
  //we are using strlen() here to get the length of
  //each of the strings inside the array
  //since they are declared with max 19 characters + NULL [20]
  //we need another way to track the length
  //strlen() returns the length to the first NULL character
  printf("bar[0] len = %2lu [%s]\n",strlen(bar[0]), bar[0]);
  printf("bar[1] len = %2lu [%s]\n",strlen(bar[1]), bar[1]);
  printf("bar[2] len = %2lu [%s]\n",strlen(bar[2]), bar[2]);
  bar[0][0] = 'h';
  bar[0][6] = 'w';
  bar[1][0] = 'f';
  bar[2][0] = 'm';
  bar[2][6] = 'd';
}

s32 main() {
  //keep in mind there is a NULL automatically
  //added to end of char/string data declared
  //this way for each literal
  //when you're dealing with multi-dimensional
  //arrays you do need to specify the number of
  //elements in the last dimension
  c8 thud[][20] = {
    {"Hello World!"},
    {"Foobar"},
    {"Multi-Dimensional"}
  };
  
  //this will give you the total size of thud
  //since there are 3 elements by 20 you should
  //see 60 stored in len
  //the NULL calculations in this case don't matter
  //because we have set a hard size for the char/string
  //buffers despite a NULL being added to the end of
  //each of the string declares
  length len = sizeof(thud) / sizeof(c8);

  foo(thud, len);
  
  //shows that the array was able to be updated
  //without having to declare the arguments
  //as pointers
  puts("\npost foo");
  printf("thud[0] [%s]\n", thud[0]);
  printf("thud[1] [%s]\n", thud[1]);
  printf("thud[2] [%s]\n", thud[2]);
  return 0;
}
```

**General Output:**
```
len = 60
bar[0] len = 12 [Hello World!]
bar[1] len =  6 [Foobar]
bar[2] len = 17 [Multi-Dimensional]

post foo
thud[0] [hello world!]
thud[1] [foobar]
thud[2] [multi-dimensional]
```

So far we have only been dealing with one form of function main.  The following example will be the last one we explore for Function use.  There are times when we need to pass information to a program when it starts.  This is done with command line arguments.  The next basic example has output, and shows how to reconfigure main to accept arguments from the command line.

```
#include <stdio.h>
#include <stdint.h>

typedef char c8;
typedef int32_t s32;

//most of the time we are not writing programs that
//deal with anything being passed to it
//however, when you write tools or have a need for
//for another reason to pass something this is the
//form of function main you should use in place of
//s32 main() {}
//count is how many arguments were passed from the
//command line
//args[] is a list of strings that represent the
//arguments that were passed
s32 main(s32 count, c8 *args[]) {
  printf("number of arguments received = %i\n", count);
  
  //this assumes we have 2 args passed
  //bad things will happen if you do not pass
  //at least 2
  //arg[0] will always be the name of the program
  //the command line arguments always start at args[1]
  //from here will be the actual arguments passed
  //to the program during execution
  printf("args[0] = [%s]\n", args[0]);
  printf("args[1] = [%s]\n", args[1]);
  printf("args[2] = [%s]\n", args[2]);
  
  return 0;
}
```

**Command Line Input:**
```
./main foo bar
```

**General Output:**
```
number of arguments received = 3
args[0] = [./main]
args[1] = [foo]
args[2] = [bar]
```

Now that we have hit some the basic building blocks of coding, in order to move forward there is a need to understand some other basic concepts around Operators and Expression building.  In order to move into branching and flow control these topics need to be addressed first.

## Part 7: Operators and Expressions

In C, there are several types of Operators to explore.  They fall into groups, such as Mathematical, Unary, Relational, Logical, Bitwise, Assignment, Comma and Conditional.  Each group of Operators are used to create Expressions.  Expressions in C are made up of Variables, Functions and Operators. These are important for various flow and branch control uses in our programs.  Let's begin with exploring what we can do with these and how they will relate to future examples and programs we will be exploring in the book. 

### Mathematical Operators

Useful for basic maths operations.

```
Operator     Description
------------------------------------------------
  +          Adds
  -          Subtracts
  *          Multiplies
  /          Divides
  %          Modulus [Remainder from Division]
```

#### Example

Basic program with ouput showing how to use each of the Mathematical Operators, and general setup of function main.

```
#include <stdio.h>
#include <stdint.h>
#include <string.h>

typedef char c8;
typedef int32_t s32;
typedef uint64_t u64;
typedef float f32;

void formatOutput(c8 foo, s32 bar, u64 baz, f32 thud, c8 *operation) {
  printf("%s\n", operation);
  puts("-----------------");
  printf("foo  = %d\n",     foo);
  printf("bar  = %i\n",     bar);
  printf("baz  = %lu\n",    baz);
  printf("thud = %.3f\n\n", thud);  
}

void formatModulus(s32 array[], c8 group) {
  printf("Modulus [group%c]\n", group);
  puts("-----------------------");
  printf(
    "       0 1 2 3 4 5 6\n"
    "result %d %d %d %d %d %d %d\n\n",
    array[0], array[1], array[2], array[3], array[4], array[5], array[6]
  );  
}


s32 main() {
  //addition
  c8  aFoo  = 5 + 9;
  s32 aBar  = 3 + 7;
  u64 aBaz  = 6754 + 8653;
  f32 aThud = 3.4f + 11.123f;

  formatOutput(aFoo, aBar, aBaz, aThud, "Addition");

  //subtraction
  c8  sFoo  = 5 - 9;
  s32 sBar  = 3 - 7;
  u64 sBaz  = 6754 - 8653;
  f32 sThud = 3.4f - 11.123f;

  formatOutput(sFoo, sBar, sBaz, sThud, "Subtraction");

  //multiplication
  c8  mFoo  = 5 * 9;
  s32 mBar  = 3 * 7;
  u64 mBaz  = 6754 * 8653;
  f32 mThud = 3.4f * 11.123f;

  formatOutput(mFoo, mBar, mBaz, mThud, "Multiplication");

  //division
  c8  dFoo  = 45 / 9;
  s32 dBar  = 21 / 7;
  u64 dBaz  = 6000 / 2000;
  f32 dThud = 3.4f / 11.123f;

  formatOutput(dFoo, dBar, dBaz, dThud, "Division");

  //modulus
  s32 groupX[] = {0 % 2, 1 % 2, 2 % 2, 3 % 2, 4 % 2, 5 % 2, 6 % 2};
  s32 groupY[] = {0 % 3, 1 % 3, 2 % 3, 3 % 3, 4 % 3, 5 % 3, 6 % 3};
  s32 groupZ[] = {0 % 4, 1 % 4, 2 % 4, 3 % 4, 4 % 4, 5 % 4, 6 % 4};

  formatModulus(groupX,'X');
  formatModulus(groupY,'Y');
  formatModulus(groupZ,'Z');

  return 0;
}
```

**General Output:**
```
Addition
-----------------
foo  = 14
bar  = 10
baz  = 15407
thud = 14.523

Subtraction
-----------------
foo  = -4
bar  = -4
baz  = 18446744073709549717
thud = -7.723

Multiplication
-----------------
foo  = 45
bar  = 21
baz  = 58442362
thud = 37.818

Division
-----------------
foo  = 5
bar  = 3
baz  = 3
thud = 0.306

Modulus [groupX]
-----------------------
       0 1 2 3 4 5 6
result 0 1 0 1 0 1 0

Modulus [groupY]
-----------------------
       0 1 2 3 4 5 6
result 0 1 2 0 1 2 0

Modulus [groupZ]
-----------------------
       0 1 2 3 4 5 6
result 0 1 2 3 0 1 2
```

The only Operator that tends to cause confusion is the Modulus Operator [%].  Let's dissect the output from the arrays that we built help in groupX, groupY and groupZ.

```
s32 groupX[] = {0 % 2, 1 % 2, 2 % 2, 3 % 2, 4 % 2, 5 % 2, 6 % 2};

Modulus [groupX]
-----------------------
       0 1 2 3 4 5 6
result 0 1 0 1 0 1 0
```

Modulus works by producing the remainder result from a division operation.

```
        R
0 / 2 = 0
1 / 2 = 1
2 / 2 = 0
3 / 2 = 1
4 / 2 = 0
5 / 2 = 1
6 / 2 = 0
```

This is useful if you need to restrict numbers to a range.  It will create a repeating cycle that has great utility.  We'll see the modulus operator in use when we get to writing some of our Containers, specifically in the Queue example.

### Roll Over and Value Side-Effects

One other thing we need to address is the side-effect of the following Expression.  

```
u64 sBaz  = 6754 - 8653;
```

This causes what is known as Roll Over.  Since u64 is declared as _typedef uint64_t u64_, this is an unsigned type.  The value of 8653 is greater than 6754, so when the subtraction operation takes place, C does not complain at all, it just rolls over to 18446744073709551615 which is the unsigned long long maximum value and continues the subtraction beyond 0.  This is why we see a strange value when we look at the result for sBaz.  

```
baz  = 18446744073709549717
```

There are no exceptions, or any warnings of any kind, where other languages would throw something like an out of bounds error.  C does not guarantee errors of this nature.  If you see strange results, you have likely caused Roll Over, some other form of Undefined Behaviour or you caused a segmantation fault and crashed your program.

```
#include <stdio.h>
#include <stdint.h>

typedef int32_t  s32;
typedef int64_t  s64;
typedef uint64_t u64;

int main() {
  // If we take the unsigned long long max value and subtract
  // the roll over value that was output above we see another
  // peculiarty that is likely to trip up programmers.
  
  u64 uFoo = 18446744073709551615ULL - 18446744073709549717ULL;

  printf("%Lu\n", foo);

  // The original expression above that showed the roll over
  u64 uBaz  = 6754 - 8653;

  printf("%Lu\n", sBaz);

  // Taking a signed long long and doing the same is going to
  // create a value that has a signed part and be larger by
  // one than the rolled over expression using the ULL values.
  
  s64 sFoo = 6754 - 8653;

  printf("%Ld\n", sBaz);
  
  return 0;
}
```

**Generated Output:**
```
1898
18446744073709549717
-1899
```

We need to consider the range of values to understand what is actually taking place here.

> u64 uBaz  = 6754 - 8653;

Then ranges to consider are the 0 to 6754.  We need to remember there is 0 here.  Before the Roll Over takes place, we cross the 0 accounting for our off by one error.

> u64 uFoo = 18446744073709551615ULL - 18446744073709549717ULL;

When we takes the above expression, this has already crossed the 0 to 6754 and then subtracted 1898 from the _unsigned long long_ max which gives us the Roll Over value of 18446744073709549717.  This is a problem if you forget during the ranges we actually had 6755 numbers that were passed through during the subtraction before we took the remaining value of 1898 from the _unsigned long long_ max.  

You can see the values do not match on the expressions with uFoo and sFoo when you try to account for what is going on.

> 1898 and abs(-1899) are off by one

NOTE: Do not forget to account for these types of annomalies when you're trying to figure out what happened.  This is another area where off by one errors are most likely to occur.  Side-effects of Roll Over can be problematic if you're trying to maths out what is happening.  Remember to always take into account signed and unsigned minimum and maximums. When in doubt, always write code that tests what the compiler is doing on your given hardware.  It is the only way to get an authoritive answer.

> "The handling of overflow, divide check, and other exceptions in expression evaluation is not defined by the language.  Most existing implementations of C ignore overflow in evaluation of signed integral expressions and assignments, but this behavior is not guaranteed."
> K&R (Second Edition) [Page 200]

This has not been updated in the C standard for the most part either.  This is compiler dependent.  Below we'll look at some of things you might encounter as side-effects.  Here is a basic program with output showing features of Roll Over, and setup of function main.

```
#include <stdio.h>
#include <stdint.h>
#include <limits.h>

typedef int32_t s32;
typedef int16_t s16;

s32 main() {
  s16 foo = INT16_MIN;
  s16 bar = INT16_MAX;
  
  printf("%d - 1 = %d\n", foo, (s16)(foo - 1));
  printf("%d + 1 = %d\n", bar, (s16)(bar + 1));

  printf("%d", 3 / 0);

  return 0;
}
```

**Compiler Output:**
```
main.c: In function ‘main’:
main.c:16:18: warning: division by zero [-Wdiv-by-zero]
   printf("%d", 3 / 0);
                  ^
```

**General Output:**
```
-32768 - 1 = 32767
32767 + 1 = -32768
Floating point exception (core dumped)
```

C is going to require you get to know your compiler.  As you can see from the warning, it is complaining about the divide by zero.  Which is Undefined Behaviour so every compiler is going to do something different.  In the case of GCC, it causes a segmentation fault (core dump) in relation to floating point maths.  We can clearly see the Roll Over taking place on the minimum and maximum values.  Here's another basic program with output showing other features of Roll Over, and setup of function main.

```
#include <stdio.h>
#include <stdint.h>
#include <limits.h>

typedef int32_t s32;
typedef uint16_t u16;

s32 main() {
  // All unsigned types default to 0 as their minimum.
  u16 foo = 0; 
  u16 bar = UINT16_MAX;
  
  printf("%u - 1 = %u\n", foo, (u16)(foo - 1));
  printf("%u + 1 = %u\n", bar, (u16)(bar + 1));

  return 0;
}
```

**General Output:**
```
0 - 1 = 65535
65535 + 1 = 0
```

NOTE: If you are encountering oddities, check your maths, range, limits, bounds, operators, casts, and heed warnings from the compiler.  This did not cover Not A Number [NAN], Infinity [INF] and other things that go wrong with Floating Point Types.  You are encouraged to explore with code what your specific compiler is going to do in relation to what you are expecting.  They may not always agree.  If things are still exploding, hit godbolt, dump debug values, worst case ask for help if you're just lost. 

### Unary Operators

These Operators come in a few different contexts.

```
Operator  Prefix  Postfix  Description
-------------------------------------------------------------------------------------
  -         Y        N     declares a value as negative
  +         Y        N     pretty much useless in C [effectively never used]
  --        Y        Y     decrement by 1
  ++        Y        Y     increment by 1
  !         Y        N     negation/checks if something equals zero
  &         Y        N     get the address of something
  *         Y        N     get the value stored at a pointer address [dereference]
  sizeof    Y        N     get the size of something
```

As always, let's write some code.  We'll gloss over &, \*, and sizeof operator, since we already covered those in the Pointer Basics section.  Here is a basic program with output covering the - and + Unary Operators, and setup of function main. (edited)

```
#include <stdio.h>
#include <stdint.h>

typedef char c8;
typedef uint16_t u16;
typedef int32_t s32;
typedef uint32_t u32;

s32 main() {
  s32 foo = -23;
  //+ unary doesn't convert to plus
  //doesn't really do much at all
  //was adopted in C++ for operator
  //overloading symmetry
  //as mentioned in C it doesn't really
  //do anything until you look at the
  //assembly emitted by the compiler
  printf("(s32)+foo  [%d]\n", (s32)+foo);

  c8 bar = -12;
  printf("bar        [%d]\n", bar);
  printf("+bar       [%d]\n", +bar);
  
  //- unary operator works like it
  //does in standard maths
  //- on a positive will convert it
  //to negative and a - on a negative
  //will convery it to a positive
  printf("-bar       [%d]\n", -bar);
  bar = -bar;
  printf("bar = -bar [%d]\n", bar);

  return 0;
}
```

**General Output:**
```
(s32)+foo  [-23]
bar        [-12]
+bar       [-12]
-bar       [12]
bar = -bar [12]
```

In conclusion, the +  prefix operator, at least in the context of GCC, is useless.  This may differ based on the compiler you are using.  Next we will look at the decrement and increment operators. (edited)

```
#include <stdio.h>
#include <stdint.h>

typedef int32_t s32;
typedef uint32_t u32;

s32 main() {
  s32 foo = 7;
  printf("foo [%d]\n\n", foo);
  //when a variable is isolated from an expression
  //it doesn't matter if the increment or decrement
  //is pre or postfixed
  
  ++foo;
  printf("++foo [%d]\n", foo);
  
  foo = 7;
  foo++;
  printf("foo++ [%d]\n\n", foo);

  foo = 7;
  --foo;
  printf("--foo [%d]\n", foo);
  
  foo = 7;
  foo--;
  printf("foo-- [%d]\n\n", foo);

  //where things begin to get complicated is when
  //the increment or decrement are used in an
  //expression, argument, or other context where
  //time of lookup and effect matter
  foo = 7;
  //this will pre increment the value of foo
  //then use the value so ++foo would become
  //a value of 8 then be used hence we will
  //see 8 for ++foo and after will also report
  //a value of 8 since the value was pre incremented
  printf("++foo [%d]\n", ++foo);
  printf("after [%d]\n\n", foo);

  foo = 7;
  //post increment uses the value of foo first
  //then increments it after we used it
  //we should see 7 then 8
  printf("foo++ [%d]\n", foo++);
  printf("after [%d]\n\n", foo);

  foo = 7;
  //the decrement operator will work the
  //same as increment merely working to
  //decrease the value under the same
  //circumstances instead
  printf("--foo [%d]\n", --foo);
  printf("after [%d]\n\n", foo);

  foo = 7;
  printf("foo-- [%d]\n", foo--);
  printf("after [%d]\n\n", foo);

  return 0;
}
```

**General Output:**
```
foo [7]

++foo [8]
foo++ [8]

--foo [6]
foo-- [6]

++foo [8]
after [8]

foo++ [7]
after [8]

--foo [6]
after [6]

foo-- [7]
after [6]
```

We do need to address some common problems programmers get into with the increment and decrement operators.  They are famous for creating undefined behaviour and other oddities.  Let's explore a few of them.  Keep in mind in each of these scenarios it will be impossible to predict what the compiler is going to do, or the sequence modern processes may execute it.  The following are guaranteed to produce unpredictable results and should be avoided.  The following examples may produce the results you are expecting, but this is not going to be consistently predictable everywhere.

#### Examples of Undefined Behaviour from Increment or Decrement Side-Effects

```
#include <stdio.h>
#include <stdint.h>

typedef int32_t s32;

s32 main() {
  s32 foo = 42;
  s32 bar = 8;

  printf("%i\n\n", ++foo + bar++ - ++bar);

  return 0;
}
```

**Compiler Output [compiled with -Wall]:**
```
main.c: In function ‘main’:
main.c:10:31: warning: operation on ‘bar’ may be undefined [-Wsequence-point]
   printf("%i\n\n", ++foo + bar++ - ++bar);
```

**General Output:**
```
41
```

```
#include <stdio.h>
#include <stdint.h>

typedef int32_t s32;

s32 main() {
  s32 foo = 42;
  foo = ++foo;

  printf("%i\n\n", foo);

  return 0;
}
```

**Compiler Output [compiled with -Wall]:**
```
main.c: In function ‘main’:
main.c:8:7: warning: operation on ‘foo’ may be undefined [-Wsequence-point]
   foo = ++foo;
```

**General Output:**
```
43
```

```
#include <stdio.h>
#include <stdint.h>

typedef int32_t s32;

s32 main() {
  s32 foo[3] = {};
  s32 i = 0;

  foo[i] = ++i;
  foo[i] = ++i;
  foo[i] = ++i;

  printf("foo[0] = %i\n", foo[0]);
  printf("foo[1] = %i\n", foo[1]);
  printf("foo[2] = %i\n", foo[2]);
  
  return 0;
}
```

**Compiler Output [compiled with -Wall]:**
```
main.c:10:12: warning: unsequenced modification and access to 'i' [-Wunsequenced]
  foo[i] = ++i;
      ~    ^
main.c:11:12: warning: unsequenced modification and access to 'i' [-Wunsequenced]
  foo[i] = ++i;
      ~    ^
main.c:12:12: warning: unsequenced modification and access to 'i' [-Wunsequenced]
  foo[i] = ++i;
      ~    ^
3 warnings generated.
```

**General Output:**
```
foo[0] = 0
foo[1] = 1
foo[2] = 2
```

```
#include <stdio.h>
#include <stdint.h>

typedef int32_t s32;

void undefinedBehaviour(s32 foo, s32 bar) {
  printf("%i\n", foo + bar);
}

s32 main() {
  s32 foo = 1;

  //the C standard does not define a mandatory
  //order in which your function arguments will be
  //handed to the function you are calling and
  //does not define the order they will be evaluated
  undefinedBehaviour(foo, ++foo);
  
  return 0;
}
```

**Compiler Output [compiled with -Wall]:**
```
main.c: In function ‘main’:
main.c:17:27: warning: operation on ‘foo’ may be undefined [-Wsequence-point]
   undefinedBehaviour(foo, ++foo);
```

**General Output:**
```
4
```

NOTE: When you introduce a side-effect of this nature, you cause UNDEFINED BEHAVIOUR across your entire program.  The moment you lose the ability to predict what your code will do, and why, you can no longer guarantee stability, or expected results.  This is very bad.  There are other scenarios created with pointers and other things.  We'll explore those when we get to strings.  Do not use or reference something and modify it in the same expression, this will guarantee potential for unwanted side-effects.

Now that we have tackled some of the problems and basics of the increment and decrement operator lets go over some examples of the ! operator.

Basic program with output showing how the ! operator works, and setup of function main.

```
#include <stdio.h>
#include <stdint.h>

typedef int32_t s32;

s32 main() {
  //this is our first introduction to a
  //logical operator
  //with any logical operator it will
  //be working on a bitwise level and
  //have a truth table

  //input       ouput
  //not 0  ->     0
  //  0    ->     1

  //not 0 literally means any value
  //that does not equal zero
  //the ! operator will make it zero
  s32 bar  = 1;
  s32 baz  = 10;
  s32 thud = 23;
  s32 fuzz = -42;

  printf("bar  %i\n", !bar);
  printf("baz  %i\n", !baz);
  printf("thud %i\n", !thud);
  printf("fuzz %i\n", !fuzz);

  //but if we have a value of 0
  //it will set it to a value of 1
  s32 foo  = 0;  

  printf("foo  %i\n", !foo);
  
  return 0;
}
```

**General Output:**
```
bar  0
baz  0
thud 0
fuzz 0
foo  1
```

We are going to skip over the & and sizeof operators as we've covered them prior and end this group with looking at the unary bitwise operator ~.

Basic program with output showing how the ~ operator works, and general setup of function main.  

```
#include <stdio.h>
#include <stdint.h>

typedef char c8;
typedef int32_t s32;

void dumpFoo(char where[], c8 foo) {
  printf("%s\n", where);
  printf("foo [%%c]  %c\n", foo);
  printf("foo [%%hhu] %hhu\n\n", foo);
}

s32 main() {  
  c8 foo = '(';
  dumpFoo("Base", foo);
  
  foo = ~foo;  
  dumpFoo("Post 1st ~", foo);
  
  foo = ~foo;
  dumpFoo("Post 2nd ~", foo);
  
  return 0;
}
```

**General Output:**
```
Base
foo [%c]  (
foo [%hhu] 40     //bit wise 00101000

Post 1st ~
foo [%c]  �
foo [%hhu] 215    //bit wise 11010111   

Post 2nd ~
foo [%c]  (
foo [%hhu] 40     //bit wise 00101000
```

Useful when you want to completely flip the bits of something you're working on.  When you're dealing with a scenario that needs flags, or attributes, or some other things inside an API, you'll find bitwise operators to be very useful. (edited)

### Relational Operators

Below is a table of each of the operators in this group.  As always, we'll keep it brief, then dive into some code.

```
Operator   Definition
--------------------------------------
   >       greater than
   <       less than
  >=       greater than or equal to
  <=       less than or equal to
  ==       tests for equality
  !=       tests for inequality
```

Basic program with output showing how each of the Relational Operators works, a trick on how to use an array and some strings to fetch values based on tests conditions, and setup of function main.

```
#include <stdio.h>
#include <stdint.h>

typedef char c8;
typedef int32_t s32;

void evaluate(s32 lValue, s32 rValue) {
  //since we haven't learned how to use if
  //statements yet, or ternary if statements
  //we can use a char array of 2 strings
  //buff[0] = "false"
  //buff[1] = "true"
  c8 *buff[] = {"false","true"};
  //displays the relational states of each
  //possible relational operator for values
  //that were passed to the function
  //the true/false is looked up based on the
  //evaluation of each expression
  //for instance if we look at the first one
  //lValue > rValue
  //if lValue is greather than rValue it will
  //return 1 [true] else it will return 0 [false]
  printf("%i >  %i = %s\n", lValue, rValue, buff[lValue > rValue]);
  printf("%i <  %i = %s\n", lValue, rValue, buff[lValue < rValue]);
  printf("%i >= %i = %s\n", lValue, rValue, buff[lValue >= rValue]);
  printf("%i <= %i = %s\n", lValue, rValue, buff[lValue <= rValue]);
  printf("%i == %i = %s\n", lValue, rValue, buff[lValue == rValue]);
  printf("%i != %i = %s\n\n", lValue, rValue, buff[lValue != rValue]);
}

s32 main() {
  //you can modify these calls to function
  //evaluate to figure out how each of the
  //relational operators works based on
  //inputs for lValue and rValue
  evaluate(1,1);
  evaluate(1,2);
  evaluate(2,1);
  evaluate(-10,20);
  evaluate(20,10);
  evaluate(42,16);

  return 0;
}
```

**General Output:**
```
1 >  1 = false
1 <  1 = false
1 >= 1 = true
1 <= 1 = true
1 == 1 = true
1 != 1 = false

1 >  2 = false
1 <  2 = true
1 >= 2 = false
1 <= 2 = true
1 == 2 = false
1 != 2 = true

2 >  1 = true
2 <  1 = false
2 >= 1 = true
2 <= 1 = false
2 == 1 = false
2 != 1 = true

-10 >  20 = false
-10 <  20 = true
-10 >= 20 = false
-10 <= 20 = true
-10 == 20 = false
-10 != 20 = true

20 >  10 = true
20 <  10 = false
20 >= 10 = true
20 <= 10 = false
20 == 10 = false
20 != 10 = true

42 >  16 = true
42 <  16 = false
42 >= 16 = true
42 <= 16 = false
42 == 16 = false
42 != 16 = true
```

### Logical Operators

This is a short group, we have already explored one with the Unary Operator !.  The other two logical operators are as follows.

```
Operator   Description
  &&       logical and
  ||       logical or
   !       logical not
```

Basic program with output showing how the Logical Operators function, and general setup of function main.

```
#include <stdio.h>
#include <stdint.h>

typedef char c8;
typedef int32_t s32;

void evaluate(s32 lValue1, s32 rValue1, s32 lValue2, s32 rValue2) {
  c8 *buff[] = {"false","true"};
  
  //when dealing with the && operator
  //both expressions must be true
  //the || operator only requires that
  //one of the expressions is true
  //you can see from the tables generated
  //how this works logically
  printf("%i > %i && %i != %i = %s\n",
    lValue1, rValue1, lValue2, rValue2,
    buff[lValue1 > rValue1 && lValue2 != rValue2]
  );

  printf("%i > %i || %i != %i = %s\n",
    lValue1, rValue1, lValue2, rValue2,
    buff[lValue1 > rValue1 || lValue2 != rValue2]
  );

  printf("%i > %i && %i == %i = %s\n",
    lValue1, rValue1, lValue2, rValue2,
    buff[lValue1 > rValue1 && lValue2 == rValue2]
  );

  printf("%i > %i || %i == %i = %s\n\n",
    lValue1, rValue1, lValue2, rValue2,
    buff[lValue1 > rValue1 || lValue2 == rValue2]
  );
}

s32 main() {
  //you can modify these calls to function
  //evaluate to figure out how each of the
  //relational operators works based on inputs
  //for lValue1, rValue1, lValue2, and rValue2
  evaluate(1,1,3,4);
  evaluate(1,2,5,2);
  evaluate(2,1,2,2);
  evaluate(-10,20,9,2);
  evaluate(20,10,2,2);
  evaluate(42,16,6,6);

  return 0;
}
```

**General Output:**
```
1 > 1 && 3 != 4 = false
1 > 1 || 3 != 4 = true
1 > 1 && 3 == 4 = false
1 > 1 || 3 == 4 = false

1 > 2 && 5 != 2 = false
1 > 2 || 5 != 2 = true
1 > 2 && 5 == 2 = false
1 > 2 || 5 == 2 = false

2 > 1 && 2 != 2 = false
2 > 1 || 2 != 2 = true
2 > 1 && 2 == 2 = true
2 > 1 || 2 == 2 = true

-10 > 20 && 9 != 2 = false
-10 > 20 || 9 != 2 = true
-10 > 20 && 9 == 2 = false
-10 > 20 || 9 == 2 = false

20 > 10 && 2 != 2 = false
20 > 10 || 2 != 2 = true
20 > 10 && 2 == 2 = true
20 > 10 || 2 == 2 = true

42 > 16 && 6 != 6 = false
42 > 16 || 6 != 6 = true
42 > 16 && 6 == 6 = true
42 > 16 || 6 == 6 = true
```

As mentioned we're skipping the ! operator and moving on to the next group of operators.

### Bitwise Operators

C provides six bit manipulation operators and are listed in the table below. These are most effectively used on Integer Types. Floating Point Types do not store their data in linear order and are made up of parts.

NOTE: Performing bitwise operations on Float Types without a strong understanding of their parts will cause Undefined Behaviour.

```
Operator  Description
--------------------------------------
   &      bitwise and
   |      bitwise or
   ^      bitwise exclusive or (xor)
   <<     bitwise left shift
   >>     bitwuse right shift 
   ~      bitwise not
```

Basic program with output showing the use of operators right shift, and, or, xor, and the general setup of function main. (edited)

```
#include <stdio.h>
#include <stdint.h>

typedef uint8_t u8;
typedef int32_t s32;

void c8ToBits(u8 byte) {
  printf(
    "%hhu%hhu%hhu%hhu%hhu%hhu%hhu%hhu [%hhu]\n",
    //to extract a specific bit we can use an
    //and mask that follows powers of 2
    //once we have the mask applied we
    //need to right shift so that we are
    //left with either a zeroed state or
    //a shifted value with a 1 in the rightmost
    //position
    
    //byte val 0b????????
    //128 mask 0b10000000
    (u8)((byte & 128) >> 7),  //if set 10000000 >> 7 yields 1 or 0 [1 or 0]
    //64  mask 0b01000000
    (u8)((byte & 64) >> 6),   //if set 01000000 >> 6 yields 01 or 000 [1 or 0]
    //32  mask 0b00100000
    (u8)((byte & 32) >> 5),   //if set 00100000 >> 5 yields 001 or 0000 [1 or 0]
    //16  mask 0b00010000
    (u8)((byte & 16) >> 4),   //if set 00010000 >> 4 yields 0001 or 00000 [1 or 0]
    //8   mask 0b00001000
    (u8)((byte & 8) >> 3),    //if set 00001000 >> 3 yields 00001 or 000000 [1 or 0]
    //4   mask 0b00000100
    (u8)((byte & 4) >> 2),    //if set 00000100 >> 2 yields 000001 or 0000000 [1 or 0]
    //2   mask 0b00000010
    (u8)((byte & 2) >> 1),    //if set 00000010 >> 1 yields 0000001 or 00000000 [1 or 0]
    //1   mask 0b00000001
    (u8)(byte & 1),           //if set 00000001 yields 00000001 or 000000000 [1 or 0]
    byte
  );
}

void dumpBitwise(u8 a, u8 b) {  
  printf("a [%3hhu]  - ",a);
  c8ToBits(a);
  printf("b [%3hhu]  - ",b);
  c8ToBits(b);  
  
  //and truth table
  //1 and 1 = 1
  //1 and 0 = 0
  //0 and 1 = 0
  //0 and 0 = 0

  printf("\na and b  - ");
  u8 foo = a & b;  
  c8ToBits(foo);
  
  //or truth table
  //1 or 1 = 1
  //1 or 0 = 1
  //0 or 1 = 1
  //0 or 0 = 0

  printf("a or b   - ");
  foo = a | b;
  c8ToBits(foo);
  
  //xor truth table
  //1 xor 1 = 0
  //1 xor 0 = 1
  //0 xor 1 = 1
  //0 xor 0 = 0

  printf("a xor b  - ");
  foo = a ^ b;
  c8ToBits(foo);

  //not truth table
  //1 = 0
  //0 = 1

  printf("not a    - ");
  foo = ~a;
  c8ToBits(foo);

  printf("not b    - ");
  foo = ~b;
  c8ToBits(foo);  
}

s32 main() {
  dumpBitwise('a',')');
  puts("\n--------------------\n");
  dumpBitwise('1','z');
  puts("\n--------------------\n");
  dumpBitwise(15,240);
  puts("\n--------------------\n");
  dumpBitwise(170,204);

  return 0;
}
```

**General Output:**
```
a [ 97]  - 01100001 [97]
b [ 41]  - 00101001 [41]

a and b  - 00100001 [33]
a or b   - 01101001 [105]
a xor b  - 01001000 [72]
not a    - 10011110 [158]
not b    - 11010110 [214]

--------------------

a [ 49]  - 00110001 [49]
b [122]  - 01111010 [122]

a and b  - 00110000 [48]
a or b   - 01111011 [123]
a xor b  - 01001011 [75]
not a    - 11001110 [206]
not b    - 10000101 [133]

--------------------

a [ 15]  - 00001111 [15]
b [240]  - 11110000 [240]

a and b  - 00000000 [0]
a or b   - 11111111 [255]
a xor b  - 11111111 [255]
not a    - 11110000 [240]
not b    - 00001111 [15]

--------------------

a [170]  - 10101010 [170]
b [204]  - 11001100 [204]

a and b  - 10001000 [136]
a or b   - 11101110 [238]
a xor b  - 01100110 [102]
not a    - 01010101 [85]
not b    - 00110011 [51]
```

Basic program with output showing how the left and right shift operators function, and general setup of function main.

```
#include <stdio.h>
#include <stdint.h>

typedef uint8_t u8;
typedef int32_t s32;

void c8ToBits(u8 byte) {
  printf(
    "%hhu%hhu%hhu%hhu%hhu%hhu%hhu%hhu [%hhu]\n", 
    (u8)((byte & 128) >> 7),    
    (u8)((byte & 64) >> 6),
    (u8)((byte & 32) >> 5),
    (u8)((byte & 16) >> 4),
    (u8)((byte & 8) >> 3),
    (u8)((byte & 4) >> 2),
    (u8)((byte & 2) >> 1),
    (u8)(byte & 1),
    byte
  );
}

s32 main() {
  //right shift does a divide by 2
  //with integer rounding
  puts("Right shift...");
  u8 foo = 0b10000000;
  c8ToBits(foo);
  c8ToBits(foo >> 1);
  c8ToBits(foo >> 2);
  c8ToBits(foo >> 3);
  c8ToBits(foo >> 4);
  c8ToBits(foo >> 5);
  c8ToBits(foo >> 6);
  c8ToBits(foo >> 7);

  puts("\n-----------------\n");
  //left shift does a multiply by 2
  //with integer rounding
  puts("Left shift...");
  u8 bar = 0b00000001;
  c8ToBits(bar);
  c8ToBits(bar << 1);
  c8ToBits(bar << 2);
  c8ToBits(bar << 3);
  c8ToBits(bar << 4);
  c8ToBits(bar << 5);
  c8ToBits(bar << 6);
  c8ToBits(bar << 7);
  

  puts("\n");
  u8 baz = 14 >> 1;  //divide 14 by 2
  c8ToBits(14);
  c8ToBits(baz);
  printf("baz = %hhu\n\n", baz);

  baz = 35 >> 1;     //divide 35 by 2
  c8ToBits(35);
  c8ToBits(baz);  
  printf("baz = %hhu\n\n", baz);

  baz = 14 << 1;     //multiply 14 by 2
  c8ToBits(14);
  c8ToBits(baz);  
  printf("baz = %hhu\n\n", baz);

  baz = 35 << 1;     //multiply 35 by 2
  c8ToBits(35);
  c8ToBits(baz);    
  printf("baz = %hhu\n", baz);

  return 0;
}
```

**General Output:**
```
Right shift...
10000000 [128]
01000000 [64]
00100000 [32]
00010000 [16]
00001000 [8]
00000100 [4]
00000010 [2]
00000001 [1]

-----------------

Left shift...
00000001 [1]
00000010 [2]
00000100 [4]
00001000 [8]
00010000 [16]
00100000 [32]
01000000 [64]
10000000 [128]


00001110 [14]
00000111 [7]
baz = 7

00100011 [35]
00010001 [17]
baz = 17

00001110 [14]
00011100 [28]
baz = 28

00100011 [35]
01000110 [70]
baz = 70
```

### Assignment Operators

There are a total of 11 operators of this kind available in C.  Now that we have covered the a majority of the basic operators the table below will show how they can be combined with the simple equals Assignment Operator to form Compound Assignment Operators.

```
           Operator   Equivalence          Description
--------------------------------------------------------------------------------            
Simple         =      var = value          general assignment
Compound      +=      var = var + value    addition and assignment
              -=      var = var - value    subtraction and assignment
              *=      var = var * value    multiplication and assignment
              /=      var = var / value    division and assignment
              %=      var = var % value    modulus and assignment
             <<=      var = var << value   bitwise shift left and assignment
             >>=      var = var >> value   bitwise shift right and assignment
              &=      var = var & mask     bitwise and with assignment
              |=      var = var | mask     bitwise or with assignment
              ^=      var = var ^ mask     bitwise xor with assignment
```

Basic program with output showing the general use of the Assignment Operators, several functions, and as always setup of function main.

```
#include <stdio.h>
#include <stdint.h>

typedef int32_t s32;

s32 main() {
  s32 foo = 0;                //general assignment
  printf("foo = %i\n", foo);

  foo += 1;                   //foo = foo + 1;
  printf("foo = %i\n", foo);
  
  foo -= 12;                  //foo = foo - 12;
  printf("foo = %i\n", foo);
  
  foo *= -6;                  //foo = foo * -6;
  printf("foo = %i\n", foo);
  
  foo /= 11;                  //foo = foo / 11;
  printf("foo = %i\n", foo);

  foo %= 5;                   //foo = foo % 5;
  printf("foo = %i\n", foo);

  foo <<= 3;                  //foo = foo << 3;
  printf("foo = %i\n", foo);

  foo >>= 2;                  //foo = foo >> 2;
  printf("foo = %i\n", foo);

  foo &= 0xFF00FF00FF;        //foo = foo & 0xFF00FF00FF;
  printf("foo = %i\n", foo);

  foo |= 0xFF00FF00FF;        //foo = foo | 0xFF00FF00FF;
  printf("foo = %i\n", foo);

  foo ^= 0xFF00FF00FF;        //foo = foo ^ 0xFF00FF00FF;
  printf("foo = %i\n", foo);

  return 0;
}
```

**General Output:**
```
foo = 0
foo = 1
foo = -11
foo = 66
foo = 6
foo = 1
foo = 8
foo = 2
foo = 2
foo = 16711935
foo = 0
```

### Comma Operator

We are only going to introduce it here.  No code showing its use will follow at this point.  This is technically an Unary Operator, and has very limited places where it can be used.  Its primary use is for sequencing side-effects from other expressions or operations.  Like many other operators in C, it shares multiple purposes generating confusion if context is not understood.  The , operator in this context should not be confused with compound variable declarations, function arguments lists, structure or union layouts.  Our use of the , operator will be limited in the future to for loops, macros, auxiliary computations of expressions in the same statement, complex returns, and avoiding the need for blocks and associated { block } braces.  Since we have not covered most of the parts of where this operator is used, it will be detailed later in each of the future programming concepts as we go over them.

### Conditional Operator

Sometimes we need to make assignments based on a decision. This is our introductory branching operator.  It's made up a few parts that must follow a specific order.  It uses an evaluation expression and has two state expressions representing true and false based on the logical result of the expression.  You will also hear the Conditional Operator commonly referred to as a ternary if statement.

Basic program with output showing an example using the ternary if statement, and the general setup of function main. (edited)

```
#include <stdio.h>
#include <stdint.h>

typedef int32_t s32;

//common form of simple find mininum of two integers
s32 minV1(s32 a, s32 b) {
  //introduction to if which will be the next section
  //but for this example we need to use it for context
  //of what not to do
  //the multiple returns in this code violate modern
  //coding ceoncepts around single entrance - single exit
  //this is spaghetti return statements
  //all functions should only have one return or
  //other method of exiting from it
  
  //checks to see if a is greater than b  
  if (a > b)
    //yes, so return b
    return b;
  else
    //no, so return a
    return a;
}                                  

s32 minV2(s32 a, s32 b) {
  //this is a better form of the above getting rid of the
  //multiple return statements using a variable declared as r
  //in this case we assign the default value of a to r
  int r = a;
  //only if a is greater than be set r = b
  if (a > b) r = b;
  //returns the value of r
  return r;
}

s32 minV3(s32 a, s32 b) {
  //this is what we are actually covering in this example
  //the construction of a ternary if from the above  
  //   if (a > b) ? return b : return a
  //with a ternary if we don't need the if 
  //we just need the expression then the ? operator
  //portion of the conditional
  //the remaining two expressions separated by the colon
  //are the true : false states of the original logical
  //resolution of the expression
  //so if a is greater than b then the return will
  //be equivalent to return b else it will be return a
  return (a > b) ? b : a;
}

//we have not covered the preprocessor yet, but this is
//generally what we would aim for in place of the functions
//above, they are completely unnecessary. we will cover
//the preprocessor after branching and loops.
#define minV4(a, b) (((a) > (b)) ? (b) : (a))

void compareFuncs(int a, int b) {
  printf("minV1(%i,%i) = %i\n", a, b, minV1(a,b));
  printf("minV2(%i,%i) = %i\n", a, b, minV2(a,b));
  printf("minV3(%i,%i) = %i\n", a, b, minV3(a,b));
  printf("minV4(%i,%i) = %i\n", a, b, minV4(a,b));
  puts("");
}

s32 main() {
  compareFuncs(3, 15);
  compareFuncs(-3, -15);
  compareFuncs(45, 23);
  compareFuncs(9, 8);

  return 0;
}
```

**General Output:**
```
minV1(3,15) = 3
minV2(3,15) = 3
minV3(3,15) = 3
minV4(3,15) = 3

minV1(-3,-15) = -15
minV2(-3,-15) = -15
minV3(-3,-15) = -15
minV4(-3,-15) = -15

minV1(45,23) = 23
minV2(45,23) = 23
minV3(45,23) = 23
minV4(45,23) = 23

minV1(9,8) = 8
minV2(9,8) = 8
minV3(9,8) = 8
minV4(9,8) = 8
```

Basic program with output showing some other examples of ternary if statements, and general setup of function main.

```
#include <stdio.h>
#include <stdint.h>

typedef int32_t s32;

s32 findMax(s32 a, s32 b, s32 c) {
  //normally we wouldn't use the /* comment */ format
  //but something with the syntax highlight linter
  //is getting confused by the code below and will
  //not colour code it correctly

  /*
  ternary if statements can be compounded making
  complex linear blocks of code this basically
  implements an if structure that follows like this
  
  if (a > b) {           //(a > b) ?
    if (a > c) {         //(a > c ?
      return a;          //a
    } else {             //:
      return c;          //c
    }                    //)
  } else {               //:
    if (b > c) {         //(b > c ?
      return b;          //b 
    } else {             //:
      return c;          //c
    }                    //)   
  }                      //;
  
  this is generally generally discoraged
  (a > b) ? (a > c ? a : c) : (b > c ? b : c);
  
  a more readable form would be
  */
  s32 t = (a > c) ? a : c;
  s32 f = (b > c) ? b : c;
  return  (a > b) ? t : f;
}

s32 main() {
  s32 foo = 3;
  s32 bar = 12;
  s32 baz = -8;

  printf("%i\n", findMax(foo, bar, baz));

  return 0;
}
```

**General Output:**
```
12
```

NOTE: Many online tutorials, books, and manuals may show something along the lines of this as a possible correct usage of ternary if statements.  

```
#include <stdio.h>

int main() {
  // if (2 > 1) {
  //   printf("if\n");
  // } else {
  //   printf("else\n");
  // }

  2 > 1 ? printf("if\n") : printf("else\n");

  return 0;
}
```

This is not a good usage.  Basic example with output showing a better form of the above, and general setup of function main.

```
#include <stdio.h>

int main() {
  // if (2 > 1) {
  //   printf("if\n");
  // } else {
  //   printf("else\n");
  // }

  printf("%s\n", (2 > 1) ? "if" : "else");
  
  return 0;
}
```

**General Output:**
```
if
```

### Zero is not always Zero

More problems are created when we consider the case of 0 with floating point numbers.  Like every other value stored inside a Floating Point Type, it will be approximated.  This creates confusion when programmers assign a value of 0 and then attempt to do comparisons only to find out 0 does not equal 0 in the world of approximated values.  We'll explore this more when we get to if branching.  This will require a basic understand of using epsilon ranges to approximate a value realtionship to 0.

#### Example 1: Issues with Floating Point Types and Approximations
Basic program with output.

1. showing various typedef assignments
2. using a portion of the C Standard Library to access Functions for output
3. exploring floating point representations of zero
4. testing certain floating point states of approximations
5. changing the character and width padding for floating point data
6. setup of function main.

```
#include <stdio.h>
#include <stdlib.h>
#include <stdint.h>

typedef int         s32;
typedef float       f32;
typedef double      f64;
typedef long double f80;

s32 main(int argc, char *argv[]) {
  f32 fltZero = 0.0F;
  f64 dblZero = 0.0;
  f80 decZero = 0.0L;
  
  printf("%.10f\n", fltZero);
  printf("%.10lf\n", dblZero);
  printf("%.10Lf\n", decZero);

  fltZero = 10.0F - 10.0F;
  dblZero = 10.0 - 10.0;
  decZero = 10.0L - 10.0L;

  printf("%.10f\n", fltZero);
  printf("%.10lf\n", dblZero);
  printf("%.10Lf\n", decZero);

  printf("(0.0 == 0.0F) %s\n", (0.0 == 0.0F) ? "True" : "False");

  // Everything looks fine to this point. Floating Point Types
  // do have a representation of 0.0 that can be exactly
  // stored. Things start to get janky when you start mixing
  // Floating Point Types. The more you work with floating point
  // data you are going to run into these results that produce
  // approximations of zero. It is generally not considered
  // good form to perform equality checks against various forms
  // of floating point data.

  printf("(23.45f == 23.45) %s\n", (23.45F == 23.45) ? "true" : "false");
  
  dblZero = 23.45F - 23.45;
  printf("%.10lf\n", dblZero);
 
  return 0;
}
```

**General Output**
```
0.0000000000
0.0000000000
0.0000000000
0.0000000000
0.0000000000
0.0000000000
(0.0 == 0.0F) True
(23.42f == 23.42) false
0.0000000763
```

[Return to Index](#index)

## Part 8: Introduction to Branching

In C there are if, else if and else statements that can make up one for of branching.  There is also the switch, case, default statements.  The ternary if operator we just went over, return statements we have been we have been using in every one of our examples to this point, and a few others that are generally discouraged from use.  These include continue, goto, labels and the function exit.  One last but slightly deficient important statement is break.  Limitations of the break statement in some contexts requires we drag the goto statement into use.

As we have already found, there are many cases where an if statement is easily replaced.  But we will start with it, and show alternatives if available. (edited)

Basic example with output showing how to create the simplest form of a branching setup for loop control using goto, and a general setup of function main.

NOTE: This is merely for example, and not a general recommendation on how to solve a problem.  It's a prime example of the mess goto statements make.  Early programming languages did not have the syntax to create better models of code structure.  The Assembly Language uses a lower model of this style of label and goto statement, except they are a series of instructional codes based on jmp which is short for jump. (edited)

```
#include <stdio.h>
#include <stdint.h>

typedef int32_t s32;

s32 main() {
  s32 foo = 0;
  
  //this is a label
  //they are used for goto statements
  //so they know where to jump to
  //this creates a label called loopHead
  loopHead:
    //prints out the state of foo 
    printf("%i\n", foo++);
    //checks to see if foo > 10
    //if so, goto afterLoop to escape it
    if (foo > 10) goto afterLoop;
  //this creates the loop
  //if we don't goto afterLoop this
  //will goto loopHead doing another iteration
  //of a loop
  goto loopHead;

  //escape label so we have somewhere to
  //goto and escape the loop
  afterLoop:
  return 0;
}
```

**General Output:**
```
0
1
2
3
4
5
6
7
8
9
10
```

Now that we know what not to do with a basic introduction to the goto and labels, we'll move on to more basic examples of using if, else if, and else, and general setup of function main.

```
#include <stdio.h>
#include <stdint.h>

typedef char c8;
typedef int32_t s32;

s32 main(s32 count, c8 *args[]) {
  //if does not require block braces { }
  //if each if, else if, or else only contains
  //a single statement of code
  //comments do not count against the single statement
  if (count > 1 && count < 4)
    //if count is greater than 1 and count is less than 4 is true
    printf("count = %d\n", count);
  else if (count >= 4) 
    //if count is greater than or equal to 4 is true
    puts("Too many arguments passed from the command line.");
  else
    //else neither of the above conditions were met
    //so we trigger this
    puts("Not enough arguments passed from the command line.");
  
  return 0;
}
```

**Command Line Input:**
```
./main
```

**General Output:**
```
Not enough arguments passed from the command line.
```

**Command Line Input 1:**
```
./main foo
```

**General Output:**
```
count = 2
```

**Command Line Input 2:**
```
./main foo bar
```

**General Output:**
```
count = 3
```

**Command Line Input 3:**
```
./main foo bar baz
```

**General Output:**
```
Too many arguments passed from the command line.
```

Basic example with output showing how to setup another basic if, else if block of statements and condition where thinking about initialisation of a declare can take the place of an else, also general setup of function main.

```
#include <stdio.h>
#include <stdint.h>

typedef char c8;
typedef unsigned char u8;
typedef int32_t s32;

c8 getLetter(u8 grade) {
  //this takes the place of the general else
  //if we default the initialisation assignment
  //to 'F' we can save a statement and assignment
  //if we had done and initial declare as
  //c8 r = 0; then we need to have an
  //else r = 'F' at the end of the if statement
  //blocks, so in this case we just assign it
  //this way so we don't need it
  c8 r = 'F';
  
  //test if grade passed is greater than or equal to 80
  if (grade >= 80) r = 'A';       //yes so set the grade to 'A'
  //else test if grade passed is greater than or equal to 70
  else if (grade >= 70) r = 'B';  //yes so set the grade to 'B'
  //else test if grade passed is greater than or equal to 60
  else if (grade >= 60) r = 'C';  //yes so set the grade to 'C'
  //else test if grade passed is greater than or equal to 50
  else if (grade >= 50) r = 'D';  //yes so set the grade to 'D'

  return r;
}

s32 main() {
  printf("%c\n", getLetter(90));
  printf("%c\n", getLetter(45));
  printf("%c\n", getLetter(52));
  printf("%c\n", getLetter(79));
  printf("%c\n", getLetter(66));

  return 0;
}
```

**General Output:**
```
A
F
D
B
C
```

Basic example showing how to test for the failure of a malloc call, and general setup of function main.

```
#include <stdlib.h>
#include <stdio.h>
#include <stdint.h>

typedef int32_t s32;

//remember when we need to allocate memory to a pointer
//and pass it through as an argument we must remember
//to use a pointer to a pointer **
s32 getMemory(void **toAllocate, s32 mbs) {
  //set r = 1 to default the return state to
  //a success state
  s32 r = 1;
  
  //and make sure we use the single dereference to
  //the pointer we are trying to allocate an address to
  *toAllocate = malloc(1000000 * mbs);
  
  //this tests to see if the malloc failed
  //if malloc fails it will return 0 [NULL]
  //so in this case we are testing if *toAllocate
  //is equal to 0 by using the ! operator
  //if not *toAllocate then set r = 0
  //this is our failed return state
  if (!(*toAllocate)) r = 0;   
    
  return r;
}

s32 main() {
  void *ptr = NULL;
  
  //run several tests to see how much RAM can be allocated
  //on the system...

  //checks to if the return state from the call to getMemory
  //is anything but 0
  //we do not need to use the block {} braces in part of the
  //if statements because there is more than one statement
  //contained within part of one of the logical states
  if (getMemory(&ptr, 1)) {
    //it succeeded so show a success message
    puts("Got 1 MB of memory successfully.");
    
    //free the memory we requested to send it back
    //to the memory pool
    free(ptr);    
  //the call to getMemory failed so trigger the else
  } else puts("Failed to get 1 MB of memory.");

  //these are just repeats of the above and could be
  //coded into a function, however these are left as
  //is to reinforce a concept of sequential if chains
  if (getMemory(&ptr, 500)) {
    puts("Got 500 MB of memory successfully.");
    free(ptr);
  } else puts("Failed to get 500 MB of memory.");

  if (getMemory(&ptr, 1000)) {
    puts("Got 1 GB of memory successfully.");
    free(ptr);
  } else puts("Failed to get 1 GB of memory.");

  if (getMemory(&ptr, 10000)) {
    puts("Got 1 TB of memory successfully.");
    free(ptr);
  } else puts("Failed to get 1 TB of memory.");

  if (getMemory(&ptr, 100000)) {
    puts("Got 10 TB of memory successfully.");
    free(ptr);
  } else puts("Failed to get 10 TB of memory.");

  if (getMemory(&ptr, 1000000)) {
    puts("Got 100 TB of memory successfully.");
    free(ptr);
  } else puts("Failed to get 100 TB of memory.");

  return 0;
}
```

**General Output:**
```
Got 1 MB of memory successfully.
Got 500 MB of memory successfully.
Got 1 GB of memory successfully.
Got 1 TB of memory successfully.
Got 10 TB of memory successfully.
Failed to get 100 TB of memory.
```

We don't know actually how much memory we could allocate on this given system, but it's somewhere between 10 terabytes and less than 100 terabytes of RAM.  This is pretty considerable.  The typical modern desktop computer maxes out as of the writing of this manual between 8 GB and 16 GB according to the latest Steam Hardware Survey [May 2021].  When the code above was run it was executed on a cloud based server which has considerably more memory than a computer you may have access to.

NOTE: Remember that the Operating System, Drivers, Services, and other Software that may be running on the system will be consuming memory.  Just because your machine may have 8 GB of RAM, you may at any given point in time only have access to about 4 GB of RAM that are not in use.  RAM is not unlimited like many courses teach, and should be treated as a finite resource and managed accordingly.

Basic program with output showing how to read and parse simple arguments from the command line, nest if statements, format complex expressions for readability, and general setup of function main.

```
#include <stdio.h>
#include <stdint.h>

typedef char c8;
typedef int32_t s32;

void showHelp(c8 *name) {
  //remember when dealing with complex printf statements
  //you can order individual strings in this manner so you
  //plan your output
  printf(
    "\n"
    "Please supply a single character from the command line.\n"    
    "Example:\n"
    "  ./%s [a..z]|[A..Z]|[0..9]\n"
    "\n"
    "Or a number followed by an operator and another number\n"
    "  Single digit numbers only.\n"
    "  Operators [a]dd, [s]ubtract, [m]ultiply, [d]ivide are known.\n"
    "\n"
    "Example:\n"
    "  ./%s 5 a 9\n"
    "\n",
    name, name
  );
}

void malformedHelp(c8 *name) {
  puts("\nMalformed command line arguments...");
  showHelp(name);
}

void divideByZero(c8 *name) {
  puts("\nUndefined Behaviour - Cannot divide by zero...");
  showHelp(name);
}

s32 main(s32 count, c8 *args[]) {  
  //this is a common form of if, else if, else
  //layout and generally acceptable
  //however, we will be covering switch, case, default
  //next as alternative cleaner version of this mess

  //show help
  if (count == 1) showHelp(args[0]);    
  
  //process single char
  else if (count == 2) {
    //in order to grab a character from inside the
    //string array of arguments from the command line
    //we can index args[1] <- the string based on location
    //             args[1][0] <- the 1st char in that string
    c8 c = args[1][0];
    
    if      (c >= 'a' && c <= 'z')  puts("Lower case letter.");
    else if (c >= 'A' && c <= 'Z')  puts("Upper case letter.");
    else if (c >= '0' && c <= '9')  puts("Number");
    else puts("Unrecognised");
  
  //process simple expression
  } else if (count == 4) {
    c8 left  = args[1][0];
    c8 op    = args[2][0];    
    c8 right = args[3][0];
        
    //left should be a number
    //right should be a number
    //op should be either a, s, m or d
    if ((left  >= '0' && left  <= '9') &&
        (right >= '0' && right <= '9') &&  
        (op == 'a' || op == 's' || op == 'm' || op == 'd'))

      //this is a trick to quickly convert an number
      //stored as '0' through '9' to an number
      //just subtract 48 from the char value
      //since char 0 on the ascii table has a value
      //of 48, 1 has a value of 49, 2 has a value of
      //50 etc, by subtracting 48 from it you get
      //a actual value of the digit
      left  -= 48;
      right -= 48;

      //perform each of the maths operations based
      //one what they supplied on the command line      
      if      (op == 'a') printf("%d\n", left + right);
      else if (op == 's') printf("%d\n", left - right);
      else if (op == 'm') printf("%d\n", left * right);
      else if (op == 'd') {
        //check to make sure do not have a divide by zero
        //test if right is not zero else dump an error
        if (right)        printf("%d\n", left / right);
        else divideByZero(args[0]);
      }
    //trigger malformed help
    else malformedHelp(args[0]);
      
  //trigger malformed help
  } else malformedHelp(args[0]);
  
  return 0;
}
```

**Command Line Input 1:**
```
./main
```

**General Output:**
```
Please supply a single character from the command line.
Example:
  ././main [a..z]|[A..Z]|[0..9]

Or a number followed by an operator and another number
  Single digit numbers only.
  Operators [a]dd, [s]ubtract, [m]ultiply, [d]ivide are known.

Example:
  ././main 5 a 9
```

**Command Line Input 2:**
```
./main a
```

General Output:
Lower case letter.

**Command Line Input 3:**
```
./main Z
```

**General Output:**
```
Upper case letter.
```

**Command Line Input 4:**
```
./main 7
```

**General Output:**
```
Number
```

**Command Line Input 5:**
```
./main {
```

**General Output:**
```
Unrecognised
```

**Command Line Input 6:**
```
./main foo bar this
```

**General Output:**
```
Malformed command line arguments...

Please supply a single character from the command line.
Example:
  ././main [a..z]|[A..Z]|[0..9]

Or a number followed by an operator and another number
  Single digit numbers only.
  Operators [a]dd, [s]ubtract, [m]ultiply, [d]ivide are known.

Example:
  ././main 5 a 9
```

**Command Line Input 7:**
```
./main 5 a 9
```

**General Output:**
```
14
```

**Command Line Input 8:**
```
./main 5 d 0
```

**General Output:**
```
Undefined Behaviour - Cannot divide by zero...

Please supply a single character from the command line.
Example:
  ././main [a..z]|[A..Z]|[0..9]

Or a number followed by an operator and another number
  Single digit numbers only.
  Operators [a]dd, [s]ubtract, [m]ultiply, [d]ivide are known.

Example:
  ././main 5 a 9
```

**Command Line Input 9:**
```
./main 5 p 2
```

**General Output:**
```
Malformed command line arguments...

Please supply a single character from the command line.
Example:
  ././main [a..z]|[A..Z]|[0..9]

Or a number followed by an operator and another number
  Single digit numbers only.
  Operators [a]dd, [s]ubtract, [m]ultiply, [d]ivide are known.

Example:
  ././main 5 a 9
```

### Introduction to Switch, Case, Default and Break

There's a few things we need go over in the basics, but otherwise, switch statements are a much cleaner mechanism than if statements generally.  Once you learn to use ternary if statements and switch statements, you won't be using if statements that much.

Basic example with output showing the basic setup of a switch statement, function pointer review, and general setup of function main. (edited)

```
#include <stdio.h>
#include <stdint.h>

typedef char c8;
typedef int32_t s32;

\\ special typedef for a function pointer type to handle
\\ each of the calls inside the caller function and
\\ satisfy a format for the function we can accept
\\
\\ void callSwitchFunc(c8 *name, switchDelegate func)
\\
\\ this will let us pass individual functions and invoke
\\ them reusing the output capabilities of that function

typedef s32 (*switchDelegate)(s32);

//NOTE: none of the following examples of switch statements
//should be considered good form

s32 standardSwitch(s32 foo) {
  s32 r = 0;
 
\\ as mentioned above the code here would be a better
\\ solution to the following and you could do something
\\ like this for each of these other examples also
\\ but as mentioned the idea is just to show form and
\\ layout of each basic switch state
\\  
\\ s32 val[] = {-1,2,3,6,1,4,5};  
\\ return val[(foo < 1 || foo > 6) ? : 0 : foo];
\\
\\ the basic standard switch statement starts off with
\\ switch (expression)
\\ switch statements must contain their case and default
\\ options inside a brace block {}  
\\ each option of a switch statement is denoted by
\\ case value:
\\ followed by C statements of code and must end each
\\ case option with a break statement to prevent a
\\ side-effect called waterfalling
\\ if you are familiar with other programming languages
\\ most will treat each case statement independently
\\ exiting the switch statement without processing any
\\ other case options
\\ this is not the case with C and you must be mindful
\\ of your break statements
\\ the method of catching your else conditions in switch
\\ is by using the default option
\\ it should be your last case option in the switch block

  switch (foo) {
    case 1:  r = 2; break;
    case 2:  r = 3; break;
    case 3:  r = 6; break;
    case 4:  r = 1; break;
    case 5:  r = 4; break;
    case 6:  r = 5; break;
    default: r = -1;
  }

  return r;
}

s32 waterfallSwitch(s32 foo) {
  s32 r = 0;
    
  switch (foo) {
    // if a case statement does not invoke a break
    // it will carry onto the next case automatically
    // until it hits a break somewhere
    // this can be advantageous if you want a series
    // of case options to perform the same option
    
    case 1: 
    case 2:
    case 3:
    case 4:
    case 5:
    case 6:  r =  1; break;
    default: r = -1; break;
  }

  return r;
}

s32 rangeSwitch(s32 foo) {
  s32 r = 0;
  
  //NOTE: not part of the C standard - compiler specific

  //a more straightforward equivalent of the above
  //removes the reliance on recognising intentional
  //waterfalling behaviour and clearly defines a
  //range for the case using the special ... [range]
  //modifier for the case statement

  switch (foo) {
    case 1 ... 6 : r = 1; break;
    default: r = -1; break;
  }

  return r;
}

//takes a name to build the function name string
//and a function that follows the form of our function
//delegate type we created above

void callSwitchFunc(c8 *name, switchDelegate func) {
  puts("\n");
  printf("%sSwitch(0) = %d\n", name, func(0));
  printf("%sSwitch(1) = %d\n", name, func(1));
  printf("%sSwitch(2) = %d\n", name, func(2));
  printf("%sSwitch(3) = %d\n", name, func(3));
  printf("%sSwitch(4) = %d\n", name, func(4));
  printf("%sSwitch(5) = %d\n", name, func(5));
  printf("%sSwitch(6) = %d\n", name, func(6));
  printf("%sSwitch(7) = %d\n", name, func(7));
}

s32 main() {
  //passes each of the names for the string construction
  //and individual functions to reuse the functional features
  callSwitchFunc("standard", &standardSwitch);
  callSwitchFunc("waterfall", &waterfallSwitch);
  callSwitchFunc("range", &rangeSwitch);

  return 0;
}
```

**General Output:**
```
standardSwitch(0) = -1
standardSwitch(1) = 2
standardSwitch(2) = 3
standardSwitch(3) = 6
standardSwitch(4) = 1
standardSwitch(5) = 4
standardSwitch(6) = 5
standardSwitch(7) = -1


waterfallSwitch(0) = -1
waterfallSwitch(1) = 1
waterfallSwitch(2) = 1
waterfallSwitch(3) = 1
waterfallSwitch(4) = 1
waterfallSwitch(5) = 1
waterfallSwitch(6) = 1
waterfallSwitch(7) = -1


rangeSwitch(0) = -1
rangeSwitch(1) = 1
rangeSwitch(2) = 1
rangeSwitch(3) = 1
rangeSwitch(4) = 1
rangeSwitch(5) = 1
rangeSwitch(6) = 1
rangeSwitch(7) = -1
```

Let's quickly cover the things you can't do with case options.

```
case "string":       //strings comparisons are not valid in this context

s32 var = 2; 
case var:            //values attached to a case statement must be constant

s32 arr[] = { ... };
case arr[0]:         //again values must be constant

case >2              //you cannot use any logical operators

case 1.1f:           //floating point types are not allowed, integer types only

case 1: int x = 2;   //declares within scope cannot be declared like this
                     //they must be encapsulated in braces [see below]

case 2:              //all values within the switch block must have unique
case 2:              //case options or undefined behaviour will result
```

Things you can do with case options.

```
case 'a':              //char literals

case 'a' ... 'z':      //ranges with char literals

case 1:                //integer values

case 1000 ... 2000:    //ranges with integer values

#define var 2          //[NOTE: pre-exposure to preprocessor syntax]
case var:              //use a defined value 

case 1: {              //declares inside a case statement encapsulated in braces
  int x = 2;
  ...
}

case 1:                //multi-line case blocks without braces as long as
  ...                  //declares do not occur within the syntax statements
  ...
  ...

case 'c': case 'C':    //pack waterfalling case statements on the same line

#define var 2          //[NOTE: pre-exposure to preprocessor syntax]
case var:              //as long as the values involved in the expression are
case var+1:            //constants you can use mathematical operator based
case var*2:            //expressions

case 1 << 2:           //bitwise operators can also be used to make expressions
case 0xF & 20:         //as long as the values used in those expressions
case 0xFE >> 1:        //are constant

case 1 << 2 + 4:       //you are able to create complex expressions also
```

We're going to revisit some code we just wrote going over if, else if and else statements to show swtich statements can clean up code.

Basic sample program excluding output, as it would replicate the output from the prior example, showing how to refactor using switch statements, and general setup of function main.

```C
#include <stdio.h>
#include <stdint.h>

typedef char c8;
typedef int32_t s32;

void showHelp(c8 *name) {
  printf(    
    "\n"
    "Please supply a single character from the command line.\n"    
    "Example:\n"
    "  ./%s [a..z]|[A..Z]|[0..9]\n"
    "\n"
    "Or a number followed by an operator and another number\n"
    "  Single digit numbers only.\n"
    "  Operators [a]dd, [s]ubtract, [m]ultiply, [d]ivide are known.\n"
    "\n"
    "Example:\n"
    "  ./%s 5 a 9\n"
    "\n",
    name, name
  );
}

void malformed(c8 *name) {
  puts("\nMalformed command line arguments...");
  showHelp(name);
}

void divideByZero(c8 *name) {
  puts("\nUndefined Behaviour - Cannot divide by zero...");
  showHelp(name);
}

//should macro this, but we haven't covered the preprocessor yet...
s32 isDigit(c8 toCheck) { return (toCheck >= '0' && toCheck <= '9'); }

void processSingleChar(c8 what) {
  switch (what) {
    case 'a' ... 'z': puts("Lower case letter."); break;
    case 'A' ... 'Z': puts("Upper case letter."); break;
    case '0' ... '9': puts("Number");             break;
    default:          puts("Unrecognised");       break;
  } 
}

void processExpression(c8 *args[]) {
  c8 left  = args[1][0];
  c8 op    = args[2][0];    
  c8 right = args[3][0];

  if (isDigit(left) && isDigit(right)) {
    left  -= 48;
    right -= 48;

    switch (op) {
      case 'a': printf("%d\n", left + right); break;
      case 's': printf("%d\n", left - right); break;
      case 'm': printf("%d\n", left * right); break;
      case 'd': 
        if (right) printf("%d\n", left / right);
        else divideByZero(args[0]);
        break;
      default: malformed(args[0]); break;
    }
  } 
}

s32 main(s32 count, c8 *args[]) {    
  switch (count) {    
    case 1:  showHelp(args[0]);             break;    
    case 2:  processSingleChar(args[1][0]); break;
    case 4:  processExpression(args);       break;
    default: malformed(args[0]);            break;
  }
    
  return 0;
}
```

General Output for this example above is identical to the prior version of the code.
Most of the basic branching methods have been explained to this point.  We are not going to cover continue, or exit, as these are considered violations of either spaghetti code or single-entrance single-exit.

# Part 9: For, Do, and While Loops

In order to save typing, handle deeper states of flow and control over our code we need loops.  We encountered our first janky loop using goto and label.  The loops we will be covering in this section will effectively accomplish the same thing, just with cleanliness and features that cannot be provided with primitive spaghetti code.  There are many reasons to repeat sections of your code.  As we progress beyond this section, loops will be an important part of your continued programming journey.  The for loop will be the first one we will be covering.

Basic program with output showing how to setup and use basic for loops, and general setup of function main. (edited)

```
#include <stdio.h>
#include <stdint.h>

typedef int32_t s32;

s32 main() {
  for (s32 i = 0; i < 10; ++i) {
    printf("%d %% 9 = %d\n", i, i % 9);
  }
  
  return 0;
}
```

**General Output:**
```
0 % 9 = 0
1 % 9 = 1
2 % 9 = 2
3 % 9 = 3
4 % 9 = 4
5 % 9 = 5
6 % 9 = 6
7 % 9 = 7
8 % 9 = 8
9 % 9 = 0
```

```C
#include <stdio.h>
#include <stdint.h>

typedef char    c8;
typedef int32_t s32;
typedef float   f32;

s32 main() {
  //for loops have 3 parts separated by a semi-colon
  //initialisation                c8 c = 'a'
  //exit expression logic         c <= 'z'
  //modification of variables     ++c

  //variables initialised in this way will be scoped
  //to the context of the for loop block and will not
  //exist beyond it

  //displays the letters from a ... z

  for (c8 c = 'a'; c <= 'z'; ++c) putchar(c);
  puts("\n");

  //initialisation                s32 i = 1
  //exit expression logic         i < 11
  //modification of variables     ++i

  //like if statements and other blocks in C
  //if there is only one statement associated with
  //it, you do not need block braces {}

  //counts from 01 to 10

  for (s32 i = 1; i < 11; ++i) printf("%02i ", i);
  puts("\n");

  //initialisation                s32 i = 1
  //exit expression logic         f < 1.0f
  //modification of variables     f += 0.2f

  //the variable modification section is effectively
  //stepping calculations that control the direction
  //the loop will resolve

  //counts from 0.00f to 0.80f
  
  for (f32 f = 0.0f; f < 1.0f; f += 0.2f) printf("%1.2f ", f);
  puts("");

  return 0;
}
```

> General Output:

```
abcdefghijklmnopqrstuvwxyz

01 02 03 04 05 06 07 08 09 10 

0.00 0.20 0.40 0.60 0.80
```

#### Example ?: More than one way to skin a for loop

```
#include <stdio.h>
#include <stdint.h>

typedef int32_t s32;

s32 main() {
  for (int x = 0; x < 100; ++x) {
    if (!(x % 10)) puts("");
    printf("%03i ", x);
  }
  puts("\n");

  for (int x = 0, y = 2; x < 100; ++x, ++y) {    
    printf("%03i ", x);
    if (y > 10) y = 1, puts("");
  }
  puts("");

  return 0;
}
```

**General Output:**
```
000 001 002 003 004 005 006 007 008 009 
010 011 012 013 014 015 016 017 018 019 
020 021 022 023 024 025 026 027 028 029 
030 031 032 033 034 035 036 037 038 039 
040 041 042 043 044 045 046 047 048 049 
050 051 052 053 054 055 056 057 058 059 
060 061 062 063 064 065 066 067 068 069 
070 071 072 073 074 075 076 077 078 079 
080 081 082 083 084 085 086 087 088 089 
090 091 092 093 094 095 096 097 098 099 

000 001 002 003 004 005 006 007 008 009 
010 011 012 013 014 015 016 017 018 019 
020 021 022 023 024 025 026 027 028 029 
030 031 032 033 034 035 036 037 038 039 
040 041 042 043 044 045 046 047 048 049 
050 051 052 053 054 055 056 057 058 059 
060 061 062 063 064 065 066 067 068 069 
070 071 072 073 074 075 076 077 078 079 
080 081 082 083 084 085 086 087 088 089 
090 091 092 093 094 095 096 097 098 099
```

Basic program with output showing forward and backward counting examples using a for loop, and general setup of function main.

```C
#include <stdio.h>
#include <stdint.h>

typedef int32_t s32;

s32 main() {
  s32 foo = 3;
  s32 bar = -1;

  //for loops do not actually require all 3 parts to be
  //present in its declaration
  //in this case we have initialised foo outside
  //the for loop declaration, but since the for
  //loop is in the same block of code it's able
  //to modifiy and use the variable

  //initialisation                implied from s32 foo = 3;
  //exit expression logic         foo >= bar
  //modification of variables     --foo

  //this outputs numbers from 3 down to -1
  for (; foo >= bar; --foo) printf("%i ", foo);

  //one reason you may do a declaration like this,
  //is if you need to use foo for some other reason
  //after the for loop has run
  //the changes to foo will persist outside the for
  //loop because it was declared outside that local
  //declaration within the for loop

  foo += 4 * bar;
  printf("%i ", foo);

  //this resues the foo variable and we set it to a new
  //value and declare another for loop around it
  //you cannot reuse variables in this way if they are
  //declared inside the initialisation portion of the for
  //as in this reminder example

  //for (int foo = 5;;) 

  //initialisation                --foo
  //exit expression logic         foo >= bar
  //modification of variables     --foo

  //outputs from -7 down to -11
  for (--foo; foo > -12; --foo) printf("%i ", foo);
  
  return 0;
}
```

**General Output:**
```
3 2 1 0 -1 -6 -7 -8 -9 -10 -11
```

```
#include <stdio.h>
#include <stdint.h>

typedef int32_t s32;

s32 main() {
  for (s32 x, counter = 1; x < 8; ++x)
    for (s32 y = x + 1; y < 9; ++y)
      for (s32 z = y + 1; z < 10; printf("%d%d%d ", x, y, z), ++z, ++counter)
        if (counter > 8) counter = 1, puts("");

  return 0;
}
```

**General Output:**
```
012 013 014 015 016 017 018 019 
023 024 025 026 027 028 029 034 
035 036 037 038 039 045 046 047 
048 049 056 057 058 059 067 068 
069 078 079 089 123 124 125 126 
127 128 129 134 135 136 137 138 
139 145 146 147 148 149 156 157 
158 159 167 168 169 178 179 189 
234 235 236 237 238 239 245 246 
247 248 249 256 257 258 259 267 
268 269 278 279 289 345 346 347 
348 349 356 357 358 359 367 368 
369 378 379 389 456 457 458 459 
467 468 469 478 479 489 567 568 
569 578 579 589 678 679 689 789
```

```
#include <stdlib.h>
#include <stdio.h>
#include <stdint.h>

typedef int32_t s32;

s32 main() {
  char list[] = {'a', 'b', 0, 'c', 0, 'd', 0 };
  char *array[] = { &list[0], &list[3], &list[5]};

  for (int index = 0; index < 3; ++index)
    for (int offset = 0; array[index][offset]; ++offset)
      printf("[%d] %c\n", index + 1, array[index][offset]);
  
  return 0;
}
```

**General Output:**
```
[1] a
[1] b
[2] c
[3] d
```

Basic program with output showing how to use nested for loops, general implementation of the Bubble Sort algorithm, some functions, tying ideas together, and the general setup of function main.

```C
#include <stdio.h>
#include <stdint.h>

typedef char c8;
typedef int32_t s32;
typedef size_t length;

//this is the slowest most cumbersome sort out there
//however, it's easy enough to implement
void bubbleSort(s32 arr[], length n, c8 sortOrder) {  
  //we have nested two for loops to implement the bubble sort
  
  //initialisation                s32 i = 0
  //exit expression logic         i < n
  //modification of variables     ++i
  
  //this iterates through each element in the array
  for (s32 i = 0; i < n; ++i) {
    //in order to nest a for loop simply indent like usual
    //make sure you have your blocking in order and carry on  
 
    //initialisation                s32 j = 0;
    //                              implies s32 jLimit = n - 1
    //                              implies s32 *a
    //                              implies s32 *b
    //exit expression logic         j < jLimit
    //modification of variables     ++j
  
    //this uses the for loop to initialise several variables that will
    //exist only within the persistence of the loop
    //this might look complicated, but it's only because we are using
    //the initialisation section to decalre so many variables
    for (s32 j = 0, jLimit = n - 1, *a, *b; j < jLimit; ++j) {  
      a = &arr[j];
      b = &arr[j + 1];            
      
      //figure out which direction we are going to sort
      //defaulting to ascending order if anything other than
      //'d' or 'D' is passwed with sortOrder
      switch (sortOrder) {        
        //the swap used by both sort orders is a bit twiddle hack
        //using xor assignment in this way avoids needing a temporay
        //variable for storage, though this only works with integral
        //data types
        case 'd':
        //if value at pointer a is less than the value at pointer b        
        //swap using the bit twiddle hack with xor        
        case 'D': if (*a < *b) *a ^= *b, *b ^= *a, *a ^= *b; break;
        //if value at pointer a is greater than the value at pointer b
        //swap using the bit twiddle hack with xor
        default : if (*a > *b) *a ^= *b, *b ^= *a, *a ^= *b; break;
      }      
    }
  }
}
 
void printArray(s32 arr[], length n) {
  puts("\nordered array:");

  //initialisation                s32 i = 0
  //exit expression logic         i < n
  //modification of variables     ++i

  //dumps out the contents of the array  
  for (s32 i = 0; i < n; ++i)
    printf("%02d ", arr[i]);
  
  puts("\n");
}
 
s32 main() {
  //generated an unordered list of numbers
  s32 numbers[] = {46, 63, 92, 27, 11, 21, 10};
  //calulate the number of elements in the array
  length n = sizeof(numbers)/sizeof(numbers[0]);
  
  //test the sorter
  puts("Ascending");
  bubbleSort(numbers, n, 'a');
  printArray(numbers, n);
  
  puts("Descending");
  bubbleSort(numbers, n, 'd');  
  printArray(numbers, n);
  
  return 0;
}
```

> General Output:

```
Ascending

ordered array:
10 11 21 27 46 63 92 

Descending

ordered array:
92 63 46 27 21 11 10
```

Basic program with output showing the difference between do and while loops, and general setup of function main.

```C
#include <stdio.h>
#include <stdint.h>

typedef int32_t s32;

s32 main() {  
  //these are equivalient loops
  //for now it doesn't really matter which is used
  //in this context, however, there are cases
  //where do is preferable over while
  //when example code is detailed in later examples
  //there will be plenty of cases where a while
  //is used traditionally, but a do should have been
  //used for clarity
  
  //the only real difference between do and while loops
  //is that do waits one cycle before executing the exit
  //expression test
  //this can cause side-effects so be mindful of why
  //you are using one over the other
  
  s32 i = 0;
  do {
    printf("%d ", i++);
  } while (i < 10);

  puts("");

  i = 0;
  while (i < 10) {
    printf("%d ", i++);
  }

  return 0;
}
```

> General Output:

```
0 1 2 3 4 5 6 7 8 9 
0 1 2 3 4 5 6 7 8 9
```

A major problem exists with nested loops in C, caused by limitations with the break statement.  It is only capable of escaping one nested layer at a time.  Unfortunately with C there is no other way to escape multiple nested loops, unless the exit conditions are met for each of them, or a goto statement is used.  This can, and will create some spaghetti in your code.

```C
for (...) {
  for (...) {
    if (outlying condition) goto label;
  }
}

label:
```

NOTE: The same problem exists for any nested code that relies on the break statement.  It is very rare that you will need to use this special case, but it is presented, for example of what to do when you have no other choice.

# Part 10: The C Preprocessor

There are plenty of ways you can abuse the C language when writing code.  The Preprocessor is by far the most abused and abusive feature of the language.  When referring to the Preprocessor, we have been using at least one directive in our programs so far called #include.  All Preprocessor directives are preceded by the # symbol.  GCC executes all Preprocessor directives before any processing of your program syntax.  The most useful process we can derive from the Preprocessor is Meta-Programming.  We can literally use the Preprocessor to write C syntax in our code, manage constants, and even determine system architecture we might be running on.  This is useful if we plan on writing cross-platform code beyond the basic C syntax we have covered so far.  Libraries we can #include are determined by the Operating System and the Architecture we are compiling against.

### Preprocessor Directives in GCC

```
//TODO: NEED TO TABLE THIS
#include                 //includes a library in your code
#define                  //defines a named macro
#undef                   //destroys a macro by name
#ifdef  or #if defined   //these are equivalent... checks if a macro is defined
#ifndef or #if !defined  //these are equivalent... checks if a macro is not defined
#elif                    //works just like a regular else if
#else                    //works just like the else in a regular if
#endif                   //ends an #if directive
#pragma                  //allows you to provide additional information to the compiler
```

There are some other handy features of the Preprocessor when it comes to GCC as it has some things predefined to make things a little easier for you.

### Predefined Macros in GCC

```
//TODO: need to table this
__FILE__             //expands the full path of the current input file as string constant
__FILENAME__         //expands the current input file name only as a string constant
__BASE_FILE__        //expands the main input file supplied on the command line as a string constant
__INCLUDE_LEVEL__    //expands to an integer constant representing how nested we are inside #includes
__LINE__             //expands the current input file line number as an integer constant
__DATE__             //expands todays date in expanded form as a string constant
__TIME__             //expands the current time stamp as a string constant
__TIMESTAMP__        //expands a string constant that described the current time and date
__cplusplus__        //being compiled with C++
__OBJC__             //being compiled with Objective C
__ASSEMBLER__        //the preprocessor in processing ASSEMBLY
__GFORTRAN__         //being compiled with Fortran
__GNUC__             //being compiled with the GNU C Compiler
__MINGW32__          //32-bit Mingw under Windows
__MINGW64__          //64-bit Mingw under Windows
__GNUC_MINOR__       //gets the compiler minor version number as an integer constant
__GNUC_PATCHLEVEL__  //gets the compiler patchlevel version number as an integer constant
__NEXT_RUNTIME__     //being compiled with Objective C using the NeXT runtime
__STD_HOSTED__       //the C standard library is available
__STDC_VERSION__     //generates the C Standard Version Number as a long integer constant
__STDC__             //will equal 1 if the compiler follows the ISO Standard of C
__STRICT_ANSI__      //will be defined if following the strict ANSI C Standard
__VERSION__          //expands to a string constant giving at least the release number
__ELF__              //good indicator we are on Linux or targeting ELF object formats
__COUNTER__          //equals an integer value of 0 which increments after use
__SANTIZE_ADDRESS__  //array bound checking and catching pointer use after free bugs
__SANITIZE_THREAD__  //looking for multi-threading race conditions
__BYTE_ORDER__       //set to either __ORDER_LITTLE_ENDIAN__, __ORDER_BIG_ENDIAN__, or __ORDER_PDP_ENDIAN__ 
__FLOAT_WORD_ORDER__ //set to either __ORDER_LITTLE_ENDIAN__ or __ORDER_BIG_ENDIAN__
__LP64__             //long int and pointers are both 64-bit and int is 32-bit
__i386__             //GNU C identifier for old intel 3x86 architecture
__i486__             //GNU C identifier for old intel 4x86 architecture
__i586__             //GNU C identifier for old intel 5x86 architecture
__i686__             //GNU C identifier for old intel 6x86 architecture
_X86_                //only defined in Mingw for intel x86 based architecture
__VA_ARGS__          //used as an extension in GCC to represent a list of arguments where an ellipsis was used
```

This is far from a complete list, but generally depending on your architecture, cpu, and otherwise, there will be some way to tell what you're running on.  Unfortunately, there is no way to get a complete list, even the GCC manual excludes most of the macros it establishes for a given compilation environment. As we require them, or you develop a need, there is always information somewhere for context.  The list above is just most of the more common ones you might need to reference.

When using GCC you can use -dM with -E on a file to see what is predefined.  This will need to be done from a terminal on Windows or Linux.

> For Windows/DOS: 
```
echo | gcc -dM -E -
```

> For Non-Windows that supports /dev/null: 
```
gcc -dM -E - < /dev/null
```

### \#include
There are two forms for an \#include directive.  Filenames declared as <stdio.h> and "myheader.h".  The \<header> form searches for a file by that name from an internal list of system directories.  These are typically part of the C Standard Library or other packages that you have installed alongside your compiler.  When including using this form "header", the compiler will search the directory that contains the file \_\_BASE\_FILE\_\_.  If you need to modify directories the compiler should be searching for with either form, you can use the -I option from the command line.
  
### Common C Standard Library Headers

```
Name            ISO   Description
-----------------------------------------------------------------------------------------
<assert.h>            Conditional macros for testing and comparison of things
<complex.h>     [C99] Complex number arithmetic
<ctype.h>             General type functions for determining and manipulating data
<errno.h>             POSIX compatible error handling
<fenv.h>        [C99] Floating point environment for control of rounding and status flags
<float.h>             Limits for floating point types
<inttypes.h>    [C99] Format conversion of integer types
<iso646.h>      [C95] Alternative operator and token representations
<limits.h>            Limits for integer based types
<locale.h>            Localization utilities for formatting and other regional details
<math.h>              C Standard mathematics functions
<setjmp.h>            Spaghetti jump utilities
<signal.h>            Macros for signal handling, raising and processing 
<stdalign.h>    [C11] Alignment convenience macros
<stdarg.h>            Variadic function and variable argument processing
<stdatomic.h>   [C11] Atomic types, fences, operations and locks
<stdbool.h>     [C99] A relatively useless header to support fake boolean operations
<stddef.h>            General macro definitions for size_t, NULL, etc
<stdint.h>      [C99] Fixed-width integer types
<stdio.h>             General functions for input and output
<stdlib.h>            Memory management, program utilities, string conversions, random numbers, algorithms
<stdnoreturn.h> [C11] Defines the noreturn macro
<string.h>            Lots of useful string handling, memory manipulation and comparitors
<tgmath.h>      [C99] Type generic math macros which wrap around math.h and complex.h
<threads.h>     [C11] A janky and old school threading model [POSIX threads are preferred]
<time.h>              General time and date utilities
<uchar.h>       [C11] UTF-16 and UTF-32 conversion utilities
<wchar.h>       [C95] Extended multibyte and wide character utilities
<wctype.h>      [C95] Functions to determine the type contained in wide character information
```
   
Most of these you will never use, and many of these we will be going over how to rewrite, or deal with the specifics in other ways.  Most of the C Standard Libraries are janky, poorly written or generic.  Modern equivalents rely on an understanding of each platform you are coding on and for.  This is especially prevalent when dealing with input and output, memory management, and threading models.  For more information on what is and isn't contained in each of these headers, you can find them on the web.  Since our concern will be more detailed and fine grained, these are merely supplied for reference when you are starting from scratch, or just need something quick and dirty.  In general you are advised to mostly avoid the C Standard Library methods, that pretty much goes for any language.

### \#define

This is the basic fundamental way we define macros in C.  It allows us to #define named and value constants, expressions, and meta-functions.  Since #define, along with all other Preprocessor Directives are not processed by any IDE or in real-time, they tend to cause massive confusion amongst programmers.  The C++ language actually frowns on the use of Preprocessor Directives in general, citing they are a direct cause for Undefined Behaviour.  Regardless, they are incredibly powerful, can help reduce errors, and keep code tidy.  Most often they are used to avoid single line functions, having to use the inline keyword, and guarantee that code will be directly replaced.

JANKY EXAMPLE: Basic program with output showing general use of #define statements, and general setup of function main.

```C
#include <stdio.h>
#include <stdint.h>

typedef int32_t s32;

#define function  //define that has no value represents an empty replacement
#define that      //define that has no value represents an empty replacement
#define has       //define that has no value represents an empty replacement
#define returns   //define that has no value represents an empty replacement
#define named     //define that has no value represents an empty replacement
#define noArgs () //define a macro named noArgs that represents ()
#define foo    2  //define a macro named foo with a constant value of 2
#define bar    4  //define a macro named bar with a constant value of 4
#define start  {  //define a macro named start that represents an open brace
#define end    }  //define a macro named end that represents a close brace
#define equals == //define a macro named equals that represents the == operator
#define and    && //define a macro named and that represents the && operator

function that returns s32 named main that has noArgs start
  if (foo equals 2 and bar equals 4) start
    puts("foo and bar checked out.");
  end

  return 0;
end
```

**Emitted by the Compiler Post Preprocessing:**
```
typedef int32_t s32;

s32 main () {
  if (2 == 2 && 4 == 4) {
    puts("foo and bar checked out.");
  }

  return 0;
}
```

> General Output:
```
foo and bar checked out.
```

By using the -E command line argument to the compiler we can trigger the compiler to emit the Preprocessor stage of compiling.  All of the \#define statements without a constant or represented value were removed from the code.  All other \#define macros were replaced at this point with the values they represented.  We can see the constant values of foo and bar, the start and end, equals, and the and macros were all replaced.

JANKY EXAMPLE: Basic program with output showing how to create an argument based #define macro, and general setup of function main.

```C
#include <stdio.h>
#include <stdint.h>

typedef int32_t s32;

#define success 1

s32 main() {
  #define buildExpress(expression) bar = (expression); break
  #define buildCase(val, expression) case val: buildExpress(expression)

  s32 foo = 2;
  s32 bar = 0;

  switch (foo) {
    buildCase(1, -1);
    buildCase(2, success);
    default: buildExpress(foo + 6);
  }

  printf("bar = %d\n", bar);

  return 0;
}
```

**Emitted by the Compiler Post Preprocessing:**
```
typedef int32_t s32;

s32 main() {
  s32 foo = 2;
  s32 bar = 0;

  switch (foo) {
    case 1: bar = (-1); break;
    case 2: bar = (1); break;
    default: bar = (foo + 6); break;
  }

  printf("bar = %d\n", bar);

  return 0;
}
```

> General Output:
```
bar = 1
```

As we can see the buildCase and buildExpress macros can be called or used just like a function.  Argument substitution happens as direct literal replacement.  There are no conversions or casts done on what is passed to a macro.  This allows you to pass things you would not normally be allowed to pass to a standard function as an argument.  The #define directive has many uses which we will explore in later examples.

There are a few operators we should cover that allow us to do some other neat things.  They are useful for concatenating strings, or casting something passed to a macro as a string.

```
Operator   Purpose
------------------------------------------------
 #         casts to a string
 ##        joins what is to the left and right regardless of type
 \         used to denote a multi-line macro [used to escape new lines]
```

JANKY EXAMPLE: Basic program with output showing how to use the \#define directive, use of the \# operator, and setup of function main.

```C
#include <stdio.h>
#include <stdint.h>

typedef int32_t s32;

s32 main() {
  #define joinStr(str1, str2) #str1 " " #str2 "!"

  puts(joinStr(hello,world));

  return 0;
}
```

**Emitted by the Compiler Post Preprocessing:**
```C
typedef int32_t s32;

s32 main() {
  puts("hello" " " "world" "!");

  return 0;
}
```

**General Output:**
```
hello world!
```

NOTE: Remember that C will join String Literals in this way automatically.

JANKY EXAMPLE: Basic program with output showing how to use the #define directive, use the ## operator, and setup of function main. (edited)
```
#include <stdio.h>
#include <stdint.h>

typedef int32_t s32;

#define joinVars(left, right) left##right

s32 main() {
  int fooBar = 4;

  printf("%i\n", joinVars(foo,Bar));

  return 0;
}
```

**Emitted by the Compiler Post Preprocessing:**
```
typedef int32_t s32;

s32 main() {
  int fooBar = 4;

  printf("%i\n", fooBar);

  return 0;
}
```

**General Output:**
```
4
```

JANKY EXAMPLE: Basic program with output showing how to use the #define directive, use the \ operator, and setup of function main.

```
#include <stdio.h>
#include <stdint.h>

typedef int32_t s32;

#define buildLoop(var, limit)           \
  for (int var = 0; var < limit; ++var) \
    printf(#var " = %i\n", var);        \
  puts("")

s32 main() {
  buildLoop(x, 10);
  buildLoop(y, 5);
  buildLoop(z, 3);
  return 0;
}
```

**Emitted by the Compiler Post Preprocessing:**
```
typedef int32_t s32;

s32 main() {
  for (int x = 0; x < 10; ++x) printf("x" " = %i\n", x); puts("");
  for (int y = 0; y < 5;  ++y) printf("y" " = %i\n", y); puts("");
  for (int z = 0; z < 3;  ++z) printf("z" " = %i\n", z); puts("");
  return 0;
}
General Output:
x = 0
x = 1
x = 2
x = 3
x = 4
x = 5
x = 6
x = 7
x = 8
x = 9

y = 0
y = 1
y = 2
y = 3
y = 4

z = 0
z = 1
z = 2
```

We need to use the \ operator with multi-line macros because the \n \[new line\] character is used as the line delimiter for macros.  They do not use the traditional ; end of statement terminator on the last line of a macro.  You do not need to use it on the last line of the macro definition.  Hopefully from this, you can begin to see the capabilities of the Preprocessor.

DOES NOT RUN: Stub code showing how to use the #define, #undef directives.
```
#define foo 3
#undef foo

#define combine(left,right) left##right
#undef combine
```

The #undef directive is useful if you need remove a macro from the known list, or to redefine a macro.  It is good practice to remove the old #define using #undef in either of these cases.

JANKY EXAMPLE: Basic program with output showing how to use the #if, #elif, #else, #endif, defined and general setup of function main. (edited)

```
#include <stdio.h>
#include <stdint.h>

typedef int32_t s32;

//always good to check the manual
//for a given compiler to find out
//what is avilable for defines.

//for microsoft visual c
//https://docs.microsoft.com/en-us/cpp/preprocessor/predefined-macros?view=vs-2019

//for gcc, mingw, tdm
//https://gcc.gnu.org/onlinedocs/cpp/Predefined-Macros.html#Predefined-Macros

s32 main() {
  printf("the build environment is ");
  
  //determines which operating system define
  //has been set by the compiler so we can find
  //out what is being used
  #if defined(_WIN32)
    // Windows (x64 and x86) specific code...
    puts("windows");
  #elif defined(__unix__)
    // Unix specific code...
    puts("unix");
  #elif defined(__linux__)
    // Linux specific code...
    puts("linux\n");
  #elif defined(__APPLE__)
    // Mac OS specific code...
    puts("mac/osx");
  #else
    puts("unknown")
  #endif

  return 0;
}
```

NOTE: Keep in mind the way this code is setup, the code will emit variations depending on what Operating System this code has been executed on.  This should not to be regarded as the best way to detect these variations, but this merely a general idea on some of the basic uses of these features of the preprocessor.

**Emitted by the Compiler Post Preprocessing [Unix]:**
```
typedef int32_t s32;

s32 main() {
  printf("the build environment is ");
  puts("unix");

  return 0;
}
```

**General Output:**
```
the build environment is unix
```

**Emitted by the Compiler Post Preprocessing [Windows]:**
```
typedef int32_t s32;

s32 main() {
  printf("the build environment is ");
  puts("windows");

  return 0;
}
```

**General Output:**
```
the build environment is windows
```

JANKY EXAMPLE: Basic program showing how you might setup debug output and control it with #define, #if, #else, #endif and the general setup of function main. (edited)
```
#include <stdio.h>
#include <stdint.h>

typedef int32_t s32;
typedef float f32;

#define isDebugging //comment out to disable debugging

#ifdef isDebugging
  #define debug(toPrint) puts(toPrint)
  #define debugArg(toPrint,value) printf(toPrint,value)
  #define debugArgV(...) printf(__VA_ARGS__)
#else
  #define debug(toPrint)
  #define debugArg(toPrint,value)
  #define debugArgV(...)
#endif

s32 main() {
  s32 intVar = 12;
  f32 floatVar = 78.123456;

  debug("This is a test");
  debugArg("int val = %i\n", intVar);
  debugArgV("int val = %i\tfloat val = %.2f\n", intVar, floatVar);

  return 0;
}
```

NOTE: This introduces the \_VA_ARGS__ macro and the use of the ellipsis [...].  When using the ellipsis, this is effectively a variable set of arguments of arbitrary length.  GCC uses the __VA_ARGS___ macro to represent all the arguments that were passed to the method that uses the ellipsis as part of its argument list.  Since debugArgV takes a full argument list like printf normally would, we can use the ellipsis and the associated \_VA_ARGS___ macro to pass the variable argument making this macro as flexible as printf would be normally.  We will explore this later in greater detail in the Intermediate coding section of the book.

**Emitted by the Compiler Post Preprocessing [#define isDebugging]:**
```
typedef int32_t s32;
typedef float f32;

s32 main() {
  s32 intVar = 12;
  f32 floatVar = 78.123456;

  puts("This is a test");
  printf("int val = %i\n",intVar);
  printf("int val = %i\tfloat val = %.2f\n", intVar, floatVar);

  return 0;
}
```

**General Output:**
```
This is a test
int val = 12
int val = 12    float val = 78.12
```

**Emitted by the Compiler Post Preprocessor [//#define isDebugging]:**
```
typedef int32_t s32;
typedef float f32;

s32 main() {
  s32 intVar = 12;
  f32 floatVar = 78.123456;

  ;  //the debug statements have been removed
  ;  //it is perfectly legal in C to have blank
  ;  //statements with only the semi-colon remaining

  return 0;
}
```

**General Output:**
```

```
 
As we can see with the #define isDebugging uncommented, or commented will either leave in or completely remove our debug statements.  This is a much better method than littering your code with older style #if isDebugging wrapped around each block of code you are using for debug output.  This method can be expanded to suit your needs.

Basic program with output showing extensive use of macros to implement a very basic virtual machine.

```
#include <stdio.h>
#include <stdint.h>

#define false 0 
#define true  1

typedef int32_t  s32;
typedef uint32_t u32;

#define ADD      0
#define SUB      1
#define MUL      2
#define IDIV     3
#define JMPLCEQ  4
#define JMPLCNEQ 5
#define JMPLCLT  6
#define JMPLCGT  7
#define JMP      8
#define LBL      9
#define SETLC    10
#define INCLC    11
#define DECLC    12
#define PUSH     13
#define POP      14
#define PUT      15
#define END      16
 
s32 main() {
  s32 stack[2500];
  s32 sp = -1;
  s32 ip = 0;
  s32 lc = 0;
  s32 lbls[2500];
  s32 atEnd = false;

  u32 code[] = {
    PUSH,5,
    PUSH,12,
    PUSH,4,    
    IDIV,
    ADD,
    SETLC,10,
    LBL,1,   
    PUT,
    PUSH,1,    
    ADD,
    DECLC,
    JMPLCNEQ,1,0,
    END
  };

  s32 codeLen = sizeof(code) / sizeof(u32);

  do {
    if (code[ip] <= IDIV) {
      //process maths operations
      s32 r = stack[sp--]; 
      s32 l = stack[sp];
      switch (code[ip++]) {
        #define mathOp(name, op) case name: stack[sp] = (int)(l op r); break;
        mathOp(ADD, +)
        mathOp(SUB, -)
        mathOp(MUL, *)
        mathOp(IDIV, /)
      }
    } else if (code[ip] <= JMPLCGT) {
      //process jump comparators
      #define arg(name) s32 name = code[ip++];
      arg(op); arg(jt); arg(v);
      
      switch (op) {
        #define jmpOp(name, op) case JMPLC##name: ip = (lc op v) ? lbls[jt] : ip++; break;
        jmpOp(EQ,  ==)
        jmpOp(NEQ, !=)
        jmpOp(LT,  <)
        jmpOp(GT,  >)
      }      
    } else {
      //process all other opcodes
      switch (code[ip++]) {
        #define otherOp(name, block) case name: block; break;
        otherOp(JMP,   ip = lbls[code[ip]])
        otherOp(LBL,   lbls[code[ip]] = ip+1; ip++)
        otherOp(SETLC, lc = code[ip++])
        otherOp(INCLC, lc++)
        otherOp(DECLC, lc--)
        otherOp(PUSH,  stack[++sp] = code[ip++])
        otherOp(POP,   sp--)
        otherOp(PUT,   printf("%d\n", stack[sp]))
        otherOp(END,   atEnd = true)
        default: {
          //terminate, bad opcode encode found...
          printf("[%d] Bad Encode\n", ip - 1);
          atEnd = true;
          break;
        }
      }
    }
  } while (!atEnd && ip < codeLen);
 
  puts("[END]\nPress enter...");
  getc(stdin);
  return 0;
}
```

**Emitted by the Compiler Post Preprocessing:**
```
typedef int32_t  s32;
typedef uint32_t u32;

s32 main() {
  s32 stack[2500];
  s32 sp = -1;
  s32 ip = 0;
  s32 lc = 0;
  s32 lbls[2500];
  s32 atEnd = 0;

  u32 code[] = {
    13,5,
    13,12,
    13,4,
    3,
    0,
    10,10,
    9,1,
    15,
    13,1,
    0,
    12,
    5,1,0,
    16
  };

  s32 codeLen = sizeof(code) / sizeof(u32);

  do {
    if (code[ip] <= 3) {
      s32 r = stack[sp--];
      s32 l = stack[sp];

      switch (code[ip++]) {
        case 0: stack[sp] = (s32)(l + r); break;
        case 1: stack[sp] = (s32)(l - r); break;
        case 2: stack[sp] = (s32)(l * r); break;
        case 3: stack[sp] = (s32)(l / r); break;
      }
    } else if (code[ip] <= 7) {
      s32 op = code[ip++]; s32 jt = code[ip++]; s32 v = code[ip++];

      switch (op) {
        case 4: ip = (lc == v) ? lbls[jt] : ip++; break;
        case 5: ip = (lc != v) ? lbls[jt] : ip++; break;
        case 6: ip = (lc < v) ? lbls[jt] : ip++; break;
        case 7: ip = (lc > v) ? lbls[jt] : ip++; break;
      }
    } else {
      switch (code[ip++]) {
        case 8: ip = lbls[code[ip]]; break;
        case 9: lbls[code[ip]] = ip+1; ip++; break;
        case 10: lc = code[ip++]; break;
        case 11: lc++; break;
        case 12: lc--; break;
        case 13: stack[++sp] = code[ip++]; break;
        case 14: sp--; break;
        case 15: printf("%d\n", stack[sp]); break;
        case 16: atEnd = 1; break;
        default: {
          printf("[%d] Bad Encode\n", ip - 1);
          atEnd = 1;
          break;
        }
      }
    }
  } while (!atEnd && ip < codeLen);

  puts("[END]\nPress enter...");
  
  _IO_getc(stdin);
  return 0;
}
```

NOTE: This is a good example of code that has a lot of replication that can be easily replaced by macros.  Despite this code being relatively simplistic in nature, it relies heavily on case statements that have their associated break statements.  Code of this type generates a lot of extra typing.  Simple macros can save typing, help reduce errors in repetitive code, and in general be used to generate code for you.  One of the advantages of using the preprocessor, we can maintain tokens that make sense which will be replaced once the code in compiled.  The function getc in this case is used to get a single character from the keyboard, but has been replaced by the preprocessor with __IO_getc_.  This is because getc is implemented internally and is replaced by the compiler to the association within the C Standard Library implementation used.  The example code above does implement a very basic integral stack based virtual machine.  It is very limited in capabilities, but does support a decent subset of instructions.  An array called code[] is used to hold the program that will be executed by the virtual machine.  Output from the program executed is below.

**General Output:**
```
8
9
10
11
12
13
14
15
16
17
[END]
Press enter...
```

## Part 11: Operator Precedence

The problem with C, the standard doesn't actually define Operator Precedence, so the following table is derived from the base grammar of the C language.  There are a few anomalies, but in general this can be regarded as the order things will fire in if you have complex or compound statements using multiple operators.  Operator order in the following table is first to last priority.

```
Order  Operators                                                          Associativity
----------------------------------------------------------------------------------------
1      #define                                                            Replacement
2      var++ var-- () [] . -> (cast){list}                                Left to Right   
3      ++var --var +var -var !var ~var (cast) *var &var sizeof _Alignof   Right to Left
4      * / %                                                              Left to Right
5      + -                                                                Left to Right
6      << >>                                                              Left to Right
7      < <= > >=                                                          Left to Right
8      == !=                                                              Left to Right
9      &                                                                  Left to Right
10     ^                                                                  Left to Right
11     |                                                                  Left to Right
12     &&                                                                 Left to Right
13     ||                                                                 Left to Right
14     **TERNARY IF** (exp) ? (true) : (false)                            Right to Left
15     = *= /= %= += -= <<= >>= &= ^= |=                                  Right to Left
16     ,                                                                  Left to Right
```

# Chapter 2: Non-Thread Safe Lists, Stacks, Queues, Hash Maps... Oh My!

The following implementations are not thread safe.  A static and dynamic allocation version is provided.  These examples are not documented.  Also due to their complexity and length, they will not have the traditional output examples or dissections.  The code will compile and provide basic use in an implementation of function main. If you need help reading the code, please refer to Chapter 1.

## Part 1: Lists

#### Static implementation of a Vectored List

```
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef struct {
  char name[100];
  int nameLen;
  int flags;
} TNode;

typedef struct {
  TNode *nodes;  
  int    count;
  int    tail;
  int    limit;
  int    lastError;
} TVectorList;

#define listFull -1
#define failed    0
#define success   1

int newVectoredList(TVectorList *list, TNode **nodes, int size) {
  int r           = failed;
  int requestSize = sizeof(TNode) * size;
  
  *nodes = malloc(sizeof(TNode) * size);
  
  if (*nodes) {  
    list->limit     = size;
    list->count     = 0;
    list->tail      = 0;
    list->lastError = success;
    
    memset(*nodes, 0, requestSize);
    
    r = success;
  }

  return r;
}

//
// ** vectorListAdd **
//
// @Accepts:
//   TVectorList *list - Should be initialised prior to use
//                       with a call to newVectoredList(...)
//
//   TNode data        - An initialised data node to add to
//                       list. Make sure TNode.name is null
//                       terminated. Function uses strncpy.
//
// @Returns:
//   success - Everything went well.
//   failed  - If the list is full when trying to add.
//
// @Sets: 
//   list->lastError:
//     success  - Everything went well.
//     listFull - Could not add to the list.

//   list->tail - to be 1 less than count to minimize
//                off by one errors and havinge to do -1
//                to count.

int vectorListAdd(TVectorList *list, TNode data) {
  int r           = success;
  list->lastError = success;
  
  list->count++;
  if (list->count <= list->limit) {
    list->tail = list->count - 1;
    
    strncpy(list->nodes[list->tail].name, data.name, data.nameLen);    
    list->nodes[list->tail].flags = data.flags;
  } else {
    list->lastError = listFull;
    r = failed;
  }
  
  return r;
}

int main() {
  TVectorList list = {};
  
  if (newVectoredList(&list, &list.nodes, 50)) {
    printf("nodes out %p\n", list.nodes[0].name);
    
    vectorListAdd(&list, (TNode) { .name = "Blah Blah",    .nameLen = 10, .flags = 2 });
    vectorListAdd(&list, (TNode) { .name = "2nd rec name", .nameLen = 13, .flags = 2 });
    vectorListAdd(&list, (TNode) { .name = "3rd rec name", .nameLen = 13, .flags = 4 });

    printf("list.nodes[0]->name = [%s]\n", list.nodes[0].name);
    printf("list.nodes[1]->name = [%s]\n", list.nodes[1].name);

    for (int i = 0; i < list.count; ++i) {
      printf("rec #%u\n", i);
      printf(".name    = %s\n",   list.nodes[i].name);
      printf(".nameLen = %d\n",   list.nodes[i].nameLen);
      printf(".flags   = %i\n\n", list.nodes[i].flags);
    }
  }

  return 0;
}
```

## Part 

Basic program with output showing how to use malloc to initialise memory from a function, assigning some values within context of the allocated memory, using free, and setup of function main.

```
#include <stdlib.h>
#include <stdio.h>
#include <stdint.h>

typedef char c8;
typedef int32_t s32;

typedef struct {
  s32 foo;
  c8 bar;  
} TFB;

TFB *newTFB() {
  //normally when using malloc we should
  //be checking to make sure the malloc
  //succeeded, however we have not learned
  //about if or expressions yet
  //for now we are just assuming everything
  //is working as it should
  TFB *r = (TFB *)malloc(sizeof(TFB));
  r->foo = 23;
  r->bar = 'A';
  return r;
}

//this is where pointers and malloc get
//a lot of programmers hung up
//we must make sure if we are going to
//use an argument pointer to pass back
//malloc allocated memory we must use
//an extra * on the pointer
//this creates a pointer to the pointer
//if you do not remember the extra *
//the argument variable you are expecting
//to be allocated will fail and you will
//create a dangling pointer
void newTFBAlt(TFB **r) {
  printf(" r   %p\n", r);
  printf("*r   %p\n", *r);

  //the next part that causes confusion is
  //remembering that we must use a
  //dereference to the pointer argument
  *r = (TFB *)malloc(sizeof(TFB));
  //remember this special form of parenthesis
  //use when assigning values to a pointer in
  //this special case
  //effectively we are (*r) looking up the
  //pointer stored at the pointer **r and
  //and then using the -> pointer member
  //method of referring to the structure
  //stored at at (*r)
  (*r)->foo = 23;
  (*r)->bar = 'A';

  printf(" r   %p\n", r);
  printf("*r   %p\n", *r);
}

s32 main() {
  TFB *bazz = newTFB();

  TFB *buzz = NULL;
  printf("buzz %p\n", &buzz);
  //when passing a pointer in this context
  //to satisfy the **r we must pass the
  //address of pointer buzz
  newTFBAlt(&buzz);
 
  printf("bazz.foo = %d\n", bazz->foo);
  printf("bazz.bar = %c\n", bazz->bar);
  printf("buzz.foo = %d\n", buzz->foo);
  printf("buzz.bar = %c\n", buzz->bar);

  free(bazz);
  free(buzz);

  return 0;
}
```

**General Output:**
```
buzz 0x7ffd5b98c5d8
 r   0x7ffd5b98c5d8
*r   (nil)
 r   0x7ffd5b98c5d8
*r   0x2091690
bazz.foo = 23
bazz.bar = A
buzz.foo = 23
buzz.bar = A
```

A little more dissection of the address outputs will hopefully clarify what is actually happening when we are calling function newTFBAlt and passing pointer buzz to it.  Since pointer buzz is merely type TFB and a single pointer, meaning we do not have an array, in the case of TFB \*buzz[] and we do not have any pointers to pointers in the case of TFB \*\*buzz, we must satisfy the conversion to the \*\*r argument expected in the call.  The easiest way to do this is to pass the address of buzz.  In this case the address of the pointer buzz is shown to be 0x7ffd5b98c5d8.   When we enter the function the address of \*\*r becomes the address of buzz as shown by the address matching.  When we call the malloc it will request a section of memory that also has an address that we need to store.  That address passed back from the malloc is shown to be 0x2091690.  The reason we need to use (\*r) in this case is because \*\*r points to the address of &buzz, and we know when we take \*ptr we are looking at the value of what is stored there, giving us access to the pointer being pointed to.  The first pointer is buzz, and it points to the address returned by the malloc.

Here is an example with output showing the side-effects of the above and further explaining why this fails to further reinforce the concept above.

```
#include <stdlib.h>
#include <stdio.h>
#include <stdint.h>

typedef int8_t s8;
typedef int32_t s32;

typedef struct {
  s32 bar;
  s8 foo;  
} TFB;

void newTFBAlt(TFB *r) {  
  printf("&r %p\n", &r);
  printf(" r %p\n", r);  
  r = (TFB *)malloc(sizeof(TFB));
  printf("&r %p\n", &r);
  printf(" r %p\n", r);
}

s32 main() {
  TFB *buzz = NULL;
  printf("&buzz %p\n", &buzz);
  printf(" buzz %p\n", buzz);
  newTFBAlt(buzz);
  
  printf("buzz.foo = %d\n", buzz->foo);
  printf("buzz.bar = %c\n", buzz->bar);

  free(buzz);

  return 0;
}
```

**General Output:**
```
&buzz 0x7ffe55680c10
 buzz (nil)
&r 0x7ffe55680be8
 r (nil)
&r 0x7ffe55680be8
 r 0x9f1670
```

The second example shows how we would normally pass a pointer to a function so we can update its value.  We can see the address of buzz is 0x7ffe55680c10.  Things get janky when we enter the function and realise that the address of the pointer argument \*r is 0x7ffe55680be8.  This is because pointers are passed by value, and so a copy of the pointer was made locally and placed on the stack.  Even though we are passing by reference, we are only able to update the value stored at what buzz is pointing to.  In this case we can see the (nil) value stored there, however, it is stored at a different address.  Where buzz and \*r exist in memory does not match.  So the address of the pointer can never truly be updated, because we do not actually have the true address of the thing we are trying to assign it to.  This is why we need the second indirection with a pointer to a pointer.  We must be able to preserve the address in the by reference call, not just the value being passed by reference.

The \*r creates a pointer to an address of a value.  What we need for preservation of the malloc address is a pointer to an address of a pointer to an address of a value.  That is where the \*\*r comes in.   Because we must pass the address of something as the argument not just what the pointer is pointing to we have changed the conditions of the by reference call.   The second indirection gives us the ability to access address.

If we think about how we normally would deal with a variable, then a pointer, and accessing the value at that pointer.

```
int buzz = 0;
int *bar = &buzz;
printf("buzz  %i\n", *bar);
```

We know buzz has an address on the stack and holds a value of 0.  Assigning the address of buzz to bar allows us to access the value of buzz through a dereference to the value stored at what bar is pointing to by using \*bar.

```
int buzz = 0;
int *foo = &buzz;
int **bar = &foo;
printf("foo   %i\n", *foo);
printf("buzz  %i\n", **bar);
```

Double indirection of pointers above is what we are actually requiring.  We need a point that can point to the value it holds.  When we call the function with _newTFBAlt(&buzz);_ we end up with something like this.

```
TFB *buzz = NULL;
TFB **r = &buzz;
*r = (TFB *)malloc(sizeof(TFB));
```

In this case we have built the proper chain for the persistence of the address passed back by the malloc.  When passing things as arguments to functions we need to be mindful of where things are pointing, and what they are pointing to.  This is a perfect example of pointer complexity that creates immense confusion.  Just remember, if you must malloc something inside a function and pass it by reference as an argument, always add one more level of pointer indirection than what the pointer has been declared as.  Make sure you pass the address, and use the proper level of dereferencing.

NOTE: The last thing we need to remember, POINTERS ARE ALWAYS PASSED BY VALUE.  You will never be able to update an address of a pointer because of this.  To accomplish this, ADD ONE EXTRA LEVEL OF INDIRECTION SO THE POINTER CAN BE PASSED BY REFERENCE.  When calling the function, PASS THE ADDRESS OF THE POINTER YOU ARE TRYING TO UPDATE.   Then make sure you DEREFERENCE ONE LEVEL OF INDIRECTION TO ACCESS THE ORIGINAL POINTER.  Everything should be okay.
If you fail to remember this, you will end up seeing a lot of this...

> Segmantation fault

Basic program with output showing how to pass data between functions, allocate a buffer, introduction to memset, and general setup of function main. (edited)

```
#include <stdio.h>
#include <stdlib.h> //for malloc()
#include <stdint.h> 
#include <string.h> //for memset()

typedef char c8;
typedef int32_t s32;
typedef size_t length;

//remember we need to declare functions before we use
//them to avoid the need to for janky forward prototypes
//this function for now is just a wrapper to memset()
//which is used to fill a region of memory with a
//character based on a given length
void bar(c8 *toFill, length len, c8 chr) {
  //void *memset(void *str, int c, size_t n)
  //first arg is what we want to fill
  //second is what to fill it with
  //third is the count/length 
  memset(toFill, chr, len);

  //memset and most functions that are part of
  //the C stdlib do not add NULLS so we need
  //to make sure we put one on the end of the
  //memory block since this is going to be
  //treated as a string for output later in
  //the program
  toFill[len + 1] = '\0';
}

c8 *foo(length len, c8 chr) {
  //this will create janky memory fragementation
  //not recommended to do indvidual memory allocations this
  //way, it's merely for example
  //remember the +1 for the null and that malloc() does
  //not initialise memory to 0
  //still have the problem of being unable to check
  //if the malloc succeeded
  //we will be getting to this soon
  c8 *r = (c8 *)malloc(sizeof(c8) + 1);

  //pass the allocated memory, the length, and the char
  //to fill the block of memory with
  bar(r, len, chr);
  
  //return the allocated block of memory
  return r;
}

s32 main() {
  //set a length for our allocated block of memory  
  int len = 12;
  
  //call function foo passing the length and a character
  //then assign the returned pointer value to our declared
  //pointer str
  c8 *str = foo(len, 'a');
    
  printf("len = %d address = %p [%s]\n", len, &str, str);
  
  return 0;
}
```

**General Output:**
```
len = 12 address = 0x7fff7842e370 [aaaaaaaaaaaa]
```



--------------------------------------------------------------------





## Part 2: Queues

Traditional queue examples use linked lists and other jank.  We all should understand this leads to poor cache performance and memory fragmentation.  The following queue implementation shows a different model using a cyclical array structure that amortizes in the dynamic model a possible growth malloc and series of calculated memcpy calls to reogranise and linearly structure the array only when it runs out of space.  The static version of the queue should be used most times calculated to your specific requirements.

This method goes one step further and removes the typical modulus calls and replaces them with a prebaked lookup.  It adds a minor performance gain, there is test code shown for each.  The tests are not complete, and only showing plausible ways to use it, and ideas on how to write efficient code in your projects.  There are likely to be improvements that can be made, but this is a much less terrible implementation than you will find elsewhere.

**NOTE** Several people have reported this code does not build.  Several other C Compilers are incapable of building the code below.  Remember, this manual only ensures the code builds with GCC and executes.  If it does not function on another compiler, remember, not all compilers are created equal.

STATIC IMPLEMENTATION WITH JANKY TESTS

```
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <stdint.h>
#include <time.h>

typedef int32_t s32;
typedef float   f32;
typedef size_t  length;

//user record struct for example queue construction and use
typedef struct {
  f32 foo;
  f32 bar;
  s32 state;
} TF32Record;

//
//only used for the #define buildNewStaticQueueContext(recordType)
//

#define begin {
#define elsewise } else {
#define elseIf } else if
#define next }
#define endIf }
#define end }

#define queueRecordPopped 4            //used to set an element to popped state
#define queueRecordPushed 3            //used to set an element to pushed state
#define queueEmptyDataElement 2        //used to set an element to empty
#define queueSuccess 1                 //returned by all queueMethods if successful
#define queueGeneralFailure 0          //returned by all queueMethods on general failure
#define queueArrayMallocFailed -1      //returned when initialising the queue
#define queueResizeFailed -2           //returned by queueSize [dynamic only]
#define queueEmpty -3                  //returned by queuePop and queuePeek when empty
#define queueRemallocGrowthFailed -4   //used only by queueSize [dynamic only]
#define queueRecordNotFound -5         //returned by qeueueGetItem and queueContains
#define queueRecordFound -6            //returned by queueContains
#define queueOutOfBounds -7            //returned by queueGetItem when element is invalid
#define queueFull -8                   //returned on a queuePush if queue is full

#define queueMaxBuffSize 2500

#define buildNewStaticQueueContext(recordType)                                  \
                                                                                \
typedef s32  (recordType##Comparator)(recordType *left, recordType *right);     \
typedef void (recordType##Stringify) (recordType *record, char *buff);          \
                                                                                \
typedef struct {                                                                \
  s32 head;                                                                     \
  s32 tail;                                                                     \
  s32 size;                                                                     \
  s32 count;                                                                    \
  s32 *preBaked;                                                                \
  recordType *array;                                                            \
  recordType##Comparator *compare;                                              \
  recordType##Stringify  *toString;                                             \
} recordType##Queue;                                                            \
                                                                                \
void recordType##QueueDebug(recordType##Queue *queue) {                         \
  printf("size  %d\n"                                                           \
         "count %d\n"                                                           \
         "head  %d\n"                                                           \
         "tail  %d\n",                                                          \
         queue->size, queue->count, queue->head, queue->tail                    \
  );                                                                            \
                                                                                \
  for (s32 i = 0; i < queue->size; ++i) begin                                   \
    char buff[queueMaxBuffSize] = {};                                           \
    queue->toString(&queue->array[i], buff);                                    \
    printf("[%06d] %s\n", i, buff);                                             \
  next                                                                          \
                                                                                \
  puts("");                                                                     \
}                                                                               \
                                                                                \
s32 recordType##NewQueue(recordType##Queue *queue, s32 capacity) {              \
  s32 r           = queueArrayMallocFailed;                                     \
  s32 baseSize    = (sizeof(recordType) * capacity);                            \
  s32 preBakeSize = (sizeof(s32) * capacity);                                   \
                                                                                \
  queue->array = malloc(baseSize + preBakeSize);                                \
  if (queue->array) begin                                                       \
    queue->preBaked = (s32 *)(queue->array + (baseSize + 1));                   \
    for (s32 index = 0; index < capacity; ++index)                              \
      queue->preBaked[index] = (index + 1) % capacity;                          \
    queue->head = 0;                                                            \
    queue->tail = 0;                                                            \
    queue->size = capacity;                                                     \
    queue->count = 0;                                                           \
    r = queueSuccess;                                                           \
  endIf                                                                         \
                                                                                \
  return r;                                                                     \
}                                                                               \
                                                                                \
s32 recordType##NewQueueDefault(recordType##Queue *queue) {                     \
  return recordType##NewQueue(queue, 32);                                       \
}                                                                               \
                                                                                \
s32 recordType##NewQueueDefaultCapacity(                                        \
  recordType##Queue *queue,                                                     \
  s32 capacity) {                                                               \
  return recordType##NewQueue(queue, capacity);                                 \
}                                                                               \
                                                                                \
void recordType##QueueClear(recordType##Queue *queue) {                         \
  memset(queue->array, 0, sizeof(recordType) * queue->size);                    \
  queue->head = 0;                                                              \
  queue->tail = 0;                                                              \
  queue->count = 0;                                                             \
}                                                                               \
                                                                                \
s32 recordType##QueuePush(recordType##Queue *queue, recordType *record) {       \
  s32 r = queueSuccess;                                                         \
  if (queue->count < queue->size) begin                                         \
    record->state = queueRecordPushed;                                          \
    memcpy(&queue->array[queue->tail], record, sizeof(recordType));             \
    queue->tail = queue->preBaked[queue->tail];                                 \
    queue->count++;                                                             \
  elsewise                                                                      \
    r = queueFull;                                                              \
  endIf                                                                         \
                                                                                \
  return r;                                                                     \
}                                                                               \
                                                                                \
s32 recordType##QueuePop(recordType##Queue *queue, recordType *record) {        \
  s32 r = queueSuccess;                                                         \
                                                                                \
  if (queue->count) begin                                                       \
    *record = queue->array[queue->head];                                        \
    record->state = queueRecordPopped;                                          \
    queue->array[queue->head].state = queueEmptyDataElement;                    \
    queue->head = queue->preBaked[queue->head];                                 \
    queue->count--;                                                             \
  elsewise                                                                      \
    r = queueEmpty;                                                             \
    record->state = queueEmptyDataElement;                                      \
  endIf                                                                         \
                                                                                \
  return r;                                                                     \
}                                                                               \
                                                                                \
s32 recordType##PeekQueue(recordType##Queue *queue, recordType *record) {       \
  s32 r = queueSuccess;                                                         \
                                                                                \
  if (queue->count) begin                                                       \
    *record = queue->array[queue->head];                                        \
  elsewise                                                                      \
    r = queueEmpty;                                                             \
    record->state = queueEmptyDataElement;                                      \
  endIf                                                                         \
                                                                                \
  return r;                                                                     \
}                                                                               \
                                                                                \
s32 recordType##PeekQueueIndex(                                                 \
  recordType##Queue *queue,                                                     \
  s32 index,                                                                    \
  recordType *record) {                                                         \
                                                                                \
  s32 r = queueOutOfBounds;                                                     \
                                                                                \
  if ((index + 1) <= queue->count) begin                                        \
    *record = queue->array[queue->preBaked[index - 1]];                         \
    r = queueRecordFound;                                                       \
  endIf                                                                         \
                                                                                \
  return r;                                                                     \
}                                                                               \
                                                                                \
s32 recordType##QueueContains(                                                  \
  recordType##Queue *queue,                                                     \
  recordType *record,                                                           \
  s32 *index) {                                                                 \
                                                                                \
  s32 r = queueRecordNotFound;                                                  \
  s32 count = queue->size;                                                      \
  *index = queue->head;                                                         \
                                                                                \
  while (count-- > 0) begin                                                     \
    if (record->state == queueEmptyDataElement) begin                           \
      if (queue->array[*index].state == queueEmptyDataElement) begin            \
        r = queueRecordFound; break;                                            \
      endIf                                                                     \
    elseIf (queue->compare(&queue->array[*index],record)) begin                 \
      r = queueRecordFound; break;                                              \
    endIf                                                                       \
                                                                                \
    *index = queue->preBaked[*index];                                           \
  end                                                                           \
                                                                                \
  return r;                                                                     \
}

//constructs the qeueue based on the type specified to the macro
//all methods will be prefixed with this type
buildNewStaticQueueContext(TF32Record);

//will need to create two functions

//
// ** TF32RecordCompare **
//
// @Notes: Function used as the internal comparator
//         for the queue.
//
// @Accepts:
//   TF32Record *left  - 1st record to compare
//   TF32Record *right - 2nd record to compare 
//
// @Returns:
//   1 - for equal
//   0 - for not equal

s32 TF32RecordCompare(TF32Record *left, TF32Record *right) {
  return (left->foo == right->foo) &&
         (left->bar == right->bar);
}

//
//** toString **
//
//NOTES: char *buff is max length 2500 bytes - 1 byte not useable for null termination
//       array should be passed initialised with nulls
void TF32RecordToString(TF32Record *record, char *buff) {  
  snprintf(buff, 2500, "[foo = %.2f | bar = %.2f | state = %d]", record->foo, record->bar, record->state);
}

s32 main() {
  //create a queue record on the stack  
  TF32RecordQueue queue = {};
  //initialise it
  TF32RecordNewQueueDefault(&queue);

  //set the internal comparator method
  queue.compare  = &TF32RecordCompare;
  //set the internel to string method
  queue.toString = &TF32RecordToString;

  //create a record to hold anything popped from the queue
  TF32Record popped = {};

  //
  //run tests...
  //

  //create a bunch of records on the stack for testing purposes
  TF32Record records[42] = {};

  //populate a mock record
  records[0] = (TF32Record){ .foo = 1.1f, .bar = 2.0f };
  //push it to the queue
  TF32RecordQueuePush(&queue,&records[0]);

  records[1] = (TF32Record){ .foo = 2.1f, .bar = 3.0f };
  TF32RecordQueuePush(&queue,&records[1]);

  //pop a record from the queue
  TF32RecordQueuePop(&queue, &popped);

  //there is a define setting the to string limit
  char buff[queueMaxBuffSize] = {};
  queue.toString(&popped, buff);
  printf("%s\n\n", buff);

  TF32RecordQueuePop(&queue, &popped);
  queue.toString(&popped, buff);
  printf("%s\n\n", buff);

  //populate a bunch of records in the test array
  for (s32 i = 2, result; i < 42; ++i) {
    records[i] = (TF32Record) { .foo = i, .bar = i*2 };
    //TF32RecordQueueDebug(&queue);
  }
  
  return 0;
}
```
**General Output**
```
[foo = 1.10 | bar = 2.00 | state = 4]

[foo = 2.10 | bar = 3.00 | state = 4]

could not push... full.
[foo = 33.00 | bar = 66.00 | state = 3] - found at index 1

[foo = 19.00 | bar = 38.00 | state = 3] - pulled from index 19

size  32
count 32
head  2
tail  2
[000000] [foo = 32.00 | bar = 64.00 | state = 3]
[000001] [foo = 33.00 | bar = 66.00 | state = 3]
[000002] [foo = 2.00 | bar = 4.00 | state = 3]
[000003] [foo = 3.00 | bar = 6.00 | state = 3]
[000004] [foo = 4.00 | bar = 8.00 | state = 3]
[000005] [foo = 5.00 | bar = 10.00 | state = 3]
[000006] [foo = 6.00 | bar = 12.00 | state = 3]
[000007] [foo = 7.00 | bar = 14.00 | state = 3]
[000008] [foo = 8.00 | bar = 16.00 | state = 3]
[000009] [foo = 9.00 | bar = 18.00 | state = 3]
[000010] [foo = 10.00 | bar = 20.00 | state = 3]
[000011] [foo = 11.00 | bar = 22.00 | state = 3]
[000012] [foo = 12.00 | bar = 24.00 | state = 3]
[000013] [foo = 13.00 | bar = 26.00 | state = 3]
[000014] [foo = 14.00 | bar = 28.00 | state = 3]
[000015] [foo = 15.00 | bar = 30.00 | state = 3]
[000016] [foo = 16.00 | bar = 32.00 | state = 3]
[000017] [foo = 17.00 | bar = 34.00 | state = 3]
[000018] [foo = 18.00 | bar = 36.00 | state = 3]
[000019] [foo = 19.00 | bar = 38.00 | state = 3]
[000020] [foo = 20.00 | bar = 40.00 | state = 3]
[000021] [foo = 21.00 | bar = 42.00 | state = 3]
[000022] [foo = 22.00 | bar = 44.00 | state = 3]
[000023] [foo = 23.00 | bar = 46.00 | state = 3]
[000024] [foo = 24.00 | bar = 48.00 | state = 3]
[000025] [foo = 25.00 | bar = 50.00 | state = 3]
[000026] [foo = 26.00 | bar = 52.00 | state = 3]
[000027] [foo = 27.00 | bar = 54.00 | state = 3]
[000028] [foo = 28.00 | bar = 56.00 | state = 3]
[000029] [foo = 29.00 | bar = 58.00 | state = 3]
[000030] [foo = 30.00 | bar = 60.00 | state = 3]
[000031] [foo = 31.00 | bar = 62.00 | state = 3]

size  32
count 32
head  2
tail  2
[000000] [foo = 32.00 | bar = 64.00 | state = 3]
[000001] [foo = 33.00 | bar = 66.00 | state = 3]
[000002] [foo = 2.00 | bar = 4.00 | state = 3]
[000003] [foo = 3.00 | bar = 6.00 | state = 3]
[000004] [foo = 4.00 | bar = 8.00 | state = 3]
[000005] [foo = 5.00 | bar = 10.00 | state = 3]
[000006] [foo = 6.00 | bar = 12.00 | state = 3]
[000007] [foo = 7.00 | bar = 14.00 | state = 3]
[000008] [foo = 8.00 | bar = 16.00 | state = 3]
[000009] [foo = 9.00 | bar = 18.00 | state = 3]
[000010] [foo = 10.00 | bar = 20.00 | state = 3]
[000011] [foo = 11.00 | bar = 22.00 | state = 3]
[000012] [foo = 12.00 | bar = 24.00 | state = 3]
[000013] [foo = 13.00 | bar = 26.00 | state = 3]
[000014] [foo = 14.00 | bar = 28.00 | state = 3]
[000015] [foo = 15.00 | bar = 30.00 | state = 3]
[000016] [foo = 16.00 | bar = 32.00 | state = 3]
[000017] [foo = 17.00 | bar = 34.00 | state = 3]
[000018] [foo = 18.00 | bar = 36.00 | state = 3]
[000019] [foo = 19.00 | bar = 38.00 | state = 3]
[000020] [foo = 20.00 | bar = 40.00 | state = 3]
[000021] [foo = 21.00 | bar = 42.00 | state = 3]
[000022] [foo = 22.00 | bar = 44.00 | state = 3]
[000023] [foo = 23.00 | bar = 46.00 | state = 3]
[000024] [foo = 24.00 | bar = 48.00 | state = 3]
[000025] [foo = 25.00 | bar = 50.00 | state = 3]
[000026] [foo = 26.00 | bar = 52.00 | state = 3]
[000027] [foo = 27.00 | bar = 54.00 | state = 3]
[000028] [foo = 28.00 | bar = 56.00 | state = 3]
[000029] [foo = 29.00 | bar = 58.00 | state = 3]
[000030] [foo = 30.00 | bar = 60.00 | state = 3]
[000031] [foo = 31.00 | bar = 62.00 | state = 3]

popped -> [foo = 2.00 | bar = 4.00 | state = 4]
popped -> [foo = 3.00 | bar = 6.00 | state = 4]
popped -> [foo = 4.00 | bar = 8.00 | state = 4]
popped -> [foo = 5.00 | bar = 10.00 | state = 4]
popped -> [foo = 6.00 | bar = 12.00 | state = 4]
popped -> [foo = 7.00 | bar = 14.00 | state = 4]
popped -> [foo = 8.00 | bar = 16.00 | state = 4]
popped -> [foo = 9.00 | bar = 18.00 | state = 4]
popped -> [foo = 10.00 | bar = 20.00 | state = 4]
popped -> [foo = 11.00 | bar = 22.00 | state = 4]
popped -> [foo = 12.00 | bar = 24.00 | state = 4]
popped -> [foo = 13.00 | bar = 26.00 | state = 4]
popped -> [foo = 14.00 | bar = 28.00 | state = 4]
popped -> [foo = 15.00 | bar = 30.00 | state = 4]
popped -> [foo = 16.00 | bar = 32.00 | state = 4]
popped -> [foo = 17.00 | bar = 34.00 | state = 4]
popped -> [foo = 18.00 | bar = 36.00 | state = 4]
popped -> [foo = 19.00 | bar = 38.00 | state = 4]
popped -> [foo = 20.00 | bar = 40.00 | state = 4]
popped -> [foo = 21.00 | bar = 42.00 | state = 4]
popped -> [foo = 22.00 | bar = 44.00 | state = 4]
popped -> [foo = 23.00 | bar = 46.00 | state = 4]
popped -> [foo = 24.00 | bar = 48.00 | state = 4]
popped -> [foo = 25.00 | bar = 50.00 | state = 4]
popped -> [foo = 26.00 | bar = 52.00 | state = 4]
popped -> [foo = 27.00 | bar = 54.00 | state = 4]
popped -> [foo = 28.00 | bar = 56.00 | state = 4]
popped -> [foo = 29.00 | bar = 58.00 | state = 4]
popped -> [foo = 30.00 | bar = 60.00 | state = 4]
popped -> [foo = 31.00 | bar = 62.00 | state = 4]
popped -> [foo = 32.00 | bar = 64.00 | state = 4]
popped -> [foo = 33.00 | bar = 66.00 | state = 4]
```

DYNAMIC IMPLEMENTATION WITH JANKY TESTS
