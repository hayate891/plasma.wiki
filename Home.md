Welcome to the PLASMA disassembler wiki! 

# Help
* About jumptables
* Read a MIPS binary
* Differences between commands dump, x and v
* The noreturn flag
* Calling conventions TODO

# Hacks
* Use the Python API
* Source code structure
* Add a support for a new architecture

# FIXME
* make plasma pip-installable issue #60
* mips: unsigned int immediate bug
* mips: delay slot with pc, the pc is the address of the current instruction, not of the delay slot instruction

# TODO
Stack :
1. stack variables for MIPS64
2. canary detection
3. set type on variables
Analyzer :
1. unicode strings
2. function detection : actually it checks first if the prolog is known, otherwise nothing is done. But if the function is in a code section we should force to analyze the function.
3. improve analyzer performances : memoryview or c_types : a disassembling is done on a block which is every time copied. It requires to modify the capstone api
4. mips: auto detect the value of gp
5. detect syscalls during the analysis, not at the decompilation
6. jump-tables for MIPS/ARM
7. detect exceptions (try/catch)
Visual :
1. unsensitive case search
2. better printing of PE imports
3. reload automatically if the analyzer has modified the content in visual
4. binary search history
5. console in the visual ?
Elf : 
1. import symbols from so : CLE does, but I've not copied this part
Memory map :
1. cleanup
2. communicate with analyzer/visual -> cursors on the map
3. zoom
Features : 
1. visual popup to modify : flags (noreturn #47)
2. multi-lines comments
3. vtables
4. structure, enum
5. Mach-o
6. text search ? will be unfortunately inefficient, it requires to disassemble all the binary
