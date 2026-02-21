# An Introduction to Assembly Programming
## What is Assembly programming?

There's a quote by Carl Sagan which I like to think about: 
> "If you wish to make an apple pie from scratch, you must first invent the universe."

If a computer application can be considered analogous to an apple pie, then coding it in a programming language such as python feels like making a pie from apples and flour. Coding it in assembly, on the other hand, feels like making it out of the remnants of the Big Bang. The end result is the same, but the process is simple in one case and quite complex in the other.

When you've done a whole lot of programming in various different languages and finaly decide to try coding in assembly, you really do feel like you're inventing the universe. 

I don't intend for the above analogy to scare you away, rather for them to give you an idea of what it's like writing low-level code. If you have prior experience with programming and are familiar with things like computer architecture, the command-line and pointers, you shouldn't have any problem understanding the concepts of assembly programming. If you're a total beginner to computers and to programming, then assembly might not be the best place to start, but will still give you a solid understanding of computers if you take the time to learn about them.

Some might argue that learning the assembly programming language is redundant and compilers can write better assembly code than humans. Still, it finds usage in places like

- The Windows bootloader and [Linux kernel](https://github.com/torvalds/linux/blob/master/arch/x86/kernel/head_64.S)
- Video encoding ([FFmpeg](https://github.com/FFmpeg/FFmpeg/tree/master/libavcodec/x86)) and media processing ([x264](https://code.videolan.org/videolan/x264))
- Hardware acceleration and parallel computing, especially computer graphics and machine-learning ([OpenBLAS](https://github.com/OpenMathLib/OpenBLAS))
- Reverse engineering
- Bootstrap compilers ([Stage0](https://github.com/oriansj/stage0)) 

## Prerequisites
Before we get started with actually learning how to code in assembly, we need to have some stuff prepared. This step is relatively easy and you shouldn't face any problems with installation.

We'll be coding for the [x86-64](https://en.wikipedia.org/wiki/X86-64) architecture using the [Linux](https://en.wikipedia.org/wiki/Linux) operating system. If you're currently using Windows, I recommend using [WSL](https://learn.microsoft.com/en-us/windows/wsl/install) (That's what I'm using). You can use any distibution of Linux. I'm using Ubuntu 20.04. 

If your PC has an [ARM64](https://en.wikipedia.org/wiki/ARM_architecture_family) architecture, or any other architecture for that matter, you can still follow along with the blog to learn about assembly, but the code you see here won't work on your device. If you're clever, you can definitely figure out how to do the same stuff on your device.

In addition to that, you'll need a text editor to write code in. I use [Vim](https://www.vim.org/), but you're free to choose whichever text editor you're comfortable with. finally, you'll need an assembler and a linker. I'll be using [NASM](https://nasm.us/) for my assembler and [GNU LD](https://sourceware.org/binutils/docs/ld/) for my linker. Since I'm using Ubuntu, a [Debian](https://www.debian.org/)-based distribution, I simply used this command:
```bash
sudo apt-get install nasm binutils
```
How you install NASM and LD depends on your package manager, and it shouldn't take more than a quick google search to find the command that does it.

You should remember that there are differences in assembly code for different devices, operating systems and assemblers. It is useless to know the exact code to write for any program. The thing you're actually supposed to learn is how computer programs work at a very low level. No one can remember all the assembly instructions and syscalls. The real skill lies in being able to refer to docs and manuals.

If you've made it this far, great job! We're ready to start writing our first assembly program.

## Printing "Hello, World!"
Open up your text editor, type in the following code and save it to a file with the `.asm` extension. In my case, I named it `hello_world.asm`.
```assembly
; A program that prints "Hello, World!".
section .data
    msg db `Hello, World!\n`

section .text
    global _start

_start:

    mov rax, 1
    mov rdi, 1
    mov rsi, msg
    mov rdx, 14
    syscall

    mov rax, 60
    mov rdi, 0
    syscall
```

Now we need to assemble our code. Run the following command in the terminal:
```bash
$ nasm -f elf64 -o hello_world.o hello_world.asm
```
Then, we need to link the object file.
```bash
$ ld -o hello_world.out hello_world.o
```
Finally, we get our executable file.
```bash
$ ./hello_world.out
Hello, World!
```

A lot just happened there, so let me break it down for you step by step. For now, I'll be explaining just enough to let you understand this one program.

The first line of our `.asm` file is a comment. In NASM assembly, comments start with semicolons. This may differ if you are using a different assembler. 

The file is divided into different sections. In our case, we have just two sections: the `.data` section and `.text` section. The data section contains *initialized* global/static variables. This data is loaded into memory when the program starts, and you can read it and write to it. In our program it looks like this:
```assembly
section .data
    msg db `Hello, World!\n`
```
`msg` is the name we gave to our message data. We can use this name in the `.text` section to reference this piece of data. `db` stands for Define Byte. It tells the assembler to allocate bytes and fill them with the values that follow. Then, `` `Hello, World!\n` `` is the message we want to print. 

Note that the string is within backticks (`` ` ``). You could use single or double quotes, but then you can't use escape sequences like `\n`. In that case, you can write the same message as `"Hello, World!", 10`. `10` is simply the ASCII value of the `\n` character. You should probably keep an ASCII table handy if you plan on writing more assembly code, so you can quickly look up the values for any characters you might need to use.

Now we come to the `.text` section. It contains instructions. The program needs a starting point, and this is specified by the `_start` symbol. We declare this symbol as `global` because we need it to be visible to the linker. `_start` is similar to `main` in a C program. This is where your program begins executing instructions from.
```assembly
section .text
    global _start

_start:
```

We can now start writing instructions. Instructions in NASM are usually in this format:
```
[label:] instruction [operands] [; comment]
; The fields in square brackets are optional.
```
Now let's understand the specific instructions we wrote. You can always refer to the [NASM Manual](https://userpages.cs.umbc.edu/chang/cs313.f04/nasmdoc/html/nasmdoc3.html) if needed.

We know that a CPU performs operations on data, but where is this data stored? The answer is, general-purpose registers. The x86-64 architecture has sixteen 64-bit general-purpose registers with their names as shown in the diagram. 

![x86-64 Register Diagram](images/registers.png)

Register memory is way faster than the main memory or RAM, and even faster than cache memory.

Each register has 64 bits of space, but we may use smaller sections of 32, 16 or 8 bits if we desire by using slightly different names shown in the table. For example, `rax` is 64 bits, but `eax` is just the lower 32 bits of the `rax` register.

How do we move data into and out of these registers? In almost all versions of assembly, this is done using the `mov` instruction. This instruction takes a value or an address and places it in a specific register. For example, `mov rax, 10` moves the value `10` to the `rax` register. We can even say `mov rsi, msg` and that will place the address of the first byte of the `msg` data in the `rsi` register.

Now the question is, how do we print something to the terminal? Most programming languages have some kind of built-in function or standard library function. Assembly has something similar in the form of `syscalls`. These are basically functions that you can call directly from the operating system's API.

You can see all the Linux system call numbers [here](https://github.com/torvalds/linux/blob/master/arch/x86/entry/syscalls/syscall_64.tbl)

The Linux manual contains documentation of all syscalls [here](https://man7.org/linux/man-pages/man2/syscalls.2.html)
You can see the manual for the write syscall by running this in the terminal:
```bash
$ man 2 write
```

We can see that the function is defined as
```
ssize_t write(int fd, const void buf[count], size_t count);
```
This is actually just a wrapper around the `sys_write` syscall. In other words, the C function `write` calls sys_write to write.

- `fd` is a file descriptor. A file descriptor of `1` specifies `stdout`.
- `buf` is the address of the buffer we want to write.
- `count` is the size of the buffer.

Where do we specify the parameters of the syscall? The answer can be found [here](https://man7.org/linux/man-pages/man2/syscall.2.html). Go to this webstie and look at the x86-64 row in the the second table.
From this we can see that the arguments for a syscall appear in the following registers in order: `rdi`, `rsi`, `rdx`, `r10`, `r8`, `r9`. Since `sys_write` only takes 3 arguments, it only checks the first three of those six registers. The syscall number itself is specified in the `rax` register.

Now we can understand what the following lines of code do:

```assembly
    mov rax, 1
    mov rdi, 1
    mov rsi, msg
    mov rdx, 14
    syscall
```
So we place the value `1` in `rax` to specify `sys_write`, `1` in `rdi` to specify `stdout`, `msg` (the address of the buffer) in `rsi`, `14` (the length of the buffer) in `rdx`. Then `syscall` calls the `sys_write` system call.

The next instructions we write are
```
    mov rax, 60
    mov rdi, 0
    syscall
```
This tells the program to exit. Unlike a C program which exits automatically, we have to explicitly tell the program to exit.
Moving `60` to `rax` specifies the `sys_exit` system call. It is defined as follows:
```
[[noreturn]] void _exit(int status);
```
A `status` of `0` means that the program executed without errors. So we simply place `0` in `rdi` and then `syscall`.

After reading this, you should hopefully understand how the `hello_world` program works.

All that's left to do is assemble and link to create our executable.
The command 
```bash
$ nasm -f elf64 -o hello_world.o hello_world.asm
```
uses NASM to assemble the file. The field `-f elf64` tells the assembler that the format of the output should be `elf64`, which stands for Executable and Linkable Format, 64-bit. The `-o` field specifies the name of the output file. Then we specify the name of the input file.

Next we have to link the object file. Though we haven't used any libraries here, we still need to link the object file because the linker tells the program where to start executing from.
```bash
$ ld -o hello_world.out hello_world.o
```
Again, the `-o` field specifies the name of the output file.
To run the program, 
```bash
$ ./hello_world.out
```
and it should print "Hello, World!"

If you followed along, then congratulations! You just wrote your first assembly program!