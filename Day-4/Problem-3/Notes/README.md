# Notes - 28. Find the Index of the First Occurrence in a String

## Problem Statement
Given two strings `needle` and `haystack`, return the index of the first occurrence of `needle` in `haystack`, or `-1` if `needle` is not part of `haystack`.

## Examples
- `haystack = "sadbutsad"`, `needle = "sad"` -> `0` (`"sad"` occurs at index 0 and 6; first is 0)
- `haystack = "leetcode"`, `needle = "leeto"` -> `-1`

## Working Logic
- Slide a window of size `needle.length()` across `haystack` from `i = 0` up to `haystack.length() - needle.length()`.
- At each index `i`, extract `haystack.substring(i, i + needle.length())` and compare it with `needle` using `.equals()`.
- If it matches, return `i` immediately (since we want the first occurrence).
- If the loop finishes without a match, return `-1`.

## Complexity
- **Time Complexity:** `O((n - m + 1) * m)` where `n = haystack.length()`, `m = needle.length()`
- **Space Complexity:** `O(m)` (due to `substring` creating a string of length `m`)
