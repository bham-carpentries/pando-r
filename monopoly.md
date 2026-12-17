---
title: 'Case study: Monopoly'
teaching: 10
exercises: 25
---

:::::::::::::::::::::::::::::::::::::: questions 

- How do we bring together what we have covered so far?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Identify bottlenecks with **profvis**
- Optimise code to speed-up identified bottlenecks

::::::::::::::::::::::::::::::::::::::::::::::::

In the game of Monopoly, players roll two die to move round the board, which has 40 squares. 
The squares on the board represent:

- Properties, train stations or utility companies to buy.
- Events that trigger an action, e.g., paying a tax or going to jail

![](fig/monopoly.jpeg){width="60%" fig-alt="A classic Monopoly board"}

Players buy assets on which they can charge rent or taxes and aim to make the most money.

At each turn, the player throws the dice, and move that number of squares around the board. If they throw a double (i.e. the two dice show the same numbers), they get another turn. If their second throw is also double, they get a third turn. If they throw a third double, they go to "Jail" (square 11).

The **efficient** package contains the `simulate_monopoly()` function to simulate game play; we’ll use this to practice profiling. (See the [setup](learners/setup.md) for instructions on installing **efficient**.)

::::::::::::::::::::::::::::::::::::: challenge 

## Profiling (5 minutes)

Use `profvis()` to profile `simulate_monopoly(10000)`. 

Explore the output, looking at least three levels up in the call-stack. 

- Which parts of the code are slow? 
- Which functions account for most of the total run-time? 
- Which functions use the most memory?

:::::::::::::::::::::::: solution 

Most time is spent in `move_square()` and, within that, in `data.frame()` and `apply()`.

The `if` statement also takes up time.

:::::::::::::::::::::::::::::::::
:::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: challenge 
## Optimising (15 minutes)

Most time in `simulate_monopoly()` is spent in the function `move_square()`. Use `View(move_square)` to view the source code. Copy the code to a new .R file and rename the function `move_square2`. 

Edit `move_square2()` to speed up the bottlenecks identified in the previous challenge within that function.

Make at least **three** optimisations to the code.

Take into account the optimisations discussed in the [base R optimisations](episodes/optimisation-base-r.Rmd) and [memory management](episodes/memory-management.Rmd) episodes.

:::::: hint
- What is the simplest data structure that could be used to store the roles of the dice?
- Are there faster built-in functions that could be used?
- Consider the logical operations
::::::

:::::::::::::::::::::::: solution 


``` r
move_square2 <- function(current) {
   # data.frame -> matrix
   # 1:6 instead of seq(1, 6)
   rolls = matrix(sample(1:6, 6, replace = TRUE), ncol = 2)
   Total = rowSums(rolls) # rowSums instead of apply			
   IsDouble = rolls[,1] == rolls[,2]
   # && instead of &
   if(IsDouble[1] && IsDouble[2] && IsDouble[3]) { 
      current = 11 # Go To Jail
   } else if(IsDouble[1] && IsDouble[2]) {
      current = current + sum(Total[1:3])
   } else if(IsDouble[1]) {
      current = current + sum(Total[1:2])
   } else {
      current = current + Total[1]
   }
   current ## don't need return()
}
```

:::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::::::::::::::::

:::::: challenge
## Benchmarking (5 minutes)
Copy this wrapper function to run a specified move square function `n` times with different seeds:


``` r
run <- function(n, fun){
   x <- numeric(n)
   for (i in seq_len(n)) {
      set.seed(i)
      x[i] <- fun(1)
   }
   x
}
```

Benchmark running `move_square()` 1000 times compared to running `move_square2()` 1000 times. 

Using the wrapper function, which sets the seeds, ensures that the outputs of `run()` are the same (for the same `n`) for `move_square` and `move_square2` (as required by default by `bench::mark`).

:::::: solution


``` r
n <- 1000
bench::mark(
   run(n, efficient::move_square), 
   run(n, move_square2)
)
```

``` warning
Warning: Some expressions had a GC in every iteration; so filtering is
disabled.
```

``` output
# A tibble: 2 × 6
  expression                          min   median `itr/sec` mem_alloc `gc/sec`
  <bch:expr>                     <bch:tm> <bch:tm>     <dbl> <bch:byt>    <dbl>
1 run(n, efficient::move_square)    199ms  210.1ms      4.79    5.62MB     28.7
2 run(n, move_square2)             11.9ms   12.9ms     69.8   150.14KB     33.0
```

:::::::
:::::::

::::::::::::::::::::::::::::::::::::: keypoints 

- Profile code to find bottlenecks and focus your optimisation efforts on speeding-up those slow parts of the code.

::::::::::::::::::::::::::::::::::::::::::::::::

