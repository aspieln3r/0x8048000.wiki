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

***


The following sections are defined in the System V ABI and the System V ABI Update.
|Name|Type|Attributes|
|--- |--- |--- |
|.bss|SHT_NOBITS|SHF_ALLOC+SHF_WRITE|
|.comment|SHT_PROGBITS|0|
|.data|SHT_PROGBITS|SHF_ALLOC+SHF_WRITE|
|.data1|SHT_PROGBITS|SHF_ALLOC+SHF_WRITE|
|.debug|SHT_PROGBITS|0|
|.dynamic|SHT_DYNAMIC|SHF_ALLOC+SHF_WRITE|
|.dynstr|SHT_STRTAB|SHF_ALLOC|
|.dynsym|SHT_DYNSYM|SHF_ALLOC|
|.fini|SHT_PROGBITS|SHF_ALLOC+SHF_EXECINSTR|
|.fini_array|SHT_FINI_ARRAY|SHF_ALLOC+SHF_WRITE|
|.hash|SHT_HASH|SHF_ALLOC|
|.init|SHT_PROGBITS|SHF_ALLOC+SHF_EXECINSTR|
|.init_array|SHT_INIT_ARRAY|SHF_ALLOC+SHF_WRITE|
|.interp|SHT_PROGBITS|SHF_ALLOC|
|.line|SHT_PROGBITS|0|
|.note|SHT_NOTE|0|
|.preinit_array|SHT_PREINIT_ARRAY|SHF_ALLOC+SHF_WRITE|
|.rodata|SHT_PROGBITS|SHF_ALLOC|
|.rodata1|SHT_PROGBITS|SHF_ALLOC|
|.shstrtab|SHT_STRTAB|0|
|.strtab|SHT_STRTAB|SHF_ALLOC|
|.symtab|SHT_SYMTAB|SHF_ALLOC|
|.tbss|SHT_NOBITS|SHF_ALLOC+SHF_WRITE+SHF_TLS|
|.tdata|SHT_PROGBITS|SHF_ALLOC+SHF_WRITE+SHF_TLS|
|.text|SHT_PROGBITS|SHF_ALLOC+SHF_EXECINSTR|

***

```
   .bss      This section holds uninitialized data that contributes to the
             program's memory image.  By definition, the system initializes the
             data with zeros when the program begins to run.  This section is of
             type SHT_NOBITS.  The attribute types are SHF_ALLOC and SHF_WRITE.

   .comment  This section holds version control information.  This section is of
             type SHT_PROGBITS.  No attribute types are used.

   .ctors    This section holds initialized pointers to the C++ constructor
             functions.  This section is of type SHT_PROGBITS.  The attribute
             types are SHF_ALLOC and SHF_WRITE.

   .data     This section holds initialized data that contribute to the program's
             memory image.  This section is of type SHT_PROGBITS.  The attribute
             types are SHF_ALLOC and SHF_WRITE.

   .data1    This section holds initialized data that contribute to the program's
             memory image.  This section is of type SHT_PROGBITS.  The attribute
             types are SHF_ALLOC and SHF_WRITE.

   .debug    This section holds information for symbolic debugging.  The contents
             are unspecified.  This section is of type SHT_PROGBITS.  No
             attribute types are used.

   .dtors    This section holds initialized pointers to the C++ destructor
             functions.  This section is of type SHT_PROGBITS.  The attribute
             types are SHF_ALLOC and SHF_WRITE.

   .dynamic  This section holds dynamic linking information.  The section's
             attributes will include the SHF_ALLOC bit.  Whether the SHF_WRITE
             bit is set is processor-specific.  This section is of type
             SHT_DYNAMIC.  See the attributes above.

   .dynstr   This section holds strings needed for dynamic linking, most commonly
             the strings that represent the names associated with symbol table
             entries.  This section is of type SHT_STRTAB.  The attribute type
             used is SHF_ALLOC.

   .dynsym   This section holds the dynamic linking symbol table.  This section
             is of type SHT_DYNSYM.  The attribute used is SHF_ALLOC.

   .fini     This section holds executable instructions that contribute to the
             process termination code.  When a program exits normally the system
             arranges to execute the code in this section.  This section is of
             type SHT_PROGBITS.  The attributes used are SHF_ALLOC and
             SHF_EXECINSTR.

   .gnu.version
             This section holds the version symbol table, an array of ElfN_Half
             elements.  This section is of type SHT_GNU_versym.  The attribute
             type used is SHF_ALLOC.

   .gnu.version_d
             This section holds the version symbol definitions, a table of
             ElfN_Verdef structures.  This section is of type SHT_GNU_verdef.
             The attribute type used is SHF_ALLOC.

   .gnu.version_r
             This section holds the version symbol needed elements, a table of
             ElfN_Verneed structures.  This section is of type SHT_GNU_versym.
             The attribute type used is SHF_ALLOC.

   .got      This section holds the global offset table.  This section is of type
             SHT_PROGBITS.  The attributes are processor specific.

   .hash     This section holds a symbol hash table.  This section is of type
             SHT_HASH.  The attribute used is SHF_ALLOC.

   .init     This section holds executable instructions that contribute to the
             process initialization code.  When a program starts to run the
             system arranges to execute the code in this section before calling
             the main program entry point.  This section is of type SHT_PROGBITS.
             The attributes used are SHF_ALLOC and SHF_EXECINSTR.

   .interp   This section holds the pathname of a program interpreter.  If the
             file has a loadable segment that includes the section, the section's
             attributes will include the SHF_ALLOC bit.  Otherwise, that bit will
             be off.  This section is of type SHT_PROGBITS.

   .line     This section holds line number information for symbolic debugging,
             which describes the correspondence between the program source and
             the machine code.  The contents are unspecified.  This section is of
             type SHT_PROGBITS.  No attribute types are used.

   .note     This section holds information in the "Note Section" format.  This
             section is of type SHT_NOTE.  No attribute types are used.  OpenBSD
             native executables usually contain a .note.openbsd.ident section to
             identify themselves, for the kernel to bypass any compatibility ELF
             binary emulation tests when loading the file.

   .note.GNU-stack
             This section is used in Linux object files for declaring stack
             attributes.  This section is of type SHT_PROGBITS.  The only
             attribute used is SHF_EXECINSTR.  This indicates to the GNU linker
             that the object file requires an executable stack.

   .plt      This section holds the procedure linkage table.  This section is of
             type SHT_PROGBITS.  The attributes are processor specific.

   .relNAME  This section holds relocation information as described below.  If
             the file has a loadable segment that includes relocation, the
             section's attributes will include the SHF_ALLOC bit.  Otherwise the
             bit will be off.  By convention, "NAME" is supplied by the section
             to which the relocations apply.  Thus a relocation section for .text
             normally would have the name .rel.text.  This section is of type
             SHT_REL.

   .relaNAME This section holds relocation information as described below.  If
             the file has a loadable segment that includes relocation, the
             section's attributes will include the SHF_ALLOC bit.  Otherwise the
             bit will be off.  By convention, "NAME" is supplied by the section
             to which the relocations apply.  Thus a relocation section for .text
             normally would have the name .rela.text.  This section is of type
             SHT_RELA.

   .rodata   This section holds read-only data that typically contributes to a
             nonwritable segment in the process image.  This section is of type
             SHT_PROGBITS.  The attribute used is SHF_ALLOC.

   .rodata1  This section holds read-only data that typically contributes to a
             nonwritable segment in the process image.  This section is of type
             SHT_PROGBITS.  The attribute used is SHF_ALLOC.

   .shstrtab This section holds section names.  This section is of type
             SHT_STRTAB.  No attribute types are used.

   .strtab   This section holds strings, most commonly the strings that represent
             the names associated with symbol table entries.  If the file has a
             loadable segment that includes the symbol string table, the
             section's attributes will include the SHF_ALLOC bit.  Otherwise the
             bit will be off.  This section is of type SHT_STRTAB.

   .symtab   This section holds a symbol table.  If the file has a loadable
             segment that includes the symbol table, the section's attributes
             will include the SHF_ALLOC bit.  Otherwise the bit will be off.
             This section is of type SHT_SYMTAB.

   .text     This section holds the "text", or executable instructions, of a
             program.  This section is of type SHT_PROGBITS.  The attributes used
             are SHF_ALLOC and SHF_EXECINSTR.
```

***
