### What is ELF
Executable and Linkable Format, is a common standard file format for executable files, object code, shared libraries, and core dumps. By design, ELF is cross platform and is not tied to any operating system. ELF counterpart in windows world is the Portable Executable (PE), whereas in macos, the preffered executable format is mach-o. The ELF format is a data structure that encapsulates the information necessary for the OS loader to manage the wrapped executable code.
### ELF Structure
```
            +-------------------+----------------------+
/-----------| ELF header        |---\                  |
+---------> +-------------------+<--+ e_phoff          |
|           | Program header 1  |                      | e_phentsize * e_phnum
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
+---------->| Section header 2  |---------+
            +-------------------+
```
![https://github.com/corkami/pics/blob/master/binary/elf101/elf101.pdf](https://i.imgur.com/y2DxmA8.png)
https://github.com/corkami/pics/blob/master/binary/elf101/elf101.pdf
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
An  executable  or shared object file's program header table is an array of structures, each describing a segment or other information the system needs to prepare the program  for  execution.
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

#### Types of Program Headers
From the elf man page,


                 PT_NULL     The array element is unused and the other mem‐
                             bers' values are undefined.  This lets the pro‐
                             gram header have ignored entries.

                 PT_LOAD     The array element specifies a loadable segment,
                             described by p_filesz and p_memsz.  The bytes
                             from the file are mapped to the beginning of
                             the memory segment.  If the segment's memory
                             size p_memsz is larger than the file size
                             p_filesz, the "extra" bytes are defined to hold
                             the value 0 and to follow the segment's ini‐
                             tialized area.  The file size may not be larger
                             than the memory size.  Loadable segment entries
                             in the program header table appear in ascending
                             order, sorted on the p_vaddr member.

                 PT_DYNAMIC  The array element specifies dynamic linking
                             information.

                 PT_INTERP   The array element specifies the location and
                             size of a null-terminated pathname to invoke as
                             an interpreter.  This segment type is meaning‐
                             ful only for executable files (though it may
                             occur for shared objects).  However it may not
                             occur more than once in a file.  If it is
                             present, it must precede any loadable segment
                             entry.

                 PT_NOTE     The array element specifies the location of
                             notes (ElfN_Nhdr).

                 PT_SHLIB    This segment type is reserved but has unspeci‐
                             fied semantics.  Programs that contain an array
                             element of this type do not conform to the ABI.

                 PT_PHDR     The array element, if present, specifies the
                             location and size of the program header table
                             itself, both in the file and in the memory
                             image of the program.  This segment type may
                             not occur more than once in a file.  Moreover,
                             it may occur only if the program header table
                             is part of the memory image of the program.  If
                             it is present, it must precede any loadable
                             segment entry.

                 PT_LOPROC, PT_HIPROC
                             Values in the inclusive range [PT_LOPROC,
                             PT_HIPROC] are reserved for processor-specific
                             semantics.

                 PT_GNU_STACK
                             This p_flags member specifies the permissions on
                             the segment containing the stack and is used to 
                             indicate wether the stack should be executable. 
                             The absense of this header indicates that the stack
                             will be executable.




#### Section header (Shdr)
A file's section header table lets one locate all the file's sections.  The section header table
is an array of Elf32_Shdr or Elf64_Shdr structures.  The ELF header's e_shoff member  gives  the
byte  offset from the beginning of the file to the section header table.  e_shnum holds the num‐
ber of entries the section header table contains.  e_shentsize holds the size in bytes  of  each
entry. 

Sections and segments are important parts of an elf file. They are related but not the same.

***

NOTE: Loadable process segments must have congruent values for p_vaddr and  p_offset, modulo  the  page size.  Values of zero and one mean no alignment is required.  Otherwise, p_align should be a positive, integral power of two, and  p_vaddr  should  equal p_offset, modulo p_align.

***

#### Section vs Segment

Segments contain information needed at runtime, while the sections contain information needed during linking.
When execve loads a file, it reads the program headers describing each segment of the file and loads them with appropriate permissions. A segment may contain many sections. It is needed for program loading and section information is needed during link time. 

Segment headers are not necessary for program execution and are usually stripped to keep binary size small when they are distributed. They can make debugging easy since they give the debugger lot of additional information about the program internals.

Sections may contain raw data to be loaded into memory, e.g. .data, .text, etc. or metadata about other sections, that will be used by the linker, but disappear at runtime e.g. .symtab, .srttab, .rela.text

all program code is contained in the text segment and .rodata holds read only data. We will look into elf segments in detail later

***
#### Types of Sections 
From the elf manpage,


       .bss      This section holds uninitialized data that contributes to
                 the program's memory image.  By definition, the system ini‐
                 tializes the data with zeros when the program begins to
                 run.  This section is of type SHT_NOBITS.  The attribute
                 types are SHF_ALLOC and SHF_WRITE.

       .comment  This section holds version control information.  This sec‐
                 tion is of type SHT_PROGBITS.  No attribute types are used.

       .ctors    This section holds initialized pointers to the C++ con‐
                 structor functions.  This section is of type SHT_PROGBITS.
                 The attribute types are SHF_ALLOC and SHF_WRITE.

       .data     This section holds initialized data that contribute to the
                 program's memory image.  This section is of type SHT_PROG‐
                 BITS.  The attribute types are SHF_ALLOC and SHF_WRITE.

       .data1    This section holds initialized data that contribute to the
                 program's memory image.  This section is of type SHT_PROG‐
                 BITS.  The attribute types are SHF_ALLOC and SHF_WRITE.

       .debug    This section holds information for symbolic debugging.  The
                 contents are unspecified.  This section is of type
                 SHT_PROGBITS.  No attribute types are used.

       .dtors    This section holds initialized pointers to the C++ destruc‐
                 tor functions.  This section is of type SHT_PROGBITS.  The
                 attribute types are SHF_ALLOC and SHF_WRITE.

       .dynamic  This section holds dynamic linking information.  The sec‐
                 tion's attributes will include the SHF_ALLOC bit.  Whether
                 the SHF_WRITE bit is set is processor-specific.  This sec‐
                 tion is of type SHT_DYNAMIC.  See the attributes above.

       .dynstr   This section holds strings needed for dynamic linking, most
                 commonly the strings that represent the names associated
                 with symbol table entries.  This section is of type
                 SHT_STRTAB.  The attribute type used is SHF_ALLOC.

       .dynsym   This section holds the dynamic linking symbol table.  This
                 section is of type SHT_DYNSYM.  The attribute used is
                 SHF_ALLOC.

       .fini     This section holds executable instructions that contribute
                 to the process termination code.  When a program exits nor‐
                 mally the system arranges to execute the code in this sec‐
                 tion.  This section is of type SHT_PROGBITS.  The
                 attributes used are SHF_ALLOC and SHF_EXECINSTR.

       .gnu.version
                 This section holds the version symbol table, an array of
                 ElfN_Half elements.  This section is of type SHT_GNU_ver‐
                 sym.  The attribute type used is SHF_ALLOC.

       .gnu.version_d
                 This section holds the version symbol definitions, a table
                 of ElfN_Verdef structures.  This section is of type
                 SHT_GNU_verdef.  The attribute type used is SHF_ALLOC.

       .gnu.version_r
                 This section holds the version symbol needed elements, a
                 table of ElfN_Verneed structures.  This section is of type
                 SHT_GNU_versym.  The attribute type used is SHF_ALLOC.

       .got      This section holds the global offset table.  This section
                 is of type SHT_PROGBITS.  The attributes are processor-spe‐
                 cific.

       .hash     This section holds a symbol hash table.  This section is of
                 type SHT_HASH.  The attribute used is SHF_ALLOC.

       .init     This section holds executable instructions that contribute
                 to the process initialization code.  When a program starts
                 to run the system arranges to execute the code in this sec‐
                 tion before calling the main program entry point.  This
                 section is of type SHT_PROGBITS.  The attributes used are
                 SHF_ALLOC and SHF_EXECINSTR.

       .interp   This section holds the pathname of a program interpreter.
                 If the file has a loadable segment that includes the sec‐
                 tion, the section's attributes will include the SHF_ALLOC
                 bit.  Otherwise, that bit will be off.  This section is of
                 type SHT_PROGBITS.

       .line     This section holds line number information for symbolic
                 debugging, which describes the correspondence between the
                 program source and the machine code.  The contents are
                 unspecified.  This section is of type SHT_PROGBITS.  No
                 attribute types are used.

       .note     This section holds various notes.  This section is of type
                 SHT_NOTE.  No attribute types are used.

       .note.ABI-tag
                 This section is used to declare the expected run-time ABI
                 of the ELF image.  It may include the operating system name
                 and its run-time versions.  This section is of type
                 SHT_NOTE.  The only attribute used is SHF_ALLOC.

       .note.gnu.build-id
                 This section is used to hold an ID that uniquely identifies
                 the contents of the ELF image.  Different files with the
                 same build ID should contain the same executable content.
                 See the --build-id option to the GNU linker (ld (1)) for
                 more details.  This section is of type SHT_NOTE.  The only
                 attribute used is SHF_ALLOC.

       .note.GNU-stack
                 This section is used in Linux object files for declaring
                 stack attributes.  This section is of type SHT_PROGBITS.
                 The only attribute used is SHF_EXECINSTR.  This indicates
                 to the GNU linker that the object file requires an exe‐
                 cutable stack.

       .note.openbsd.ident
                 OpenBSD native executables usually contain this section to
                 identify themselves so the kernel can bypass any compati‐
                 bility ELF binary emulation tests when loading the file.

       .plt      This section holds the procedure linkage table.  This sec‐
                 tion is of type SHT_PROGBITS.  The attributes are proces‐
                 sor-specific.

       .relNAME  This section holds relocation information as described
                 below.  If the file has a loadable segment that includes
                 relocation, the section's attributes will include the
                 SHF_ALLOC bit.  Otherwise, the bit will be off.  By conven‐
                 tion, "NAME" is supplied by the section to which the relo‐
                 cations apply.  Thus a relocation section for .text nor‐
                 mally would have the name .rel.text.  This section is of
                 type SHT_REL.

       .relaNAME This section holds relocation information as described
                 below.  If the file has a loadable segment that includes
                 relocation, the section's attributes will include the
                 SHF_ALLOC bit.  Otherwise, the bit will be off.  By conven‐
                 tion, "NAME" is supplied by the section to which the relo‐
                 cations apply.  Thus a relocation section for .text nor‐
                 mally would have the name .rela.text.  This section is of
                 type SHT_RELA.

       .rodata   This section holds read-only data that typically contrib‐
                 utes to a nonwritable segment in the process image.  This
                 section is of type SHT_PROGBITS.  The attribute used is
                 SHF_ALLOC.

       .rodata1  This section holds read-only data that typically contrib‐
                 utes to a nonwritable segment in the process image.  This
                 section is of type SHT_PROGBITS.  The attribute used is
                 SHF_ALLOC.

       .shstrtab This section holds section names.  This section is of type
                 SHT_STRTAB.  No attribute types are used.

       .strtab   This section holds strings, most commonly the strings that
                 represent the names associated with symbol table entries.
                 If the file has a loadable segment that includes the symbol
                 string table, the section's attributes will include the
                 SHF_ALLOC bit.  Otherwise, the bit will be off.  This sec‐
                 tion is of type SHT_STRTAB.

       .symtab   This section holds a symbol table.  If the file has a load‐
                 able segment that includes the symbol table, the section's
                 attributes will include the SHF_ALLOC bit.  Otherwise, the
                 bit will be off.  This section is of type SHT_SYMTAB.

       .text     This section holds the "text", or executable instructions,
                 of a program.  This section is of type SHT_PROGBITS.  The
                 attributes used are SHF_ALLOC and SHF_EXECINSTR.

