Lets first make a C program that does nothing, ie, with an empty main function and see whats inside it
```
int main()
{
}
```
size of this program, which apparently does nothing is 16304 bytes, and you can see that by
```
$ wc -c test   
16304 test
```
and if you execute it, you can indeed see that it does well, nothing. Or, it's doing anything?

We can see that the program returned `0` as exit code, even though we didn't explicitly made it return anything. If we modify definition on main to make it `void main(){}`, we can see that it returns a non zero value. Why is this behaviour? Who is returning those values? 

In the first case, the behaviour is defined in the C standard specification. If declaration is int main, upon reaching end, the function will return zero by default if a return statement is not given. The compiler will add the code to return zero. What else might be the compiler adding in both cases? Why program with void main returns a non integer?

void main behaviour is undefined. ie, the return value can be anything and it doesn't have any meaning.

In both cases, we can say the program gets executed. What makes a file executable? If we set executable flag to a simple text file, that is not a shell script or to an image file and try to execute it, the shell will throw us an error, usually an exec format error.

If we run `file` command on an executable file like `/bin/ls`, we will get something like this
`/bin/ls: ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, BuildID[sha1]=4fef2dc9762eb7d4593f402a65cc02bb3d4c48de, for GNU/Linux 3.2.0, stripped`

On on an image file, something like this
`renamed_png: PNG image data, 780 x 780, 8-bit/color RGBA, non-interlaced`

How `file` detects the file type without looking at extension?

Well, it does so by looking at the [magic number](https://en.wikipedia.org/wiki/File_format#Magic_number) 
there are special magic number for each file type and in our case, the executable files conform to the [elf-standard](www.skyfree.org/linux/references/ELF_Format.pdf). Magic number alone will not allow a file to be executed successfully.

GCC will be giving us the final program as an elf file after compiling and linking it against glibc in a GNU/Linux system. It will add lot of additional code and execution doesn't really start at main() as we first thought. So, now we know that the file should be an elf file if you want to execute it directly on cpu, in linux. The elf specification allows the operating system to interpret its underlying machine instructions correctly and it provides the kernel with lot of additional information about the file as well, such as what's the program entry, what all library files should be loaded dynamically, etc. 

To read more about elf files, read this [page](https://github.com/aspieln3r/spergland/wiki/ELF-File-:-short-summary) or run man elf in your terminal.

now that you know something about elf files, we are going to inspect an actual unstripped elf file. Stripping is the process of removing all unnecessary information in a binary file to reduce it's size and almost all repos distribute stripped binary files.

readelf is a small utility to inspect elf files and the contained information in them. In a 64 bit system, the first 64 bytes of elf file is reserved for the elf header. We can see the header file through hexdump.
```
$ hexdump test -C | head -n4
00000000  7f 45 4c 46 02 01 01 00  00 00 00 00 00 00 00 00  |.ELF............|
00000010  03 00 3e 00 01 00 00 00  20 10 00 00 00 00 00 00  |..>..... .......|
00000020  40 00 00 00 00 00 00 00  f0 38 00 00 00 00 00 00  |@........8......|
00000030  00 00 00 00 40 00 38 00  0b 00 40 00 1b 00 1a 00  |....@.8...@.....|
```
you can see what each byte mean easily by going to [wikipedia](https://en.wikipedia.org/wiki/Executable_and_Linkable_Format), or you can use readelf
```
$ readelf test -h                    
ELF Header:
  Magic:   7f 45 4c 46 02 01 01 00 00 00 00 00 00 00 00 00 
  Class:                             ELF64
  Data:                              2's complement, little endian
  Version:                           1 (current)
  OS/ABI:                            UNIX - System V
  ABI Version:                       0
  Type:                              DYN (Shared object file)
  Machine:                           Advanced Micro Devices X86-64
  Version:                           0x1
  Entry point address:               0x1020
  Start of program headers:          64 (bytes into file)
  Start of section headers:          14576 (bytes into file)
  Flags:                             0x0
  Size of this header:               64 (bytes)
  Size of program headers:           56 (bytes)
  Number of program headers:         11
  Size of section headers:           64 (bytes)
  Number of section headers:         27
  Section header string table index: 26
```
here, `Entry point address:               0x1020` gives us the programs entry point. ie, the first instruction to be executed. 0x1020 is the address offset from the beginning of the file. 
We are going to disassemble out test elf binary and see what's stored in 0x1020
```
$ objdump test -d

test:     file format elf64-x86-64

Disassembly of section .text:

0000000000001020 <_start>:
    1020:	f3 0f 1e fa          	endbr64 
    1024:	31 ed                	xor    %ebp,%ebp
    1026:	49 89 d1             	mov    %rdx,%r9
    1029:	5e                   	pop    %rsi
    102a:	48 89 e2             	mov    %rsp,%rdx
    102d:	48 83 e4 f0          	and    $0xfffffffffffffff0,%rsp
    1031:	50                   	push   %rax
    1032:	54                   	push   %rsp
    1033:	4c 8d 05 56 01 00 00 	lea    0x156(%rip),%r8        # 1190 <__libc_csu_fini>
    103a:	48 8d 0d df 00 00 00 	lea    0xdf(%rip),%rcx        # 1120 <__libc_csu_init>
    1041:	48 8d 3d d1 00 00 00 	lea    0xd1(%rip),%rdi        # 1119 <main>
    1048:	ff 15 92 2f 00 00    	callq  *0x2f92(%rip)        # 3fe0 <__libc_start_main@GLIBC_2.2.5>
    104e:	f4                   	hlt    
    104f:	90                   	nop
```
rest of the file, I omit here for brevity.
so where is main()?
```
...
0000000000001119 <main>:
    1119:	55                   	push   %rbp
    111a:	48 89 e5             	mov    %rsp,%rbp
    111d:	90                   	nop
    111e:	5d                   	pop    %rbp
    111f:	c3                   	retq
...
```
So, main is not executed first even though that's how they usually teach in a beginner C programming class.
program execution starts at _start and from there, after execution lot of glibc initialisation code, program control is passed to main and main returns to the caller function `__libc_start_main()` and then the program executes some finalisation code before finally calling exit() systemcall and at this point, program exits.
so that's why even a simple program that doesn't do anything takes up 16304 bytes.

We can see rest of the sections of the file using readelf

Section headers
```
>> readelf test -S
There are 27 section headers, starting at offset 0x38f0:

Section Headers:
  [Nr] Name              Type             Address           Offset
       Size              EntSize          Flags  Link  Info  Align
  [ 0]                   NULL             0000000000000000  00000000
       0000000000000000  0000000000000000           0     0     0
  [ 1] .interp           PROGBITS         00000000000002a8  000002a8
       000000000000001c  0000000000000000   A       0     0     1
  [ 2] .note.gnu.build-i NOTE             00000000000002c4  000002c4
       0000000000000024  0000000000000000   A       0     0     4
  [ 3] .note.ABI-tag     NOTE             00000000000002e8  000002e8
       0000000000000020  0000000000000000   A       0     0     4
  [ 4] .gnu.hash         GNU_HASH         0000000000000308  00000308
       000000000000001c  0000000000000000   A       5     0     8
  [ 5] .dynsym           DYNSYM           0000000000000328  00000328
       0000000000000090  0000000000000018   A       6     1     8
  [ 6] .dynstr           STRTAB           00000000000003b8  000003b8
       000000000000007d  0000000000000000   A       0     0     1
  [ 7] .gnu.version      VERSYM           0000000000000436  00000436
       000000000000000c  0000000000000002   A       5     0     2
  [ 8] .gnu.version_r    VERNEED          0000000000000448  00000448
       0000000000000020  0000000000000000   A       6     1     8
  [ 9] .rela.dyn         RELA             0000000000000468  00000468
       00000000000000c0  0000000000000018   A       5     0     8
  [10] .init             PROGBITS         0000000000001000  00001000
       000000000000001b  0000000000000000  AX       0     0     4
  [11] .text             PROGBITS         0000000000001020  00001020
       0000000000000175  0000000000000000  AX       0     0     16
  [12] .fini             PROGBITS         0000000000001198  00001198
       000000000000000d  0000000000000000  AX       0     0     4
  [13] .rodata           PROGBITS         0000000000002000  00002000
       0000000000000004  0000000000000004  AM       0     0     4
  [14] .eh_frame_hdr     PROGBITS         0000000000002004  00002004
       000000000000002c  0000000000000000   A       0     0     4
  [15] .eh_frame         PROGBITS         0000000000002030  00002030
       00000000000000b0  0000000000000000   A       0     0     8
  [16] .init_array       INIT_ARRAY       0000000000003e28  00002e28
       0000000000000008  0000000000000008  WA       0     0     8
  [17] .fini_array       FINI_ARRAY       0000000000003e30  00002e30
       0000000000000008  0000000000000008  WA       0     0     8
  [18] .dynamic          DYNAMIC          0000000000003e38  00002e38
       00000000000001a0  0000000000000010  WA       6     0     8
  [19] .got              PROGBITS         0000000000003fd8  00002fd8
       0000000000000028  0000000000000008  WA       0     0     8
  [20] .got.plt          PROGBITS         0000000000004000  00003000
       0000000000000018  0000000000000008  WA       0     0     8
  [21] .data             PROGBITS         0000000000004018  00003018
       0000000000000010  0000000000000000  WA       0     0     8
  [22] .bss              NOBITS           0000000000004028  00003028
       0000000000000008  0000000000000000  WA       0     0     1
  [23] .comment          PROGBITS         0000000000000000  00003028
       0000000000000020  0000000000000001  MS       0     0     1
  [24] .symtab           SYMTAB           0000000000000000  00003048
       00000000000005b8  0000000000000018          25    43     8
  [25] .strtab           STRTAB           0000000000000000  00003600
       00000000000001f7  0000000000000000           0     0     1
  [26] .shstrtab         STRTAB           0000000000000000  000037f7
       00000000000000f9  0000000000000000           0     0     1
Key to Flags:
  W (write), A (alloc), X (execute), M (merge), S (strings), I (info),
  L (link order), O (extra OS processing required), G (group), T (TLS),
  C (compressed), x (unknown), o (OS specific), E (exclude),
  l (large), p (processor specific)
```
Program Headers
```
 >> readelf test -l

Elf file type is DYN (Shared object file)
Entry point 0x1020
There are 11 program headers, starting at offset 64

Program Headers:
  Type           Offset             VirtAddr           PhysAddr
                 FileSiz            MemSiz              Flags  Align
  PHDR           0x0000000000000040 0x0000000000000040 0x0000000000000040
                 0x0000000000000268 0x0000000000000268  R      0x8
  INTERP         0x00000000000002a8 0x00000000000002a8 0x00000000000002a8
                 0x000000000000001c 0x000000000000001c  R      0x1
      [Requesting program interpreter: /lib64/ld-linux-x86-64.so.2]
  LOAD           0x0000000000000000 0x0000000000000000 0x0000000000000000
                 0x0000000000000528 0x0000000000000528  R      0x1000
  LOAD           0x0000000000001000 0x0000000000001000 0x0000000000001000
                 0x00000000000001a5 0x00000000000001a5  R E    0x1000
  LOAD           0x0000000000002000 0x0000000000002000 0x0000000000002000
                 0x00000000000000e0 0x00000000000000e0  R      0x1000
  LOAD           0x0000000000002e28 0x0000000000003e28 0x0000000000003e28
                 0x0000000000000200 0x0000000000000208  RW     0x1000
  DYNAMIC        0x0000000000002e38 0x0000000000003e38 0x0000000000003e38
                 0x00000000000001a0 0x00000000000001a0  RW     0x8
  NOTE           0x00000000000002c4 0x00000000000002c4 0x00000000000002c4
                 0x0000000000000044 0x0000000000000044  R      0x4
  GNU_EH_FRAME   0x0000000000002004 0x0000000000002004 0x0000000000002004
                 0x000000000000002c 0x000000000000002c  R      0x4
  GNU_STACK      0x0000000000000000 0x0000000000000000 0x0000000000000000
                 0x0000000000000000 0x0000000000000000  RW     0x10
  GNU_RELRO      0x0000000000002e28 0x0000000000003e28 0x0000000000003e28
                 0x00000000000001d8 0x00000000000001d8  R      0x1

 Section to Segment mapping:
  Segment Sections...
   00     
   01     .interp 
   02     .interp .note.gnu.build-id .note.ABI-tag .gnu.hash .dynsym .dynstr .gnu.version .gnu.version_r .rela.dyn 
   03     .init .text .fini 
   04     .rodata .eh_frame_hdr .eh_frame 
   05     .init_array .fini_array .dynamic .got .got.plt .data .bss 
   06     .dynamic 
   07     .note.gnu.build-id .note.ABI-tag 
   08     .eh_frame_hdr 
   09     
   10     .init_array .fini_array .dynamic .got 
```
