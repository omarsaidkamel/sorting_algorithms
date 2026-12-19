# Sorting Algorithms · C Learning Collection

Implementations of bubble sort, insertion sort for linked lists, selection sort and quicksort, together with complexity notes and printing helpers.

## Implementations

| Algorithm | Source | Complexity notes |
| --- | --- | --- |
| Bubble sort | [0-bubble_sort.c](0-bubble_sort.c) | [0-O](0-O) |
| Insertion sort | [1-insertion_sort_list.c](1-insertion_sort_list.c) | [1-O](1-O) |
| Selection sort | [2-selection_sort.c](2-selection_sort.c) | [2-O](2-O) |
| Quicksort | [3-quick_sort.c](3-quick_sort.c) | [3-O](3-O) |

[sort.h](sort.h) contains the array/list interfaces. Additional declarations in the header do not mean all advanced algorithms are implemented here.

## Work with the code

```bash
git clone https://github.com/omarsaidkamel/sorting_algorithms.git
cd sorting_algorithms
gcc -Wall -Wextra -fsyntax-only 3-quick_sort.c print_array.c
```

Use GCC in a Linux/WSL environment. Functions need a separate driver with `main()`; this repository is a collection of routines rather than a standalone executable.

For example, a driver can include `sort.h`, create an integer array, call `quick_sort(values, count)` and then `print_array(values, count)`. Link that driver with `3-quick_sort.c` and `print_array.c`.

## Learning status

Review implementations before using them with real data. In particular, the current bubble-sort loop accesses `array[index + 1]` while iterating to `index < size`; bounds handling needs attention. This documentation update does not modify the algorithms or claim runtime correctness.

---

<details>
<summary>Original project notes and attribution (historical)</summary>

done

</details>
