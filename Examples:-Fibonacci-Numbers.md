## Fibonacci Numbers up to 100 in CryptScript

### With a loop

```
a = 1
b = 1
as long as a < 100 do
    write(a)
    c = a + b
    a = b
    b = c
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