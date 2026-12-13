# Notes - 58. Length of Last Word

Handwritten notes image: `Leetcode 58.jpg` (top section of the notebook page)

## Problem Statement
Given a string `s` consisting of words and spaces, return the length of the last word in the string.

## Examples
- `s = "Hello World"` -> `5` (`"World"`)
- `s = "   fly me   to   the moon  "` -> `4` (`"moon"`)
- `s = "luffy is still joyboy"` -> `6` (`"joyboy"`)

## Working Logic (from Handwritten Notes)
- Trim leading and trailing spaces with `s.trim()`.
- Split into words on one or more whitespace characters using `.split("\\s+")`.
- Take the last element `String last = words[words.length - 1];`.
- Return `last.length()`.

## Complexity
- **Time Complexity:** `O(n)`
- **Space Complexity:** `O(n)`
