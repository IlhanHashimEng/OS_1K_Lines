# OS_1K_Lines

## Linker Script Basics

| Code | Description | 
| --- | --- |
| `ENTRY(boot)` | finds the symbol `boot` as the entry point |
| `SECTIONS`    | each object file **(.o)** contains input sections, this blocks says how to merge them in outpt sections in the final .elf | 
| `.0x80200000;` | `.` is the current address. This means put `0x80200000` as the starting addresss. |
| `.text: {}` | creates an output section named text | 
|`KEEP(*(.text.boot))` | `.text.boot` is the section name <br> `*` means from any file <br> `KEEP` protects it from unused section removal | 
`*(.text .text.*);` | `*` Outer Asterisk means take from all other .o files, take the sections labeled as .text and put **HERE** <br>Adds all remaining code <br> `.text` is needed because `.text.*` does not include .text | 
| `    .rodata : ALIGN(4)` | Start `.rodata` at the next multiple of 4 Bytes | 
| `*(.rodata .rodata.*)` | Holds the Read Only Data
|`.data : ALIGN(4)` | Start `.data` at the next multiple of 4 Byte address.
| `*(.data .data.*)` | Take the rest of `.data` sections and put **HERE**
|`.bss : ALIGN(4)` | Start `.data` at the next multiple of 4 Byte address.
| `__bss = .;` | `.` is the current address <br> `__bss` call this address `__bss`
 `*(.bss .bss.* .sbss .sbss.*);` | `.bss` the normal section for zeroed variables <br> `.bss.*` sections like `.bss.counter` <br> `.sbss` sectrion for small zeroed variables <br> `.sbss.*` sections like .sbss.flag
| `__bss_end = .` | the `__bss_end` is not at `.` address
| `. : ALIGN(4);` | Rounds the cursor to the next multiple of **4 Bytes** | 
| `. += 128 * 1024;` |  Move the coursor to 128KB
| `__stack_top = .` | `__stack_top` is now at `.` address