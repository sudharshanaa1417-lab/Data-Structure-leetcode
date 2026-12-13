# Notes - 1189. Maximum Number of Balloons

Handwritten notes image: `Leetcode 1189.jpg`

## Problem Statement
Given a string `text`, use the characters of `text` to form as many instances of the word `"balloon"` as possible (using each character at most once).

## Examples
- `text = "nlaebolko"` -> `1`
- `text = "loonbalxballpoon"` -> `2` (`b:2, a:2, l:4, o:4, n:2`, min is `2`)
- `text = "leetcode"` -> `0`

## Working Logic (from Handwritten Notes)
- The word `"balloon"` requires:
  - `'b'`: 1
  - `'a'`: 1
  - `'l'`: 2
  - `'o'`: 2
  - `'n'`: 1
- Count character frequencies in `int[] freq = new int[26]`.
- Divide counts of `'l'` and `'o'` by `2` because each `"balloon"` needs two of each.
- Return the minimum across `b, a, l, o, n`:
  `Math.min(b, Math.min(a, Math.min(l, Math.min(o, n))))`

## Complexity
- **Time Complexity:** `O(n)`
- **Space Complexity:** `O(1)` (fixed array of size 26)
