# Compiling a For Loop and optimizing.

## C function

```c
int suma(int *v, int n) {
    int s = 0;
    for (int i = 0; i < n; i++)
        s += v[i];
    return s;
}
```

## Prediction
Nothing. I don't know anything about the asm and optimization, so I will keep expectating
## -O1 Output
```asm
suma(int*, int):
        pushq   %rbp
        movq    %rsp, %rbp
        movq    %rdi, -24(%rbp)
        movl    %esi, -28(%rbp)
        movl    $0, -4(%rbp)
        movl    $0, -8(%rbp)
        jmp     .L2
.L3:
        movl    -8(%rbp), %eax
        cltq
        leaq    0(,%rax,4), %rdx
        movq    -24(%rbp), %rax
        addq    %rdx, %rax
        movl    (%rax), %eax
        addl    %eax, -4(%rbp)
        addl    $1, -8(%rbp)
.L2:
        movl    -8(%rbp), %eax
        cmpl    -28(%rbp), %eax
        jl      .L3
        movl    -4(%rbp), %eax
        popq    %rbp
        ret
```
## Notes
God. When I heard to "godbolt is addictive" and such phrases, I thought they were exaggerating. I was wrong. It cost me a lot of mental work, but I was able to read AND understood the compiler output. I never felt such dopamine for understanding something.
## -O1 Output
```asm
suma(int*, int):
        testl   %esi, %esi
        jle     .L4
        movq    %rdi, %rax
        movslq  %esi, %rsi
        leaq    (%rdi,%rsi,4), %rcx
        movl    $0, %edx
.L3:
        addl    (%rax), %edx
        addq    $4, %rax
        cmpq    %rcx, %rax
        jne     .L3
.L1:
        movl    %edx, %eax
        ret
.L4:
        movl    $0, %edx
        jmp     .L1
```
## what was erased and why
It remove plenty of functions and functionality. The initial setup, the calls on the stack, and it works entirely whit registers. If there's nothing to sum, jumps to L4. If not, prepares the registers to the following functions.
## What I learned
First, how to read asm(again), how to compare with the source, how the assm calc the n number in a array(first multiply by 4, then save the initial position, and then sum the initial position by n*4), and how the compiler optimize the code.
