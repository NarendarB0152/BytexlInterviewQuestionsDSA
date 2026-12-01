# First Unique Customer in a Queue

## Problem Statement

A customer support system receives customer IDs one by one. Some customers may contact the support system multiple times.

After receiving each customer ID, identify the first customer whose ID has appeared exactly once among all the customer IDs received so far.

If no such customer exists, print `-1`.

Write a Java program to solve this problem.

## Input Format

- The first line contains an integer `N`, representing the total number of customer arrivals.
- The second line contains `N` space-separated integers representing the customer IDs in their arrival order.

## Output Format

Print `N` space-separated integers, where the ith integer represents the first non-repeating customer ID after processing the first i customer arrivals.

If no non-repeating customer ID exists, print `-1` at that position.

## Constraints

- 1 ≤ N ≤ 100,000
- 1 ≤ Customer ID ≤ 1,000,000

## Sample Test Case 1

**Input:**

```
7
101 102 101 103 102 103 104
```

**Output:**

```
101 101 102 102 103 -1 104
```

**Explanation:**

| Customer Arrival | Customers Received | First Unique Customer |
|---|---|---|
| 101 | 101 | 101 |
| 102 | 101, 102 | 101 |
| 101 | 101, 102, 101 | 102 |
| 103 | 101, 102, 101, 103 | 102 |
| 102 | 101, 102, 101, 103, 102 | 103 |
| 103 | 101, 102, 101, 103, 102, 103 | -1 |
| 104 | 101, 102, 101, 103, 102, 103, 104 | 104 |

## Sample Test Case 2

**Input:**

```
5
10 20 30 40 50
```

**Output:**

```
10 10 10 10 10
```

## Sample Test Case 3

**Input:**

```
5
10 10 10 10 10
```

**Output:**

```
10 -1 -1 -1 -1
```

## Sample Test Case 4

**Input:**

```
6
1 2 1 3 2 4
```

**Output:**

```
1 1 2 2 3 3
```

## Sample Test Case 5

**Input:**

```
1
100
```

**Output:**

```
100
```

## Requirements

- Read input dynamically from the user.
- Use appropriate Java data structures.
- Handle all edge cases.
- Avoid unnecessary nested loops.
- Explain the time and space complexity of your solution.
