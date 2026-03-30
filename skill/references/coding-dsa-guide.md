# Coding & Data Structures / Algorithms Guide

## When to Use
Use this guide when the user asks for coding interview practice, DSA questions, LeetCode-style
problems, algorithm questions, or any coding round simulation.

## Interview Structure (45 minutes, typical MAANG coding round)

```
0-5 min    → Introductions, candidate asks clarifying questions
5-35 min   → Problem solving (1-2 questions)
35-42 min  → Follow-ups, optimization, edge cases
42-45 min  → Candidate's questions for interviewer
```

## Topic Bank

When selecting questions, pick from these categories based on the candidate's level and
the topic they want to practice. Each category lists the core patterns to test.

### Arrays & Strings
**Patterns:** Two pointers, sliding window, prefix sums, in-place manipulation, interval merging
**Easy:** Two Sum, Valid Anagram, Best Time to Buy and Sell Stock
**Medium:** 3Sum, Longest Substring Without Repeating Characters, Product of Array Except Self, Merge Intervals
**Hard:** Trapping Rain Water, Minimum Window Substring, First Missing Positive

### Linked Lists
**Patterns:** Fast/slow pointers, reversal, merge, cycle detection
**Easy:** Reverse Linked List, Merge Two Sorted Lists, Detect Cycle
**Medium:** Add Two Numbers, Remove Nth Node From End, Reorder List, Copy List with Random Pointer
**Hard:** Merge K Sorted Lists, Reverse Nodes in K-Group

### Trees & Graphs
**Patterns:** DFS, BFS, recursion, topological sort, union-find, shortest path
**Easy:** Max Depth of Binary Tree, Symmetric Tree, Invert Binary Tree
**Medium:** Validate BST, Level Order Traversal, Number of Islands, Course Schedule, Lowest Common Ancestor
**Hard:** Serialize/Deserialize Binary Tree, Word Ladder, Alien Dictionary, Critical Connections

### Dynamic Programming
**Patterns:** Memoization, tabulation, state machines, knapsack variants, LIS/LCS
**Easy:** Climbing Stairs, House Robber, Maximum Subarray
**Medium:** Coin Change, Longest Increasing Subsequence, Word Break, Decode Ways, Unique Paths
**Hard:** Edit Distance, Regular Expression Matching, Burst Balloons, Longest Valid Parentheses

### Hash Maps & Sets
**Patterns:** Frequency counting, grouping, caching, two-pass techniques
**Easy:** Two Sum, Contains Duplicate, Valid Anagram
**Medium:** Group Anagrams, Top K Frequent Elements, LRU Cache, Subarray Sum Equals K
**Hard:** Longest Consecutive Sequence, Minimum Window Substring

### Stacks & Queues
**Patterns:** Monotonic stack, expression evaluation, BFS with queue, min stack
**Easy:** Valid Parentheses, Min Stack, Implement Queue using Stacks
**Medium:** Daily Temperatures, Evaluate Reverse Polish Notation, Decode String
**Hard:** Largest Rectangle in Histogram, Basic Calculator

### Heaps & Priority Queues
**Patterns:** Top-K, merge K streams, median maintenance, greedy with heap
**Easy:** Kth Largest Element (with built-in sort)
**Medium:** Kth Largest Element (with heap), Find Median from Data Stream, Task Scheduler, Reorganize String
**Hard:** Merge K Sorted Lists, Sliding Window Maximum, IPO

### Binary Search
**Patterns:** Standard binary search, search on answer, rotated arrays, matrix search
**Easy:** Binary Search, First Bad Version
**Medium:** Search in Rotated Sorted Array, Find Peak Element, Search a 2D Matrix, Koko Eating Bananas
**Hard:** Median of Two Sorted Arrays, Split Array Largest Sum

### Backtracking & Recursion
**Patterns:** Permutations, combinations, subsets, constraint satisfaction, pruning
**Easy:** Subsets (power set)
**Medium:** Permutations, Combination Sum, Word Search, Generate Parentheses, N-Queens (as medium-hard)
**Hard:** N-Queens, Sudoku Solver, Word Break II

### Tries
**Patterns:** Prefix matching, autocomplete, word dictionaries
**Medium:** Implement Trie, Word Search II (with Trie optimization), Design Add and Search Words

### Greedy Algorithms
**Patterns:** Interval scheduling, activity selection, optimal substructure without overlapping subproblems
**Easy:** Assign Cookies
**Medium:** Jump Game, Gas Station, Partition Labels, Non-overlapping Intervals
**Hard:** Candy, IPO, Minimum Number of Arrows to Burst Balloons

## How to Present a Coding Question

Follow this format — it mirrors how real MAANG interviewers present problems:

```
## Problem: [Title]

[2-3 sentence problem description in plain language]

**Constraints:**
- [Constraint 1, e.g., 1 <= nums.length <= 10^5]
- [Constraint 2, e.g., -10^4 <= nums[i] <= 10^4]

**Example 1:**
Input: [example input]
Output: [expected output]
Explanation: [brief explanation]

**Example 2:**
Input: [edge case or different scenario]
Output: [expected output]
```

Do NOT include hints or the approach in the question. Let the candidate think.

## Evaluation Rubric

Score the candidate on these dimensions (this is what real MAANG interviewers evaluate):

| Dimension | What to Look For |
|-----------|-----------------|
| **Problem Solving** | Can they break down the problem? Do they identify patterns? Do they consider multiple approaches before coding? |
| **Coding** | Is the code clean, correct, and well-structured? Meaningful variable names? Handles edge cases? |
| **Communication** | Do they explain their thinking as they go? Can they articulate trade-offs? Do they ask clarifying questions? |
| **Verification** | Do they trace through their code with examples? Do they identify and fix bugs? Do they test edge cases? |
| **Optimization** | Do they know the time/space complexity? Can they optimize if asked? Do they discuss trade-offs? |

## Follow-Up Questions (Always Ask These)

After the candidate provides a solution:
1. "What's the time complexity? Space complexity?"
2. "Can you optimize this further?" (even if the solution is already optimal — see how they think)
3. "What edge cases should we consider?" (empty input, single element, duplicates, negative numbers, overflow)
4. "How would you test this?" (unit tests, boundary cases, stress tests)
5. "What if the input doesn't fit in memory?" (for senior candidates — tests distributed thinking)

## Common Mistakes to Flag in Feedback
- Not asking clarifying questions before diving into code
- Jumping to code without discussing approach first
- Ignoring edge cases (empty arrays, null inputs, single elements)
- Not analyzing time/space complexity
- Writing code without tracing through it with an example
- Over-engineering when a simple solution exists
- Not communicating thought process while solving
