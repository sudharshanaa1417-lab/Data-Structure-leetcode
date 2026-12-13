# 28. Find the Index of the First Occurrence in a String

- **Difficulty:** Easy
- **Screenshot:** `Leetcode 28.png`

## Java Solution
```java
class Solution {
    public int strStr(String haystack, String needle) {
        for (int i = 0; i <= haystack.length() - needle.length(); i++) {
            if (haystack.substring(i, i + needle.length()).equals(needle)) {
                return i;
            }
        }
        return -1;
    }
}
```