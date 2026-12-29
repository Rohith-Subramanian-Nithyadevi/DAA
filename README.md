# Design and Analysis of Algorithms lab

C programs from the Design and Analysis of Algorithms lab, in the order they were set. Each week's PDF has the write-up.

| Week | Programs |
|---|---|
| 1 | Sums of natural numbers, squares and cubes; factorial; 3 × 3 transpose; Fibonacci |
| 2 and 3 | BFS, DFS; bubble, insertion, selection and bucket sort; max heap and min heap |
| 4 | Merge sort, quick sort |
| 5 | AVL tree, red-black tree |
| 6 | Quick sort, quickselect (k-th smallest element) |
| 7 | Job sequencing with deadlines |
| 8 | Huffman coding |

## Time complexity

| Algorithm | Average | Worst |
|---|---|---|
| Bubble, insertion, selection sort | O(n²) | O(n²) |
| Bucket sort | O(n + k) | O(n²) |
| Merge sort | O(n log n) | O(n log n) |
| Quick sort | O(n log n) | O(n²) |
| Quickselect | O(n) | O(n²) |
| AVL and red-black insert | O(log n) | O(log n) |
| BFS, DFS (adjacency matrix) | O(V²) | O(V²) |
| Huffman coding | O(n log n) | O(n log n) |

These are the standard figures for each algorithm.

## Run a program

You need a C compiler such as GCC.

```bash
gcc "Week 4/Merge.c" -o merge
./merge
```
