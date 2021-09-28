## undefined behavior

What is stated as undefined in [John McCarthy's paper][1], is left as is, period.

```LISP
(CAR NIL)
... the result is undefined ...

(COND (NIL NIL))
... may never decide what to answer ...
```

It is the user responsibility to feed valid input to the interpreter.
Our sectorlisp is not able to emit errors or check for border cases.

## `ATOM` and `CONS` tagging

### case `ATOM` tag is 0

```C
#define ATOM 0
#define CONS 1
#define OBJECT(t, v)    (((v)<<1)|(t))
#define VALUE(x) ((x) >> 1)
#define NIL  0
```

Testing for zero or NULL value in C/C++ yields shorter machine code
```asm
  test %ax,%ax
  jnz ...
```

than comparing explicitly with the zero value
```asm
  cmp $0, %ax
  jne ...
```

the compiler generated code to get the value of `Cdr(di)` is
```asm
Car:
  and $-2,%di
  mov (%di),%ax
  ret
```
but, as we are now quite sure that we never pass an `ATOM` to `Car()` or `Cdr()`
this can simplified as
```asm
Car:
  dec %di
  mov (%di),%ax
  ret
```

_It there a relation to the "content of the decrement register" on an IBM 704 ? Who knows ?_

### case `ATOM` tag is 1

```C
#define ATOM 1
#define CONS 0
...
#define NIL  (ATOM | 0)
```

In this case, every `CONS` cell is the address of that cell.
The code becomes quite easy to understand.

```asm
Cadr:
  mov 2(%di),%di
  mov (%di),%ax
  ret
```

## Eval() v1
...

### Bind()
...

## Eval() v2
...

[//]: links
[1]: http://www-formal.stanford.edu/jmc/recursive/recursive.html
[2]: http://www.softwarepreservation.org/projects/LISP/book/LISP%201.5%20Programmers%20Manual.pdf