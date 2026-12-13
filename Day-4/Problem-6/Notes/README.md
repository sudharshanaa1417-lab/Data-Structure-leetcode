# Notes - 557. Reverse Words in a String III

## Problem Statement
Given a string `s`, reverse the order of characters in each word within a sentence while preserving whitespace and initial word order.

## Examples
- `s = "Let's take LeetCode contest"` -> `"s'teL ekat edoCteeL tsetnoc"`
- `s = "Mr Ding"` -> `"rM gniD"`

## Working Logic
- Split the sentence into words using `s.split(" ")`.
- Create a `StringBuilder result` to build the output sentence.
- For each word `words[i]`:
  - Wrap it in a `StringBuilder`, call `.reverse()`, and append it to `result`.
  - Append `" "` between words (`if (i < words.length - 1)`).
- Return `result.toString()`.

## Complexity
- **Time Complexity:** `O(n)`
- **Space Complexity:** `O(n)`
