# 151. Reverse Words in a String

- **Difficulty:** Medium
- **Screenshot:** `Leetcode 151.png`

## Java Solution
```java
class Solution {
    public String reverseWords(String s) {
        String[] words = s.trim().split("\\s+");
        String result = "";
        for (int i = words.length - 1; i >= 0; i--) {
            result = result + words[i] + " ";
        }
        return result.trim();
    }
}
```