# Notes - 13. Roman to Integer

## Problem Statement
Given a Roman numeral string `s`, convert it to an integer.

## Symbol Values
`I = 1`, `V = 5`, `X = 10`, `L = 50`, `C = 100`, `D = 500`, `M = 1000`

## Working Logic
- Traverse `s` from left to right and look up `current = value(s.charAt(i))`.
- If a smaller numeral appears before a larger one (`i + 1 < s.length() && current < value(s.charAt(i + 1))`), subtract `current` from `total` (handles `IV`, `IX`, `XL`, `XC`, `CD`, `CM`).
- Otherwise, add `current` to `total`.
- Return `total`.

## Complexity
- **Time Complexity:** `O(n)`
- **Space Complexity:** `O(1)`
