# Hyperquicksort

A parallel in-memory implementation of the **Hypercube Quicksort** algorithm using OpenMP.

## Algorithm

Hyperquicksort is a parallel sorting algorithm designed for hypercube-topology multiprocessors. It works as follows:

1. Distribute the input array evenly across `p` threads (where `p` is a power of 2).
2. Each thread locally sorts its partition using standard quicksort.
3. Over `log(p)` iterations, threads are paired in a hypercube communication pattern:
   - The broadcaster thread selects a pivot (median of its local array).
   - Each thread finds the pivot index in its local array.
   - Paired threads exchange halves: lower-ranked threads keep elements `< pivot`, higher-ranked threads keep elements `>= pivot`.
   - Each thread merges its retained half with the received half.
4. After all iterations, concatenating each thread's sorted partition yields the fully sorted array.

## Requirements

- GCC with OpenMP support
- G++ (for the random array generator)
- Math library (`-lm`)

## Build

```bash
# Build the random array generator
g++ random_array_generator.cpp -o random

# Build the sorter
gcc -fopenmp hyperquicksort.c -lm
```

## Usage

**Generate a random input array:**
```bash
./random <output_filename> <number_of_elements>
```

**Run the sorter:**
```bash
./a.out <input_file> <output_file> <num_threads>
```

> `num_threads` is rounded down to the nearest power of 2 internally.

## Example

```bash
# Generate 1,000,000 random integers
./random input.txt 1000000

# Sort using 8 threads
./a.out input.txt output.txt 8
```

## Notes

- If heap/stack memory is exceeded, a segfault will be returned.
- `num_threads` must be a power of 2; non-power-of-2 values are automatically rounded down.

## Contributing

Suggestions, improvements, or bug reports are welcome — open a PR or create an issue.