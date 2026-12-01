---
title: 'Base R optimisations'
teaching: 30
exercises: 10
---

:::::::::::::::::::::::::::::::::::::: questions 

- Why are R loops slower than vectorised functions?
- How can I make my code more readable and faster?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Explain the importance of getting to underlying C code as soon as possible
- Take advantage of vectorisation in R to write concise and fast code
- Identify the most efficient built-in R solution for a number of common scenarios

::::::::::::::::::::::::::::::::::::::::::::::::

## Introduction

Much of the core R codebase is written in C and Fortran. As compiled languages, this code is much faster to run. Calling an R function always ends up calling some underlying C or Fortran code. We can inspect the source code for an R function by entering its name in the console, *not* followed by parentheses. The base R function `runif`, for example, only contains a single line, which consists of a call, via `.Call`, to an implementation written in C, `C_runif`:

```r
function (n, min = 0, max = 1) 
.Call(C_runif, n, min, max)
```

A golden rule in R programming is to access underlying C/Fortran routines as quickly as possible, making as few R function calls as possible. Consider a standard numeric vector, `x`, of length `n`. Then the following involves a single function call to `+`L  

```r
x <- x + 1
```

Consider an alternative implementation:

```r
for (i in seq_along(x)) {
   x[i] <- x[i] + 1
}
```

:::::: discussion

How many function calls are there in the above `for` loop?

::::::

:::::: instructor
- `n` function calls to +;
- `n` function calls to the `[` function;
- `n` function calls to the `[<-` function (used in the assignment operation);
- Two function calls: one to `for` and another to `seq_along()`.
::::::


`for` loops tend to be slow in R, not because `for` itself is slow, but because loops have far more function calls than their vectorised alternatives, each with overhead.

Let's benchmark to see the difference, wrapping each in a function so the the value of `x` in the global environment doesn't change:


``` r
vect <- function(x) {
   x <- x + 1
   x
}
loop <- function(x) {
   for (i in seq_along(x)) {
      x[i] <- x[i] + 1
   }
   x   
}

x <- runif(10000)
bench::mark(
   vect(x),
   loop(x)
)
```

``` output
# A tibble: 2 × 6
  expression      min   median `itr/sec` mem_alloc `gc/sec`
  <bch:expr> <bch:tm> <bch:tm>     <dbl> <bch:byt>    <dbl>
1 vect(x)      4.83µs   36.3µs    27457.    78.2KB    44.0 
2 loop(x)    558.01µs  616.2µs     1635.   101.5KB     2.03
```

The vectorised version is about 200x faster.

## Vectorised code

In the above section, `x <- x + 1` is an example of a vectorised operation. *Vectorisation* is operating on vectors (or vector-like objects) as a whole, rather than individual elements. This whole-object approach has a number of benefits:

- It makes problems simpler to think about entire vectors, rather than individual elements
- Loops in vectorised functions are written in C, and are much faster than loops in R because they have less overhead
- Vectorised code is shorter and easier to read

Many functions in R are vectorised, e.g.


``` r
x <- 1:3
y <- 3:1
x == y
```

``` output
[1] FALSE  TRUE FALSE
```

``` r
log(x)
```

``` output
[1] 0.0000000 0.6931472 1.0986123
```

``` r
res <- list(a = 1:3, b = 1:6)
lengths(res)
```

``` output
a b 
3 6 
```


:::::: challenge

## Variance (10 mins)

Write a function, `variance` to compute the variance of a numeric vector, `x`, of length `n`, making use of R's built in vectorisation.

$$
Var(x) = \frac{1}{n-1}\sum_{i=1}^n(x_i - \bar{x})^2
$$

::: solution

``` r
variance <- function(x) {
  1/(length(x) - 1) * sum((x - mean(x))^2)
}

x <- runif(10000)
bench::mark(
   variance(x),
   var(x)
)
```

``` output
# A tibble: 2 × 6
  expression       min   median `itr/sec` mem_alloc `gc/sec`
  <bch:expr>  <bch:tm> <bch:tm>     <dbl> <bch:byt>    <dbl>
1 variance(x)   75.9µs   79.1µs    12178.    78.2KB    19.1 
2 var(x)          71µs   74.7µs    13163.    15.3KB     2.01
```

`var()` performs the variance calculation in C.
:::

::::::

## Logical operations

Logical operators such as `&` and `|` are vectorized, e.g.


``` r
x <- c(0.3, 1, 0.6, 1.2, 0.4, 0.5)
x > 0.4 & x < 0.8
```

``` output
[1] FALSE FALSE  TRUE FALSE FALSE  TRUE
```

If we only want to compare vectors of length 1 the operators `&&` and `||` are more efficient as they only compute the RHS if needed


``` r
x[1] > 0.4 && x[1] < 0.8
```

``` output
[1] FALSE
```

Make sure the vectors are of length 1, otherwise you get an error. This change was introduced in R >= 4.3. 


``` r
x > 0.4 && x < 0.8
```

``` error
Error in `x > 0.4 && x < 0.8`:
! 'length = 6' in coercion to 'logical(1)'
```

::: {.notes}
In R >= 4.2.0 you get a warning but it still returns a comparison of only the first element. In earlier versions, there was no warning. 
:::

## Vectorisation and matrices

Vectorisation applies to matrices too, both for matrix algebra, and vectorised functions:


``` r
M <- matrix(1:4, nrow = 2)
M + M
```

``` output
     [,1] [,2]
[1,]    2    6
[2,]    4    8
```

``` r
M + 1.3
```

``` output
     [,1] [,2]
[1,]  2.3  4.3
[2,]  3.3  5.3
```

``` r
round(M + 1.3)
```

``` output
     [,1] [,2]
[1,]    2    4
[2,]    3    5
```

## The `apply()` family of functions

The `apply` family of functions provides an alternative to writing loops. The general idea is to apply (or map) a function to each element of an object. Here, we'll focus on the four most commonly used: `apply()`, `lapply()`, `sapply()` and `vapply()`. Each of these takes at least two arguments: the object to iterate over and the function to apply. Every `apply` function has the dots, `...`, argument that is used to pass on arguments to the function that is given as an argument.

- `apply()` is used to apply a function to each row or column of a matrix or array. The first argument of `apply()` is the object of interest. The second argument is the `MARGIN`. This is a vector giving the subscripts which the function (the third argument) will be applied over. When the object is a matrix, a margin of `1` indicates rows and `2` indicates columns. 

::: callout
There are several functions available for implementing efficient row/column-wise operations on matrices (and numeric data frames), e.g.`colMeans()`, `rowMeans()`, `colSums()`, `rowSums()`. These provide a much faster alternative to iterating over rows or columns. 
:::

- `lapply()` applies a given function to each element of a list or vector and returns a list:


``` r
x <- list(a = 1:3, b = c(4, NA, 5, 6))
lapply(x, mean, na.rm = TRUE) # using ... to pass arg to mean
```

``` output
$a
[1] 2

$b
[1] 5
```

::: instructor
Demo this both with and without the `NA` and passing to `...`.
:::

- `sapply()` is like `lapply()` but attempts to simplify the answer (e.g., provide a vector rather than a list). `vapply()` is like `sapply()`, but specifies the return type and length of each iteration, making it safer and faster - it is the better choice in efficient programming:


``` r
sapply(x, mean, na.rm = TRUE) 
```

``` output
a b 
2 5 
```

``` r
vapply(x, mean, numeric(1), na.rm = TRUE)
```

``` output
a b 
2 5 
```

::: instructor
Demo this with `numeric(2)` here as well, to show the error.
:::


## Faster common operations

There are often many different ways to achieve the same result in R. Looking at the help page for a function is a good way to check whether there are any arguments to the function, or any faster implementations for certain cases. Here are some examples of fast ways to solve common problems:

- Sorting
   - Use `sort(x, partial = 1:10)[1:10]` instead of `sort(x)[1:10]` to get the top 10
   - Use `sort(x, decreasing = TRUE)` instead of `rev(sort(x))`

::: instructor
Show the difference between the following:

``` r
x <- sample(50)
x
```

``` output
 [1] 45 36 31 15 19 37 39 24  9 34 35 11 23 27 16 17  7 25  5 46 38  3 41 33  6
[26] 20 48  8 40 21 26 47 10 28 43 13 44 22  4 50 29  2 32 14 30 49 12 18  1 42
```

``` r
sort(x)
```

``` output
 [1]  1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25
[26] 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50
```

``` r
sort(x, partial=1:10)
```

``` output
 [1]  1  2  3  4  5  6  7  8  9 10 12 11 13 27 16 17 23 25 32 14 29 24 30 33 19
[26] 20 22 15 31 21 26 28 18 47 43 40 44 48 41 50 38 46 35 34 39 49 37 36 45 42
```
:::

- Generating numeric vectors
   - `seq.int()`, `seq_along(x)`, `seq_len(n)` instead of `seq()`
   - `rep.int()` or `rep_len(x, length.out)` vs `rep()`

- `which.min()`, `which.max()` instead of e.g. `which(x == min(x))`

- `anyNA(x)` instead of `any(is.na(x))`

::::::::::::::::::::::::::::::::::::: keypoints 

- Avoid extraneous function calls - get to the underlying C code as fast as possible
- Think in terms of whole vectors rather than individual elements, and take advantage of R's built-in vectorisation
- Look at the help pages for base R functions to see if they contain any arguments or alternative versions which might speed-up calculations.

::::::::::::::::::::::::::::::::::::::::::::::::

