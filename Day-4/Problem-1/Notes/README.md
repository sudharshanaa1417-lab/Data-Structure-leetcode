# Notes - 387. First Unique Character in a String

Handwritten notes image: `Leetcode 387.jpg`

## Problem Statement
Given a string `s`, find the first non-repeating character in it and return its index. If it does not exist, return `-1`.

## Examples
- `s = "leetcode"` -> `0` (`'l'` appears once at index 0)
- `s = "loveleetcode"` -> `2` (`'v'` appears once at index 2)
- `s = "aabb"` -> `-1`

## Approaches (from Handwritten Notes)
1. **Brute Force (Nested Loops):**
   - For each character `ch = s.charAt(i)`, count occurrences across the string using an inner loop.
   - Return `i` as soon as `count == 1`.
   - Time Complexity: `O(n^2)`
2. **Frequency Array (Optimal):**
   - Create `int[] freq = new int[26];`.
   - First pass: increment `freq[s.charAt(i) - 'a']++` for every character.
   - Second pass: iterate `i` from `0` to `s.length() - 1` and return `i` if `freq[s.charAt(i) - 'a'] == 1`.
   - If none found, return `-1`.

## Complexity
- **Time Complexity:** `O(n)`
- **Space Complexity:** `O(1)` (fixed array of size 26)
