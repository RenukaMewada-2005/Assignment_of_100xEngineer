# Resource: Longest Consecutive Sequence

- Source: LeetCode
- Source Type: Coding Problem
- Title: Longest Consecutive Sequence
- URL: https://leetcode.com/problems/longest-consecutive-sequence/description/

## Raw Content
The problem asks for the length of the longest consecutive-elements sequence in an unsorted integer array. The solution should run in O(n) time.
A key approach is to store all numbers in a HashSet for O(1) average-time lookup. 
The main insight is to avoid starting a sequence from every number. Only sequence starting points are processed, allowing the overall 
solution to achieve O(n) average time.
