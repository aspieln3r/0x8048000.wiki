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
ELF header is defined in elf.h 
```
The following types are used for N-bit architectures (N=32,64, ElfN stands for Elf32  or  Elf64,
       uintN_t stands for uint32_t or uint64_t):

           ElfN_Addr       Unsigned program address, uintN_t
           ElfN_Off        Unsigned file offset, uintN_t
           ElfN_Section    Unsigned section index, uint16_t
           ElfN_Versym     Unsigned version symbol information, uint16_t
           Elf_Byte        unsigned char
           ElfN_Half       uint16_t
           ElfN_Sword      int32_t
           ElfN_Word       uint32_t
           ElfN_Sxword     int64_t
           ElfN_Xword      uint64_t

   ELF header (Ehdr)
       The ELF header is described by the type Elf32_Ehdr or Elf64_Ehdr:

           #define EI_NIDENT 16

           typedef struct {
               unsigned char e_ident[EI_NIDENT];
               uint16_t      e_type;                //  object file type
               uint16_t      e_machine;             //  required architecture for an individual file.
               uint32_t      e_version;             //  identifies the file version [ is 1 for all in 2020 ]
               ElfN_Addr     e_entry;               //  program entry, first instruction to get executed
               ElfN_Off      e_phoff;               //  program header table's file offset in bytes
               ElfN_Off      e_shoff;               //  section header table's file offset in bytes
               uint32_t      e_flags;               //   processor-specific flags associated with the file [unused]
               uint16_t      e_ehsize;              //  ELF header's size in bytes
               uint16_t      e_phentsize;           //  size in bytes of one entry in the file's program  header  table
               uint16_t      e_phnum;               //  number of entries in the program header table
               uint16_t      e_shentsize;           //  a sections header's size in bytes
               uint16_t      e_shnum;               //  number of entries in the section header table
               uint16_t      e_shstrndx;            //  section header table index of the section name string table
           } ElfN_Ehdr;
```
#### Program Headers (Phdr)
An  executable  or shared object file's program header table is an array of structures, each de‐
scribing a segment or other information the system needs to prepare the program  for  execution.
An  object  file segment contains one or more sections.  Program headers are meaningful only for
executable and shared object files.  A file specifies its own program header size with  the  ELF
header's  e_phentsize  and  e_phnum  members.
```
           typedef struct {
               uint32_t   p_type;
               Elf32_Off  p_offset;
               Elf32_Addr p_vaddr;
               Elf32_Addr p_paddr;
               uint32_t   p_filesz;
               uint32_t   p_memsz;
               uint32_t   p_flags;
               uint32_t   p_align;
           } Elf32_Phdr;

           typedef struct {
               uint32_t   p_type;     // header type [can be load, interpreter path, etc]
               uint32_t   p_flags;    // segment permissions to be set on loading
               Elf64_Off  p_offset;   // offset of the segment in bytes from start of the file
               Elf64_Addr p_vaddr;    // virtual address in which the segment should be loaded
               Elf64_Addr p_paddr;    // physical address of segment in ram [ ignored ]
               uint64_t   p_filesz;   // size in bytes of the segment in disk
               uint64_t   p_memsz;    // size in bytes of the segment in memory
               uint64_t   p_align;    // value to which the segments are aligned in memory and in the file
           } Elf64_Phdr;
```

#### Section header (Shdr)
A file's section header table lets one locate all the file's sections.  The section header table
is an array of Elf32_Shdr or Elf64_Shdr structures.  The ELF header's e_shoff member  gives  the
byte  offset from the beginning of the file to the section header table.  e_shnum holds the num‐
ber of entries the section header table contains.  e_shentsize holds the size in bytes  of  each
entry. 

Sections and segments are important parts of an elf file. They are related but not the same.

***

note:Loadable process segments must have congruent values for p_vaddr and  p_offset, modulo  the  page size.  Values of zero and one mean no alignment is required.  Otherwise, p_align should be a positive, integral power of two, and  p_vaddr  should  equal p_offset, modulo p_align.

***

#### Section vs Segment

Segments contain information needed at runtime, while the sections contain information needed during linking.
When execve loads a file, it reads the program headers describing each segment of the file and loads them with appropriate permissions. A segment may contain many sections. It is needed for program loading and section information is needed during link time. 

Segment headers are not necessary for program execution and are usually stripped to keep binary size small when they are distributed. They can make debugging easy since they give the debugger lot of additional information about the program internals.

Sections may contain raw data to be loaded into memory, e.g. .data, .text, etc. or metadata about other sections, that will be used by the linker, but disappear at runtime e.g. .symtab, .srttab, .rela.text

all program code is contained in the text segment and .rodata holds read only data. We will look into elf segments in detail later

***
