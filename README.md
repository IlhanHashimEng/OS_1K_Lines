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

## Minimal Kernel

### Definitons of memset and typedefs
| Code | Description |
| --- | --- | 
| `typedef unsigned char uint_t` <br> `typedef unsigned int uint32_t` <br> `typedef uint32_t size_t` | typedef gives a different type another name 
| `extern char __bss[], __bss_end[], __stack_top[];` | `extern` means "these are defined elsewhere". <br> Writing `[]` makes each name give the address, without `[]` it gives the 0th bytes of `.bss` section.
| `void *memset(void *buf, char c, size_t n)` | It fills `n` bytes of `c` starting at `buf`.
| ` uint8_t *p = (uint8_t *) buf;` | Makes the data at `buf` read as a single byte |
| `while (n--)` <br> `*p++ = c` | Put the value of `c` into the address at `p` and advance the pointer by 1 Bytes (uint_t *).
| `return buf` | Returns the original start address.

### Kernel Code
| Code | Description |
| --- | --- | 
| `void kernel_main(void) {` <br> &nbsp;&nbsp;&nbsp;&nbsp; `memset(__bss, 0,` <br> &nbsp;&nbsp;&nbsp;&nbsp;`(size_t) __bss_end -`<br> &nbsp;&nbsp;&nbsp;&nbsp;` (size_t) __bss);` | Starting at adress of `__bss`, write zeroes. <br> The length is the end minus the starting address (in Bytes).
|`for (;;)` | Endless Loop |

### Boot Code
| Code | Description |
| --- | --- | 
| `__attribute__((section(".text.boot")))` | Put this function in `.text.book`, which Linker places in `0x80200000`.
| `__attribute__((naked))` <br> &nbsp;&nbsp;&nbsp;&nbsp; `void boot(void) {` | `naked` tells the compiler to not add its usual startup code to the function. <br> That code might use the stack which is not setup yet.
| `__asm__ __volatile__(` | This inserts assembly inside C. `__volatile__` tells compiler not to remove it
|`"mv sp, %[stack_top]\n"` | Copy the stack's top address into sp, the stack pointer register.
| `j kernel_main\n"` | jump to kernel_main without saving a return address
|`:` <br> `: [stack_top] "r" (__stack_top)` | The first semicolon lists the output (none). <br> The second semicolon lists input : <br>Put __stack_top in a register `"r"` and call it `%[stack_top]`

### OpenSBI Function Calls
| Code | Description |
| --- | --- | 
| `struct sbiret sbi_call(long arg0, long arg1, long arg2, long arg3, long arg4,long arg5, long fid, long eid)` | `arg0` to `arg5` are the data requests <br> `eid` (extension ID) picks the group of services <br> `fid` (Function ID) picks the function within that group <br> It retuns `struct sbiret` which returns two values 
| `register long a0 __asm__("a0") = arg0;` | First `a0` is the C name <br> Second `a0` is the Real CPU register name. 
| `__asm__ __volatile__("ecall"` <br> &nbsp;&nbsp;&nbsp;&nbsp;     `: "=r"(a0), "=r"(a1)        // out`<br> &nbsp;&nbsp;&nbsp;&nbsp;   `: "r"(a0), "r"(a1), ... // in`         <br> &nbsp;&nbsp;&nbsp;&nbsp;`: "memory");` | `ecall` switches CPU into priveleged mode, where OpenSBI runs. <br> `inputs` make sure all 8 registers are filled before `ecall` <br> `outputs` say that register `a0` and `a1` come back with new values <br> `"memory"` stops compiler from asuming memory is unchanged across call. | 
| `return (struct sbiret){.error = a0, .value = a1};` | `a0` becomes `error` <br> `a1` becomes `value`.

### C Standard Library
| Code | Description |
| --- | --- | 
| `paddr_t` | Type that represents Physical Memory
| `vaddr_t` | Type that represents Virtual Memory
| `align_up` | Rounds up `value` to the nearest multple of `align`. `align` must be a power of 2.
| `is_aligned` | Check if `value` is a multiple of `align`. `align` must be a power of 2.
| `offsetof` | Returns the offset of a member within a structure

#### Memory Operations

The `memcpy` function copies `n` Bytes from `src` to `dst`.

```
void *memcpy(void *dst, const void *src, size_t n) 
{
    uint8_t *d = (uint8_t *) dst;
    const uint8_t *s = (const uint8_t *) src;
    while (n--)
        *d++ = *s++;
    return dst;
}
```

The `memset` function fill the first `n` Bytes of `buf` with `c`.

```
void *memset(void *buf, char c, size_t n) {
    uint8_t *p = (uint8_t *) buf;
    while (n--)
        *p++ = c;
    return buf;
}
```

#### String Operations

`strcpy` copies string from `src` to `dst`.

```
char *strcpy(char *dst, const char *src) {
    char *d = dst;
    while (*src)
        *d++ = *src++;
    *d = '\0';
    return dst;
}
```

`strcmp` compares two strings

| Condition | Result | 
| --- | --- |
| `s1` == `s2` | 0 | 
| `s1` > `s2` | +Ve Value | 
| `s1` < `s2` | -Ve Value | 

## Kernel Panic 

`Kernel` panic occurs when 
- Enters unrecoverable error

| Code | Explanation | 
| --- | --- |
| `#define PANIC(fmt, ...)` | Macro that takes a format and any other args with it | 
| `do {...}` | `do` is used to help with if else statement and ;. <br> This is just to ensure the print happens together.
| `__LINE__` `__FILE__` | Used to show while "line" and "file" the error occured | 
| `##__VA_ARGS` | Print out the args for the format specifier. <br> `##` is so the preceding comma is not used. |


