# Notes - 2351. First Letter to Appear Twice

Handwritten notes image: `Leetcode 2351.jpg`

## Problem Statement
Given a string `s` consisting of lowercase English letters, return the first letter to appear twice (the letter whose second occurrence has the smallest index).

## Examples
- `s = "abccbaacz"` -> `'c'` (`'c'` appears twice first at indices 2 and 3)
- `s = "abcdd"` -> `'d'`

## Working Logic (from Handwritten Notes)
- Maintain a `boolean[] visited = new boolean[26];` array initialized to `false`.
- Loop through `s` from `i = 0` to `s.length() - 1`:
  - Get `char ch = s.charAt(i);`.
  - If `visited[ch - 'a']` is already `true`, return `ch` immediately (or print and `break` in standalone `main`).
  - Otherwise, mark `visited[ch - 'a'] = true;`.

## Complexity
- **Time Complexity:** `O(n)`
- **Space Complexity:** `O(1)` (fixed boolean array of size 26)
