# Vectorization.
I am following an entire AI-written full roadmap about low level hacking and cybersecurity. Its only week one, but what I've learn(here and in Microcorruption) is invaluable. I have a series problem maintaining an habit. But, I wish(well, I'll fight for) I will end this plan, for real. 
When I gave the first 3 phases to another agent to check that everything was correct, It tell me to change, here, the target optimization from -O2 to -O3, because in a newer version of C the compiler does not vectorize the output, as the exercise describes. So, here is the thing:

## C Function
```c
int sum(int *v, int n) {
    int s = 0;
    for (int i = 0; i < n; i++)
        s += v[i];
    return s;
}
```
## Prediction
I have actually no idea what vectorization is, so I will keep watching.
## Output -O1
```asm
sum:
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
## Output -O3
```asm
sum:
        testl   %esi, %esi
        jle     .L5
        leal    -1(%rsi), %eax
        cmpl    $2, %eax
        jbe     .L6
        movl    %esi, %ecx
        movq    %rdi, %rax
        pxor    %xmm0, %xmm0
        shrl    $2, %ecx
        movl    %ecx, %edx
        salq    $4, %rdx
        addq    %rdi, %rdx
.L4:
        movdqu  (%rax), %xmm2
        addq    $16, %rax
        paddd   %xmm2, %xmm0
        cmpq    %rdx, %rax
        jne     .L4
        movdqa  %xmm0, %xmm1
        leal    0(,%rcx,4), %edx
        psrldq  $8, %xmm1
        paddd   %xmm1, %xmm0
        movdqa  %xmm0, %xmm1
        psrldq  $4, %xmm1
        paddd   %xmm1, %xmm0
        movd    %xmm0, %eax
        cmpl    %edx, %esi
        je      .L1
.L3:
        movl    %edx, %ecx
        leal    1(%rdx), %r8d
        addl    (%rdi,%rcx,4), %eax
        cmpl    %r8d, %esi
        jle     .L1
        addl    $2, %edx
        addl    4(%rdi,%rcx,4), %eax
        cmpl    %edx, %esi
        jle     .L1
        addl    8(%rdi,%rcx,4), %eax
        ret
.L5:
        xorl    %eax, %eax
.L1:
        ret
.L6:
        xorl    %edx, %edx
        xorl    %eax, %eax
        jmp     .L3
```
## What was removed and why
In fact, the -O1 version is more short. But, here it changes a lot how the function works and sums. The program calculates how many groups of four are in the array, and sums it all in memory using special methods. Also, the program handles other scenarios, like n not being a 4 multiple, and handling all the extra numbers. 
## What I learned
The compiler know how to really optimize and improve simple code bare-metal.
