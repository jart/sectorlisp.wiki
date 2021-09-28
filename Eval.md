## undefined behavior

In [John McCarthy paper][1], what is stated as undefined, is left as is, period.

```LISP
(CAR NIL)
... the result is undefined ...

(COND (NIL NIL))
... may never decide what to answer ...
```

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