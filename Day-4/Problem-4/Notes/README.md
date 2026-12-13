# Notes - 1347. Minimum Number of Steps to Make Two Strings Anagram

## Problem Statement
Given two strings `s` and `t` of the same length, return the minimum number of steps (replacing any character in `t` with another character) to make `t` an anagram of `s`.

## Examples
- `s = "bab"`, `t = "aba"` -> `1` (replace one `'a'` in `t` with `'b'` -> `"bba"`)
- `s = "leetcode"`, `t = "practice"` -> `5`

## Working Logic
- Use a single `int[] freq = new int[26]` array to track net character differences between `s` and `t`:
  - Increment `freq[s.charAt(i) - 'a']++` for every character in `s`.
  - Decrement `freq[t.charAt(j) - 'a']--` for every character in `t`.
- Wherever `freq[i] < 0`, `t` has extra occurrences (`-freq[i]`) of that letter that are not in `s` and must be replaced.
- Sum `-freq[i]` for all `freq[i] < 0` to get the minimum steps.

## Complexity
- **Time Complexity:** `O(n)`
- **Space Complexity:** `O(1)` (fixed array of size 26)
