---
title: "Data frames"
teaching: 15
exercises: 10
---

:::::::::::::::::::::::::::::::::::::: questions

- How do `data.frame`, `tibble` and `data.table` differ in how they store and copy data?
- Why are some ways of modifying a table so much slower than others?
- Which data structure should I use for my own work?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Explain the difference between copy-on-modify and modify-by-reference, and how it affects performance.
- Compare the performance and memory use of common operations across the three structures with `bench::mark()`.
- Benchmark different data structures fairly, avoiding common pitfalls.
- Choose an appropriate data structure for a given task.

::::::::::::::::::::::::::::::::::::::::::::::::


``` r
library(tibble)
library(dplyr)
library(data.table)
library(bench)
```

## Three ways to hold a table

Most data analysis in R works with rectangular data: rows of observations and columns of variables. There are three widely used structures for data frames:

- `data.frame` is built into base R.
- `tbl_df` (pronounced *tibble diff*) comes from the [**tibble**](https://tibble.tidyverse.org) package and is the table structure of the [tidyverse](https://tidyverse.org) (which includes **dplyr**, **readr** and **tidyr**).
- `data.table` comes from the [data.table](https://r-datatable.com) package, which is designed for speed and low memory use on large data.

Let's create some example data to work with: one million rows of measurements from 100,000 sites, each belonging to one of 26 groups.


``` r
set.seed(42)
n <- 1e6
make_data <- function(n) {
   data.frame(
      id    = sample(n),
      group = sample(letters, n, replace = TRUE),
      site  = sample(1e5, n, replace = TRUE),
      value = runif(n)
   )
}
df <- make_data(n)
tb <- as_tibble(df)
dt <- as.data.table(df)
```

`data.frame`, `tbl_df`, and `data.table` have much in common. All three are **lists of columns**, where each column is an ordinary R vector of the same length. Both `tibble` and `data.table` are built *on top of* `data.frame`, i.e. they all inherit the class `data.frame`. This means that almost any function that accepts a `data.frame` will also accept a `tibble` or a `data.table`.


``` r
class(df)
```

``` output
[1] "data.frame"
```

``` r
class(tb)
```

``` output
[1] "tbl_df"     "tbl"        "data.frame"
```

``` r
class(dt)
```

``` output
[1] "data.table" "data.frame"
```

There are, however, notable differences between them. For example, tibbles are data.frames that are lazy and surly: they do less (i.e. they don’t change variable names or types, and don’t do partial matching) and complain more (e.g. when a variable does not exist). Tibbles also have an enhanced `print()` method which makes them easier to use with large datasets containing complex objects.

What is most relevant for this lesson, though, are the differences in **how operations on them are implemented**.

## How much memory does a table use?

For the same data, all three structures take up almost exactly the same space, because the columns are the same vectors underneath. What's more interesting is what happens when we convert between the different classes.

- `as_tibble()` reuses the columns of `df` without copying them, so `df` and `tb` together take no more space than `df` alone.
- `as.data.table()` makes a full copy, so `df` and `dt` together take twice the space.

If you want to convert a `data.frame` to a `data.table` without copying, use `setDT()`. It converts the object **in place**.

This matters because data takes up a large share of your computer's RAM. Making unnecessary copies uses more memory, and slows down performance.

## Copy-on-modify vs modify-by-reference

In the [episode on memory management](episodes/memory-management.Rmd), we saw that R normally uses **copy-on-modify**. `data.frame` and `tbl_df` follow this rule: changing a single value in a column copies that whole column (but not the other columns, which stay shared with the original). With our large data, that means copying all one million numbers in `value` to change one of them.

`data.table` instead provides the `:=` operator and the `set()` function, which **modify by reference**: they change a table in place, and no copy is made. Compare the memory allocated to set 10 values to zero:


``` r
# helper to print only the most useful columns from `bench::mark()` results:
show_bench <- function(b) b[, c("expression", "median", "mem_alloc")]

idx <- 1:10
b <- bench::mark(
   base       = { d <- df; d$value[idx] <- 0; d },
   dplyr      = mutate(tb, value = replace(value, idx, 0)),
   data.table = dt[idx, value := 0],
   check = FALSE,
   iterations = 20
)
show_bench(b)
```

``` output
# A tibble: 3 × 3
  expression   median mem_alloc
  <bch:expr> <bch:tm> <bch:byt>
1 base       375.87µs    7.63MB
2 dplyr        1.03ms    9.21MB
3 data.table  208.6µs    1.92MB
```

The base version is wrapped in `{ d <- df; ...; d }` so that, like the `dplyr` version, it makes a modified copy and leaves `df` unchanged. To keep the updated the values in `tb`, we would have needed to reassign: `tb <- mutate(tb, value = replace(value, idx, 0))`.

The base and dplyr versions each allocate at least a full copy of the `value` column (around 8 MB). The `data.table` version allocates much less and is correspondingly faster.

Note, though, that the `data.table` version has changed `dt` itself: its first 10 values are now zero, so `dt` no longer holds the same data as `df` and `tb`. We'll recreate it before going any further:


``` r
head(dt$value, 12)
```

``` output
 [1] 0.0000000 0.0000000 0.0000000 0.0000000 0.0000000 0.0000000 0.0000000
 [8] 0.0000000 0.0000000 0.0000000 0.9786970 0.2643423
```

``` r
dt <- as.data.table(df)
```

::::::::::::::::::::::::::::::::::::: caution

### By-reference changes are visible everywhere

Modify-by-reference is efficient, but it breaks the usual R rule that changing one name never affects another:


``` r
a <- data.table(x = 1:3)
b <- a           # b and a are the SAME table, not a copy
b[, x := 0L]
a$x              # a has changed too!
```

``` output
[1] 0 0 0
```

The same happens inside functions. A function that uses `:=` on its argument will change the caller's table. If you need an independent table, make one explicitly with `copy()`:


``` r
a <- data.table(x = 1:3)
b <- copy(a)
b[, x := 0L]
a$x
```

``` output
[1] 1 2 3
```

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: callout

### Avoid modifying tables element by element

Because of copy-on-modify, code that loops over rows and updates a `data.frame` or `tbl_df` one cell at a time copies a whole column on every iteration. The `[` methods for tibbles and data.tables also do extra checking on every call, which adds up inside a loop. Slow table code is usually caused by *how* the table is used, not by *which* table it is. As in the earlier episodes, extract the column as a vector, or better still, use a vectorised operation.

::::::::::::::::::::::::::::::::::::::::::::::::

## Reading files

For larger files, reading data is often the slowest step of an analysis. The **readr** package is the tidyverse option for reading data, whilst **data.table** provides `fread()`. Base R's `read.csv()` is much slower than either.


``` r
csv_file <- tempfile(fileext = ".csv")
fwrite(df, csv_file)

b <- bench::mark(
   base  = read.csv(csv_file),
   readr = readr::read_csv(csv_file, show_col_types = FALSE, progress = FALSE),
   fread = fread(csv_file),
   check = FALSE, iterations = 2
)
show_bench(b)
```

``` output
# A tibble: 3 × 3
  expression   median mem_alloc
  <bch:expr> <bch:tm> <bch:byt>
1 base          2.57s   130.9MB
2 readr      588.23ms    34.5MB
3 fread      140.36ms    25.6MB
```

`fread()` returns a `data.table`, but you can use `fread(..., data.table = FALSE)` if you'd rather have a `data.frame`, or convert the result with `as_tibble()`. This is still faster than using **readr**.

`data.table` can use several CPU cores for some operations, including `fread()`, grouping and sorting (`getDTthreads()` shows how many). This means its timings depend more on the machine than base R or `dplyr` timings do.

## Grouped summaries

Summarising data by group is one of the most common operations on tables, and one where the three approaches differ most. You may not be familiar with the base R or `data.table` syntax for doing this, so here is the mean of `value` for each `group`, calculated three ways:


``` r
# base R: tapply() applies mean() to value, split by group
base_res <- tapply(df$value, df$group, mean)

# dplyr
# .by syntax in dplyr >= 1.1.0 (Jan 2023)
dplyr_res <- tb |>
   summarise(m = mean(value), .by = group) 

# data.table: dt[i, j, by]
# here, no row filter (i), compute j, grouped by `by`
# `.` is alias for `list`: ensures you get a data.table back
dt_res <- dt[, .(m = mean(value)), by = group]
```

:::::::::::::::::::::::::::::::::::::: challenge

### Grouped summaries (10 minutes)

1. Use `bench::mark()` to compare the three approaches above. Why do you need `check = FALSE`?
2. Check that the three approaches give the same means. Look at each result first: what class is it, and what order are the groups in? You will need to create an alphabetically ordered vector of means for each of `base_res` (see hint for this part of the solution, as requires some code which may not be familiar and has not been taught)
3. Repeat the benchmark grouping by `site` (100,000 sites) instead of `group` (26 groups). What difference does this make?

::: hint
In part 2, to convert to ordered vectors:

``` r
base_sorted_means <- as.vector(base_res)
dplyr_sorted_means <- dplyr_res |> arrange(group) |> pull(m)
dt_sorted_means <- dt_res[order(group), m]
```

:::

::::::::::::::::::::::::::::::::: solution

1. The three approaches return different classes (an array, a `tbl_df` and a `data.table`), so the default check fails.


``` r
b <- bench::mark(
   base       = tapply(df$value, df$group, mean),
   dplyr      = summarise(tb, m = mean(value), .by = group),
   data.table = dt[, .(m = mean(value)), by = group],
   check = FALSE
)
show_bench(b)
```

``` output
# A tibble: 3 × 3
  expression   median mem_alloc
  <bch:expr> <bch:tm> <bch:byt>
1 base         39.9ms    38.5MB
2 dplyr        16.9ms    27.1MB
3 data.table   11.2ms    27.5MB
```

2. First check classes:

``` r
class(base_res)
```

``` output
[1] "array"
```

``` r
class(dplyr_res)
```

``` output
[1] "tbl_df"     "tbl"        "data.frame"
```

``` r
class(dt_res)
```

``` output
[1] "data.table" "data.frame"
```

`tapply()` sorts the groups alphabetically, but **data.table** and **dplyr** with `.by = group` keeps them in the order they first appear in the data (note that the older **dplyr** syntax calling `group_by()` before `summarise()` *does* rearrange alphabetically). Sort before comparing:


``` r
base_sorted_means <- as.vector(base_res)
dplyr_sorted_means <- dplyr_res |> arrange(group) |> pull(m)
dt_sorted_means <- dt_res[order(group), m]
all.equal(base_sorted_means, dplyr_sorted_means)
```

``` output
[1] TRUE
```

``` r
all.equal(dplyr_sorted_means, dt_sorted_means)
```

``` output
[1] TRUE
```

3. With 26 groups, all three are fast. With 100,000 groups, `data.table` is many times faster than the other two:


``` r
b <- bench::mark(
   base       = tapply(df$value, df$site, mean),
   dplyr      = summarise(tb, m = mean(value), .by = site),
   data.table = dt[, .(m = mean(value)), by = site],
   check = FALSE, iterations = 5
)
show_bench(b)
```

``` output
# A tibble: 3 × 3
  expression   median mem_alloc
  <bch:expr> <bch:tm> <bch:byt>
1 base          593ms    41.6MB
2 dplyr         854ms    24.5MB
3 data.table     35ms    30.6MB
```

The gap between structures grows with the number of groups, so a benchmark on a few groups can be misleading if your real data has many.

:::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::

## Benchmarking different structures fairly

The challenge illustrates some traps that are specific to benchmarking across data structures:

1. **Results won't be identical.** Different classes, column orders or row orders fail `bench::mark()`'s check, so use `check = FALSE` and verify the results separately.
2. **By-reference code changes the input.** An expression like `dt[, value := 0]` modifies `dt` on the first iteration, so later iterations, and later benchmarks, run on different data. Run it on `copy(dt)` (remembering that the copy is then included in the timing), or recreate the table afterwards, as we did above.
3. **Size and shape matter.** On a few thousand rows, overheads dominate and `data.frame` often wins. On millions of rows or many groups, algorithms dominate. Benchmark with data similar to your real data.
4. **`mem_alloc` only counts R's own memory.** Memory allocated directly by compiled C code, as `data.table` does, isn't included.

## Choosing a data structure

Here are some comparisons between the three classes, to guide a choice of which is appropriate:

|                                  | `data.frame`                        | `tbl_df` (+ `dplyr`)                                  | `data.table`                                          |
|----------------------------------|-------------------------------------|-------------------------------------------------------|-------------------------------------------------------|
| Syntax                           | Base R                              | Readable verbs; tidyverse ecosystem                   | Compact `DT[i, j, by]`; steeper learning curve        |
| Modifying data                   | Copy-on-modify                      | Copy-on-modify                                        | By reference (`:=`, `set()`), or copy                 |
| Grouping, joins, sorting on large data | Often slow                    | Good                                                  | Usually fastest, especially with many groups          |
| Reading large CSVs               | `read.csv()`: slow                  | `readr`: fast                                         | `fread()`: fastest                                    |
| Multithreading                   | No                                  | Mostly no                                             | Yes                                                   |
| Main pitfall                     | Partial matching, slow idioms       | Per-call overhead in loops                            | Unexpected changes through shared references          |

Some rules of thumb:

- **Small to medium data (up to around 100,000 rows):** use whatever you and your collaborators find clearest. Differences between structures will rarely be noticeable. Focus on avoiding element-by-element loops.
- **Large data, or the same analysis run many times:** profile first. If the slow parts are grouping, joining, sorting or reading files, `data.table` (or `fread()` alone) is likely to give large gains.
- **Memory is tight:** `data.table`'s modify-by-reference and `setDT()` let you avoid copies. You can also keep your current structure and simply avoid code that copies large columns repeatedly.
- **Writing a package or long-lived code with few dependencies:** base `data.frame` (or `data.table`, which has no hard dependencies) keeps installation simple.

You don't have to choose one structure for a whole project. Conversion is cheap, and in some cases free (`as_tibble()`, `setDT()`, `setDF()`), so you could, for example, read with `fread()`, do one heavy grouped summary in `data.table`, and continue in `dplyr`.

::: callout
### dtplyr

Another option worth considering is [dtplyr](https://dtplyr.tidyverse.org/), which provides a **data.table** backend for **dplyr**. The goal of **dtplyr** is to allow you to write **dplyr** code that is automatically translated to the equivalent, but usually much faster, **data.table** code. This can provide a nice compromise between tidyverse style analysis and data.table efficiency.
:::

:::::::::::::::::::::::::::::::::::::: discussion

### Discussion: your own work

Think about a project you're working on, or have recently worked on.

- How big is the data, and which operations take the most time?
- Based on this episode, would changing the data structure help, or would changing *how* you use your current structure help more?
- What would it cost you (learning time, rewriting code, collaborators' familiarity) to switch?

::::::::::::::::::::::::::::::::::::::::::::::::



::::::::::::::::::::::::::::::::::::: keypoints

- `data.frame`, `tibble` and `data.table` are all lists of column vectors. `tibble` and `data.table` are both built on `data.frame`.
- `data.frame` and `tibble` use copy-on-modify: changing one value copies the whole column. `data.table`'s `:=` and `set()` modify in place, which saves time and memory but means changes are visible through every name for that table.
- Modifying a table element by element in a loop is slow for every structure. Extract the column as a vector or, better, use vectorised operations.
- For grouping, joining, sorting and reading large files, `data.table` is usually fastest. The gap grows with data size and number of groups.
- When benchmarking across structures, check results separately, beware of by-reference changes, and benchmark on data of a realistic size and shape.
- Profile first, then choose: for small data, readability matters more than the choice of structure.

::::::::::::::::::::::::::::::::::::::::::::::::
