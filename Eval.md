## undefined behavior

What is stated as undefined in [John McCarthy paper][1], is left as is, period.

```LISP
(CAR NIL)
... the result is undefined ...

(COND (NIL NIL))
... may never decide what to answer ...
```

It is the user responsibility to feed valid input to the interpreter.
Our sectorlisp is not able to emit errors or check for border cases.

## Cons()
...

## Eval() v1
...

### Bind()
...

## Eval() v2
...

[//]: links
[1]: http://www-formal.stanford.edu/jmc/recursive/recursive.html
[2]: http://www.softwarepreservation.org/projects/LISP/book/LISP%201.5%20Programmers%20Manual.pdf