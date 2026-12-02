# leetcode.problem.87

The solution uses recursion and dynamic programming (memoization) to determine whether one string can be transformed into another by repeatedly splitting and swapping substrings. It also checks character frequencies to eliminate impossible cases early.

Complexity Analysis

- Time Complexity: Approximately \(O(n^4)\) with substring creation and sorting overhead.
- Space Complexity: \(O(n^3)\) for memoization and recursive calls in the worst case.
