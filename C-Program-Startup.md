### What happens when you run a program in your shell?
The shell will first fork itself and will call execve() wrapper function, which executes the linux system call execve().

execve() has the following prototype in unistd.h

int execve(const char *pathname, char *const argv[], char *const envp[]);

That means, the shell has to pass the pathname of the binary, and environment variables along with the arguments through argv to the function. It will then set up a stack for you, and push onto it argc, argv, and envp. The file descriptions 0, 1, and 2, (stdin, stdout, stderr), are left to whatever the shell set them to. The loader then sets up the memory using information from the tables embedded in the elf file. Then it passes flow of control to the _start() function, whose address will be given in the elf header field. We will analyse a binary file in the coming parts.

https://code.woboq.org/userspace/glibc/sysdeps/x86_64/start.S.html

https://eli.thegreenplace.net/2012/08/13/how-statically-linked-programs-run-on-linux

http://dustin.schultz.io/how-is-glibc-loaded-at-runtime.html

auxiliary vector : https://lwn.net/Articles/519085/

http://refspecs.linuxfoundation.org/ELF/zSeries/lzsabi0_zSeries/x895.html

memory layout on entry to start
```
                                              lower address
+-------------------------------------------+ <- rsp
| argc                                      |  
+-------------------------------------------+
| *argv [array of pointers]                 |
+-------------------------------------------+
| 0x0                                       |
+-------------------------------------------+
| *envp [array of pointers]                 |
+-------------------------------------------+
| 0x0                                       |                      
+-------------------------------------------+                      
| auxiliary vector[8 byte key:8 byte value] |                      
+-------------------------------------------+                      
| 0x0                                       |                      
+-------------------------------------------+                      
| 0x0                                       |                      
+-------------------------------------------+                      
| argv string table                         |                      
+-------------------------------------------+                      
| env string table                          |
+-------------------------------------------+
| 0x0                                       |
+-------------------------------------------+
| inaccessible                              |  
+-------------------------------------------+  higher address
```