# Operating systems in C

Two lab programs explore how an operating system manages limited resources. Each file builds as a separate executable.

## 1. Can every process finish?

[Banker’s safety check](oslab05.c) uses five processes and three resource types. It subtracts allocated resources from the totals, then checks which process can finish. Each completed process releases its allocation for the next one.

Run from the repository root with GCC in a Linux or macOS terminal, or in WSL on Windows.

~~~sh
gcc -std=c11 oslab05.c -o banker
./banker
~~~

Expected output for the built-in data

~~~text
System is in a safe state.
Safe sequence is: 1 3 4 0 2
~~~

## 2. Which free block should a request use?

[Memory allocation simulator](oslab06.c) models 1,000 units of memory, numbered 0 through 999.

~~~sh
gcc -std=c11 oslab06.c -o memory
./memory
~~~

### Try the same request with three strategies

Start a fresh run for each strategy. Choose option 1 three times and allocate 200, 100 and 300 units in order, using method `f` each time. Choose option 2 and enter `0 200` to free the first 200 units. This leaves two gaps of 200 and 400 units.

Choose option 1 again and request 150 units.

| Method | Expected start | Why |
| --- | ---: | --- |
| First fit (f) | 0 | The first gap is large enough. |
| Best fit (b) | 0 | The smaller gap leaves only 50 units unused. |
| Worst fit (w) | 600 | The last gap is the largest. |

Choose 3 to inspect occupied units or 4 to exit. Use positive sizes and valid allocated ranges. The simulator assumes valid numeric input and does not guard against negative addresses.
