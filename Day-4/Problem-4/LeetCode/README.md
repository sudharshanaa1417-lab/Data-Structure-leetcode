# 1347. Minimum Number of Steps to Make Two Strings Anagram

- **Difficulty:** Medium
- **Screenshot:** `Leetcode 1347.png`

## Java Solution
```java
class Solution {
    public int minSteps(String s, String t) {
        int[] freq = new int[26];
        for (int i = 0; i < s.length(); i++) {
            freq[s.charAt(i) - 'a']++;
        }
        for (int j = 0; j < s.length(); j++) {
            freq[t.charAt(j) - 'a']--;
        }

        int count = 0;
        for (int i = 0; i < 26; i++) {
            if (freq[i] < 0) {
                count = count + -freq[i];
            }
        }
        return count;
    }
}
```