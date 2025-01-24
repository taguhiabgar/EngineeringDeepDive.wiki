*21 January, 2025*

To use DP on a problem, that problem must be 
1. divisible to smaller pieces
2. those pieces must overlap


## Fibonacci N'th value

`F(n) = F(n-1) + F(n-2)`

Pseudocode:
```
function fib(n):
	if n == 1 or n == 0:
		return n
	else:
		return fib(n-1) + fib(n-2)
```

The time complexity of the pseudocode will be exponential - O(2<sup>N</sup>)

### Recursion with memoization

We will remember the calculated values and reuse them on the next calls.

Pseudocode:
```
var values[0..N] = {-1, -1, ..., -1}

function fib(n):
	// TODO: continue implementation

```

If a problem can be solved with dynamic programming, it can also be solved with memoizaztion, and vice versa.

| Memoization                              | Dynamic Programming                              |
| ---------------------------------------- | ------------------------------------------------ |
| Top-down approach                        | Bottom-up approach                               |
| Uses function calls                      | Doesn't use function calls                       |
| Has alike O(N) memory complexity         | Often needs much less memory                     |
| Skips calculation of unnecesssary values | Requires calculataion of all intermediary values |
 
## Shortest path in a matrix

possible moves: right-up, right, right-down

Trivial solution is to check all possible solutions:
- on every step we have 3 options
- there are always N-1 steps
- this gives 3<sup>N-1</sup> possible values
- ...
- ...

Many different paths might pass through the same cell, so once calculated, it can be reused later.

We will keep another matrix with shortest paths to the end from each cell.

### Dynamic programming solution

Copy last column.
Starting from the N-1 column, to the right for each column:
- Choose minimal of 3 neighboring values
- Add that value to the value in original matrix

Դինամիկ ծրագրավորումը մշակում է բոլոր կախվածությունները:

Memoization is implemented with recursion.

For problem "Shortest path in matrix", we don't need O(N * M) additional memory, we can only remember the last 2 adjacent columns (or even only the last column). 

## Calculating Fibonacci(N) in logarithmic time

F<sub>N</sub> = F<sup>2</sup><sub>N/2</sub> + F<sup>2</sup><sub>N/2-1</sub>       if **N** is even
or
F<sub>N</sub> = F<sub>N/2</sub> * (F<sub>N/2-1</sub> + F<sub>N/2+1</sub>)      otherwise

Algorithm description:
- Recursion with the formulas above
- On each step check if the requested value is calculated already, if so, use the saved value
- Otherwise, calculate and save the value
- For saving values, use a map (instead of an array or vector), because otherwise we will have a lot of empty cells

Time complexity of the algorithm:
- On every step we cut N into half
- but also we increment number of values, necessary to calculate
- so the time complexity is - O(log<sup>2</sup>N)

# Literature

[1] - Ներածական մակարդակի բացատրություններ, պարզ խնդիրների վրա։
https://stackoverflow.blog/2022/01/31/the-complete-beginners-guide-to-dynamic-programming/

[2] - Սա կարծես թե մի փոքր ավելի խորը բացատրություններ են։
https://medium.com/@al.eks/the-ultimate-guide-to-dynamic-programming-65865ef7ec5b

[3] - Ամենածավալուն ու մանրամասն գրվածը կարծես թե հենց Wikipedia-ում է։
https://en.wikipedia.org/wiki/Dynamic_programming

[4] - Սա էլ կոնկրետ Knapsack problem-ի, իր տարբերակների և լուծումների մասին է։ Երկար է, բայց լավ է շարադրված։
https://en.wikipedia.org/wiki/Knapsack_problem

