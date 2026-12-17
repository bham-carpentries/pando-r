---
title: 'Microbenchmarking with bench'
teaching: 20
exercises: 10
---

:::::::::::::::::::::::::::::::::::::: questions 

- What is microbenchmarking?
- How can the **bench** package be used to time R code?
- How can I visualise and interpret the results of microbenchmarking?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Explain why it is important to benchmark code 
- Use **bench** to measure the execution time of different R expressions that produce the same result 
- Interpret the tabular and plotted output of `bench::mark()` and identify the fastest option.

::::::::::::::::::::::::::::::::::::::::::::::::

## Introduction

Microbenchmarking measures the performance of a very small piece of code, 
typically something that might take milliseconds (ms), microseconds (μs) or nanoseconds (ns), where, if a microbenchmark takes:

- 1 ms, then one thousand calls take a second.
- 1 µs, then one million calls take a second.
- 1 ns, then one billion calls take a second.

In R, the package [**bench**](https://bench.r-lib.org/) uses a high precision timer, making it possible to compare the speed of operations that run extremely quickly.

## Using the bench package

### `bench::mark()`

We can use the `bench::mark()` function to compare approaches to solving the same problem, e.g. finding the square roots of a vector of numbers:


``` r
x <- runif(1000)
sqrt_bench <- bench::mark(
  sqrt(x),
  x ^ 0.5
)

sqrt_bench
```

``` output
# A tibble: 2 × 6
  expression      min   median `itr/sec` mem_alloc `gc/sec`
  <bch:expr> <bch:tm> <bch:tm>     <dbl> <bch:byt>    <dbl>
1 sqrt(x)      7.27µs   10.5µs    93259.    7.86KB     9.33
2 x^0.5       12.64µs   13.1µs    69819.    7.86KB    14.0 
```

By default, `bench::mark()` runs each expression enough times to take 0.5 seconds. It also checks that each run returns the same value. 

`bench::mark()` returns results as a tibble, with one row per expression. Although the print version of `sqrt_bench` above only shows 6 columns, there are in fact 13:


``` r
colnames(sqrt_bench)
```

``` output
 [1] "expression" "min"        "median"     "itr/sec"    "mem_alloc" 
 [6] "gc/sec"     "n_itr"      "n_gc"       "total_time" "result"    
[11] "memory"     "time"       "gc"        
```

- To compare time taken, the `min`, `median` and `itr/sec` (estimated number of executions performed per second) summarise the time taken by the expression, `n_itr` gives number of iterations and `total_time` gives the total time to perform the benchmarks. 
- To compare memory usage, `mem_alloc` is the total amount of memory allocated by R while running the expression, `n_gc` gives the total number of garbage collections and `gc/sec` give the number per second. 
- `result`, `memory`, `time` and `gc` are list-columns that store the underlying raw data.


We can visualise the distribution of the individual timings with `plot()`:




``` r
plot(sqrt_bench) # requires ggplot2, tidyr and ggbeeswarm to be installed 
```

<img src="fig/microbenchmarking-rendered-unnamed-chunk-4-1.png" alt="" style="display: block; margin: auto;" />

In the plot, `gc` refers to the levels of garbage collection. There might be none, or one of three levels. When there is garbage collection, the levels refer to how recently the objects were created. Level 0 happens most often and is a minor collection (objects allocated since the last collection), with level 1 (checking the two youngest generations) and level 2 (checking all generations) taking more work. 

:::::: discussion

## Useful columns

Which columns in the output of `bench::mark()` do you think are most useful in determining the best-performing expression? Why?

::::::

::::::::::::::::::::::::::::::::::::: challenge 


## Exercise 1: square root (5 mins)

Here are two other ways to compute the square root of a vector. Of these along with the two methods already seen, how do you think they'll rank on speed? Use microbenchmarking to check your intuition.

```
x ^ (1/2)
exp(log(x) / 2)
```

:::: solution
Note that the solution my vary, depending on the computer's hardware and operating system.

``` r
bm <- bench::mark(
  sqrt(x),
  x ^ 0.5,
  x ^ (1 / 2),
  exp(log(x) / 2)
)

bm[order(bm$median), ]
```

``` output
# A tibble: 4 × 6
  expression         min   median `itr/sec` mem_alloc `gc/sec`
  <bch:expr>    <bch:tm> <bch:tm>     <dbl> <bch:byt>    <dbl>
1 sqrt(x)         7.26µs   7.43µs   125075.    7.86KB     37.5
2 exp(log(x)/2)   9.87µs  10.42µs    93475.    7.86KB     18.7
3 x^0.5          12.63µs  12.84µs    72430.    7.86KB     21.7
4 x^(1/2)        12.79µs  13.18µs    73547.    7.86KB     14.7
```
::::

::: instructor
Talking about why the rankings are as they are foreshadows some of the discussions in the optimisation episodes, e.g., use specialised built-in functions, get to the underlying C code as quickly as possible, minimise the number of function calls.
:::


:::::::::::::::::::::::::::::::::

::: callout
If the code is more than a single expression, you have a couple of options:

1. Create function wrappers for each alternative (the functions can also take arguments):

```r
fun1 <- function() {
  # some code
}

fun2 <- function() {
  # some other code
}

bench::mark(fun1(), fun2())
```

2. Wrap the code in `{}` within the call to `bench::mark()` and give it a name, which shows in the `expression` column:

```r
bench::mark(
  exp1 = {
    # some code
  },
  exp2 = {
    # some other code
  }
)
```

Putting in a function is usually preferable: 

- avoids overwriting objects in global workspace
- easier to verify same object returned in one iteration before running benchmark
- automatically have clear expression to use in result table


:::


### Scaling and `bench::press()`

Benchmarking can be difficult as the best option can depend on the size of the data, e.g. memory allocation can overshadow run time for small objects.

When thinking about how our code scales to bigger, we need to consider what we mean by "big"

- number of rows or number of columns?
- number of observations or number of factor levels?

`bench::press()` compares a function over a grid of parameters.
The parameters you want to set are given as named arguments and a grid of all possible combinations is automatically created. 
The code to benchmark is then given by one unnamed expression.

Consider, for example, the `gl()` function. `gl(n, k)` generates a factor by specifying the pattern of its levels, where `n` is the number of levels and `k` is the number of replications, e.g.


``` r
gl(2, 3)
```

``` output
[1] 1 1 1 2 2 2
Levels: 1 2
```

We can use `bench::press()` to compare its performance over different values of `n` and `k`:



``` r
bp <- bench::press(
  n = c(10, 100, 1000), 
  k = c(100, 10, 1),
  bench::mark(gl(n, k)), # gl creates a factor with repeated levels
  .quiet = TRUE # don't print progress messages
)

bp
```

``` output
# A tibble: 9 × 8
  expression     n     k      min   median `itr/sec` mem_alloc `gc/sec`
  <bch:expr> <dbl> <dbl> <bch:tm> <bch:tm>     <dbl> <bch:byt>    <dbl>
1 gl(n, k)      10   100   8.02µs   9.58µs   100376.    7.91KB     20.1
2 gl(n, k)     100   100  54.81µs   60.1µs    16295.   81.36KB     39.1
3 gl(n, k)    1000   100 554.35µs 627.24µs     1414.  809.06KB     32.3
4 gl(n, k)      10    10   3.25µs   4.47µs   217959.      896B     21.8
5 gl(n, k)     100    10  11.99µs  13.54µs    71109.   11.05KB     21.3
6 gl(n, k)    1000    10 128.24µs 133.01µs     7357.  105.94KB     21.8
7 gl(n, k)      10     1   2.75µs   3.12µs   308285.        0B      0  
8 gl(n, k)     100     1   7.13µs   7.93µs   120949.    4.02KB     12.1
9 gl(n, k)    1000     1  82.98µs  84.79µs    11550.   35.62KB     12.8
```

::::::: challenge
## Exercise 2 (5 mins)

Looking at `bp` created above:

1. For each fixed value of `n`, what is the effect of increasing `k`?
2. For each fixed value of `k`, what is the effect of increasing `n`?
3. Increasing which of `n` (number of levels) or `k` (number of replications) has the biggest impact on the performance of `gl()`?

::: hint
`plot(bp)` is useful for visualising all the benchmarks together.

The order of the facets can be flipped by changing the order of the first two arguments to `bench::press` when creating `bp`.

You can also rearrange the order of the rows (e.g. by `n` or `k` or `median`) to see patterns a different way.
:::

::: solution
Increasing `n` has the biggest impact. An order of magnitude increase in `n` for a fixed `k` leads to an order of magnitude increase in time.

This is because the expensive part of `gl()` is creating the factor level labels, and that scales only in `n` (this involves converting integers to character strings). Increasing `k` creates copies of integers, and that is very cheap.
:::
:::::::

::::::::::::::::::::::::::::::::::::: keypoints 

- Microbenchmarking is the most accurate way to compare the execution time of different R expressions that produce the same result
- **bench** is a powerful package for microbenchmarking R code
- Use `bench::mark()` to compare the performance of different expressions
- Use `bench::press()` to compare the performance of the same expression over a grid of different parameters

::::::::::::::::::::::::::::::::::::::::::::::::

