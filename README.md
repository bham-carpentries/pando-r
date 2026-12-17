# Profiling and Optimisation (R)

This course is designed for researchers who want to write efficient R code. It focuses on practical skills for identifying computationally expensive functions and lines of code through profiling, applying best practices for writing performant code, and measuring improvements through benchmarking. You may already be working with large datasets, complex simulations, or have R scripts which take a while to run and you expect that it is possible that the code could be faster. Whether you want to speed up your code because you are frustrated with its slowness, care about the environmental impact of compute, or because you want to reduce the resources you require on HPC, this course will help you adopt coding practices that are more efficient and sustainable.

Who is it for: Both research staff and research students

Difficulty rating: 4 stars (Advanced)

Learning objectives: 

- Identify the most computationally expensive functions and lines of code in an R script using `profvis`
- Use `bench` to compare the execution time of different R expressions that produce the same result
- Identify coding patterns in R that are known to cause slow performance
- Rewrite a profiled bottleneck using established optimisation techniques so that it runs faster without changing its output

Prerequisites. Learners should have **at least six months of experience using R** and be comfortable with:

- Writing and running R scripts
- R data structures, such as vectors, matrices, lists and data frames
- Writing and using functions
- Installing and using R packages
- Familiarity with an IDE (the course will be taught in RStudio)

The [Software Carpentry - R](https://www.birmingham.ac.uk/research/arc/bear/training/software-carpentry-r) course covers the expected material. Technical pre-requisites (e.g. packages to install in preparation) will be sent a few days in advance of the course.

Duration: 6 hours (over two half days)

There were two pilots of the course taught in late 2026, with Ella Kaye (@EllaKaye) as the instructor, and Heather Turner (@hturner), Liz Ing-Simmons (@liz-is) and Jost Migenda (@JostMigenda) as helpers.
 
- [November 16th and 18th 2026, 1pm-4pm both days (attend both sessions), University of Birmingham](https://www.eventbrite.co.uk/e/profiling-and-optimisation-in-r-tickets-2002285123705)
- [December 2nd 1pm-4pm and December 3rd 10am-1pm, (attend both sessions), KCL](https://www.eventbrite.co.uk/e/profiling-and-optimisation-in-r-tickets-2002426609894)

There are slides that can be used when teaching the course in-person: [Slides](https://bham-carpentries.github.io/pando-r-slides/), [GitHub](https://github.com/bham-carpentries/pando-r-slides)