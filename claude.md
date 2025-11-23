# Union-Find (Disjoint Set) Data Structure

## Project Overview

This is a Python implementation of the Union-Find (also known as Disjoint Set Union or DSU) data structure, based on the implementation described in the "Competitive Programming" book by Steven Halim and Felix Halim.

**Repository**: union_disjoint_sets
**Language**: Python
**License**: BSD 2-Clause License
**Author**: Mohamad Fazeli (2019)

## What is Union-Find?

Union-Find is a data structure that efficiently tracks a partition of a set into disjoint (non-overlapping) subsets. It provides two main operations:

1. **Find**: Determine which subset a particular element is in
2. **Union**: Join two subsets into a single subset

**Common Use Cases**:
- Kruskal's algorithm for finding minimum spanning trees
- Detecting cycles in undirected graphs
- Network connectivity problems
- Image processing (connected components)
- Social network analysis (friend groups)

## Implementation Details

### File Structure

```
.
├── UnionFind.py    # Main implementation (25 lines)
├── test.py         # Test/validation using Codeforces problem
├── README.md       # Project description
├── LICENSE         # BSD 2-Clause License
└── .gitignore      # Git ignore rules
```

### Core Algorithm (`UnionFind.py`)

The implementation uses two key optimizations:

#### 1. Path Compression (in `find_set`)
```python
def find_set(self, i):
    if self.p[i] == i:
        return i
    else:
        self.p[i] = self.find_set(self.p[i])  # Path compression
        return self.p[i]
```
- During find operations, makes all nodes along the path point directly to the root
- Reduces tree height for future operations
- Improves amortized time complexity

#### 2. Union by Rank (in `union_set`)
```python
def union_set(self, i, j):
    if not self.is_same_set(i, j):
        x, y = self.find_set(i), self.find_set(j)
        if self.rank[x] > self.rank[y]:
            self.p[y] = x
        else:
            self.p[x] = y
            if self.rank[x] == self.rank[y]:
                self.rank[y] += 1
```
- Always attaches the smaller tree under the root of the larger tree
- Keeps trees relatively flat
- Maintains balance across operations

### Data Members

- `self.p`: Parent array - `p[i]` is the parent of element `i`
- `self.rank`: Rank array - approximates the height of the tree rooted at each node

### Time Complexity

With both path compression and union by rank:
- **Find**: O(α(n)) amortized
- **Union**: O(α(n)) amortized
- **is_same_set**: O(α(n)) amortized

Where α(n) is the inverse Ackermann function, which grows extremely slowly (effectively constant for all practical values of n).

### API Methods

1. `__init__(self, size)`: Initialize with `size` disjoint sets
2. `find_set(self, i)`: Find the representative/root of element `i`'s set
3. `is_same_set(self, i, j)`: Check if elements `i` and `j` are in the same set
4. `union_set(self, i, j)`: Merge the sets containing elements `i` and `j`

## Testing Approach

The project uses an unconventional but effective testing method:
- `test.py` solves a Codeforces problem ([Contest 1167, Problem C](https://codeforces.com/contest/1167/problem/C))
- This problem extensively tests the Union-Find implementation under competitive programming constraints
- The test handles up to 250,000 elements and operations, validating both correctness and performance

### Test Problem Summary
The test reads groups of people and uses Union-Find to:
1. Merge groups that share members
2. Count the size of each connected component
3. Output the group size for each person

## Motivation

Created due to dissatisfaction with existing Python implementations of Union-Find. This implementation prioritizes:
- Correctness (based on well-established textbook algorithms)
- Performance (includes both major optimizations)
- Simplicity (clean, minimal code)
- Real-world validation (tested on competitive programming problems)

## Notes for Development

- The implementation is complete and battle-tested
- Code is minimal and focused (25 lines for core logic)
- Both optimizations (path compression + union by rank) are properly implemented
- Zero-indexed: elements are numbered from 0 to size-1
- No external dependencies (pure Python)
