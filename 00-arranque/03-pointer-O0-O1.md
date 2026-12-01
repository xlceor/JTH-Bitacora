# Pointers in -O1

## C Function
```c
void copy(int *dst, int *src, int n) {
    for (int i = 0; i < n; i++)
        dst[i] = src[i];
}
```
## Prediction
Well, 
## Output -O1
```asm
```
## Output -O2
```asm
```
## What was removed and why
## What I learned
