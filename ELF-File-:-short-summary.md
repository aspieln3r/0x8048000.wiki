### ELF Structure
```
            +-------------------+----------------------+
            | ELF header        |---+                  |
+---------> +-------------------+   | e_phoff          |
|           | Program header 1  |<--+                  | e_phentsize * e_phnum
|           +-------------------+                      |
|           | Program header 2  |                      |
|           +-------------------+                      |
|           | Program header n  |<---------------------+
|           +-------------------+
|           | Section 0         |<--+ 
|           +-------------------+   |sh_offset
|           | Section 1         |<--|--+  
|           +-------------------+   |  |sh_offset  
|           | Section 2         |<--|--|--+
| e_shoff   +-------------------+   |  |  |
+---------->|                   |   |  |  |
| Section   | Section header 0  |   |  |  |
|           |                   |---+  |  |
| Header    +-------------------+      |  |
|           | Section header 1  |------+  |sh_offset
| Table     +-------------------+         |
+-----------| Section header 2  |---------+
            +-------------------+
```
#### ELF Header
An executable file using the ELF file format consists of an ELF header, followed  by  a  program
header table or a section header table, or both.  The ELF header is always at offset zero of the
file.  The program header table and the section header table's offset in the file are defined in
the ELF header.  The two tables describe the rest of the particularities of the file.
#### Program Headers (Phdr)
An  executable  or shared object file's program header table is an array of structures, each de‐
scribing a segment or other information the system needs to prepare the program  for  execution.
An  object  file segment contains one or more sections.  Program headers are meaningful only for
executable and shared object files.  A file specifies its own program header size with  the  ELF
header's  e_phentsize  and  e_phnum  members.
#### Section header (Shdr)
A file's section header table lets one locate all the file's sections.  The section header table
is an array of Elf32_Shdr or Elf64_Shdr structures.  The ELF header's e_shoff member  gives  the
byte  offset from the beginning of the file to the section header table.  e_shnum holds the num‐
ber of entries the section header table contains.  e_shentsize holds the size in bytes  of  each
entry. 

Sections and segments are important parts of an elf file. They are related but not the same

***

#### Section vs Segment

Segments contain information needed at runtime, while the sections contain information needed during linking.
When execve loads a file, it reads the program headers describing each segment of the file and loads them with appropriate permissions. A segment may contain many sections. It is needed for program loading and section information is needed during link time. 

Segment headers are not necessary for program execution and are usually stripped to keep binary size small when they are distributed. They can make debugging easy since they give the debugger lot of additional information about the program internals.

Sections may contain raw data to be loaded into memory, e.g. .data, .text, etc. or metadata about other sections, that will be used by the linker, but disappear at runtime e.g. .symtab, .srttab, .rela.text

all program code is contained in the text segment and .rodata holds read only data. We will look into elf segments in detail later

***

