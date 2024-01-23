# CourseUp Scheduler Generator

## Motivation

As a user, I want to create my schedule easily. I know approximately how I want it to look, but I don't want to fiddle with resolving conflicts.

I want to automatically generate a number of possible schedules that I can explore. Once I find a variant that I like, I want to fiddle with it manually. It should feel instant.

## Tasks

### Algorithm

* Brute force
    * Unit test
    * Benchmark
* Lazy brute force?
    * If brute force takes too long, choose cutoff
    * Make resumeable algorithm that operates in chunks
    * Fuzz (use regular brute force as oracle)
* Randomized greedy
    * Really fast, gives illusion of many schedules
    * Could be used to give results Just-In-Time
    * Issue: could duplicate schedules 🤷

### Integration

* Integrate data model
    * Write adapter from courseup types to our types

### Frontend

We get there when we get there
