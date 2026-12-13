# Notes - 392. Is Subsequence

Handwritten notes image: `Leetcode 392.jpg` (bottom section of the notebook page)

## Problem Statement
Given two strings `s` and `t`, return `true` if `s` is a subsequence of `t`, or `false` otherwise.

## Examples
- `s = "abc"`, `t = "ahbgdc"` -> `true`
- `s = "axc"`, `t = "ahbgdc"` -> `false`

## Working Logic (from Handwritten Notes)
- Use two pointers: `i = 0` for `s` and `j = 0` for `t`.
- Loop while `i < s.length() && j < t.length()`:
  - If `s.charAt(i) == t.charAt(j)`, advance `i++`.
  - Always advance `j++`.
- After the loop, `s` is a subsequence of `t` if all characters of `s` were matched (`i == s.length()`).

## Complexity
- **Time Complexity:** `O(n)` where `n = t.length()`
- **Space Complexity:** `O(1)`
