# Malloc

## C Function
```c
#include <stdlib.h>

void reserva(size_t n) {
    void *p = malloc(n);
    free(p);
}

void reserva_sin_free(size_t n) {
    void *p = malloc(n);
    (void)p;
}

void *reserva_devuelta(size_t n) {
    void *p = malloc(n);
    free(p);
    return p;
}
```
## Prediction
well, the 2 fist ones do nothing with the data, so I asume that the compiler will delete all the redundancy that -O0 compiles
## Output -O1
```asm
reserva:
        pushq   %rbp
        movq    %rsp, %rbp
        subq    $32, %rsp
        movq    %rdi, -24(%rbp)
        movq    -24(%rbp), %rax
        movq    %rax, %rdi
        call    malloc
        movq    %rax, -8(%rbp)
        movq    -8(%rbp), %rax
        movq    %rax, %rdi
        call    free
        nop
        leave
        ret
reserva_sin_free:
        pushq   %rbp
        movq    %rsp, %rbp
        subq    $32, %rsp
        movq    %rdi, -24(%rbp)
        movq    -24(%rbp), %rax
        movq    %rax, %rdi
        call    malloc
        movq    %rax, -8(%rbp)
        nop
        leave
        ret
reserva_devuelta:
        pushq   %rbp
        movq    %rsp, %rbp
        subq    $32, %rsp
        movq    %rdi, -24(%rbp)
        movq    -24(%rbp), %rax
        movq    %rax, %rdi
        call    malloc
        movq    %rax, -8(%rbp)
        movq    -8(%rbp), %rax
        movq    %rax, %rdi
        call    free
        movq    -8(%rbp), %rax
        leave
        ret
```
## Output -O2
```asm
reserva:
        ret
reserva_sin_free:
        ret
reserva_devuelta:
        pushq   %rbx
        call    malloc
        movq    %rax, %rbx
        movq    %rax, %rdi
        call    free
        movq    %rbx, %rax
        popq    %rbx
        ret
```
## What was removed and why
The compiler remove not only the redundant lines(data "dancing" between rbp and rax), it deleted the whole functions rewriting them to a simple ret, and the last one actually have some logic because we return the pointer in the end.
## What I learned
the compiler is very intelligent :D
