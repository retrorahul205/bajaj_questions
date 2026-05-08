# Coding Problems

A bunch of coding problems I've been solving in Java — mostly from LeetCode and Codeforces. I've been organizing them by day as I go through them, plus a mixed folder for random problems I tackle outside the daily grind.

---

## What's in here

### Day-1 — Sliding Window
Getting comfortable with the sliding window pattern. Fixed size, variable size, two pointers — the works.

- `FindPairWithKSum.java` — find two numbers that add up to K
- `FixedSizeSlidingWindow.java` — classic fixed-window problems
- `MaxSubArray.java` — max subarray sum (basically Kadane's)
- `SlidingWindowTwoPointers.java` — sliding window + two pointer combo
- `VariableSizeSlidingWindow.java` — when the window size isn't fixed
- `VariableSizeSubarray.java` — subarray problems with variable conditions

### Day-2 — Arrays
Prefix sums, range queries, array splitting — the bread and butter of array problems.

- `EquilibiriumIndex.java` — find the index where left sum equals right sum
- `RangeSum.java` — range sum queries
- `SplitArray.java` — split arrays based on some condition

### Day-3 — Search + OOP
A mix of binary search and some Java OOP concepts I was revisiting.

- `BinarySearch.java` — binary search from scratch
- `Inherit.java` — inheritance demo
- `MethodOver.java` — method overloading
- `OverrideMethod.java` — method overriding

### Day-4 — More Arrays
Circular arrays and Kadane's algorithm proper.

- `Circular.java` — problems on circular arrays
- `Kadane.java` — Kadane's algorithm, clean implementation

### Day-5 — Strings (LeetCode)
A focused day on string problems. Anagrams, palindromes, permutations.

- `PermutationInString567.java` — LC 567
- `RansomNote383.java` — LC 383
- `ReverseString344.java` — LC 344
- `ValidAnagram242.java` — LC 242
- `ValidPalindrome125.java` — LC 125
- `ValidPalindromeII680.java` — LC 680

### Day-6 — Linked Lists + Strings
- `AddTwoNumbers.java` — LC 2, adding numbers stored in linked lists
- `lps.java` — longest palindromic substring stuff

### Day-7 — Misc
- `firstUniqChar` — LC 387, first non-repeating character
- `numOfSubArray` — counting subarrays with certain properties

---

### Mix Problems
These are LeetCode classics I've been solving in no particular order — good for revision and interview prep.

| Problem | LeetCode |
|---|---|
| Best Time to Buy and Sell Stock | #121 |
| Climbing Stairs | #70 |
| Coin Change | #322 |
| Contains Duplicate | #217 |
| Course Schedule | #207 |
| Daily Temperatures | #739 |
| House Robber | #198 |
| Longest Palindromic Substring | #5 |
| Longest Substring Without Repeating | #3 |
| Maximum Subarray | #53 |
| Merge Two Sorted Lists | #21 |
| Number of Islands | #200 |
| Product of Array Except Self | #238 |
| Reverse Linked List | #206 |
| Search in Rotated Sorted Array | #33 |
| Top K Frequent Elements | #347 |
| Trapping Rain Water | #42 |
| Two Sum | #1 |
| Valid Parentheses | #20 |

---

### Practice — Codeforces
Easy to medium Codeforces problems. Good for warming up or when I just want to solve something quick.

`ABBB`, `Anton and Danik`, `Anton and Polyhedrons`, `Beautiful Matrix`, `Books`, `Boredom`, `Boy or Girl`, `Calculating Function`, `Domino Piling`, `Flowers`, `Football`, `George and Accommodation`, `Helpful Maths`, `HQ9+`, `I Wanna Be the Guy`, `In Search of an Easy Problem`, `Kefa and First Steps`, `Kill the Monster`, `Less or Equal`, `Nearly Lucky Number`, `Next Round`, `Petya and Strings`, `Puzzles`, `Soldier and Bananas`, `String Task`, `Sum of Cubes`, `Sum of Round Numbers`, `Team`, `Translation`, `Triple`, `Two Gram`, `Way Too Long Words`, `Word Capitalization`, `Word`

---

## Running the code

Every file has a `main` method so you can just compile and run directly:

```bash
javac Day-1/MaxSubArray.java
java Day-1.MaxSubArray
```

## Topics I'm covering

- Arrays, Strings, Linked Lists
- Sliding Window & Two Pointers
- Binary Search
- Dynamic Programming
- Graphs (DFS/BFS)
- Greedy, Backtracking, Bit Manipulation