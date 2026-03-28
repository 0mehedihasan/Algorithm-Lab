# Algorithm-Lab

Algorithm-Lab is an educational collection of fundamental algorithm implementations written across different lab tasks.

## Repository Overview

This repository contains small, focused programs for:

- Searching
- Number theory
- Sorting
- Dynamic programming

## Folder-by-Folder Breakdown

### `/home/runner/work/Algorithm-Lab/Algorithm-Lab/Lab-1`

- `linear search` (C): Linear search in an array from user input.
- `perfect number` (C++): Checks whether each input number is a perfect number.

### `/home/runner/work/Algorithm-Lab/Algorithm-Lab/Lab-02`

- `insertion sort` (C++): Insertion sort on a sample integer array.
- `selection sort` (C++): Selection sort on a sample integer array.
- `n`: Empty placeholder file.

### `/home/runner/work/Algorithm-Lab/Algorithm-Lab/lab-04`

- `mergesort` (C): Merge sort implementation with array print before/after sorting.

### `/home/runner/work/Algorithm-Lab/Algorithm-Lab/Lab-05`

- `heapsort.c` (C): Heap sort using heapify and swap functions.
- `radixsort.c` (Python code): Radix-sort-style bucket pass implementation and digit-length inspection.
- `N`: Empty placeholder file.

### `/home/runner/work/Algorithm-Lab/Algorithm-Lab/lab-06`

- `LCS` (C++): Recursive Longest Common Subsequence length.
- `knapSackRec` (C++): Recursive + memoized 0/1 knapsack.
- `rodCutting` (C++): Bottom-up rod cutting maximum profit.
- `n`: Empty placeholder file.

### `/home/runner/work/Algorithm-Lab/Algorithm-Lab/LCS`

- `lcs_dp_sub_sequence` (C): DP table + traceback to print LCS subsequence.
- `detals or tutorials`: Reference links for learning LCS.
- `N`: Empty placeholder file.

## Languages Used

- C
- C++
- Python (in `Lab-05/radixsort.c`, despite the `.c` extension)

## Build and Run

There is no centralized build system (no Makefile/CMake) and no automated test suite in this repository.  
Compile or run each file individually.

Examples:

```bash
# C
gcc "/home/runner/work/Algorithm-Lab/Algorithm-Lab/Lab-1/linear search" -o linear_search
gcc /home/runner/work/Algorithm-Lab/Algorithm-Lab/lab-04/mergesort -o mergesort

# C++
g++ "/home/runner/work/Algorithm-Lab/Algorithm-Lab/Lab-02/insertion sort" -o insertion_sort
g++ /home/runner/work/Algorithm-Lab/Algorithm-Lab/lab-06/knapSackRec -o knapsack

# Python
python3 /home/runner/work/Algorithm-Lab/Algorithm-Lab/Lab-05/radixsort.c
```

## Open Source

This project is open source under the MIT License.  
You are welcome to use, study, modify, and share the code under the terms in `LICENSE`.

Contributions are welcome:

1. Fork the repository
2. Create a feature/fix branch
3. Make focused changes
4. Open a pull request with a clear description
