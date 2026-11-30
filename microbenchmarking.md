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
1 sqrt(x)      7.79µs   10.4µs    95213.    7.86KB     9.52
2 x^0.5       12.93µs   13.4µs    68786.    7.86KB    13.8 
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
1 sqrt(x)         7.75µs   7.88µs   118698.    7.86KB     47.5
2 exp(log(x)/2)  10.15µs  10.52µs    93385.    7.86KB     28.0
3 x^0.5          12.91µs  13.05µs    75387.    7.86KB     30.2
4 x^(1/2)        13.01µs  13.22µs    73692.    7.86KB     29.5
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
1 gl(n, k)      10   100   7.78µs   8.91µs   106877.    7.91KB     42.8
2 gl(n, k)     100   100  56.37µs  58.81µs    16016.   81.36KB     44.9
3 gl(n, k)    1000   100 596.33µs 642.87µs     1524.  809.06KB     28.1
4 gl(n, k)      10    10   3.05µs   3.54µs   266352.      896B      0  
5 gl(n, k)     100    10  11.77µs  12.87µs    73620.   11.05KB     22.1
6 gl(n, k)    1000    10 122.28µs 127.57µs     7592.  105.94KB     16.9
7 gl(n, k)      10     1    2.5µs   2.95µs   315746.        0B      0  
8 gl(n, k)     100     1   6.98µs   7.62µs   125473.    4.02KB     12.5
9 gl(n, k)    1000     1  76.91µs  81.18µs    11913.   35.62KB     12.2
```

::::::: challenge
## Exercise 2 (5 mins)

Looking at `bp` created above:

1. For each fixed value of `n`, what is the effect of increasing `k`?
2. For each fixed value of `k`, what is the effect of increasing `n`?
3. Increasing which of `n` (number of levels) or `k` (number of replications) has the biggest impact on the performance of `gl()`?

::: hint
`plot(bp)` is useful for visualising all the benchmarks together.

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

