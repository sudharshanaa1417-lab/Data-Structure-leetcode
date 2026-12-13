# Notes - 151. Reverse Words in a String

## Problem Statement
Given an input string `s`, reverse the order of the words. Return a string of the words in reverse order concatenated by a single space, with no leading/trailing spaces or extra spaces between words.

## Examples
- `s = "the sky is blue"` -> `"blue is sky the"`
- `s = "  hello world  "` -> `"world hello"`

## Working Logic
- Call `s.trim()` to remove leading and trailing whitespace.
- Split by `"\\s+"` (regex for one or more spaces) to handle multiple spaces between words cleanly.
- Iterate backward from `words.length - 1` down to `0`, appending each word followed by `" "`.
- Call `result.trim()` at the end to remove the trailing space.

## Complexity
- **Time Complexity:** `O(n)` to split/traverse (using `StringBuilder` avoids `O(n^2)` string concatenation)
- **Space Complexity:** `O(n)`
