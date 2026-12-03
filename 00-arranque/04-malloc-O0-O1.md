# Malloc

## C Function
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
## Prediction
well, the 2 fist ones do nothing with the data, so I asume that the compiler will delete all the redundancy that -O0 compiles
## Output -O1
## Output -O2
## What was removed and why
## What I learned
