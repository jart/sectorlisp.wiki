Here is the Read code for the REPL.

This is the first GetToken() version:

```C
void GetToken(void) {
  char *t;
  unsigned char b, x;
  b = q->look;
  t = q->token;
  for (;;) {
    x = XlatSyntax(b);
    if (x != ' ') break;
    b = GetChar();
  }
  if (x) {
    STOS(t, b);
    b = GetChar();
  } else {
    while (b && !x) {
      STOS(t, b);
      b = GetChar();
      x = XlatSyntax(b);
    }
  }
  STOS(t, 0);
  q->look = b;
}
```

The second version use the fact that GetChar() is assumed to never return '\0' via BIOS int 0x10/0x00.
The goal of this modification is to reduce the number of jumps at the assembler level.

```C
...
  for (;;) {
    x = XlatSyntax(b);
    if (x == ' ') {
      b = GetChar();
      continue;
    }

    do {
      STOS(t, b);
      b = GetChar();
      if (x) break;
      x = XlatSyntax(b);
    } while (!x);

    STOS(t, 0);
    q->look = b;
    return;
  }
```

Then reducing the number of calls, because a call is 3 opcodes and a jump is only 2:

```C
void GetToken(void) {
  char *t;
  unsigned char b, x;
  b = q->look;
  t = q->token;
L0:
    x = XlatSyntax(b);
    if (x == ' ') goto L2;
L1: STOS(t, b);
L2: b = GetChar();
    if (x == ' ') goto L0;
    if (x) goto L3;
    x = XlatSyntax(b);
    if (!x) goto L1;
L3:
  STOS(t, 0);
  q->look = b;
  return;
}
```
