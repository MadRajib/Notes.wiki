# 📘 Week 1 --- C Deep Dive + Memory + Pointers + Debuggers Basics

Topics

✅ Stack / Heap / Global memory layout in C\
✅ Pointer arithmetic & array vs pointer\
✅ const, volatile, restrict [volatile example](https://github.com/MadRajib/Notes/blob/master/pl_notes/c_notes/examples.md#volatile) \
✅ Struct padding, alignment, packing \
✅ Unions & hardware register mappings [example](https://github.com/MadRajib/Notes/blob/master/c_notes/examples.md#union-struct-trick) \
✅ Bit manipulation, bitfields [link](https://github.com/MadRajib/Code_snippets-1/blob/main/bits_hacks/readme.md) \
✅ Function pointers, callbacks \
✅ Memory pool, ring buffer, linked list\
✅ Understanding undefined behavior (UB)\
✅ Compilation pipeline: preprocess → compile → assemble → link → load

Practice

✅ Write your own memcpy, memset, strlen\
✅ Implement a dynamic array in C\
✅ Write a linked list with insert/delete at head/tail\
✅ Detect dangling pointer & double free cases\
✅ Implement circular linked list\
✅ Pointer-to-pointer modifications

GDB Basics [link](https://github.com/MadRajib/Notes/tree/master/gdb_notes#gdb)

✅ TUI mode\
✅ bt, frame, info locals\
✅ disassemble /m\
✅ x/20x, x/s, x/i\
✅ breakpoints, watchpoints\
✅ Debug segmentation fault\
✅ Core file debugging

------------------------------------------------------------------------

# 📘 Week 2 --- Advanced C, Debuggers, Linux Internals, Tooling

Topics

🔲 Linker, relocation, PLT/GOT\
🔲 Static vs shared libs\
🔲 ELF sections\
🔲 Inline assembly\
🔲 Memory-mapped I/O\
🔲 pthreads, race conditions\
🔲 Mutex, semaphore\
🔲 Cache lines & false sharing

Debugging Tools

🔲 GDB reverse debugging\
🔲 Multi-process debugging\
🔲 Multi-thread debugging\
🔲 Valgrind: memcheck, helgrind\
🔲 strace, ltrace\
🔲 perf\
🔲 objdump, readelf, nm

Practice

🔲 Implement malloc\
🔲 Deadlock simulation\
🔲 Producer--consumer\
🔲 Parse ELF header

------------------------------------------------------------------------
# 📘 Week 3 --- Data Structures + Problem Solving

Core DSA

🔲 Linked list --- insert/delete/reverse\
🔲 Circular linked list\
🔲 Stack & queue\
🔲 Trees (DFS + BFS)\
🔲 Level order traversal\
🔲 Binary search variants\
🔲 Strings

Arista DSA Questions

🔲 Prime factor of HCF\
🔲 Level order traversal of 3-array tree\
🔲 Find missing number in sorted array\
🔲 Sum last 2 nodes → if even swap\
🔲 Pointer update → predict output\
🔲 Recursion output prediction\
🔲 Complete broken code\
🔲 Debug C program

------------------------------------------------------------------------

# 📘 Week 4 --- System Design + Display Rendering + Printer Support

Linux Internals

🔲 Syscalls & FD\
🔲 epoll, select\
🔲 IPC: pipes, shm, mq\
🔲 mmap\
🔲 Linux daemon\
🔲 FSM design

Display Rendering (Sequence Diagram)

🔲 Load display driver\
🔲 Init framebuffer\
🔲 Draw primitives\
🔲 Render pipeline diagram\
🔲 Double buffering\
🔲 Display HAL → Hardware

Add New Printer Support

🔲 CUPS architecture\
🔲 PPD capabilities\
🔲 Printer driver filters\
🔲 Rendering pipeline\
🔲 Raster → printer conversion\
🔲 Write a mock printer driver

------------------------------------------------------------------------

# 📘 Week 5 --- Mock Interviews + Debugging Drills

Daily Practice

🔲 3 coding Q\
🔲 1 bug fix\
🔲 1 pointer output\
🔲 1 recursion output\
🔲 20 min gdb\
🔲 Debug core dump\
🔲 Inspect assembly

Mock Interviews

🔲 C + pointers\
🔲 DSA\
🔲 Debugging + GDB\
🔲 Problem solving\
🔲 System design

------------------------------------------------------------------------

# 📘 Final Sprint

C Revision

🔲 Pointers, array decay\
🔲 Memory layout\
🔲 Function pointers\
🔲 Bitfields

Debugging Revision

🔲 Core dumps\
🔲 objdump\
🔲 valgrind\
🔲 Multi-thread debugging

DSA Revision

🔲 Trees\
🔲 Linked lists\
🔲 Heaps\
🔲 Strings\
🔲 Recursion