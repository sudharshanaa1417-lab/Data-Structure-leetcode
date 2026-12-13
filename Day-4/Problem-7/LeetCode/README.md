# 58. Length of Last Word

- **Difficulty:** Easy
- **Screenshot:** `Leetcode 58.png`

## Java Solution
```java
class Solution {
    public int lengthOfLastWord(String s) {
        String[] words = s.trim().split("\\s+");
        String last = words[words.length - 1];
        return last.length();
    }
}
```