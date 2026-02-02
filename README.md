Experiment 1.2: Competitive Coding

This repository contains solutions to three competitive coding problems implemented using Python, focusing on efficient algorithms and clean logic.

1. Search Insert Position

Language: Python

Logic:
I used binary search to locate the target element in the sorted array. If the target was found, I returned its index. If not, I returned the position where the target should be inserted to maintain sorted order. The left pointer naturally ended at the correct insert position.

Time Complexity:
O(log n)

2. Find Minimum in Rotated Sorted Array

Language: Python

Logic:
I applied binary search to determine which half of the rotated array contained the minimum element. By comparing the middle element with the rightmost element, I narrowed the search space until both pointers converged at the minimum value.

Time Complexity:
O(log n)

3. Find the Duplicate Number

Language: Python

Logic:
I treated the array as a linked list and used Floyd’s Tortoise and Hare cycle detection algorithm. Since one number is duplicated, a cycle must exist. I first detected the cycle and then found its entry point, which corresponds to the duplicate number.

Time Complexity:
O(n)
