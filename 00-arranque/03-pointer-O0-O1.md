# Copying Pointers in -O1

## C Function
```c
void copy(int *dst, int *src, int n) {
    for (int i = 0; i < n; i++)
        dst[i] = src[i];
}
```
## Prediction
Well, actually the function takes 2 pointers(well, arrays) and copy each element of the source to the destiny. So, I've heard that the compiler skips all the copying process and just call a specific function. Lets see
## Output -O1
```asm
copy:
        pushq   %rbp
        movq    %rsp, %rbp
        movq    %rdi, -24(%rbp)
        movq    %rsi, -32(%rbp)
        movl    %edx, -36(%rbp)
        movl    $0, -4(%rbp)
        jmp     .L2
.L3:
        movl    -4(%rbp), %eax
        cltq
        leaq    0(,%rax,4), %rdx
        movq    -32(%rbp), %rax
        addq    %rdx, %rax
        movl    -4(%rbp), %edx
        movslq  %edx, %rdx
        leaq    0(,%rdx,4), %rcx
        movq    -24(%rbp), %rdx
        addq    %rcx, %rdx
        movl    (%rax), %eax
        movl    %eax, (%rdx)
        addl    $1, -4(%rbp)
.L2:
        movl    -4(%rbp), %eax
        cmpl    -36(%rbp), %eax
        jl      .L3
        nop
        nop
        popq    %rbp
        ret
```
## Output -O2
```asm
copy:
        testl   %edx, %edx
        jle     .L1
        movslq  %edx, %rdx
        leaq    0(,%rdx,4), %rcx
        movl    $0, %eax
.L3:
        movl    (%rsi,%rax), %edx
        movl    %edx, (%rdi,%rax)
        addq    $4, %rax
        cmpq    %rcx, %rax
        jne     .L3
.L1:
        ret
```
## What was removed and why
All the assignment of memory in stack, that have been replaced to work directly with registers. All the loop have been compressed to .L3 and the logic became more efficient(actually copying by making offset != total_bytes, instead of taking n directly).
## What I learned
how the compiler simplify the logic and takes more efficient steps.
