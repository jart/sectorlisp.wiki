REPL Print

## PrintObject()

Does print an `ATOM` or a `CONS`, that is a string or an S-expression.
The kDot " . " string seperator is replaced by a single character in
order to save 5 bytes.

The object is passed in the `ax` register as it's the ouptut of `Eval()`.

_The code to test if it's an `ATOM` is shorter when using `ax` (and this
is the case for many instructions)._

```asm
test $1,%al		# 2 bytes
test $1,%di		# more bytes
```
