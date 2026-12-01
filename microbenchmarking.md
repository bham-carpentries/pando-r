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
1 sqrt(x)      4.87µs   7.32µs   131374.    7.86KB     13.1
2 x^0.5        8.84µs    9.2µs    97569.    7.86KB     19.5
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
1 sqrt(x)         4.75µs    4.9µs   193052.    7.86KB     77.3
2 exp(log(x)/2)   7.12µs    7.9µs   122788.    7.86KB     36.8
3 x^0.5           8.76µs   9.05µs   108247.    7.86KB     43.3
4 x^(1/2)         8.94µs   9.15µs   107632.    7.86KB     21.5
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
1 gl(n, k)      10   100   5.94µs   6.55µs   144317.    7.91KB     43.3
2 gl(n, k)     100   100  40.95µs  43.02µs    22912.   81.36KB     58.3
3 gl(n, k)    1000   100 415.17µs 429.61µs     2279.  809.06KB     64.7
4 gl(n, k)      10    10   2.52µs   3.04µs   318040.      896B     31.8
5 gl(n, k)     100    10   9.17µs  10.21µs    94963.   11.05KB     38.0
6 gl(n, k)    1000    10   92.8µs  97.59µs    10139.  105.94KB     35.4
7 gl(n, k)      10     1   2.13µs   2.65µs   368298.        0B      0  
8 gl(n, k)     100     1   5.72µs   6.51µs   147633.    4.02KB     14.8
9 gl(n, k)    1000     1  61.08µs   63.1µs    15415.   35.62KB     17.5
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

