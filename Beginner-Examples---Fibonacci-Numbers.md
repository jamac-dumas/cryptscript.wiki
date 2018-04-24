## Fibonacci Numbers up to 100 in CryptScript

### With a loop

```
a = 1
b = 1
c = 1
write(1)
as long as c < 100 do
    c = a + b
    a = b
    b = c

    write(a)
concur
```

### With recursion

```
routine fibonacci(a, b, limit)
    given that a < limit do
        write(a)
        fibonacci(b, a + b, limit)
    concur
concur

fibonacci(1, 1, 100)
```